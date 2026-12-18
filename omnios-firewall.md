# IPFilter Firewall Administration on OmniOS

OmniOS' native firewall is **IPFilter** (`ipf`), managed by the SMF service `svc:/network/ipfilter:default`. Rule syntax applies to OpenIndiana/illumos generally.

## Enable, disable, reload

```sh
svcadm enable ipfilter      # start firewall service (FMRI: network/ipfilter:default)
svcadm disable ipfilter     # stop entirely
svcadm disable -t ipfilter  # stop until next boot only
svcadm refresh ipfilter     # reload after rule changes

ipf -E                      # enable packet filtering in the kernel (without SMF)
ipf -D                      # disable packet filtering in the kernel (rules stay loaded)
ipf -V                      # version info
```

**Boot persistence (important):** the service's `svc.ipfd` framework only loads `/etc/ipf/ipf.conf` automatically when the policy is set to `custom`:

```sh
svccfg -s ipfilter:default setprop firewall_config_default/policy = astring: "custom"
svccfg -s ipfilter:default setprop firewall_config_default/custom_policy_file = astring: "/etc/ipf/ipf.conf"
svcadm refresh ipfilter
```

Without this, rules may load when running but **not after reboot**.

## Config files

| File | Purpose |
|---|---|
| `/etc/ipf/ipf.conf` | IPv4 packet filtering rules |
| `/etc/ipf/ipf6.conf` | IPv6 rules |
| `/etc/ipf/ipnat.conf` | NAT/redirection rules (`ipnat`) |
| `/etc/ipf/ippool.conf` | Named address pools (`ippool`) — referenced as `pool/13` etc. |

Rule order matters: **first match wins** unless rules use `quick`. The classic safe structure is "block dangerous/default first, allow specifics later", or default-deny with explicit passes.

## Open a port

```sh
# Allow inbound SSH, stateful
pass in quick on vioif0 proto tcp from any to any port = 22 flags S/SA keep state

# Allow inbound HTTPS from one source network
pass in quick on vioif0 proto tcp from 192.0.2.0/24 to any port = 443 flags S/SA keep state

# Allow inbound UDP (syslog receiver)
pass in quick on vioif0 proto udp from any to any port = 514 keep state
```

Apply:

```sh
ipf -Fa -f /etc/ipf/ipf.conf     # flush all rules, load file (immediate, no reboot)
```

`keep state` makes the firewall stateful: reply packets are allowed automatically, no `pass out` rule needed for them.

## Close a port / deny traffic

```sh
# Deny all inbound to a port, before any pass rules
block in quick proto tcp from any to any port = 23

# Deny outbound SMTP except from the mail relay
block out quick proto tcp from any to any port = 25
pass out quick proto tcp from 10.0.0.25 to any port = 25 keep state

# Default-deny inbound (put at the TOP of ipf.conf, then list passes after)
block in log all
pass in quick on lo0 all
pass in quick on vioif0 proto tcp from any to any port = 22 flags S/SA keep state
```

Flush (remove) all loaded rules without loading new ones: `ipf -Fa`. Flush state table too: `ipf -F st`.

## Allow / deny specific hosts

```sh
# Single host allowed to a service
pass in quick proto tcp from 192.0.2.10 to any port = 22 flags S/SA keep state

# Single host fully denied (before any pass rules)
block in quick from 203.0.113.66 to any

# Whole subnet denied
block in quick from 203.0.113.0/24 to any

# Outbound: allow this host to reach that host only on 5432
pass out quick proto tcp from any to 10.0.10.5 port = 5432 keep state
```

**Groups of hosts:** use address pools instead of long rules.

```sh
# /etc/ipf/ippool.conf
pool trusted ( name "adminsrc"; type hash; )
	{ ip 192.0.2.10; ip 192.0.2.11; ip 198.51.100.0/24; };
```
```sh
# ipf.conf — reference the pool
pass in quick proto tcp from pool/adminsrc to any port = 22 flags S/SA keep state
```
Load pools first: `ippool -F; ippool -f /etc/ipf/ippool.conf` (loaded automatically at boot from `/etc/ipf`).

## Firewall logging

### 1. Turn on logging per rule

Add the `log` keyword to any rule (`log` can also stand alone as the action):

```sh
block in log quick proto tcp from any to any port = 23
block in log body quick from 203.0.113.0/24 to any   # 'body' = first ~128 bytes of packet
pass in log quick proto tcp from any to any port = 22 keep state
```

### 2. Run the log reader (ipmon)

```sh
ipmon -D            # run as daemon: reads /dev/ipl, writes to syslog (facility local0)
ipmon -D /var/log/ipmon.log     # daemon writing straight to a file
ipmon -a            # one-shot: dump current buffer contents to stdout
ipmon -a -b         # also hex-dump packet bodies for 'log body' rules
```

The daemon is normally started by the ipfilter SMF service at boot; do not start a second one with `-a` while it runs.

### 3. Route to a dedicated file via syslog

In `/etc/syslog.conf` (separator must be a **TAB**, not spaces):

```
local0.debug				/var/log/ipmon.log
```

```sh
touch /var/log/ipmon.log
svcadm restart system-log
```

Syslog levels ipmon uses: `LOG_NOTICE` = packet logged and passed, `LOG_WARNING` = logged and blocked, `LOG_INFO` = rule where `log` itself is the action (packet neither passed nor blocked).

Rotate with `logadm` if using a dedicated file.

### 4. Turn logging off

- Remove the `log` keyword from the rules and reload (`ipf -Fa -f /etc/ipf/ipf.conf`), or
- Stop the reader: `pkill ipmon` (or the daemon stops with `svcadm disable ipfilter`), and
- Remove the `local0.debug` line from `/etc/syslog.conf`, then `svcadm restart system-log`.

## Inspect what is loaded

```sh
ipfstat                       # summary counters (blocked/passed)
ipfstat -io                   # list active in/out rules
ipfstat -hio                  # ... with hit counters per rule
ipfstat -t                    # live "top" of state table
ipfstat -sl                   # list state table entries
ipnat -l                      # NAT table
ipf -T list                   # kernel tunables (e.g. fr_tcpidletimeout)
ipf -T fr_tcpidletimeout,fr_tcpidletimeout=3600   # set a tunable
```

## Non-global zones

Each non-global zone has **two** ipfilter instances: the in-zone instance and the Global-Zone-controlled (GZ) instance. The zone can only manage its own; `ipf -Gz <zone>` (and `ipfstat -Gz <zone>`) operate on the GZ-controlled instance from the global zone. This is the mechanism behind per-zone firewall policies (rules under the zone's root cannot be overridden from inside the zone).

## Safety rules

- **Keep an existing session open** while applying new rules; test a fresh login before closing it.
- Use `svcadm disable -t ipfilter` as an instant "off switch" that self-heals at next boot when testing risky default-deny sets.
- `block in all` at the top of the file without a matching `pass` for your source IP is the classic self-lockout.
- Rules loaded with `ipf -f` are live immediately but **not** persistent unless the custom-policy properties above are set.

## Man pages

`ipf(8)`, `ipf(5)` (rule syntax), `ipfilter(7)`, `svc.ipfd(8)`, `ipmon(8)`, `ipnat(8)`, `ippool(8)`, `ipfstat(8)` — all browsable at man.omnios.org (see [omnios-manpages.md](omnios-manpages.md)).
