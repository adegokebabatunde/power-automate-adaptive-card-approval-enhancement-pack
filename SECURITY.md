# Security Policy

## Supported versions

The latest released version on the default branch receives fixes. Older tagged
releases are provided as-is.

| Version | Supported |
| ------- | --------- |
| 1.0.x   | Yes       |
| < 1.0   | No        |

## Reporting a vulnerability or data exposure

This repository contains **documentation, templates, and structured starter
content only** — there is no executable runtime service. The most likely
"security" issue is therefore **accidental disclosure of sensitive data** in a
template, example, or sample file.

If you find any of the following, please report it privately **before** opening
a public issue:

- A real client or organization name, tenant ID, or domain
- A real user principal name, email address, or display name
- An internal URL, server name, or IP address
- Any credential, secret, key, or connection string

### How to report

1. Open a **private security advisory** through the repository's Security tab, or
2. Contact the maintainer directly through the profile listed on the repository.

Please include the file path, line number, and the nature of the exposure. We
aim to acknowledge reports within 5 business days and to remediate confirmed
data-exposure issues within 10 business days.

## Scope

In scope: data exposure in committed files, malicious content in templates,
misleading guidance that could cause an insecure configuration.

Out of scope: the security of Microsoft 365 itself, third-party tools referenced
in documentation, or configurations you derive from these templates in your own
tenant (always validate in a non-production environment first).
