# Lab 02: Network Tools – DNS Investigation

## 1. Objective

To understand how DNS translates domain names into IP addresses, how Windows uses its DNS resolver cache, and how to troubleshoot DNS resolution problems using Command Prompt.

## 2. Setup

- Operating System: Windows 11
- Terminal: Command Prompt (CMD)
- Network: iPhone hotspot
- Configured DNS server: 172.20.10.1
- External DNS server tested: 8.8.8.8 (Google Public DNS)
- Additional DNS server tested: 1.1.1.1 (Cloudflare DNS)

## 3. Steps and Commands

### Test 1: DNS lookup using the default DNS server

**Command:**
```cmd
nslookup google.com
```

**What I observed:**

The command queried the default DNS server configured on my computer. The DNS server returned IP addresses for google.com.

**What it means:**

This demonstrated how my computer uses its configured DNS server to translate a domain name into an IP address.

![View nslookup screenshot](Images/nslookup-google.com.png)


### Test 2: DNS lookup using Google's public DNS server

**Command:**
```cmd
nslookup google.com 8.8.8.8
```

**What I observed:**

The command queried Google's public DNS server directly and returned IP addresses for google.com.

The IP addresses returned were different from those returned by my default DNS server.

**What it means:**

Different DNS servers can return different IP addresses for the same domain. Large services such as Google use multiple servers and content delivery systems. DNS responses can vary depending on location, network conditions, and load balancing.

The message "Server: UnKnown" appeared because Windows could not identify a hostname for the DNS server through a reverse DNS lookup. It does not automatically mean the DNS server is faulty.

![View nslookup screenshot](Images/nslookup-google.com-8.8.8.8.png)

### Test 3: Checking DNS resolution with ping

**Command:**
```cmd
ping google.com
```

**What I observed:**

Google.com resolved to `172.217.22.14`. All four ping requests received replies, with 0% packet loss.


**What it means:**

My computer successfully translated google.com into an IP address and communicated with the destination.
![View ping screenshot](Images/ping-google.com.png)

### Test 4: Displaying the DNS resolver cache

**Command:**
```cmd
ipconfig /displaydns
```

**What I observed:**

Before flushing the cache, the output contained several DNS records, including google.com.


**What it means:**

Windows stores recently resolved domain names and their IP addresses in its DNS resolver cache. This allows the computer to reuse previously obtained DNS information instead of always requesting a new lookup.
![View displaydns screenshot](Images/dns-before.png)

### Test 5: Flushing the DNS cache

**Command:**
```cmd
ipconfig /flushdns
```

**What I observed:**

Windows returned:

`Successfully flushed the DNS Resolver Cache.`
![View flushdns screenshot](Images/flushdns.png)


I then ran:

```cmd
ipconfig /displaydns
```

The previous google.com records were no longer present in the displayed cache.

**What it means:**

The command cleared the Windows DNS resolver cache. The remaining records were newly available or system-related records that appeared in the subsequent output.
![View displaydns screenshot](Images/dns-after.png)

## 4. Verification

I used IP-based and domain-based ping tests to verify network connectivity and DNS resolution.

**Command 1:**
```cmd
ping 8.8.8.8
```

The IP-based ping worked, confirming connectivity to Google's public DNS IP address.

**Command 2:**
```cmd
ping 1.1.1.1
```

All four requests received replies, with 0% packet loss.

**Command 3:**
```cmd
ping google.com
```

The domain resolved to 172.217.22.14, and all four requests received replies.

These results confirmed that my computer had network connectivity and could successfully resolve and reach google.com.

## 5. What Went Wrong

During an earlier DNS troubleshooting exercise, I experienced DNS request timeouts while Cloudflare's DNS server (`1.1.1.1`) was configured as my primary DNS server.

When I ran:

```cmd
nslookup google.com
```
```text
Server:  UnKnown
Address:  1.1.1.1

DNS request timed out.
    timeout was 2 seconds.
DNS request timed out.
    timeout was 2 seconds.
DNS request timed out.
    timeout was 2 seconds.
DNS request timed out.
    timeout was 2 seconds.
*** Request to UnKnown timed-out
```

The requests repeatedly timed out, meaning that my computer was not receiving DNS responses from the configured server within the expected time.
DNS traffic to that server was probably blocked or dropped somewhere, but it remains unproven.
To address this, I changed my DNS configuration from manual Cloudflare DNS to automatic DNS. My computer subsequently used the DNS server provided by my network, which was `172.20.10.1`.

During the current lab, I did not experience the previous DNS timeout problem.

I also tested Cloudflare's IP address again using:

```cmd
ping 1.1.1.1
```

All four ping requests received replies, with 0% packet loss.

I also successfully resolved and pinged `google.com`.

## 6. What I learned:

- Changing my DNS configuration to automatic allowed my computer to use the DNS server provided by my network.
- A successful ping to `1.1.1.1` confirms IP-level connectivity to Cloudflare, but does not independently confirm that its DNS service is responding.
- DNS timeouts and general network connectivity problems are not necessarily the same thing.
- nslookup bypasses the laptop's cache, but ping and browsers use it, and the cached google.com records had lifetimes counting down. 
Although changing to automatic DNS resolved the issue I was experiencing, I did not establish the exact technical cause of the original Cloudflare DNS timeouts.



## DHCP Configuration and Lease Renewal

### Objective
To examine how DHCP automatically assigns IP addresses and test the process of releasing and renewing an IP address.

### Commands Used
```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

### Initial Configuration
The initial `ipconfig /all` output showed that DHCP was enabled on the Wi-Fi adapter.

- IPv4 Address: 172.20.10.3
- Subnet Mask: 255.255.255.240
- Default Gateway: 172.20.10.1
- DHCP Server: 172.20.10.1
- DNS Server: 172.20.10.1

### Troubleshooting Process

1. Ran `ipconfig /all` to inspect the existing network configuration.
2. Ran `ipconfig /release` to release the current DHCP-assigned IP configuration.
3. Confirmed that the Wi-Fi adapter's default gateway became blank.
4. Ran `ipconfig /renew` to request a new IP configuration from the DHCP server.

### Result
The DHCP renewal process completed successfully. My computer received an IPv4 address of 172.20.10.3, with the subnet mask 255.255.255.240 and default gateway 172.20.10.1.

Interestingly, the DHCP server assigned the same IP address after renewal. This demonstrated that renewing a DHCP lease does not necessarily result in a different IP address.

### Evidence
- [View initial DHCP configuration](Images/dhcp-ipconfig.png)
- [View DHCP release output](Images/dhcp-release.png)
- [View DHCP renewal output](Images/dhcp-renew.png)



## Traceroute Analysis

### Objective
To investigate the network path taken by packets when communicating with external destinations and identify intermediate routers using TTL.

### Commands Used

```cmd
tracert -d 8.8.8.8
tracert google.com
ping -i 1 8.8.8.8
ping -i 2 8.8.8.8
```

### Observations

**Traceroute to 8.8.8.8**
- Destination was successfully reached in 11 hops.
- The first hop was 172.20.10.1.
- The second hop was 10.176.127.254.
- Hops 6 and 7 returned request timeouts.
- The trace continued despite the timeouts and eventually reached 8.8.8.8.

**Traceroute to google.com**
- Destination was successfully reached in 8 hops.
- The first five hops were identical to the trace to 8.8.8.8.
- At hop 6, one probe received a response from 192.168.50.2, while two timed out.
- The remaining hops responded successfully.

### TTL Verification Using Ping

I used ping with different TTL values to verify the first two hops identified by tracert.

- `ping -i 1 8.8.8.8` returned a TTL-expired message from 172.20.10.1.
- `ping -i 2 8.8.8.8` returned a TTL-expired message from 10.176.127.254.

Both results agreed with the first two hops identified by tracert.

### Analysis

Both tracert and ping use the TTL mechanism to identify network hops.

Tracert gradually increases the TTL value to discover intermediate routers along a network path. By setting the TTL manually with ping, I was able to verify the first two routers independently.

The timeouts observed at some hops did not prevent the destination from being reached. This suggests that some intermediate devices did not respond to the probes, even though they continued forwarding network traffic.

### Result

Both destinations were successfully reached. The first two intermediate routers were independently verified using ping with TTL values of 1 and 2.

This exercise helped me understand how TTL works and how traceroute uses it to identify the path packets take across a network.

### Evidence

- [Traceroute to 8.8.8.8](Images/tracert-8.8.8.8.png)
- [Traceroute to Google](Images/tracert-google.png)
- [Ping TTL 1](Images/ping-ttl-1.png)
- [Ping TTL 2](Images/ping-ttl-2.png)
