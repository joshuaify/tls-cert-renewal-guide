# TLS certificate renewal and troubleshooting

This runbook covers public TLS certificates for websites, control panels, webmail, and mail services. It applies to cPanel hosting and self-managed Linux servers. Replace example hostnames and paths with the values for your server.

Start by checking the certificate that clients actually receive. An expired certificate, an untrusted issuer, and a hostname mismatch need different fixes.

## 1. Inspect the live certificate

Use the hostname clients connect to. The `-servername` option sends SNI, which lets shared servers select the certificate for that hostname.

```bash
host=www.example.com
port=443

openssl s_client -connect "$host:$port" -servername "$host" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Check each service separately. Common ports include:

| Service | Host example | Port | TLS mode |
| --- | --- | ---: | --- |
| Website | `www.example.com` | 443 | TLS immediately |
| cPanel | `cpanel.example.com` | 2083 | TLS immediately |
| Webmail | `webmail.example.com` | 2096 | TLS immediately |
| IMAP | `mail.example.com` | 993 | TLS immediately |
| SMTP submission | `mail.example.com` | 465 | TLS immediately |
| SMTP submission | `mail.example.com` | 587 | STARTTLS |

For STARTTLS services, use the appropriate protocol option. For example:

```bash
openssl s_client -starttls smtp -connect mail.example.com:587 \
  -servername mail.example.com </dev/null
```

Use `curl -Iv https://www.example.com/` to check that the public HTTPS endpoint presents a certificate trusted by the local system and valid for that hostname. Avoid `-k` when verifying trust because it disables certificate validation.

Interpret the results:

- **Expired:** `notAfter` is earlier than the current time.
- **Hostname mismatch:** the requested hostname is not in the certificate's Subject Alternative Names (SANs).
- **Untrusted issuer:** the certificate may be self-signed or issued by a private CA. Cloudflare Origin CA certificates are intended for Cloudflare-to-origin traffic; browsers do not trust them when connecting directly to the origin.
- **Different certificates on different ports:** renew or deploy the certificate for each service. A website certificate does not prove that webmail, IMAP, or SMTP is configured with the same certificate.

## 2. Choose the renewal path

### cPanel hosting

In cPanel, open **SSL/TLS Status** and run AutoSSL if the account has that feature. From SSH, an account may also be able to start a check with:

```bash
uapi --output=jsonpretty SSL start_autossl_check
```

Check the result's `status`, `errors`, and `messages`. If it says the account does not have the `autossl` feature, the account cannot start AutoSSL through UAPI. Use another supported ACME method or ask the hosting administrator to enable AutoSSL. AutoSSL can provision certificates for web, mail, webmail, and other cPanel services when enabled for the account. See [cPanel's AutoSSL documentation](https://docs.cpanel.net/whm/ssl-tls/manage-autossl/).

### Self-managed Linux server

Use the ACME client that manages the web server configuration. For Certbot with Nginx or Apache, the installer can request and install a certificate:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

```bash
sudo certbot --apache -d example.com -d www.example.com
```

For a webroot setup, use HTTP-01 validation and the actual document root:

```bash
sudo certbot certonly --webroot -w /var/www/example \
  -d example.com -d www.example.com
```

HTTP-01 requires the ACME server to reach the hostname on port 80. Wildcard certificates require DNS-01 validation. See [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/).

### Wildcard or DNS-validated certificate with acme.sh

DNS-01 is useful when port 80 is unavailable or a wildcard certificate is needed. The example below uses acme.sh's Cloudflare DNS provider. Other DNS providers use different environment variables and plugins.

Create a Cloudflare API token restricted to the zone being validated. The acme.sh Cloudflare provider needs **Zone:Read**, **DNS:Read**, and **DNS:Edit** access. Avoid granting access to every zone when only one domain is needed. See [Cloudflare's API token guide](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) and the [acme.sh Cloudflare DNS provider](https://github.com/acmesh-official/acme.sh/blob/master/dnsapi/dns_cf.sh).

Enter the token at a hidden prompt in the same shell where acme.sh will run. Do not put the token in the prompt text or a command argument.

```bash
read -r -s -p "Cloudflare API token: " CF_Token
printf '\n'
export CF_Token
```

For a new certificate, request both the apex and wildcard names if both are needed. A wildcard covers one subdomain level, such as `mail.example.com`, but not `a.mail.example.com`.

```bash
"$HOME/.acme.sh/acme.sh" --issue --dns dns_cf --keylength ec-256 \
  -d example.com -d '*.example.com'
```

For an existing certificate, renew it using its original account and validation setup:

```bash
"$HOME/.acme.sh/acme.sh" --renew -d example.com --ecc
```

Then clear the token from the current shell:

```bash
unset CF_Token
```

Run the commands one at a time so the hidden prompt receives the token before the renewal starts. If a token is replaced, confirm that the new value is valid and that the saved acme.sh configuration is not still loading an old credential. Do not print or paste acme.sh domain configuration files: they can contain DNS API tokens. In particular, avoid sharing raw output from `acme.sh --info` because provider credentials may appear in it.

## 3. Install the issued certificate

Issuing a certificate and serving it are separate steps. Deploy the certificate, private key, and full chain to the service that terminates TLS, then reload that service using its normal configuration process.

For a self-managed Nginx or Apache server, Certbot's Nginx/Apache plugins handle installation and reload. If using `certonly`, configure the server to use the new certificate and full-chain files, then reload Nginx or Apache.

For cPanel, acme.sh provides a UAPI deployment hook. Run it as the cPanel account that owns the domain:

```bash
"$HOME/.acme.sh/acme.sh" --deploy -d example.com --ecc \
  --deploy-hook cpanel_uapi
```

The hook can deploy to matching cPanel sites. Review its include/exclude settings when a certificate covers multiple domains. A successful ACME issuance does not guarantee that every service was updated, so verify each live endpoint in the next section. See the [acme.sh cPanel UAPI deployment hook](https://github.com/acmesh-official/acme.sh/blob/master/deploy/cpanel_uapi.sh).

If the hosting provider's post-install hook reports an error, check both the cPanel UAPI result and the live certificate. Provider-specific hooks can fail even when cPanel installed the certificate successfully, or report success for some sites while others failed.

## 4. Verify deployment and renewal

Repeat the live certificate check from section 1 for every hostname and port clients use. Confirm that:

1. The issuer is the expected public CA.
2. `notBefore` and `notAfter` include the current date and a future expiry.
3. The SAN list contains each requested hostname.
4. Normal client verification succeeds. For HTTPS, run `curl -Iv https://www.example.com/` without `-k`.
5. Webmail and mail ports present a valid certificate, not only the website port.

Check the ACME client's scheduled renewal as well. For acme.sh:

```bash
"$HOME/.acme.sh/acme.sh" --list
crontab -l | grep acme.sh
```

For Certbot, use the system's configured timer and test the renewal configuration with:

```bash
sudo certbot renew --dry-run
```

## 5. Common failures

### Cloudflare DNS validation says `invalid domain`

In acme.sh's Cloudflare provider, this can mean the API could not resolve or read the configured zone. Check that:

- The token is active and actually reached the acme.sh process.
- The token has Zone:Read, DNS:Read, and DNS:Edit for the correct zone.
- A saved zone ID belongs to the same Cloudflare account and zone as the token.
- The public DNS zone is hosted by Cloudflare.
- An old token is not still stored in the acme.sh renewal configuration. The DNS provider can save `CF_Token` in a per-domain file. Check for an entry without printing its value, then remove only that stale line before retrying with the new token:

  ```bash
  conf="$HOME/.acme.sh/example.com_ecc/example.com.conf"
  if grep -q '^CF_Token=' "$conf"; then
    sed -i '/^CF_Token=/d' "$conf"
  fi
  ```

  The directory name differs for RSA certificates. Confirm the path for your account, but do not display the file contents. Read and export the replacement token in the same shell before retrying renewal.

The acme.sh message is generic. Use the ACME log carefully and redact credentials before sharing it. Avoid debug output until you know whether it includes request headers or secrets.

### Webmail shows a certificate warning while the certificate is not expired

Check the issuer and SAN. A Cloudflare Origin CA certificate can be valid for years but still be untrusted by a browser connecting directly to a DNS-only webmail hostname. Install a publicly trusted certificate for the service hostname, or configure the service to use the hosting provider's trusted service certificate. Do not make mail hostnames orange-cloud proxied as a substitute: Cloudflare's standard proxy does not proxy IMAP/SMTP ports.

### cPanel reports that AutoSSL is unavailable

The cPanel account may lack the AutoSSL feature. An account-level UAPI call cannot enable a feature that the hosting administrator has disabled. Use a supported DNS-validation deployment path if available, or ask the provider to enable AutoSSL or install the required service certificates.

### Certificate is renewed in the control panel but clients still see the old one

The service may be serving a different certificate, using a different SNI name, or terminating TLS at a proxy/load balancer. Check the exact public hostname and port. Confirm that the deployment target and reload action match the component that accepts the connection.

## Security notes

- Use a narrowly scoped DNS API token and rotate it if it is exposed.
- Never commit API tokens, private keys, or unredacted ACME logs.
- Do not type credentials into shell command text, screenshots, tickets, or chat. Use a hidden prompt or an appropriate secret store.
- Treat a certificate's private key as a secret. A public certificate can be shared; its private key cannot.
- Do not rely only on the certificate list in a control panel. Verify what clients receive over the network.
