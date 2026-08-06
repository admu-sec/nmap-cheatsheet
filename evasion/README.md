# Evasion & Timing

## Set timing template (0=slowest/stealthiest, 5=fastest/aggressive)
```bash
nmap -T2 target
```

## Fragment packets (evade simple packet filters)
```bash
nmap -f target
```

## Use a decoy to hide your real IP among fake ones
```bash
nmap -D RND:10 target
```

## Spoof source IP
```bash
nmap -S spoofed-ip target
```

## Spoof source port (bypass port-based firewall rules)
```bash
nmap -g 53 target
```

## Randomize target scan order
```bash
nmap --randomize-hosts target
```

## Set custom packet size (bypass size-based detection)
```bash
nmap --data-length 25 target
```

## Idle/zombie scan (fully blind, uses a third-party host)
```bash
nmap -sI zombie-host target
```

## Slow down scan to avoid IDS/IPS detection
```bash
nmap -T0 --scan-delay 5s target
```
