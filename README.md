<div align="center">

# SSL Checker

**See when an SSL certificate expires and whether browsers will trust it.**

[Check a certificate](https://royalplugins.com/tools/ssl-checker/) · [All free tools](https://royalplugins.com/tools/) · [HTTP headers checker](https://royalplugins.com/tools/http-headers-checker/)

</div>

---

When a certificate expires or doesn't match the domain, visitors get a full-page browser warning instead of your site. Enter a domain here and you'll know in one check whether yours is healthy and how many days are left.

## What gets tested

- **Validity:** the certificate is in date.
- **Time left:** a warning at 30 days or fewer, and a fail at 7 or fewer.
- **Domain match:** the certificate covers the name you typed, including wildcards.
- **Trust chain:** the certificate links back to a recognized authority.
- **TLS version:** the connection uses TLS 1.2 or 1.3.
- **Key strength:** at least 2048-bit RSA or 256-bit ECDSA.

You also see the issuer, dates, cipher and every domain the certificate covers, with an overall grade from A to F.

## How to use it

1. Type a domain into the [SSL checker](https://royalplugins.com/tools/ssl-checker/).
2. Look at the days remaining and any failed test.
3. Renew or reinstall the certificate with your host, then check again.

## Questions

**Does the check run in my browser?**
No. You send us a domain name, and our server opens a secure connection to it on port 443.

**Will it remind me before the certificate expires?**
No. Each check is a one-off, so set a calendar reminder.

**Is a good certificate enough to secure WordPress?**
No. It protects the connection, not the site. [GuardPress](https://royalplugins.com/guardpress/), our paid plugin, covers the firewall, logins and malware scans.

## About this repository

This repository introduces the SSL checker and links to it. The checker itself is part of royalplugins.com.

---

More from Royal Plugins: [GuardPress](https://github.com/royalplugins/guardpress) · [HTTP headers checker](https://github.com/royalplugins/http-headers-checker) · [WordPress security scanner](https://github.com/royalplugins/wordpress-security-scanner) · [Hardening checklist](https://github.com/royalplugins/wordpress-hardening-checklist) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
