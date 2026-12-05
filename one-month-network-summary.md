# ONE-MONTH NETWORK SUMMARY

**Author:** [Nana Akowuah]  
**Summary Date:** 5 December 2026  
**Period Covered:** Days 21–30 of the MyFirstHack curriculum  
**Purpose:** Consolidate the past month of network learning into a portfolio-ready reflection

---

## 1. THE FOUR-PART CONVERSATION

I now think of network communication as a conversation involving four essentials: a sender, a receiver, a shared language (protocol), and a route between them. This framework gave me a simple way to organise the topics that followed: IP addressing helps identify the endpoints, ports identify the service on a device, protocols define how the communication works, and routing moves traffic towards its destination. Instead of treating networking as a collection of unrelated terms, I can connect each concept to one part of the conversation.

## 2. HOW A PACKET ACTUALLY GETS THERE

When I enter a website address, my device first uses DNS to find the IP address associated with the domain; the result may come from a cache or from a DNS lookup. My device then sends traffic towards that IP address, using a destination port to identify the service—usually port 443 for HTTPS—and a transport protocol such as TCP, or UDP when the connection uses a protocol such as QUIC. Inside a home or school network, my device will usually have a private IP address; the router commonly uses network address translation (NAT) to let devices share the network's public IP address when communicating with the internet. Routers forward packets towards the destination, and the response travels back through the network.

## 3. THE CONTROLS THAT SHAPE THE NETWORK

A **firewall** applies rules to network traffic and can allow or block connections, but it does not automatically make a device safe or stop every kind of attack. A **VPN** creates an encrypted tunnel between a device and a VPN endpoint for the traffic sent through it; it can protect traffic across an untrusted network, but it does not make someone anonymous or protect against every threat. A **proxy** acts as an intermediary for particular traffic, forwarding requests on a user's behalf and potentially applying logging, filtering, or caching; it does not necessarily encrypt the connection by itself. They have different jobs: a firewall enforces traffic rules, a VPN provides a protected tunnel, and a proxy intermediates selected requests. They can be used together, but none is a complete security solution on its own.

## 4. ONE THING I CAN DO NOW THAT I COULDN'T ON DAY 21

I can now describe the main stages of a basic website connection—from resolving a domain with DNS, to addressing the destination with an IP address, selecting a service with a port, and carrying the data using a transport protocol. I can also organise publicly available domain and technology information into a structured network-footprint report, while keeping the work passive and within an appropriate scope. My first report used `example.com`, an IANA-reserved training domain, so it was a practice exercise rather than an assessment of a live business.

## 5. ONE THING I STILL FIND CONFUSING

I still want to get more confident with DNS caching and what happens after a DNS record changes. I understand that resolvers can cache answers for a period controlled by the record's time to live (TTL), but I need more practice explaining how different caches affect when a change is seen by different users. This is an area I want to revisit with diagrams and safe, controlled examples.

## 6. ARTIFACTS PRODUCED THIS MONTH

- [x] **Day 26: Network Footprint Report** — passive reconnaissance practice using the IANA-reserved `example.com` training domain. This was not a live-business security audit.
- [x] **Day 30: One-Month Network Summary** — this reflection on the networking concepts covered during Days 21–30.

Both files belong in my GitHub portfolio folder. I will update this summary as I practise these concepts and build more projects.

---

**END OF SUMMARY**
