# Cloudflare IP updater

The `Patch Cloudflare IP updater host` Gitea Actions workflow runs weekly on
Sunday at 05:00 UTC and can also be started manually. It uses the shared Ansible
workflow to update APT and upgrade packages on the configured Debian or Ubuntu
host.

The workflow connects to `cloudflare-ip-updater.home.arpa`. Configure the `SSH_PRIVATE_KEY` and
`DEPLOY_KNOWN_HOSTS` repository secrets (the known_hosts entry must use that
name). Set `SSH_PRIVATE_KEY_PASSPHRASE` too
if the key is encrypted. The workflow connects as `deploy`, which must accept
that key and have passwordless sudo. The `setup-deploy-user.sh` helper in the
homelab repository can set it up.
