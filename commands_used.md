# Commands Used

## Display network interfaces
ip a

Purpose:
Identify local IP addresses and active interfaces.

---

## Test internet connectivity
ping -c 4 8.8.8.8

Purpose:
Verify outbound network connectivity and packet response.

---

## Display neighbor table
ip neigh

Purpose:
Identify nearby network devices and MAC address mappings.

---

## Scan localhost with Nmap
nmap 127.0.0.1

Purpose:
Identify open TCP ports and exposed services on localhost.

---

## Review listening ports
ss -tulnp

Purpose:
Display active listening TCP/UDP services and associated processes.

---

## Save evidence files
> evidence/file.txt

Purpose:
Store investigation evidence for documentation and review.

---

## Display saved evidence
cat filename

Purpose:
Verify evidence contents after collection.
