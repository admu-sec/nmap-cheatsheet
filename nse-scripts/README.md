# NSE Scripts

## Run default safe scripts
```bash
nmap -sC target
```

## Run a specific script
```bash
nmap --script=http-title target
```

## Run scripts from a category
```bash
nmap --script=vuln target
```

## Check for common vulnerabilities
```bash
nmap --script=vuln -sV target
```

## Enumerate SMB shares and users
```bash
nmap --script=smb-enum-shares,smb-enum-users -p 445 target
```

## Check for SSL/TLS certificate info and weak ciphers
```bash
nmap --script=ssl-cert,ssl-enum-ciphers -p 443 target
```

## Brute-force common services (use carefully)
```bash
nmap --script=brute -p 21,22,23 target
```

## HTTP enumeration (title, headers, methods)
```bash
nmap --script=http-title,http-headers,http-methods -p 80,443 target
```

## Combine multiple script categories
```bash
nmap --script="default,safe,vuln" target
```

## List all available NSE scripts
```bash
nmap --script-help all
```
