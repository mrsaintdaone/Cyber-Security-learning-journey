Packet tracer Lab 01
Goal: Connect two separate networks through a router.

## Topology
one router in the middle, two switches, and one laptop connected to each switch.

## assigning addressing the laptops

### Laptop 0
- IP Address: 192.168.10.11
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

### Laptop 1
- IP Address: 192.168.20.11
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.20.1

## Router Configuration

### GigabitEthernet0/0/0
- IP Address: 192.168.10.1
- Subnet Mask: 255.255.255.0
- Status: Up
- Protocol: Up

### GigabitEthernet0/0/1
- IP Address: 192.168.20.1
- Subnet Mask: 255.255.255.0
- Status: Up
- Protocol: Up

I configured both router interfaces using the Cisco CLI
and verified their status using the
`show ip interface brief` command.

## Troubleshooting

### Problem
Initially, I was unable to ping between the two
laptops, resulting in 100% packet loss.

### Cause
I incorrectly configured the default gateway
using the laptop's own IP address instead of
the router interface's IP address.

### Solution
I checked the router interfaces and corrected
the default gateway configuration.

### Lesson Learned
The default gateway must be the IP address of
the router interface connected to the laptop's
local network.

## Connectivity Testing

After correcting the default gateway configuration,
I successfully pinged between the two laptops
using the Command Prompt.

### Ping Results
- Packets Sent: 4
- Packets Received: 4
- Packets Lost: 0
- Packet Loss: 0%

### Outcome
The successful ping confirmed that both laptops
could communicate across two separate networks
through the router.

## Skills Developed

- Building a network using Cisco Packet Tracer.
- Connecting routers, switches and laptops.
- Configuring router interfaces using Cisco CLI.
- Assigning IP addresses and subnet masks.
- Configuring default gateways.
- Testing network connectivity using ping.
- Identifying and resolving network configuration errors.

## Conclusion

This project improved my understanding of how
routers connect separate networks and how default
gateways enable communication between them.

I also developed my troubleshooting skills by
identifying and correcting a configuration error
and successfully restoring network connectivity.
