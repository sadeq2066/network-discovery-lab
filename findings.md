# Findings
Local network information was collected using `ip a`.

The active network interface was identified as `wlan0`.

The host had working internet connectivity, confirmed by a successful ping test to `8.8.8.8`.

Neighbor discovery was performed using `ip neigh`, showing known local network neighbors and their reachability states.

A localhost Nmap scan was performed against `127.0.0.1`.

No open TCP ports were identified during the localhost scan.

Listening ports were reviewed using `ss -tulnp` to check for exposed local services.
