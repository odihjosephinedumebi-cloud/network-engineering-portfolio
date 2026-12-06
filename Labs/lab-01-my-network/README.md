# Lab 01: Understanding My Network

## 1. Objective

The objective of this lab was to investigate my laptop's network configuration, understand IPv4 addressing and subnetting, test network connectivity, and examine MAC addresses and their role in network communication.

## 2. Setup

**Environment:**
- Operating System: Windows 11
- Terminal: Windows Command Prompt
- Network Adapter: Intel Dual Band Wireless-AC 7265
- Network Connection: Wi-Fi
- Editor: Visual Studio Code

**Tools and Commands:**
- ipconfig
- ipconfig /all
- ping
- Git and GitHub

## 3. Steps and Commands

### A. Inspecting IP Configuration

I used `ipconfig /all` to inspect my laptop's network configuration and identify its IPv4 address, subnet mask, default gateway, DNS server, and physical address.

My network configuration was:

| Parameter | Value |
|---|---|
| IPv4 Address | 172.20.10.3 |
| Subnet Mask | 255.255.255.240 |
| Prefix Length | /28 |
| Default Gateway | 172.20.10.1 |
| DNS Server | 172.20.10.1 |

Screenshot:

![IP Configuration](images/ipconfig.png)

### B. Testing Network Connectivity

I performed three ping tests to investigate connectivity at different levels.

**Test 1: External IP Address**

Command:

```cmd
ping 8.8.8.8
```
Result: Successful. Four packets were sent and received, with 0% packet loss.

Explanation: This confirmed that my laptop could reach an external IP address over the network.
Screenshot:

![Ping Tests](images/ping-test-1.png)

**Test 2: Loopback Address**

Command:

```cmd
ping 127.0.0.1
```

Result: Successful. Four packets were sent and received, with 0% packet loss.

Explanation: This tested the local TCP/IP stack on my computer and confirmed that it was responding correctly.
Screenshot:

![Ping Tests](images/ping-test-2.png)


**Test 3: Default Gateway**

Command:

```cmd
ping 172.20.10.1
```

Result: Successful. Four packets were sent and received, with 0% packet loss.

Explanation: This confirmed that my laptop could communicate with its default gateway.


Screenshot:

![Ping Tests](images/ping-test-3.png)


### C. Understanding MAC Addresses

A MAC address is a Layer 2 address associated with a network interface.

My wireless network adapter reported the following MAC address:

50-76-AF-XX-XX-XX

The first three octets (50-76-AF) form the Organizationally Unique Identifier (OUI).

The OUI lookup identified the registered manufacturer as Intel Corporate.

**MAC Addresses and Router Hops**

I learned that MAC addresses are used for communication within a local network.

When a packet passes through a router:

- The existing Layer 2 frame is removed.
- A new Layer 2 frame is created for the next network hop.
- The source and destination MAC addresses change.
- The source and destination IP addresses generally remain the same end-to-end.

This helped me understand the difference between Layer 2 addressing (MAC) and Layer 3 addressing (IP).

Screenshot:

![MAC Address and OUI Lookup](images/mac-address.png)

## 4. Verification

I used the following commands to verify my network configuration and connectivity.

| Command | Purpose | Result |
|---|---|---|
| ipconfig /all | Displays detailed network configuration | Successful |
| ping 172.20.10.1 | Tests connectivity to the default gateway | Successful |
| ping 127.0.0.1 | Tests the local TCP/IP stack | Successful |
| ping 8.8.8.8 | Tests connectivity to an external IP address | Successful |

All three ping tests returned four successful replies with 0% packet loss.

The results confirmed that my laptop could communicate with its gateway, its local TCP/IP stack was responding, and an external IP address was reachable.


## 5. What I Learned

Through this lab, I learned:

- How to inspect network configuration using ipconfig and ipconfig /all.
- How to use ping to test connectivity.
- The difference between testing a gateway, a loopback address, and an external IP address.
- The relationship between IPv4 addresses, subnet masks, and prefix lengths.
- How to calculate network addresses, broadcast addresses, and usable host ranges.
- Why a default gateway must be reachable on the local subnet.
- The difference between MAC addresses and IP addresses.
- How MAC addresses change across router hops while IP addresses generally remain unchanged end-to-end.
- How to use an OUI lookup to identify a registered manufacturer.

This lab strengthened my understanding of IPv4 networking, subnetting, and basic network troubleshooting.