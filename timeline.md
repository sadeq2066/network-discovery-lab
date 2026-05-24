# Investigation Timeline

## Step 1
Created the network discovery lab folder structure.

## Step 2
Collected local IP and interface information using `ip a`.

## Step 3
Saved interface evidence into `evidence/ip_config.txt`.

## Step 4
Tested internet connectivity using `ping -c 4 8.8.8.8`.

## Step 5
Saved ping results into `evidence/ping_test.txt`.

## Step 6
Reviewed local neighbor information using `ip neigh`.

## Step 7
Saved neighbor discovery evidence into `evidence/arp_table.txt`.

## Step 8
Scanned localhost using `nmap 127.0.0.1`.

## Step 9
Saved Nmap scan results into `evidence/nmap_scan.txt`.

## Step 10
Reviewed listening services using `ss -tulnp`.

## Step 11
Saved listening port evidence into `evidence/listening_ports.txt`.

## Step 12
Documented findings, severity, and recommendations.
