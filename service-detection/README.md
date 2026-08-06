# Service & OS Detection

## Detect service versions on open ports
```bash
nmap -sV target
```

## Detect operating system
```bash
nmap -O target
```

## Aggressive scan (OS, version, scripts, traceroute)
```bash
nmap -A target
```

## Set version detection intensity (0-9, higher = more accurate but slower)
```bash
nmap -sV --version-intensity 9 target
```

## Light version detection (faster, less accurate)
```bash
nmap -sV --version-light target
```

## Guess OS even with limited data
```bash
nmap -O --osscan-guess target
```

## Combine SYN scan with service/OS detection
```bash
nmap -sS -sV -O target
```

## Save output in all formats (normal, XML, grepable)
```bash
nmap -sV -oA scan-results target
```
