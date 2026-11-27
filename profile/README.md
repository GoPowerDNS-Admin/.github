# GoPowerDNS-Admin

A modern, self-hosted web UI for [PowerDNS](https://www.powerdns.com/). Written in Go, it ships as one binary or a multi-arch container.

**[Live demo](https://demo.gopowerdnsadmin.org/login)** · **[Documentation](https://docs.gopowerdnsadmin.org)** · **[Releases](https://github.com/GoPowerDNS-Admin/GoPowerDNS-Admin/releases)**

[![GoPowerDNS-Admin dashboard](https://raw.githubusercontent.com/GoPowerDNS-Admin/GoPowerDNS-Admin/main/screenshots/dashboard.jpg)](https://demo.gopowerdnsadmin.org/login)

## What it does

- Manage forward and reverse zones and their records. PTR records can be kept in sync automatically.
- Run the full DNSSEC lifecycle: enable signing, copy DS records and verify the trust chain.
- Log in with local accounts, LDAP or OIDC, with optional TOTP.
- Control who sees and edits what with roles, groups and zone tags.
- See every change in the activity log, and undo record changes.
- Switch between light and dark mode, or follow your operating system.

## Try it

The live demo resets every day. Log in as `admin` with the password `changeme`.

To run your own, pull the image and follow the [installation guide](https://docs.gopowerdnsadmin.org/docs/getting-started/installation/):

```bash
docker pull ghcr.io/gopowerdns-admin/gopowerdns-admin:latest
```

Images run on amd64, arm64 and armv7, so a Raspberry Pi works too.

## Get involved

Bug reports, ideas and pull requests are welcome in the [main repository](https://github.com/GoPowerDNS-Admin/GoPowerDNS-Admin). If the project helps you, a star helps others find it.
