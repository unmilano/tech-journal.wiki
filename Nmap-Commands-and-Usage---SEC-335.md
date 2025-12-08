# Nmap Commands and Usage

## Nmap Filters

### -p - Specifies a particular port or ports you are looking at

### -sS - sends a SYN packet in order to create a "half-open" scan. While fewer sites log this particular scan, you will need root privileges to build these packets. Also, it doesn't scan as much data.

### -sV - provides the version number of services on each port, also determines what service is running on each port.

### -A - runs OS detection, version detection, script scanning, and traceroute aganist the exposed ports.

### -Pn - does a version scan for any successfully discovered ports.