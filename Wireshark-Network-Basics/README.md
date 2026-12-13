# Exploring DNS, TCP and TLS with Wireshark

## Project overview

This beginner network-analysis project uses Wireshark to observe how a device looks up a domain name and establishes an encrypted web connection. The capture was made from my own computer and network.

The project focuses on three things:

1. **DNS** — how a domain name can be matched to IP addresses.
2. **TCP** — how two devices establish a reliable connection using the three-way handshake.
3. **TLS** — what Wireshark can show after a connection moves on to encrypted communication.

> **Scope and privacy:** This is a passive observation of traffic from my own device/network. Before publishing evidence, redact IP addresses, MAC addresses, device names, personal domain lookups and other identifying details. Do not publish a raw packet-capture file (`.pcap` or `.pcapng`) from a home network.

## Tools and environment

- Computer: Mac (Apple silicon)
- Network analyser: Wireshark
- Capture interface: Wi-Fi (`en0`)
- Analysis type: passive packet capture using Wireshark display filters

The Wireshark version and exact capture date were not recorded in the notes, so they are intentionally not specified here.

## What I did

### 1. Captured traffic

I opened Wireshark, selected the Wi-Fi interface (`en0`) and captured packets while using the computer normally.

### 2. Looked at DNS traffic

I applied this display filter:

```wireshark
dns
```

The DNS results included lookups for `chatgpt.com`. In the captured responses, I observed:

- **A records**, which contain IPv4 addresses.
- **AAAA records**, which contain IPv6 addresses.

This shows that the DNS responses in that capture supplied both IPv4 and IPv6 address information for the queried name. DNS answers can change over time and by resolver or location, so the addresses in one capture should not be treated as permanent.

### 3. Found initial TCP connection requests

I used:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

This displays TCP packets with the SYN flag set and the ACK flag not set. These are initial connection requests (SYN packets).

In the capture, I saw initial SYN packets for several connections. One of the connections used client port `59073` and destination port `443`. The port `59073` is an ephemeral client-side port; `443` is commonly used for HTTPS traffic.

### 4. Displayed SYN and SYN-ACK packets

I changed the filter to:

```wireshark
tcp.flags.syn == 1
```

This showed both SYN packets and SYN-ACK packets, because both types have the SYN flag set. The third handshake packet, a plain ACK, does not have the SYN flag set, so this filter does not show it.

### 5. Examined one client/server port pair

I then used:

```wireshark
tcp.port == 59073 && tcp.port == 443
```

This displayed packets using both ports. In the beginning of the matching exchange, the packet list showed the three handshake stages:

| Stage | Direction | Wireshark Info | Meaning |
|---|---|---|---|
| 1 | Client `59073` → server `443` | `[SYN]` | The client asks to start a TCP connection. |
| 2 | Server `443` → client `59073` | `[SYN, ACK]` | The server acknowledges the request and responds with its own SYN. |
| 3 | Client `59073` → server `443` | `[ACK]` | The client acknowledges the server's response. |

This is the **TCP three-way handshake**. The three packets establish the TCP connection before the application exchanges data over it.

**Filter note:** A port filter can match more than one connection that uses the same port pair. For a tightly isolated conversation, use Wireshark's **Follow → TCP Stream** feature or identify the stream number and filter with `tcp.stream eq N`.

### 6. Observed TLS traffic

After the handshake, the packet list showed TLS-related entries, including:

- `Client Hello`
- `Server Hello`
- `Application Data`

This is consistent with the connection proceeding to TLS negotiation and encrypted application communication. The packet list can reveal protocol metadata and timing, but the application data is not normally readable as plain text because it is encrypted.

### 7. Noted other packet behaviours

The broader capture also contained Wireshark annotations such as `TCP Retransmission` on separate traffic and a later `RST, ACK` packet in the port-filtered results.

- A **retransmission** means Wireshark has identified a packet as a repeat transmission. The screenshot alone is not enough to determine why it happened.
- **RST, ACK** is a TCP reset with an acknowledgement. It indicates that the connection was reset, but the capture shown does not establish the reason.

These are observations, not diagnoses.

## Main findings

1. The DNS capture showed both A (IPv4) and AAAA (IPv6) answers for a queried domain.
2. The TCP capture showed the complete three-way handshake: SYN, SYN-ACK and ACK.
3. The connection then showed TLS Client Hello, Server Hello and Application Data records.
4. Wireshark also flagged retransmission and reset-related traffic elsewhere in the capture, but the available screenshots do not provide enough evidence to explain their causes.
5. A packet capture can reveal useful network behaviour without revealing the contents of encrypted application traffic.

## What I learned

Before analysing the packets, I understood the TCP handshake as a concept. By filtering and reading the packets, I could identify each stage in a real capture:

- **SYN:** “I want to establish a connection.”
- **SYN-ACK:** “I received your request, and here is my response.”
- **ACK:** “I received your response; the TCP connection is established.”

I also learned that DNS translates names into address information, that A and AAAA records relate to IPv4 and IPv6 respectively, and that TLS protects application data after the connection is established.

## Limitations

- This was a short, observational capture from one device and network.
- The screenshots show only the packets selected by the display filters, not every event on the network.
- The capture does not establish the cause of retransmissions or the TCP reset.
- Port numbers are clues, not proof of which application generated traffic.
- TLS application data was encrypted, so I did not inspect or claim to know its contents.
- DNS answers are time- and network-dependent.

## How to reproduce the analysis

1. Open Wireshark and select the network interface you are authorised to monitor.
2. Start a capture while using the device normally.
3. Enter `dns` to inspect DNS packets.
4. Enter `tcp.flags.syn == 1 && tcp.flags.ack == 0` to find initial SYN packets.
5. Enter `tcp.flags.syn == 1` to display both SYN and SYN-ACK packets.
6. Select a connection and inspect its packets. You can use **Follow → TCP Stream**, or use the stream number in a filter such as `tcp.stream eq N`.
7. Look for SYN, SYN-ACK and ACK in the same TCP stream, then note any TLS handshake or application-data records.
8. Save only sanitised screenshots for a public portfolio. Keep raw captures private unless you have carefully reviewed and removed sensitive information.



I used Wireshark on my own Mac to investigate DNS lookups and the setup of a TCP/TLS connection. I applied display filters to identify DNS traffic, initial TCP SYN packets and the three-way handshake. I then observed TLS handshake and application-data records. This project helped me connect networking theory with real packet-capture evidence while recognising the limits of what encrypted traffic and a short capture can prove.
