# Port Scanning

## Scan the top 100 most common ports
```bash
nmap --top-ports 100 target
```

## Scan the top 1000 ports (default)
```bash
nmap target
```

## Fast scan (fewer ports, quicker)
```bash
nmap -F target
```

## Scan ports in a specific order (sequential, not randomized)
```bash
nmap -r target
```

## Show only open ports
```bash
nmap --open target
```

## Scan the most common UDP ports
```bash
nmap -sU --top-ports 20 target
```

## Exclude specific ports from scan
```bash
nmap -p- --exclude-ports 22,80 target
```

## Scan multiple targets from a file
```bash
nmap -iL targets.txt
```

## Output results while scan is running (see progress)
```bash
nmap -v -p- target
```
