# SSH Bastion Hardening on OmniOS (OpenSSH)

Guidance for OpenSSH on OmniOS (verified against r151060-era OpenSSH 10.x defaults). The defaults are already good (ML-KEM hybrid KEX first, no DSA). Most of the work is access policy, not crypto tuning.

**First rule:** run `sshd -t` after any `pkg update` before relying on a restart — legacy options left in the config can stop the SSH service from starting after an upgrade (an explicit OmniOS upgrade-guide warning).

## sshd_config (bastion baseline)

```
ListenAddress 192.0.2.10          # mgmt-facing interface only
HostKey /etc/ssh/ssh_host_ed25519_key

PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
AuthenticationMethods publickey
UsePAM yes                        # keep for illumos account/audit handling

AllowGroups ssh-bastion
LoginGraceTime 20
MaxAuthTries 3
MaxSessions 4
# PerSourcePenalties is on by default since OpenSSH 9.8; tune with
# PerSourcePenalties / PerSourceMaxStartups

X11Forwarding no
AllowAgentForwarding no
AllowStreamLocalForwarding no
GatewayPorts no
PermitTunnel no
PermitUserEnvironment no

ClientAliveInterval 300
ClientAliveCountMax 2
LogLevel VERBOSE                  # logs key fingerprint / cert ID per login
Banner /etc/ssh/banner
```

## Match block: no-shell jump host

```
Match Group ssh-bastion
    PermitTTY no
    ForceCommand /usr/bin/false   # no shell; -J / -W still works
    AllowTcpForwarding yes        # required for ProxyJump
    PermitOpen 10.0.10.5:22 10.0.10.6:22
```

- `PermitOpen` takes **host:port pairs, not CIDRs**. It is the main thing that stops the bastion being a general pivot, so list targets explicitly.
- Clients use `ssh -J bastion target`, which needs no agent forwarding and no TTY on the bastion.

## Authentication hardening

- **SSH certificates** beat per-user authorized_keys once you have more than a handful of users: `TrustedUserCAKeys`, `AuthorizedPrincipalsFile`, short-lived certs, plus `RevokedKeys`.
- **FIDO2 keys** (`sk-ssh-ed25519@openssh.com`) with `PubkeyAuthOptions verify-required` force PIN/user verification. Server-side verification of sk keys does not need libfido2, but test on your build.
- **Fix locked accounts (illumos-specific):** accounts created with `useradd` have `*LK*` in `/etc/shadow`, and sshd refuses them even with a valid key. For key-only users set the NP (no password) state:
  ```sh
  passwd -N <user>
  ```

## Optional crypto pinning

Only worth it to exclude legacy algorithms for compliance. If you pin:

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,curve25519-sha256
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
HostKeyAlgorithms ssh-ed25519
```

- You must then keep the lists current and watch for old clients (network gear especially).
- Prefer subtract syntax if you only want to drop specific algorithms: `KexAlgorithms -diffie-hellman-group14-sha1`.
- Verify the result: `sshd -T` and `ssh -Q kex` / `ssh -Q cipher` / `ssh -Q mac`.
- If group-exchange KEX is still enabled, prune `/etc/ssh/moduli` to 3072 bits or more.

## OmniOS specifics

- **Firewall:** IPFilter — `svcadm enable ipfilter`, rules in `/etc/ipf/ipf.conf`, allow port 22 only from known source ranges. Keep console/out-of-band access while testing so you don't lock yourself out.
- **Audit:** enable `auditd` with the `lo` class in `/etc/security/audit_control` so logins land in BSM audit records alongside syslog.
- **Syslog:** route `auth.info` to a dedicated file in `/etc/syslog.conf`, or ship it to a remote collector. The bastion's logs are the ones an attacker will try to wipe.
- **Isolation:** run the bastion in its own zone (exclusive-IP lipkg or sparse) so a compromise doesn't land in the global zone.
- **Reload:** `svcadm refresh ssh` (or `svcadm restart ssh`). Keep an existing session open while you test a new login in a second one.
- **Patching:** keep `pkg update` on a regular cadence; a bastion must stay current on OpenSSH and OpenSSL.

## Runbook: sshd won't start

Work from the SMF side first, then the config, then a foreground run.

### 1. What SMF says

```sh
svcs -xv ssh
tail -50 /var/svc/log/network-ssh:default.log
```

If the service went to maintenance it **stays there until cleared**, even after the config is fixed:

```sh
svcadm clear ssh
```

The log usually has the exact sshd error. If it only says the method failed, continue.

### 2. Validate the config

```sh
svcprop -p start/exec ssh      # find the real binary path
/usr/lib/ssh/sshd -t           # adjust path if the above differs
/usr/lib/ssh/sshd -T | less    # effective config, if -t passes
```

`-t` prints the offending line number. With the hardening list above, the usual causes:

- **Legacy/removed option** left from an older config: `Bad configuration option` / `Unsupported option`.
- **Typo in an algorithm name** in KexAlgorithms/Ciphers/MACs/HostKeyAlgorithms — with a pinned list, one unknown name is fatal. Compare against `ssh -Q kex`, `ssh -Q cipher`, `ssh -Q mac`.
- **Bad Match block** — an option not allowed inside Match, or malformed `PermitOpen` (host:port pairs only, no CIDRs).
- **Bad ListenAddress** — typo, or address that doesn't exist yet (see step 4).
- **Host key file missing**, or readable by group/other — sshd refuses it.

### 3. Foreground run

If `-t` passes but the service still dies:

```sh
/usr/lib/ssh/sshd -D -ddd -p 2222
```

Alternate port, logs to stderr, handles one connection. Connect from a second session with `ssh -p 2222 ...`. A startup failure prints immediately; a login failure shows up when you connect.

### 4. Other bind/start failures

- **ListenAddress not up yet:** if the address isn't plumbed when ssh starts at boot, sshd gets `Cannot assign requested address` and exits. Check `ipadm show-addr`. Fixes: listen on `0.0.0.0` and restrict with ipf, or ensure the interface is configured before `network/ssh` (check `svcs -d ssh`).
- **Port already in use:** `netstat -an | grep '\.22 '`.
- **Privsep directory:** `/var/empty` must exist, be owned by root, and not be group/world writable.
- **Host keys:** if deleted, regenerate:
  ```sh
  ssh-keygen -t ed25519 -f /etc/ssh/ssh_host_ed25519_key -N ''
  ```
  If `HostKey` points at a type you removed, sshd won't start.
- **Syslog:** `grep sshd /var/adm/messages` or your redirected authlog.

Once fixed: `svcadm clear ssh` (if it was in maintenance), then `svcadm restart ssh`. Keep an existing session open while you test.
