# Install FileMaker Server on Linux

## Main purpose
This playbook installs (or upgrades) FileMaker Server on Ubuntu using the Assisted Install file.

Supports FileMaker Server 26 on Ubuntu 22.04 LTS and 24.04 LTS (amd64 / arm64).
Originally tested with FileMaker Server 21 on Ubuntu 22.04.

## Features
- checks the target is a supported Ubuntu release before doing anything
- copies and unpacks the FileMaker Server installer, auto-detecting the `.deb`
- generates `Assisted Install.txt` from variables (any Assisted Install key can be added)
- installs the necessary dependencies (adds `libxt6` on 22.04)
- installs FileMaker Server and its license certificate, or upgrades an existing install in place
- waits for the server to come up and reports the installed version
- (optional) gets a Let's Encrypt SSL certificate using Cloudflare DNS verification, imports it into FileMaker Server and sets up automatic renewal
- (optional) installs OttoFMS from the official Ottomatic APT repository
- removes the installer, Assisted Install file (contains the Admin Console password) and license copy afterwards
- optionally mounts SMB shares

# Steps

1. Make sure you have an Ansible connection to the target machine.
   Copy `inventory.yml.sample` to `inventory.yml` and edit it.
2. Put these files in the `files/` directory:
   - FileMaker Server installer zip for the target Ubuntu release (for example `fms_26.0.3.309_Ubuntu24_amd64.zip`)
   - FileMaker license certificate (`LicenseCert.fmcert`). A FileMaker 26 certificate is needed; older-version certificates won't license 26.
3. Copy `fms_vars.yml.sample` to `vars/fms_vars.yml` and edit it.
   Anything in `defaults/main.yml` can be overridden there. Assisted Install keys go under `assisted_install:`.
4. (optional) Copy `smb_shares.yml.sample` to `vars/smb_shares.yml`. If the file is missing, SMB mounting is skipped.
5. Run the playbook:

       ansible-playbook -i inventory.yml main.yml

   Use `--check --diff` first to preview, and `-K` if sudo needs a password.

## SSL certificate (Let's Encrypt + Cloudflare DNS)
Set `fms_ssl_enabled: true`, `fms_ssl_domain`, `fms_ssl_email` and `cloudflare_api_token`.
The token needs **Zone > DNS > Edit** on the zone that holds the domain (Cloudflare's "Edit zone DNS" template).
DNS verification means the server doesn't need to be reachable from the internet.

- Certbot (apt package + Cloudflare plugin) keeps its files in `/etc/letsencrypt`, and the packaged `certbot.timer` renews them.
- `/usr/local/sbin/fms-import-cert.sh` is the Certbot deploy hook. On each new or renewed certificate it imports the cert into
  FileMaker Server with `fmsadmin certificate import` and restarts the Database Server and web server
  (clients get `fms_ssl_restart_gracetime` seconds of warning). Set `fms_ssl_restart: false` to restart by hand instead.
- Admin Console credentials for the hook live in `/etc/fms-cert-hook.conf` (root only, mode 0600).
- Rerunning the playbook re-imports the cert only if FileMaker Server isn't already using it. That covers a reinstall too.
- `fms_ssl_staging: true` tests Cloudflare DNS and Certbot without using up Let's Encrypt rate limits. FileMaker Server
  only accepts certificates that chain to a CA in its trust store (`CStore/certifiedroot.pem`), so staging certificates
  are **not** imported (FMS would fail with error 20408). Set it back to `false` and rerun; the playbook replaces the
  staging certificate with a real one and imports it.

## OttoFMS
Set `ottofms_enabled: true`. OttoFMS is installed from `https://downloads.ottomatic.cloud/ottofms/apt` (the same
repository Otto's `install-linux.sh --repo` uses). Later Otto updates come through `apt upgrade`, or set `ottofms_state: latest`.
Pin a version with `ottofms_version`. After install, open `https://<domain>/otto/`.

## nginx and unattended-upgrades
FileMaker Server runs its own nginx and supplies the TLS key passphrase through a pipe only when it starts nginx
itself. If unattended-upgrades updates the `nginx` package, nginx gets restarted outside FileMaker's control, hangs,
and the Admin Console, WebDirect, Data API and OttoFMS go down. The playbook therefore excludes nginx from
unattended-upgrades (`/etc/apt/apt.conf.d/51filemaker-unattended-upgrades`). Update nginx deliberately, then run
`fmsadmin restart httpserver`.

## Upgrading an existing server
FileMaker Server 26 ships as a full installer that can also upgrade an existing installation.
Point `src_file` at the new zip and run the playbook again. Back up `Data/Databases`, `CStore/`
and any custom web server config before you do. When FileMaker Server is already installed, `Load Previous Configuration=1` is set automatically so the
existing configuration is kept. Plugins are not managed here.

## Assisted Install keys
Each key under `assisted_install` becomes `Key Name=value` (underscores become spaces).
The defaults match the `Assisted Install.txt` template shipped in the 26.0.3 installer zip, including
`Preserve_Firewall` (keep your own UFW rules), `FileMaker_Server_User` and `Deployment_Options: 4`
(command line tools only).
