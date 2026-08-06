# Scan Types

## TCP SYN scan (default, stealthy, requires root)
```bash
nmap -sS target
```

## TCP connect scan (no root required)
```bash
nmap -sT target
```

## UDP scan
```bash
nmap -sU target
```

## TCP ACK scan (firewall rule mapping)
```bash
nmap -sA target
```

## Scan all 65535 ports
```bash
nmap -p- target
```

## Scan specific ports
```bash
nmap -p 22,80,443 target
```

## Scan a port range
```bash
nmap -p 1-1000 target
```

## Combine TCP and UDP scan
```bash
nmap -sS -sU -p T:22,80,443,U:53,161 target
```
