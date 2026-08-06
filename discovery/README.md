# Host Discovery

## Ping sweep (discover live hosts on a subnet)
```bash
nmap -sn 192.168.1.0/24
```

## Skip host discovery (treat all hosts as up)
```bash
nmap -Pn target
```

## ARP scan (local network, fast and reliable)
```bash
nmap -PR 192.168.1.0/24
```

## TCP SYN ping (discovery via specific port)
```bash
nmap -PS22,80,443 target
```

## TCP ACK ping
```bash
nmap -PA80 target
```

## UDP ping
```bash
nmap -PU53 target
```

## ICMP echo ping only
```bash
nmap -PE target
```

## List targets without scanning (sanity check)
```bash
nmap -sL 192.168.1.0/24
```

## Reverse DNS resolution for a range
```bash
nmap -sL -R 192.168.1.0/24
```
