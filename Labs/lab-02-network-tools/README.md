# Lab 02: Network Tools – DNS, DHCP and Traceroute

## 1. Objective

To understand how DNS translates domain names into IP addresses, how DHCP automatically assigns IP addresses, and how to investigate network paths using Traceroute. This lab also explores Windows DNS caching, DHCP lease renewal and the TTL mechanism.

## 2. Setup

- Operating System: Windows 11
- Terminal: Command Prompt (CMD)
- Network: iPhone hotspot
- Configured DNS server: 172.20.10.1
- External DNS server tested: 8.8.8.8 (Google Public DNS)
- Additional DNS server tested: 1.1.1.1 (Cloudflare DNS)

---

## Part 1: DNS Investigation

### Objective

To understand how DNS translates domain names into IP addresses, how Windows uses its DNS resolver cache, and how to troubleshoot DNS resolution problems using Command Prompt.

### Test 1: DNS lookup using the default DNS server

**Command:**

```cmd
nslookup google.com
```

**What I observed:**

The command queried the default DNS server configured on my computer. The DNS server returned IP addresses for google.com.

**What it means:**

This demonstrated how my computer uses its configured DNS server to translate a domain name into an IP address.

![nslookup google.com using the default DNS server](Images/nslookup-google.com.png)

### Test 2: DNS lookup using Google's public DNS server

**Command:**

```cmd
nslookup google.com 8.8.8.8
```

**What I observed:**

The command queried Google's public DNS server directly and returned IP addresses for google.com.

The IP addresses returned were different from those returned by my default DNS server.

**What it means:**

Different DNS servers can return different IP addresses for the same domain. Large services such as Google use multiple servers and content delivery systems. DNS responses can vary depending on location, network conditions and load balancing.

The message "Server: UnKnown" appeared because Windows could not identify a hostname for the DNS server through a reverse DNS lookup. It does not automatically mean the DNS server is faulty.

![nslookup google.com using Google's public DNS server](Images/nslookup-google.com-8.8.8.8.png)

### Test 3: Checking DNS resolution with ping

**Command:**

```cmd
ping google.com
```

**What I observed:**

Google.com resolved to `172.217.22.14`. All four ping requests received replies, with 0% packet loss.

**What it means:**

My computer successfully translated google.com into an IP address and communicated with the destination.

![ping google.com showing successful replies](Images/ping-google.com.png)

### Test 4: Displaying the DNS resolver cache

**Command:**

```cmd
ipconfig /displaydns
```

**What I observed:**

Before flushing the cache, the output contained several DNS records, including google.com.

**What it means:**

Windows stores recently resolved domain names and their IP addresses in its DNS resolver cache. This allows the computer to reuse previously obtained DNS information instead of always requesting a new lookup.

![ipconfig displaydns showing cached DNS records](Images/dns-before.png)

### Test 5: Flushing the DNS cache

**Command:**

```cmd
ipconfig /flushdns
```

**What I observed:**

Windows returned:

`Successfully flushed the DNS Resolver Cache.`

![ipconfig flushdns showing successful cache flush](Images/flushdns.png)

I then ran:

```cmd
ipconfig /displaydns
```

The previous google.com records were no longer present in the displayed cache.

**What it means:**

The command cleared the Windows DNS resolver cache. The remaining records were newly available or system-related records that appeared in the subsequent output.

![ipconfig displaydns after flushing the cache](Images/dns-after.png)

### Verification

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

The domain resolved to `172.217.22.14`, and all four requests received replies.

These results confirmed that my computer had network connectivity and could successfully resolve and reach google.com.

### What Went Wrong and How I Fixed It

During an earlier DNS troubleshooting exercise, I experienced DNS request timeouts while Cloudflare's DNS server (`1.1.1.1`) was configured as my primary DNS server.

When I ran:

```cmd
nslookup google.com
```

The output showed:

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

DNS traffic to that server was probably blocked or dropped somewhere, but this remains unproven.

To address this, I changed my DNS configuration from manual Cloudflare DNS to automatic DNS. My computer subsequently used the DNS server provided by my network, which was `172.20.10.1`.

During the current lab, I did not experience the previous DNS timeout problem.

I also tested Cloudflare's IP address again using:

```cmd
ping 1.1.1.1
```

All four ping requests received replies, with 0% packet loss.

I also successfully resolved and pinged `google.com`.

---

## Part 2: DHCP Configuration and Lease Renewal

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

- DHCP Enabled: Yes
- IPv4 Address: 172.20.10.3
- Subnet Mask: 255.255.255.240
- Default Gateway: 172.20.10.1
- DHCP Server: 172.20.10.1
- DNS Server: 172.20.10.1
- Lease Obtained: Friday, 11 December 2026 16:29:52
- Lease Expires: Friday, 11 December 2026 17:29:52
- Lease Duration: 1 hour

![ipconfig /all showing DHCP enabled](Images/dhcp-ipconfig.png)

### Steps

1. Ran `ipconfig /all` to inspect the existing network configuration.
2. Ran `ipconfig /release` to release the current DHCP-assigned IP configuration.
3. Confirmed that the Wi-Fi adapter's default gateway became blank.
4. Ran `ipconfig /renew` to request a new IP configuration from the DHCP server.

### What Went Wrong

Initially, I mistakenly checked the DHCP status of the wrong network adapter and saw `DHCP Enabled: No`.

I later realised that I needed to inspect the Wi-Fi adapter block because that was the active network connection being used for the test.

After checking the correct adapter, I confirmed that DHCP was enabled.

This taught me to identify the active network interface before interpreting network configuration information.

![ipconfig /release output](Images/dhcp-release.png)

![ipconfig /renew output](Images/dhcp-renew.png)

### Understanding the DHCP Process (DORA)

DHCP uses a four-step process known as DORA to assign IP addresses automatically:

1. **Discover:** The client broadcasts a message to find available DHCP servers.
2. **Offer:** A DHCP server responds by offering an available IP address.
3. **Request:** The client requests the offered IP address.
4. **Acknowledgment:** The DHCP server confirms the assignment and provides the network configuration.

### Result

The DHCP renewal process completed successfully. My computer received an IPv4 address of `172.20.10.3`, with the subnet mask `255.255.255.240` and default gateway `172.20.10.1`.

Interestingly, the DHCP server assigned the same IP address after renewal. This demonstrated that renewing a DHCP lease does not necessarily result in a different IP address.

---

## Part 3: Traceroute Analysis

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
- Hop 1 was `172.20.10.1`, my default gateway.
- Hop 2 was `10.176.127.254`.
- Hops 6 and 7 returned request timeouts.
- The trace continued despite the timeouts and eventually reached `8.8.8.8`.

**Traceroute to google.com**

- Destination was successfully reached in 8 hops.
- The first five hops were identical to the trace to `8.8.8.8`.
- At hop 6, one probe received a response from `192.168.50.2`, while two timed out.
- The remaining hops responded successfully.

![tracert -d 8.8.8.8](Images/tracert-8.8.8.8.png)

![tracert google.com](Images/tracert-google.png)

### TTL Verification Using Ping

I used ping with different TTL values to verify the first two hops identified by tracert.

- `ping -i 1 8.8.8.8` returned a TTL-expired message from `172.20.10.1`.
- `ping -i 2 8.8.8.8` returned a TTL-expired message from `10.176.127.254`.

![ping -i 1 8.8.8.8, TTL expired from hop 1](Images/ping-ttl-1.png)

![ping -i 2 8.8.8.8, TTL expired from hop 2](Images/ping-ttl-2.png)

### Analysis

**1. How TTL identifies routers**

Both tracert and ping use the TTL mechanism to identify network hops.

Tracert gradually increases the TTL value to discover intermediate routers along a network path.

When a router receives a packet whose TTL expires, it discards the packet and sends an ICMP Time Exceeded message back to the sender.

This explains why the ping commands returned the message `TTL expired in transit`.

When I used a TTL of 1, the first router (`172.20.10.1`) returned the message. When I increased the TTL to 2, the second router (`10.176.127.254`) returned it.

Both ping tests therefore agreed with the first two hops identified by tracert.

**2. Understanding the 0% packet loss result**

The ping commands showed:

- Packets sent: 4
- Received: 4
- Lost: 0 (0% loss)

However, these four responses were ICMP TTL-expired messages from intermediate routers, not successful replies from `8.8.8.8`.

The destination itself did not respond to these particular ping tests because the packets expired before reaching it.

This taught me that receiving four responses does not necessarily mean the intended destination was successfully reached.

**3. Understanding the response times**

The second hop (`10.176.127.254`) recorded relatively high response times, ranging from approximately 165 ms to 336 ms across the two traceroute tests.

However, hops 3 to 5 responded much faster.

A slow response from one intermediate router followed by faster responses from subsequent routers does not necessarily indicate a network bottleneck.

Routers may process or respond to ICMP Time Exceeded messages at a lower priority than ordinary traffic forwarding.

Therefore, the high response time at hop 2 alone is insufficient evidence of a forwarding bottleneck.

**4. Understanding traceroute timeouts**

Some intermediate hops returned asterisks instead of response times.

These timeouts do not automatically mean that the routers are failing or that packets cannot pass through them.

Some network devices may forward traffic normally while limiting or ignoring responses to traceroute probes.

This explains why both traces continued and successfully reached their destinations despite some intermediate timeouts.

### Result

Both destinations were successfully reached.

The first two intermediate routers were independently verified using ping with TTL values of 1 and 2.

This exercise helped me understand how TTL works, how ICMP Time Exceeded messages are generated, and how traceroute identifies the path packets take across a network.

---

## What I Learned

- Changing my DNS configuration to automatic allowed my computer to use the DNS server provided by my network.
- Different DNS servers can return different IP addresses for the same domain.
- Windows maintains a DNS resolver cache that can be displayed and cleared using Command Prompt.
- A successful ping to `1.1.1.1` confirms IP-level connectivity to Cloudflare, but does not independently confirm that its DNS service is responding.
- DNS timeouts and general network connectivity problems are not necessarily the same thing.
- DHCP automatically assigns IP addresses and other network configuration through the DORA process.
- The device received a one-hour lease from the DHCP server. The lease allows the device to use its assigned IP configuration for that period, after which it can renew the lease.
- Releasing and renewing a DHCP lease does not necessarily result in a different IP address.
- It is important to identify the active network adapter before interpreting its configuration.
- Traceroute uses TTL expiration and ICMP Time Exceeded messages to identify intermediate routers.
- Ping commands with manually configured TTL values can help verify individual network hops.
- A ping response from an intermediate router does not necessarily mean the intended destination was reached.
- Traceroute timeouts do not automatically indicate network failure.
- A slow response from an intermediate router does not necessarily indicate a forwarding bottleneck.

Although changing to automatic DNS resolved the issue I was experiencing, I did not establish the exact technical cause of the original Cloudflare DNS timeouts.