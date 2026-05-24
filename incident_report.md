# Incident Report

## Incident Summary

A network discovery investigation was performed on the local Kali Linux host.

The investigation focused on identifying local network configuration details, testing connectivity, reviewing nearby network neighbors, checking listening services, and scanning localhost for exposed ports.

## Investigation Performed

The following activities were completed:

- Local interface discovery using `ip a`
- Connectivity testing using `ping`
- Neighbor discovery using `ip neigh`
- Localhost scanning using `nmap`
- Listening port review using `ss -tulnp`

Evidence was collected and saved throughout the investigation.

## Findings

- The active network interface was identified as `wlan0`
- Internet connectivity was working successfully
- Neighbor discovery identified reachable local devices
- No open TCP ports were detected during the localhost Nmap scan
- No suspicious listening services were confirmed

## Severity

Low

## Recommendations

- Monitor listening ports regularly
- Investigate unexpected open services
- Maintain a baseline of normal network activity
- Use network scanning tools only on authorized systems

## Outcome

The network discovery workflow, evidence collection, and analyst documentation process were completed successfully.
