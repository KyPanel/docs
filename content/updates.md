---
title: Updates
description: How KyPanel and the operating system stay up to date.
---

A KyPanel server keeps itself up to date in two independent ways: KyPanel's own releases and the operating system's security updates. Nodes do both on their own.

## KyPanel releases

Settings: **Server Configuration › Basic Setup**.

| Setting | |
|---|---|
| Channel | **Stable** (default) gets a release once it has run on beta. **Beta** gets each release first. |
| Automatic | On by default. New releases install by themselves between 00:00 and 02:00 server time, before the nightly backups and the operating system update; a release with a security fix installs as soon as it's found. An update also waits for a running backup, restore or transfer. Off: you get a notification and install with **Update now**. |

Releases are numbered (0.2.0, 0.2.1); the same release, with the same package, moves from beta to stable. What's new in each one is in the [changelog](/changelog/) and shows in **Server Configuration › Basic Setup** before you install it. Which versions get fixes: [support policy](/support-policy/).

Every release is signed by KyPanel; the server checks the signature and the package checksum before anything runs. An update:

1. prepares with the panel still running: package repositories, new packages, SELinux policy, the webmail and phpMyAdmin releases. If this part fails, nothing the panel runs on has changed and the update just doesn't happen;
2. stops the panel and backs up its binaries, its database and the service configurations;
3. installs the new release; mail, DNS, FTP and the databases restart only when the update changes their configuration or packages;
4. checks that the panel answers, and **rolls everything back** if it doesn't.

While it runs, the panel shows an updating screen with the current step, and changes that would get in the way (another update, a system update, a server restore, starting or stopping services) wait until it ends. While the panel is stopped, its addresses on port 443 show the same screen, and the API answers `503` with `Retry-After`. Pages reload by themselves once the panel is back. How long an update takes depends on the server: the number of accounts, the services installed, disk and network speed. Sites keep running throughout.

If an update fails, the previous version comes back and the administrators get a notification. The log of each update is in `/var/lib/kypanel-updates/` on the server.

From the command line: `ky server update --check` shows whether an update is available and `ky server update` installs it. See [the CLI](/developers/cli/).

The channel and the automatic setting apply to the panel server and all of its nodes, so they always run the same version. Moving to a channel with an older release changes nothing until that channel catches up: a server never downgrades.

## Operating system updates

Every day around 04:00 server time KyPanel installs security updates. Turn it off in **Software › System Update** (on the server and its nodes at once).

| Source | What's installed |
|---|---|
| AlmaLinux, Rocky, CloudLinux, EPEL | Security fixes only |
| Ubuntu | The `-security` pocket |
| PHP, MariaDB, PowerDNS, Dovecot, Rspamd, nginx repositories | Every update of the pinned branch (patch releases) |

The update runs at the lowest CPU and disk priority, with a memory cap, so it never starves the sites. On a server with too little memory for the package manager the run fails with an error instead.

Afterwards the services still running an old binary or library are restarted (nginx, Apache, PHP-FPM, Exim, Dovecot, MariaDB, PowerDNS, Pure-FTPd, Rspamd, Valkey, app processes, cron, SSH). When a new kernel or system library needs a reboot, administrators are notified. **The server never reboots on its own**; reboot from **System Reboot** when it suits you.

**Update this server now** in **Software › System Update** starts a run immediately and shows its log.

Customers' own software (WordPress, plugins, an app's dependencies) is theirs to update.

## The KyPanel package mirror

PHP, nginx, MariaDB, PowerDNS, Dovecot and Rspamd don't come straight from their vendors: servers install them from
KyPanel's mirror at `updates.kypanel.com/repo`, which publishes the vendors' packages (with the vendors' own signatures)
as tested snapshots, signed by KyPanel. A new vendor version reaches your servers once KyPanel has installed it on
every supported distribution. The mirror follows the panel's channel: **beta** servers get a snapshot first, **stable** servers after it
passed.

If the mirror can't be reached during an install, the vendors' repositories are used instead.

### Security fast lane

When a fix can't wait for the next day, KyPanel publishes a **security advisory** on the mirror. Servers (and their
nodes) check for advisories every 15 minutes and install the update right away; the admins get a notification.
Turning off the operating system updates turns this off too.
