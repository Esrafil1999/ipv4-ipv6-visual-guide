[COVER]

[TITLE]

[CONTENTS]

## How to use this book

Author: [Md Esrafil Hossen](https://github.com/Esrafil1999), Penetration Tester.

This book teaches IPv4 and IPv6 as one complete subject. Every structure has a visual diagram. Every calculation is worked step by step. Every lab is for your own authorised lab network only.

Read in order the first time. After that, use the contents table to jump to the exact topic you need in a lab, an interview, or a client report.

![diagram](images/address-types.png)

# IPv4 and IPv6 Complete for Penetration Testers

## Part 1: IPv4

**Author:** Md Esrafil Hossen

**Role:** Penetration Tester

This part teaches IPv4 from the first idea to the skills a penetration tester uses every day. The language is simple. Every hard idea is broken into small steps. Every calculation is shown with tables, so you can check your work with a pen and paper. Read slowly, do the drills, and check the answers at the end of each section. Do not only read. Write the numbers yourself. Your hand must learn the method, because in real work you will often check a scope, a route, or a scan target under time pressure, and a small address mistake can put you outside the agreed scope.

A note on safe practice: use these skills only on networks you own, on lab networks you built, or on systems where you have clear written permission. Address knowledge is powerful. It helps you find systems, understand trust, and prove impact. It also creates risk when it is used without permission. A professional penetration tester always checks scope first, works inside the scope, and keeps clear notes.

![chapter visual](images/address-types.png)

## Chapter 1: IPv4 Foundations

IPv4 means Internet Protocol version 4. It is the system that gives each network interface an address and moves packets from one network to another. A packet is a small unit of data. Think of a packet as a sealed envelope. The data inside is the letter. The IPv4 header is the writing on the outside of the envelope. It says where the packet came from, where it must go, how long it may travel, and what kind of data is inside.

An IPv4 address is 32 bits long. A bit is a single 0 or 1. Thirty two bits can make about 4.3 billion different addresses. We write the address as four decimal numbers separated by dots, for example 192.168.1.10. This form is called dotted decimal notation. Each number is one octet. One octet is 8 bits. Each octet can hold a value from 0 to 255. Four octets times 8 bits equals 32 bits. That simple fact controls almost every calculation in this book.

An address alone is not enough. A host also needs a subnet mask or a prefix length. The mask tells the host which part of the address is the network part and which part is the host part. For example, 192.168.1.10 with mask 255.255.255.0 means the network is 192.168.1.0 and the host part is 10. Another host at 192.168.1.20 is on the same network, so the first host can send directly to it through the local link. A host at 192.168.2.20 is on a different network, so the packet must go to a gateway, which is usually a router.

This local or remote decision is the heart of IPv4. Every time a host sends a packet, it compares the destination network with its own network. If they match, it delivers locally. If they do not match, it sends the packet to the default gateway. If the gateway address is wrong, remote traffic fails even when local traffic works. Many network faults and many test findings start with this one decision.

| Term | Simple meaning | Example | Why a penetration tester cares |
| --- | --- | --- | --- |
| Host | A device that sends or receives packets | Laptop, server, phone, printer | Each host may hold services, data, and trust |
| Interface | One network connection point on a host | Ethernet port or WiFi adapter | One host can have many addresses, one per interface |
| IPv4 address | A 32 bit label for an interface | 10.20.30.40 | It defines the target and the scope boundary |
| Subnet mask | The rule that splits network and host parts | 255.255.255.0 | A wrong mask changes who is local and who is remote |
| Prefix length | A short way to write the mask | /24 means 24 network bits | Scope documents and routes use this form often |
| Network address | The first address, host bits all zero | 192.168.1.0/24 | It names the subnet and is not given to a host |
| Broadcast address | The last address, host bits all one | 192.168.1.255/24 | It can reach all hosts on the local subnet |
| Gateway | The router used for remote networks | 192.168.1.1 | It is often the path to other segments and to the internet |
| Packet | One unit of IP data with a header | A ping packet or a TCP segment inside IP | Packet captures show truth when tools disagree |
| Scope | The addresses you are allowed to test | 10.10.0.0/24 only | Testing outside scope can break law and contract |

IPv4 is connectionless. That means IP itself does not set up a call before sending and does not promise delivery. Each packet travels on its own. Packets can arrive out of order, can be duplicated, or can be lost. Higher protocols such as TCP add reliability when the application needs it. UDP does not add reliability, so the application must handle loss. This design makes IP simple and strong. Routers forward packets based on the destination address and their routing table. They do not need to remember every conversation, although firewalls and NAT devices often do remember flows for security and translation.

IPv4 also does not promise secrecy. The header and the payload are visible to anyone who can capture traffic on the path, unless encryption such as TLS or a VPN protects the payload. Even with encryption, the source and destination addresses are usually visible. For a penetration tester, this means packet capture in an authorized lab can reveal hosts, services, timing, and trust relationships. It also means you must protect captures, because they may contain sensitive data.

| Question | How IPv4 answers it | Where you see it |
| --- | --- | --- |
| Who sent this packet? | Source address field in the header | Packet capture, logs, firewall rules |
| Where must it go? | Destination address field in the header | Routing table, scan target list |
| Is the target local? | Compare network parts with the mask | Host routing decision |
| How far can it travel? | Time to Live field counts router hops | Traceroute output |
| What is inside? | Protocol field names TCP, UDP, ICMP, or another protocol | Capture filters and service scans |
| Was the header damaged? | Header checksum checks the header only | Capture analysis, but many systems offload checks |

Common beginner mistakes are simple but costly. The first mistake is treating an address as only a name and forgetting the mask. The second mistake is scanning a network address or a broadcast address as if it were a normal host. The third mistake is assuming that private addresses are safe by themselves. Private addresses are not routed on the public internet, but inside a company they can reach valuable systems. The fourth mistake is trusting a hostname without checking which address it resolves to. A name can point to a different system than you expect. Always confirm the address, the prefix, and the scope in writing.

### Drill 1: Foundations

1. How many bits are in an IPv4 address?
2. How many octets are in an IPv4 address and how many bits are in each octet?
3. What is the lowest value and the highest value in one octet?
4. For 172.16.5.9/24, what is the network address?
5. For 172.16.5.9/24, is 172.16.5.200 local or remote?
6. For 172.16.5.9/24, is 172.16.6.200 local or remote?
7. What device is used when the destination is remote?
8. Does IP promise delivery by itself? Explain in one line.
9. Which header field names TCP or UDP inside the packet?
10. Why must a tester confirm scope before scanning?

### Answers to Drill 1

| Question | Answer |
| --- | --- |
| 1 | 32 bits. |
| 2 | Four octets, 8 bits each. |
| 3 | Lowest 0, highest 255. |
| 4 | 172.16.5.0. |
| 5 | Local, because the first 24 bits match. |
| 6 | Remote, because the third octet changes the network. |
| 7 | The default gateway, usually a router. |
| 8 | No. IP is connectionless and best effort. TCP adds reliability when needed. |
| 9 | The Protocol field. |
| 10 | To stay inside permission, contract, and law, and to avoid harm to systems that were not agreed for testing. |

![chapter visual](images/subnetting.png)

## Chapter 2: Address Classes and Special Ranges

In the early design of IPv4, addresses were divided into classes. Class A used a large network part and a huge host part. Class B was in the middle. Class C used a small host part. Class D was for multicast, which sends to a group. Class E was reserved for experiments. Today we use CIDR, which is classless, so the prefix length tells the true size. Still, you must know the old classes because old documents, old devices, and exam questions still mention them, and the first bits still help you recognize special ranges quickly.

| Class | First bits | First octet range | Old default mask | Old use | Modern note |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 0 to 127 | 255.0.0.0 or /8 | Very large networks | 0 and 127 are special, so normal Class A use is 1 to 126 |
| B | 10 | 128 to 191 | 255.255.0.0 or /16 | Medium networks | CIDR can split or join these blocks freely |
| C | 110 | 192 to 223 | 255.255.255.0 or /24 | Small networks | Most home and office subnets look like this size |
| D | 1110 | 224 to 239 | No normal host mask | Multicast groups | One packet can go to many group members |
| E | 1111 | 240 to 255 | Reserved | Experiments and future use | Do not assign to normal hosts |

Special ranges matter more than classes in daily work. A private address belongs inside an organization or home. A public address can be routed on the internet. A loopback address points back to the same host. A link local address works only on the local link when normal configuration fails or is not present. A multicast address names a group. A broadcast address speaks to all hosts on a subnet or, in the limited form, on the local link. A documentation address is safe for examples in books and training. A reserved address must not be used as a normal host address.

![x](images/private-ip.png)

| Range | Name | Routable on public internet | Normal use | Penetration tester note |
| --- | --- | --- | --- | --- |
| 10.0.0.0/8 | Private | No | Large private networks | Common in companies and cloud networks. Check scope carefully because the block is huge |
| 172.16.0.0/12 | Private | No | Private networks, 172.16 to 172.31 in the second octet | A common trap is calling all 172 addresses private. Only 16 to 31 are private |
| 192.168.0.0/16 | Private | No | Home and small office networks | Very common in labs and branch offices |
| 100.64.0.0/10 | CGNAT shared address space | No, it is shared between provider and customer | Carrier grade NAT between customer router and provider | It is not private in the RFC 1918 sense and not normal public space |
| 127.0.0.0/8 | Loopback | No | Traffic to the same host, most often 127.0.0.1 | Services bound only to loopback are not reachable from other hosts |
| 169.254.0.0/16 | Link local | No | Automatic address when DHCP fails | Seeing it often means DHCP trouble or a direct link |
| 224.0.0.0/4 | Multicast | Only with multicast routing | Group delivery for media, routing protocols, and discovery | Discovery protocols may reveal hosts and services |
| 255.255.255.255/32 | Limited broadcast | No, local link only | Reach all hosts on the local link | Routers do not forward it to other networks |
| 192.0.2.0/24 | Documentation TEST NET 1 | No | Examples in documents | Safe for training examples, never a real target |
| 198.51.100.0/24 | Documentation TEST NET 2 | No | Examples in documents | Safe for training examples, never a real target |
| 203.0.113.0/24 | Documentation TEST NET 3 | No | Examples in documents | Safe for training examples, never a real target |
| 198.18.0.0/15 | Benchmarking | No | Lab testing of network devices | Rare in production, note it if you see it |
| 192.0.0.0/24 | IETF protocol assignments | Mostly no | Special protocol uses with small exceptions | Do not treat it as normal private space |
| 192.88.99.0/24 | Former 6to4 relay anycast | Deprecated | Old IPv6 transition use | Historical. Do not plan new work on it |
| 240.0.0.0/4 | Reserved Class E | No | Reserved for future and experimental use | Includes most of 240 to 255 except the limited broadcast |
| 0.0.0.0/8 | This network and unspecified source | No | A host that does not know its address yet, or a default route written as 0.0.0.0/0 | In routing, 0.0.0.0/0 means all IPv4 destinations |
| 192.31.196.0/24 | AS112 anycast | Yes for that service | DNS anycast service addresses | Special public use, not for normal host assignment |
| 192.52.193.0/24 | AMT anycast | Yes for that service | Automatic multicast tunneling relays | Special public use, not for normal host assignment |
| 192.175.48.0/24 | Direct delegation AS112 | Yes for that service | DNS anycast service addresses | Special public use, not for normal host assignment |
| Any address not in a special range | Public unicast | Yes | Normal internet hosts and servers | Confirm ownership and scope before any test |

Private addresses are defined by RFC 1918. The three private blocks are 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16. Memorize the middle one with care. The second octet runs from 16 to 31 only. So 172.15.0.1 is public, 172.16.0.1 is private, 172.31.255.1 is private, and 172.32.0.1 is public. This one fact prevents many scope and firewall mistakes.

CGNAT space, 100.64.0.0/10, covers 100.64.0.0 to 100.127.255.255. Internet providers use it when they do not have enough public IPv4 addresses for every customer. The customer router gets a CGNAT address on its outside interface, and the provider translates again to a public address. This means port forwarding from the internet often fails, and logs may show a shared public address for many customers. For a tester, a CGNAT address on a router outside interface explains why a service that works locally is not reachable from outside.

Loopback is larger than many people think. The whole 127.0.0.0/8 block is loopback, although 127.0.0.1 is the address used most. A service that listens only on 127.0.0.1 can be reached by local users and local processes, but not directly by another host. In authorized testing, this is why a local foothold can reveal services that an external scan cannot see. Never assume a closed external port means the service does not exist. It may be bound to loopback or filtered by a firewall.

Broadcast needs two clear ideas. A directed broadcast is the last address of a subnet, such as 192.168.1.255 for 192.168.1.0/24. A limited broadcast is 255.255.255.255 and stays on the local link. Routers normally do not forward directed broadcasts because they were abused in old amplification attacks. Discovery protocols still use broadcast or multicast on the local link, so local network position matters in an authorized test.

### Drill 2: Classify the address

1. Classify 10.4.5.6 and say if it is normally routed on the public internet.
2. Classify 172.15.1.1 and say if it is normally routed on the public internet.
3. Classify 172.20.1.1 and say if it is normally routed on the public internet.
4. Classify 172.32.1.1 and say if it is normally routed on the public internet.
5. Classify 192.168.0.50 and say if it is normally routed on the public internet.
6. Classify 100.100.1.1 and say if it is normally routed on the public internet.
7. Classify 127.0.0.1 and say if it is normally routed on the public internet.
8. Classify 169.254.10.20 and say if it is normally routed on the public internet.
9. Classify 224.0.0.5 and say if it is normally routed on the public internet.
10. Classify 203.0.113.9 and say if it is normally routed on the public internet.
11. Classify 8.8.8.8 and say if it is normally routed on the public internet.
12. Classify 240.1.2.3 and say if it is normally routed on the public internet.
13. Classify 255.255.255.255 and say if it is normally routed on the public internet.
14. Classify 198.51.100.7 and say if it is normally routed on the public internet.
15. Classify 192.0.2.44 and say if it is normally routed on the public internet.

### Answers to Drill 2

| Address | Classification |
| --- | --- |
| 10.4.5.6 | Private, not routed publicly |
| 172.15.1.1 | Public, because 15 is below the private range |
| 172.20.1.1 | Private, because 20 is from 16 to 31 |
| 172.32.1.1 | Public, because 32 is above the private range |
| 192.168.0.50 | Private, not routed publicly |
| 100.100.1.1 | CGNAT shared space, not normal public space |
| 127.0.0.1 | Loopback, same host only |
| 169.254.10.20 | Link local, local link only |
| 224.0.0.5 | Multicast group address |
| 203.0.113.9 | Documentation, examples only |
| 8.8.8.8 | Public unicast, routed publicly |
| 240.1.2.3 | Reserved Class E, not for normal hosts |
| 255.255.255.255 | Limited broadcast, local link only |
| 198.51.100.7 | Documentation, examples only |
| 192.0.2.44 | Documentation, examples only |

![chapter visual](images/cidr-vlsm.png)

## Chapter 3: Binary and Decimal Conversion

Computers store addresses in binary. Humans read them in decimal. Subnetting is the bridge between the two. If binary feels slow, subnetting feels like magic and mistakes follow. If binary is clear, subnetting becomes simple counting. This chapter teaches the place value method. It is the only method you need. Learn it well and use it every time until it is automatic.

Each octet has eight bit positions. From left to right, the values are 128, 64, 32, 16, 8, 4, 2, and 1. These values double as you move left and halve as you move right. To convert decimal to binary, ask one question at each position: does this value fit in the number that remains? If yes, write 1 and subtract the value. If no, write 0 and move on. To convert binary to decimal, add the values where the bit is 1.

| Bit position from left | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Power of two | 2 to the power 7 | 2 to the power 6 | 2 to the power 5 | 2 to the power 4 | 2 to the power 3 | 2 to the power 2 | 2 to the power 1 | 2 to the power 0 |

| Decimal | Binary octet | Place values that are on | Check sum |
| --- | --- | --- | --- |
| 0 | 00000000 | none | 0 |
| 1 | 00000001 | 1 | 1 |
| 2 | 00000010 | 2 | 2 |
| 3 | 00000011 | 2 + 1 | 3 |
| 5 | 00000101 | 4 + 1 | 5 |
| 10 | 00001010 | 8 + 2 | 10 |
| 13 | 00001101 | 8 + 4 + 1 | 13 |
| 25 | 00011001 | 16 + 8 + 1 | 25 |
| 50 | 00110010 | 32 + 16 + 2 | 50 |
| 100 | 01100100 | 64 + 32 + 4 | 100 |
| 128 | 10000000 | 128 | 128 |
| 168 | 10101000 | 128 + 32 + 8 | 168 |
| 192 | 11000000 | 128 + 64 | 192 |
| 200 | 11001000 | 128 + 64 + 8 | 200 |
| 224 | 11100000 | 128 + 64 + 32 | 224 |
| 240 | 11110000 | 128 + 64 + 32 + 16 | 240 |
| 248 | 11111000 | 128 + 64 + 32 + 16 + 8 | 248 |
| 252 | 11111100 | 128 + 64 + 32 + 16 + 8 + 4 | 252 |
| 254 | 11111110 | 128 + 64 + 32 + 16 + 8 + 4 + 2 | 254 |
| 255 | 11111111 | 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 | 255 |

Worked example: convert 168 to binary. Does 128 fit in 168? Yes, write 1, remainder 40. Does 64 fit in 40? No, write 0. Does 32 fit in 40? Yes, write 1, remainder 8. Does 16 fit in 8? No, write 0. Does 8 fit in 8? Yes, write 1, remainder 0. The last three bits are 0. The result is 10101000. Check: 128 plus 32 plus 8 equals 168. Always check with the sum. The check takes five seconds and saves long debugging later.

| Step | Place value | Remainder before | Fits? | Bit written | Remainder after |
| --- | --- | --- | --- | --- | --- |
| 1 | 128 | 168 | Yes | 1 | 40 |
| 2 | 64 | 40 | No | 0 | 40 |
| 3 | 32 | 40 | Yes | 1 | 8 |
| 4 | 16 | 8 | No | 0 | 8 |
| 5 | 8 | 8 | Yes | 1 | 0 |
| 6 | 4 | 0 | No | 0 | 0 |
| 7 | 2 | 0 | No | 0 | 0 |
| 8 | 1 | 0 | No | 0 | 0 |

Worked example in reverse: convert 11000000 to decimal. The bits that are on are 128 and 64. The sum is 192. So 11000000 equals 192. This is why a mask octet of 192 means two network bits in that octet. In the same way, 11100000 equals 128 plus 64 plus 32, which is 224. And 11111100 equals 252. These mask values appear again and again, so learn them as a small set.

| Network bits in octet | Binary mask octet | Decimal mask | Block size in that octet | Host bits left in octet |
| --- | --- | --- | --- | --- |
| 0 | 00000000 | 0 | 256 | 8 |
| 1 | 10000000 | 128 | 128 | 7 |
| 2 | 11000000 | 192 | 64 | 6 |
| 3 | 11100000 | 224 | 32 | 5 |
| 4 | 11110000 | 240 | 16 | 4 |
| 5 | 11111000 | 248 | 8 | 3 |
| 6 | 11111100 | 252 | 4 | 2 |
| 7 | 11111110 | 254 | 2 | 1 |
| 8 | 11111111 | 255 | 1 | 0 |

The full octet reference table below lists every value from 0 to 255. Use it while learning. Do not try to memorize all 256 lines. Memorize the place values and the nine mask values. The table is here so you can check drills quickly and build speed.

| Decimal | Binary | Hexadecimal |
| --- | --- | --- |
| 0 | 00000000 | 00 |
| 1 | 00000001 | 01 |
| 2 | 00000010 | 02 |
| 3 | 00000011 | 03 |
| 4 | 00000100 | 04 |
| 5 | 00000101 | 05 |
| 6 | 00000110 | 06 |
| 7 | 00000111 | 07 |
| 8 | 00001000 | 08 |
| 9 | 00001001 | 09 |
| 10 | 00001010 | 0A |
| 11 | 00001011 | 0B |
| 12 | 00001100 | 0C |
| 13 | 00001101 | 0D |
| 14 | 00001110 | 0E |
| 15 | 00001111 | 0F |
| 16 | 00010000 | 10 |
| 17 | 00010001 | 11 |
| 18 | 00010010 | 12 |
| 19 | 00010011 | 13 |
| 20 | 00010100 | 14 |
| 21 | 00010101 | 15 |
| 22 | 00010110 | 16 |
| 23 | 00010111 | 17 |
| 24 | 00011000 | 18 |
| 25 | 00011001 | 19 |
| 26 | 00011010 | 1A |
| 27 | 00011011 | 1B |
| 28 | 00011100 | 1C |
| 29 | 00011101 | 1D |
| 30 | 00011110 | 1E |
| 31 | 00011111 | 1F |
| 32 | 00100000 | 20 |
| 33 | 00100001 | 21 |
| 34 | 00100010 | 22 |
| 35 | 00100011 | 23 |
| 36 | 00100100 | 24 |
| 37 | 00100101 | 25 |
| 38 | 00100110 | 26 |
| 39 | 00100111 | 27 |
| 40 | 00101000 | 28 |
| 41 | 00101001 | 29 |
| 42 | 00101010 | 2A |
| 43 | 00101011 | 2B |
| 44 | 00101100 | 2C |
| 45 | 00101101 | 2D |
| 46 | 00101110 | 2E |
| 47 | 00101111 | 2F |
| 48 | 00110000 | 30 |
| 49 | 00110001 | 31 |
| 50 | 00110010 | 32 |
| 51 | 00110011 | 33 |
| 52 | 00110100 | 34 |
| 53 | 00110101 | 35 |
| 54 | 00110110 | 36 |
| 55 | 00110111 | 37 |
| 56 | 00111000 | 38 |
| 57 | 00111001 | 39 |
| 58 | 00111010 | 3A |
| 59 | 00111011 | 3B |
| 60 | 00111100 | 3C |
| 61 | 00111101 | 3D |
| 62 | 00111110 | 3E |
| 63 | 00111111 | 3F |
| 64 | 01000000 | 40 |
| 65 | 01000001 | 41 |
| 66 | 01000010 | 42 |
| 67 | 01000011 | 43 |
| 68 | 01000100 | 44 |
| 69 | 01000101 | 45 |
| 70 | 01000110 | 46 |
| 71 | 01000111 | 47 |
| 72 | 01001000 | 48 |
| 73 | 01001001 | 49 |
| 74 | 01001010 | 4A |
| 75 | 01001011 | 4B |
| 76 | 01001100 | 4C |
| 77 | 01001101 | 4D |
| 78 | 01001110 | 4E |
| 79 | 01001111 | 4F |
| 80 | 01010000 | 50 |
| 81 | 01010001 | 51 |
| 82 | 01010010 | 52 |
| 83 | 01010011 | 53 |
| 84 | 01010100 | 54 |
| 85 | 01010101 | 55 |
| 86 | 01010110 | 56 |
| 87 | 01010111 | 57 |
| 88 | 01011000 | 58 |
| 89 | 01011001 | 59 |
| 90 | 01011010 | 5A |
| 91 | 01011011 | 5B |
| 92 | 01011100 | 5C |
| 93 | 01011101 | 5D |
| 94 | 01011110 | 5E |
| 95 | 01011111 | 5F |
| 96 | 01100000 | 60 |
| 97 | 01100001 | 61 |
| 98 | 01100010 | 62 |
| 99 | 01100011 | 63 |
| 100 | 01100100 | 64 |
| 101 | 01100101 | 65 |
| 102 | 01100110 | 66 |
| 103 | 01100111 | 67 |
| 104 | 01101000 | 68 |
| 105 | 01101001 | 69 |
| 106 | 01101010 | 6A |
| 107 | 01101011 | 6B |
| 108 | 01101100 | 6C |
| 109 | 01101101 | 6D |
| 110 | 01101110 | 6E |
| 111 | 01101111 | 6F |
| 112 | 01110000 | 70 |
| 113 | 01110001 | 71 |
| 114 | 01110010 | 72 |
| 115 | 01110011 | 73 |
| 116 | 01110100 | 74 |
| 117 | 01110101 | 75 |
| 118 | 01110110 | 76 |
| 119 | 01110111 | 77 |
| 120 | 01111000 | 78 |
| 121 | 01111001 | 79 |
| 122 | 01111010 | 7A |
| 123 | 01111011 | 7B |
| 124 | 01111100 | 7C |
| 125 | 01111101 | 7D |
| 126 | 01111110 | 7E |
| 127 | 01111111 | 7F |
| 128 | 10000000 | 80 |
| 129 | 10000001 | 81 |
| 130 | 10000010 | 82 |
| 131 | 10000011 | 83 |
| 132 | 10000100 | 84 |
| 133 | 10000101 | 85 |
| 134 | 10000110 | 86 |
| 135 | 10000111 | 87 |
| 136 | 10001000 | 88 |
| 137 | 10001001 | 89 |
| 138 | 10001010 | 8A |
| 139 | 10001011 | 8B |
| 140 | 10001100 | 8C |
| 141 | 10001101 | 8D |
| 142 | 10001110 | 8E |
| 143 | 10001111 | 8F |
| 144 | 10010000 | 90 |
| 145 | 10010001 | 91 |
| 146 | 10010010 | 92 |
| 147 | 10010011 | 93 |
| 148 | 10010100 | 94 |
| 149 | 10010101 | 95 |
| 150 | 10010110 | 96 |
| 151 | 10010111 | 97 |
| 152 | 10011000 | 98 |
| 153 | 10011001 | 99 |
| 154 | 10011010 | 9A |
| 155 | 10011011 | 9B |
| 156 | 10011100 | 9C |
| 157 | 10011101 | 9D |
| 158 | 10011110 | 9E |
| 159 | 10011111 | 9F |
| 160 | 10100000 | A0 |
| 161 | 10100001 | A1 |
| 162 | 10100010 | A2 |
| 163 | 10100011 | A3 |
| 164 | 10100100 | A4 |
| 165 | 10100101 | A5 |
| 166 | 10100110 | A6 |
| 167 | 10100111 | A7 |
| 168 | 10101000 | A8 |
| 169 | 10101001 | A9 |
| 170 | 10101010 | AA |
| 171 | 10101011 | AB |
| 172 | 10101100 | AC |
| 173 | 10101101 | AD |
| 174 | 10101110 | AE |
| 175 | 10101111 | AF |
| 176 | 10110000 | B0 |
| 177 | 10110001 | B1 |
| 178 | 10110010 | B2 |
| 179 | 10110011 | B3 |
| 180 | 10110100 | B4 |
| 181 | 10110101 | B5 |
| 182 | 10110110 | B6 |
| 183 | 10110111 | B7 |
| 184 | 10111000 | B8 |
| 185 | 10111001 | B9 |
| 186 | 10111010 | BA |
| 187 | 10111011 | BB |
| 188 | 10111100 | BC |
| 189 | 10111101 | BD |
| 190 | 10111110 | BE |
| 191 | 10111111 | BF |
| 192 | 11000000 | C0 |
| 193 | 11000001 | C1 |
| 194 | 11000010 | C2 |
| 195 | 11000011 | C3 |
| 196 | 11000100 | C4 |
| 197 | 11000101 | C5 |
| 198 | 11000110 | C6 |
| 199 | 11000111 | C7 |
| 200 | 11001000 | C8 |
| 201 | 11001001 | C9 |
| 202 | 11001010 | CA |
| 203 | 11001011 | CB |
| 204 | 11001100 | CC |
| 205 | 11001101 | CD |
| 206 | 11001110 | CE |
| 207 | 11001111 | CF |
| 208 | 11010000 | D0 |
| 209 | 11010001 | D1 |
| 210 | 11010010 | D2 |
| 211 | 11010011 | D3 |
| 212 | 11010100 | D4 |
| 213 | 11010101 | D5 |
| 214 | 11010110 | D6 |
| 215 | 11010111 | D7 |
| 216 | 11011000 | D8 |
| 217 | 11011001 | D9 |
| 218 | 11011010 | DA |
| 219 | 11011011 | DB |
| 220 | 11011100 | DC |
| 221 | 11011101 | DD |
| 222 | 11011110 | DE |
| 223 | 11011111 | DF |
| 224 | 11100000 | E0 |
| 225 | 11100001 | E1 |
| 226 | 11100010 | E2 |
| 227 | 11100011 | E3 |
| 228 | 11100100 | E4 |
| 229 | 11100101 | E5 |
| 230 | 11100110 | E6 |
| 231 | 11100111 | E7 |
| 232 | 11101000 | E8 |
| 233 | 11101001 | E9 |
| 234 | 11101010 | EA |
| 235 | 11101011 | EB |
| 236 | 11101100 | EC |
| 237 | 11101101 | ED |
| 238 | 11101110 | EE |
| 239 | 11101111 | EF |
| 240 | 11110000 | F0 |
| 241 | 11110001 | F1 |
| 242 | 11110010 | F2 |
| 243 | 11110011 | F3 |
| 244 | 11110100 | F4 |
| 245 | 11110101 | F5 |
| 246 | 11110110 | F6 |
| 247 | 11110111 | F7 |
| 248 | 11111000 | F8 |
| 249 | 11111001 | F9 |
| 250 | 11111010 | FA |
| 251 | 11111011 | FB |
| 252 | 11111100 | FC |
| 253 | 11111101 | FD |
| 254 | 11111110 | FE |
| 255 | 11111111 | FF |

Hexadecimal is base 16. It is useful because one hex digit equals four bits. IPv4 work uses hex less than IPv6 work, but packet captures and MAC addresses use hex often. For an octet, split the binary into two groups of four bits. For example, 10101000 splits into 1010 and 1000, which are A and 8 in hex, so 168 equals A8 in hex. You do not need deep hex skill for IPv4 subnetting, but you should recognize it in captures.

### Drill 3: Binary practice

1. Convert decimal 7 to an 8 bit binary octet and show the place values that are on.
2. Convert decimal 19 to an 8 bit binary octet and show the place values that are on.
3. Convert decimal 33 to an 8 bit binary octet and show the place values that are on.
4. Convert decimal 65 to an 8 bit binary octet and show the place values that are on.
5. Convert decimal 90 to an 8 bit binary octet and show the place values that are on.
6. Convert decimal 111 to an 8 bit binary octet and show the place values that are on.
7. Convert decimal 130 to an 8 bit binary octet and show the place values that are on.
8. Convert decimal 171 to an 8 bit binary octet and show the place values that are on.
9. Convert decimal 199 to an 8 bit binary octet and show the place values that are on.
10. Convert decimal 215 to an 8 bit binary octet and show the place values that are on.
11. Convert decimal 233 to an 8 bit binary octet and show the place values that are on.
12. Convert decimal 250 to an 8 bit binary octet and show the place values that are on.

13. Convert binary 01010101 to decimal.
14. Convert binary 11110000 to decimal.
15. Convert binary 10011001 to decimal.
16. Convert binary 01111110 to decimal.
17. Convert binary 11010110 to decimal.
18. Convert binary 00111100 to decimal.

### Answers to Drill 3

| Decimal | Binary | Place values on |
| --- | --- | --- |
| 7 | 00000111 | 4 + 2 + 1 |
| 19 | 00010011 | 16 + 2 + 1 |
| 33 | 00100001 | 32 + 1 |
| 65 | 01000001 | 64 + 1 |
| 90 | 01011010 | 64 + 16 + 8 + 2 |
| 111 | 01101111 | 64 + 32 + 8 + 4 + 2 + 1 |
| 130 | 10000010 | 128 + 2 |
| 171 | 10101011 | 128 + 32 + 8 + 2 + 1 |
| 199 | 11000111 | 128 + 64 + 4 + 2 + 1 |
| 215 | 11010111 | 128 + 64 + 16 + 4 + 2 + 1 |
| 233 | 11101001 | 128 + 64 + 32 + 8 + 1 |
| 250 | 11111010 | 128 + 64 + 32 + 16 + 8 + 2 |

| Binary | Decimal |
| --- | --- |
| 01010101 | 85 |
| 11110000 | 240 |
| 10011001 | 153 |
| 01111110 | 126 |
| 11010110 | 214 |
| 00111100 | 60 |

![chapter visual](images/arp.png)

## Chapter 4: Subnetting Step by Step

![diagram](images/subnetting.png)


Subnetting means dividing one network into smaller networks, or finding the boundaries of the network that contains a given address. Routers connect subnets. Hosts inside one subnet talk directly through switches. Hosts in different subnets talk through a router, where firewall rules, access lists, and monitoring can control the traffic. For a penetration tester, subnet boundaries are security boundaries only when a control device enforces them. A subnet by itself does not stop traffic. A router or firewall rule does.

Use this five step method every time. Step one: write the address and the prefix length. Step two: find the interesting octet, which is the octet where the mask changes from ones to zeros. Step three: find the block size, which is 256 minus the mask value in the interesting octet. Step four: count by the block size to find the network address at or below the given address. Step five: the broadcast is the address just before the next network, the first usable host is network plus one, and the last usable host is broadcast minus one. For normal subnets with at least two host bits, usable hosts equal total addresses minus two.

| Step | Action | Example for 192.168.1.130/26 | Result |
| --- | --- | --- | --- |
| 1 | Write address and prefix | 192.168.1.130 with /26 | Mask is 255.255.255.192 |
| 2 | Find interesting octet | /26 puts 2 network bits in the fourth octet | Fourth octet, mask value 192 |
| 3 | Block size equals 256 minus mask | 256 minus 192 | Block size 64 |
| 4 | Count networks by block size | 0, 64, 128, 192 in the fourth octet | 130 is in the 128 block |
| 5 | Network, broadcast, usable range | Network 192.168.1.128, next network 192.168.1.192 | Broadcast 192.168.1.191, usable 129 to 190 |

The number of host bits decides the size. If h is the number of host bits, total addresses equal 2 to the power h. Usable host addresses normally equal total minus two, because the network address and broadcast address are reserved. Two special cases need care. A /31 link has two addresses and is used for point to point links between routers under RFC 3021, with no network and broadcast waste. A /32 is a single host route, used for one exact address, such as a loopback interface or a firewall rule for one host. Do not apply the minus two rule blindly to /31 and /32.

| Host bits | Total addresses | Normal usable hosts | Typical prefix | Typical use |
| --- | --- | --- | --- | --- |
| 8 | 256 | 254 | /24 | Office or lab subnet |
| 7 | 128 | 126 | /25 | Half of a /24 |
| 6 | 64 | 62 | /26 | Small department |
| 5 | 32 | 30 | /27 | Small team or server group |
| 4 | 16 | 14 | /28 | Very small group |
| 3 | 8 | 6 | /29 | Tiny group or link with spares |
| 2 | 4 | 2 | /30 | Classic router to router link |
| 1 | 2 | 2 on point to point links | /31 | Modern router to router link |
| 0 | 1 | 1 exact host | /32 | Host route or loopback |

Worked example with the third octet: find the subnet for 10.20.35.77/20. A /20 mask is 255.255.240.0. The interesting octet is the third octet, mask value 240, block size 16. Count in the third octet: 0, 16, 32, 48. The value 35 falls in the 32 block. So the network is 10.20.32.0. The next network is 10.20.48.0. The broadcast is 10.20.47.255. Usable hosts run from 10.20.32.1 to 10.20.47.254. Total addresses are 4096, usable hosts are 4094.

| Item | Value | How it was found |
| --- | --- | --- |
| Address and prefix | 10.20.35.77/20 | Given |
| Mask | 255.255.240.0 | 20 ones then 12 zeros |
| Interesting octet | Third octet | /20 is 8 plus 8 plus 4 bits |
| Block size | 16 | 256 minus 240 |
| Network | 10.20.32.0 | Largest block start at or below 35 |
| Next network | 10.20.48.0 | 32 plus block size 16 |
| Broadcast | 10.20.47.255 | One below next network |
| First usable | 10.20.32.1 | Network plus one |
| Last usable | 10.20.47.254 | Broadcast minus one |
| Usable hosts | 4094 | 2 to power 12 minus 2 |

The worked examples table below gives many subnets. Study the pattern. In each row, the network address has host bits all zero and the broadcast has host bits all one. If your answer does not follow that rule, your answer is wrong. This one check catches most subnetting errors.

| Given address | Mask | Network | First usable | Last usable | Broadcast | Usable hosts |
| --- | --- | --- | --- | --- | --- | --- |
| 192.168.1.10/24 | 255.255.255.0 | 192.168.1.0 | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 | 254 |
| 192.168.1.130/25 | 255.255.255.128 | 192.168.1.128 | 192.168.1.129 | 192.168.1.254 | 192.168.1.255 | 126 |
| 192.168.1.130/26 | 255.255.255.192 | 192.168.1.128 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 | 62 |
| 192.168.1.200/27 | 255.255.255.224 | 192.168.1.192 | 192.168.1.193 | 192.168.1.222 | 192.168.1.223 | 30 |
| 192.168.1.77/28 | 255.255.255.240 | 192.168.1.64 | 192.168.1.65 | 192.168.1.78 | 192.168.1.79 | 14 |
| 10.0.0.55/29 | 255.255.255.248 | 10.0.0.48 | 10.0.0.49 | 10.0.0.54 | 10.0.0.55 | 6 |
| 10.0.0.55/30 | 255.255.255.252 | 10.0.0.52 | 10.0.0.53 | 10.0.0.54 | 10.0.0.55 | 2 |
| 172.16.9.200/22 | 255.255.252.0 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255 | 1022 |
| 172.16.9.200/23 | 255.255.254.0 | 172.16.8.0 | 172.16.8.1 | 172.16.9.254 | 172.16.9.255 | 510 |
| 10.20.35.77/20 | 255.255.240.0 | 10.20.32.0 | 10.20.32.1 | 10.20.47.254 | 10.20.47.255 | 4094 |
| 10.20.35.77/21 | 255.255.248.0 | 10.20.32.0 | 10.20.32.1 | 10.20.39.254 | 10.20.39.255 | 2046 |
| 192.168.100.100/24 | 255.255.255.0 | 192.168.100.0 | 192.168.100.1 | 192.168.100.254 | 192.168.100.255 | 254 |
| 192.168.100.100/25 | 255.255.255.128 | 192.168.100.0 | 192.168.100.1 | 192.168.100.126 | 192.168.100.127 | 126 |
| 10.50.60.70/16 | 255.255.0.0 | 10.50.0.0 | 10.50.0.1 | 10.50.255.254 | 10.50.255.255 | 65534 |
| 10.50.60.70/18 | 255.255.192.0 | 10.50.0.0 | 10.50.0.1 | 10.50.63.254 | 10.50.63.255 | 16382 |
| 172.31.250.250/12 | 255.240.0.0 | 172.16.0.0 | 172.16.0.1 | 172.31.255.254 | 172.31.255.255 | 1048574 |
| 100.70.80.90/10 | 255.192.0.0 | 100.64.0.0 | 100.64.0.1 | 100.127.255.254 | 100.127.255.255 | 4194302 |
| 203.0.113.55/28 | 255.255.255.240 | 203.0.113.48 | 203.0.113.49 | 203.0.113.62 | 203.0.113.63 | 14 |
| 198.51.100.130/26 | 255.255.255.192 | 198.51.100.128 | 198.51.100.129 | 198.51.100.190 | 198.51.100.191 | 62 |
| 192.0.2.200/27 | 255.255.255.224 | 192.0.2.192 | 192.0.2.193 | 192.0.2.222 | 192.0.2.223 | 30 |

Subnetting for scope: when a client gives you a range, convert it to exact prefixes before you scan. A range such as 10.10.10.10 to 10.10.10.50 is not one clean subnet. Scanning the whole /24 would go outside scope. Use the exact range in your tool or split it into smaller prefixes that stay inside the range. Write the scope conversion in your notes and keep the client approval with it. This is professional protection for you and for the client.

### Drill 4: Subnetting

1. For 192.168.5.77/26, give mask, network, first usable, last usable, broadcast, and usable host count.
2. For 192.168.5.200/25, give mask, network, first usable, last usable, broadcast, and usable host count.
3. For 10.1.2.3/24, give mask, network, first usable, last usable, broadcast, and usable host count.
4. For 172.16.100.50/22, give mask, network, first usable, last usable, broadcast, and usable host count.
5. For 10.99.88.77/20, give mask, network, first usable, last usable, broadcast, and usable host count.
6. For 192.168.1.65/27, give mask, network, first usable, last usable, broadcast, and usable host count.
7. For 192.168.1.65/28, give mask, network, first usable, last usable, broadcast, and usable host count.
8. For 10.0.0.129/30, give mask, network, first usable, last usable, broadcast, and usable host count.
9. For 172.20.5.5/16, give mask, network, first usable, last usable, broadcast, and usable host count.
10. For 10.10.10.10/29, give mask, network, first usable, last usable, broadcast, and usable host count.

### Answers to Drill 4

| Given | Mask | Network | First | Last | Broadcast | Usable |
| --- | --- | --- | --- | --- | --- | --- |
| 192.168.5.77/26 | 255.255.255.192 | 192.168.5.64 | 192.168.5.65 | 192.168.5.126 | 192.168.5.127 | 62 |
| 192.168.5.200/25 | 255.255.255.128 | 192.168.5.128 | 192.168.5.129 | 192.168.5.254 | 192.168.5.255 | 126 |
| 10.1.2.3/24 | 255.255.255.0 | 10.1.2.0 | 10.1.2.1 | 10.1.2.254 | 10.1.2.255 | 254 |
| 172.16.100.50/22 | 255.255.252.0 | 172.16.100.0 | 172.16.100.1 | 172.16.103.254 | 172.16.103.255 | 1022 |
| 10.99.88.77/20 | 255.255.240.0 | 10.99.80.0 | 10.99.80.1 | 10.99.95.254 | 10.99.95.255 | 4094 |
| 192.168.1.65/27 | 255.255.255.224 | 192.168.1.64 | 192.168.1.65 | 192.168.1.94 | 192.168.1.95 | 30 |
| 192.168.1.65/28 | 255.255.255.240 | 192.168.1.64 | 192.168.1.65 | 192.168.1.78 | 192.168.1.79 | 14 |
| 10.0.0.129/30 | 255.255.255.252 | 10.0.0.128 | 10.0.0.129 | 10.0.0.130 | 10.0.0.131 | 2 |
| 172.20.5.5/16 | 255.255.0.0 | 172.20.0.0 | 172.20.0.1 | 172.20.255.254 | 172.20.255.255 | 65534 |
| 10.10.10.10/29 | 255.255.255.248 | 10.10.10.8 | 10.10.10.9 | 10.10.10.14 | 10.10.10.15 | 6 |

![chapter visual](images/ipv4-header.png)

## Chapter 5: CIDR and Every Prefix from /0 to /32

CIDR means Classless Inter Domain Routing. It replaced the old class system with prefix lengths of any size. A prefix such as /24 means the first 24 bits are the network part and the last 8 bits are the host part. A shorter prefix means a larger network. A longer prefix means a smaller network. Each extra network bit cuts the size in half. Each removed network bit doubles the size. This is why a /23 is twice as large as a /24, and a /25 is half as large.

The mask is ones for network bits and zeros for host bits. The wildcard mask is the reverse, used in some access lists and routing protocols. Wildcard equals 255 minus mask in each octet. For example, mask 255.255.255.192 has wildcard 0.0.0.63. Learn to move between prefix, mask, and wildcard without delay. Firewall rules, router configurations, and scan scopes all use one of these forms, and you must be sure they mean the same range before you act.

| Prefix | Subnet mask | Wildcard mask | Host bits | Total addresses | Usable hosts | Typical note |
| --- | --- | --- | --- | --- | --- | --- |
| /0 | 0.0.0.0 | 255.255.255.255 | 32 | 4294967296 | 4294967294 | Default route, all IPv4 |
| /1 | 128.0.0.0 | 127.255.255.255 | 31 | 2147483648 | 2147483646 | General subnet size |
| /2 | 192.0.0.0 | 63.255.255.255 | 30 | 1073741824 | 1073741822 | General subnet size |
| /3 | 224.0.0.0 | 31.255.255.255 | 29 | 536870912 | 536870910 | General subnet size |
| /4 | 240.0.0.0 | 15.255.255.255 | 28 | 268435456 | 268435454 | General subnet size |
| /5 | 248.0.0.0 | 7.255.255.255 | 27 | 134217728 | 134217726 | General subnet size |
| /6 | 252.0.0.0 | 3.255.255.255 | 26 | 67108864 | 67108862 | General subnet size |
| /7 | 254.0.0.0 | 1.255.255.255 | 25 | 33554432 | 33554430 | General subnet size |
| /8 | 255.0.0.0 | 0.255.255.255 | 24 | 16777216 | 16777214 | Very large block |
| /9 | 255.128.0.0 | 0.127.255.255 | 23 | 8388608 | 8388606 | General subnet size |
| /10 | 255.192.0.0 | 0.63.255.255 | 22 | 4194304 | 4194302 | General subnet size |
| /11 | 255.224.0.0 | 0.31.255.255 | 21 | 2097152 | 2097150 | General subnet size |
| /12 | 255.240.0.0 | 0.15.255.255 | 20 | 1048576 | 1048574 | Private 172.16 block size |
| /13 | 255.248.0.0 | 0.7.255.255 | 19 | 524288 | 524286 | General subnet size |
| /14 | 255.252.0.0 | 0.3.255.255 | 18 | 262144 | 262142 | General subnet size |
| /15 | 255.254.0.0 | 0.1.255.255 | 17 | 131072 | 131070 | General subnet size |
| /16 | 255.255.0.0 | 0.0.255.255 | 16 | 65536 | 65534 | Large site or private 192.168 block |
| /17 | 255.255.128.0 | 0.0.127.255 | 15 | 32768 | 32766 | General subnet size |
| /18 | 255.255.192.0 | 0.0.63.255 | 14 | 16384 | 16382 | General subnet size |
| /19 | 255.255.224.0 | 0.0.31.255 | 13 | 8192 | 8190 | General subnet size |
| /20 | 255.255.240.0 | 0.0.15.255 | 12 | 4096 | 4094 | Medium site block |
| /21 | 255.255.248.0 | 0.0.7.255 | 11 | 2048 | 2046 | General subnet size |
| /22 | 255.255.252.0 | 0.0.3.255 | 10 | 1024 | 1022 | General subnet size |
| /23 | 255.255.254.0 | 0.0.1.255 | 9 | 512 | 510 | General subnet size |
| /24 | 255.255.255.0 | 0.0.0.255 | 8 | 256 | 254 | Common office subnet |
| /25 | 255.255.255.128 | 0.0.0.127 | 7 | 128 | 126 | Half subnet |
| /26 | 255.255.255.192 | 0.0.0.63 | 6 | 64 | 62 | Quarter subnet |
| /27 | 255.255.255.224 | 0.0.0.31 | 5 | 32 | 30 | Small group |
| /28 | 255.255.255.240 | 0.0.0.15 | 4 | 16 | 14 | Very small group |
| /29 | 255.255.255.248 | 0.0.0.7 | 3 | 8 | 6 | Tiny group |
| /30 | 255.255.255.252 | 0.0.0.3 | 2 | 4 | 2 | Router link classic |
| /31 | 255.255.255.254 | 0.0.0.1 | 1 | 2 | 2 | Router link modern |
| /32 | 255.255.255.255 | 0.0.0.0 | 0 | 1 | 1 | Single host |

Read the table from top to bottom and watch the pattern. At /0, there are no network bits, so the prefix matches every IPv4 address. That is why the default route is 0.0.0.0/0. At /32, there are no host bits, so the prefix matches exactly one address. Routing always prefers the longest matching prefix, which is taught in the routing chapter. A /32 host route therefore beats a /24 subnet route, which beats the /0 default route, when all three match the same destination.

CIDR blocks must start on a boundary that fits their size. A /25 block in the fourth octet can start only at 0 or 128. A /26 can start only at 0, 64, 128, or 192. A /24 in the third octet can start at any third octet value because the block size there is 1 in that octet, but a /23 must start on an even third octet value. If a document says 192.168.1.64/24, the network part is really 192.168.1.0/24 and 64 is a host inside it. Tools may accept the input and silently correct it. Silent correction is dangerous in scope work. Always write the true network address.

| Written form | True network | Why |
| --- | --- | --- |
| 192.168.1.64/24 | 192.168.1.0/24 | Host bits must be zero in the network address |
| 192.168.1.65/26 | 192.168.1.64/26 | /26 blocks start at 0, 64, 128, 192 |
| 10.0.1.0/23 | 10.0.0.0/23 | /23 blocks start on even third octet values |
| 172.16.33.0/20 | 172.16.32.0/20 | /20 block size in third octet is 16 |
| 192.168.1.1/32 | 192.168.1.1/32 | A host route is already exact |

### Drill 5: CIDR

1. What mask matches /18?
2. What prefix matches mask 255.255.255.224?
3. What is the wildcard for 255.255.240.0?
4. How many total addresses are in a /27?
5. How many usable hosts are in a /27?
6. Which is larger, /21 or /22, and by what factor?
7. What does 0.0.0.0/0 match?
8. What does a /32 match?
9. Correct this network address: 10.5.6.7/16.
10. Correct this network address: 192.168.10.200/25.

### Answers to Drill 5

| Question | Answer |
| --- | --- |
| 1 | 255.255.192.0 |
| 2 | /27 |
| 3 | 0.0.15.255 |
| 4 | 32 total addresses |
| 5 | 30 usable hosts |
| 6 | /21 is larger by a factor of two |
| 7 | Every IPv4 destination, so it is the default route |
| 8 | Exactly one host address |
| 9 | 10.5.0.0/16 |
| 10 | 192.168.10.128/25 |

![chapter visual](images/mtu-fragment.png)

## Chapter 6: VLSM Worked Design

![diagram](images/cidr-vlsm.png)


VLSM means Variable Length Subnet Masking. It means you do not give every subnet the same size. You give each subnet the size it needs, with room for growth. A large office may need a /24. A small server group may need a /27. A router link needs only a /30 or /31. VLSM saves addresses and keeps the design clean. It also makes firewall rules clearer, because each group has its own subnet that matches its role.

The VLSM method has four rules. First, list every group and the number of hosts it needs now and in the near future. Second, sort the groups from largest to smallest. Third, assign the largest block first from the start of your address space. Fourth, move to the next free address after each block and assign the next group, checking that each block starts on its correct boundary. Sorting largest first is the key. It prevents gaps that waste space and cause overlap errors.

Worked design: you have 192.168.10.0/24. You need 100 hosts for staff, 50 hosts for servers, 25 hosts for printers, 10 hosts for management, and one router link with 2 hosts. Staff needs 100 usable hosts, so a /25 with 126 usable hosts fits. Servers need 50, so a /26 with 62 fits. Printers need 25, so a /27 with 30 fits. Management needs 10, so a /28 with 14 fits. The router link fits in a /30 with 2 usable hosts, or a /31 on modern routers.

| Order | Group | Hosts needed | Prefix chosen | Network | Usable range | Broadcast | Spare usable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Staff | 100 | /25 | 192.168.10.0 | 192.168.10.1 to 192.168.10.126 | 192.168.10.127 | 26 |
| 2 | Servers | 50 | /26 | 192.168.10.128 | 192.168.10.129 to 192.168.10.190 | 192.168.10.191 | 12 |
| 3 | Printers | 25 | /27 | 192.168.10.192 | 192.168.10.193 to 192.168.10.222 | 192.168.10.223 | 5 |
| 4 | Management | 10 | /28 | 192.168.10.224 | 192.168.10.225 to 192.168.10.238 | 192.168.10.239 | 4 |
| 5 | Router link | 2 | /30 | 192.168.10.240 | 192.168.10.241 to 192.168.10.242 | 192.168.10.243 | 0 |
| 6 | Free for growth | 0 | Free | 192.168.10.244 to 192.168.10.255 | Not assigned | Not assigned | 12 |

Check the design for overlap. Staff ends at broadcast 127. Servers start at 128. Servers end at 191. Printers start at 192. Printers end at 223. Management starts at 224 and ends at 239. The router link uses 240 to 243. Addresses 244 to 255 remain free. No block overlaps. Each block starts on its boundary. The design uses one /24 with clear groups and some spare space. A firewall can now allow staff to reach servers on needed ports, block printers from reaching management, and log each group separately.

### Practice design from 10.30.0.0/24

Design subnets inside 10.30.0.0/24 for these needs, largest first. The answer table follows the needs table, so cover it while you work if you want a true test.

| Group | Hosts needed |
| --- | --- |
| Sales | 60 |
| Support | 30 |
| Finance | 14 |
| Cameras | 12 |
| Link A | 2 |
| Link B | 2 |

| Group | Needed | Prefix | Network | Usable range | Broadcast |
| --- | --- | --- | --- | --- | --- |
| Sales | 60 | /26 | 10.30.0.0 | 10.30.0.1 to 10.30.0.62 | 10.30.0.63 |
| Support | 30 | /27 | 10.30.0.64 | 10.30.0.65 to 10.30.0.94 | 10.30.0.95 |
| Finance | 14 | /28 | 10.30.0.96 | 10.30.0.97 to 10.30.0.110 | 10.30.0.111 |
| Cameras | 12 | /28 | 10.30.0.112 | 10.30.0.113 to 10.30.0.126 | 10.30.0.127 |
| Link A | 2 | /31 | 10.30.0.128 | 10.30.0.128 to 10.30.0.129 | 10.30.0.129 |
| Link B | 2 | /31 | 10.30.0.130 | 10.30.0.130 to 10.30.0.131 | 10.30.0.131 |

### Practice design from 172.16.50.0/23

Design subnets inside 172.16.50.0/23 for these needs, largest first. The answer table follows the needs table, so cover it while you work if you want a true test.

| Group | Hosts needed |
| --- | --- |
| Head office | 200 |
| Warehouse | 90 |
| Servers | 40 |
| Voice | 25 |
| Management | 10 |

| Group | Needed | Prefix | Network | Usable range | Broadcast |
| --- | --- | --- | --- | --- | --- |
| Head office | 200 | /24 | 172.16.50.0 | 172.16.50.1 to 172.16.50.254 | 172.16.50.255 |
| Warehouse | 90 | /25 | 172.16.51.0 | 172.16.51.1 to 172.16.51.126 | 172.16.51.127 |
| Servers | 40 | /26 | 172.16.51.128 | 172.16.51.129 to 172.16.51.190 | 172.16.51.191 |
| Voice | 25 | /27 | 172.16.51.192 | 172.16.51.193 to 172.16.51.222 | 172.16.51.223 |
| Management | 10 | /28 | 172.16.51.224 | 172.16.51.225 to 172.16.51.238 | 172.16.51.239 |

### Practice design from 192.168.77.0/24

Design subnets inside 192.168.77.0/24 for these needs, largest first. The answer table follows the needs table, so cover it while you work if you want a true test.

| Group | Hosts needed |
| --- | --- |
| Users | 110 |
| Lab | 45 |
| IoT | 20 |
| Printers | 8 |
| Router link | 2 |

| Group | Needed | Prefix | Network | Usable range | Broadcast |
| --- | --- | --- | --- | --- | --- |
| Users | 110 | /25 | 192.168.77.0 | 192.168.77.1 to 192.168.77.126 | 192.168.77.127 |
| Lab | 45 | /26 | 192.168.77.128 | 192.168.77.129 to 192.168.77.190 | 192.168.77.191 |
| IoT | 20 | /27 | 192.168.77.192 | 192.168.77.193 to 192.168.77.222 | 192.168.77.223 |
| Printers | 8 | /28 | 192.168.77.224 | 192.168.77.225 to 192.168.77.238 | 192.168.77.239 |
| Router link | 2 | /31 | 192.168.77.240 | 192.168.77.240 to 192.168.77.241 | 192.168.77.241 |

Growth planning is part of honest design. If a group needs 60 hosts today and will grow past 62 soon, a /26 is too small even though it fits today. Choose a /25 and say why. Address space inside private ranges is usually plentiful, but clean boundaries still matter for routing and firewall rules. Do not make subnets so large that every device shares one broadcast domain with no control. Balance size, growth, security groups, and broadcast load.

For penetration testing, a VLSM map is a trust map. Management subnets, server subnets, camera subnets, and user subnets should have different rules. When you find that a user subnet can reach a management interface that should be isolated, you have a segmentation finding. Prove it with the exact source, destination, port, and time, inside scope. Do not prove it by disrupting the service.

### Drill 6: VLSM

1. You have 192.168.20.0/24. Design for 90, 40, 20, and 2 hosts. Give each network and prefix.
2. Why do we assign the largest group first?
3. A group needs 30 hosts and will grow to 40 next year. Which prefix should you choose and why?
4. A group needs exactly 2 hosts on a router link. Name two prefix choices and one caution.
5. What is wrong with assigning 192.168.1.0/25 and 192.168.1.64/26 in the same design?

### Answers to Drill 6

| Question | Answer |
| --- | --- |
| 1 | 90 hosts: 192.168.20.0/25. 40 hosts: 192.168.20.128/26. 20 hosts: 192.168.20.192/27. 2 hosts: 192.168.20.224/30. |
| 2 | Largest first keeps blocks on clean boundaries and prevents wasted gaps and overlap. |
| 3 | Choose a /26. It gives 62 usable hosts, so it fits 30 hosts now and 40 hosts after growth, with spare room. Choose a /25 only if growth may pass 62 hosts. |
| 4 | /30 classic with 2 usable hosts, or /31 modern point to point. Caution: confirm both routers support /31. |
| 5 | They overlap. The /25 covers 0 to 127, which includes the /26 block at 64 to 127. |

Note the careful check in answer three. Always compare the needed hosts with usable hosts from the CIDR table. Do not guess from memory when a design decision depends on the number.

![chapter visual](images/routing.png)

## Chapter 7: Supernetting and Route Summarization

Supernetting is the reverse of subnetting. It joins several smaller networks into one larger prefix. In routing, this is called route summarization or aggregation. One summary route can replace many smaller routes. This keeps routing tables smaller and can hide internal changes. If one small subnet goes down inside a summary, the summary may stay up because other subnets still exist. That stability is useful, but it can also hide a fault, so engineers must design summaries with care.

To summarize, write the networks in binary or use the boundary rule. The summary prefix must cover all the networks and must start on the correct boundary. The best summary is the smallest prefix that covers exactly the needed networks and no extra space. A summary that covers extra space can attract traffic for addresses you do not own or do not want. That can cause black holes, where traffic goes to the wrong place and is dropped.

| Networks to join | Summary | Addresses covered | Exact or extra space |
| --- | --- | --- | --- |
| 192.168.0.0/24 and 192.168.1.0/24 | 192.168.0.0/23 | 192.168.0.0 to 192.168.1.255 | Exact |
| 192.168.2.0/24 and 192.168.3.0/24 | 192.168.2.0/23 | 192.168.2.0 to 192.168.3.255 | Exact |
| 192.168.1.0/24 and 192.168.2.0/24 | 192.168.0.0/22 is the smallest single cover | 192.168.0.0 to 192.168.3.255 | Extra space: includes .0 and .3 networks |
| 10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24 | 10.0.0.0/22 | 10.0.0.0 to 10.0.3.255 | Exact |
| 172.16.0.0/24 to 172.16.15.0/24 in steps of one /24 | 172.16.0.0/20 | 172.16.0.0 to 172.16.15.255 | Exact |

Worked example: summarize 10.10.4.0/24, 10.10.5.0/24, 10.10.6.0/24, and 10.10.7.0/24. Four /24 networks need two fewer network bits, so the prefix becomes /22. A /22 block in the third octet has block size 4. Blocks start at 0, 4, 8, and so on. The value 4 is a valid start. So the summary is 10.10.4.0/22. It covers third octet values 4, 5, 6, and 7 exactly. No extra space is included.

| Input networks | Summary route | Note |
| --- | --- | --- |
| 10.10.0.0/24 to 10.10.3.0/24 | 10.10.0.0/22 | Exact, four networks joined |
| 10.10.4.0/24 to 10.10.7.0/24 | 10.10.4.0/22 | Exact, four networks joined |
| 10.10.8.0/24 to 10.10.11.0/24 | 10.10.8.0/22 | Exact, four networks joined |
| 10.10.12.0/24 to 10.10.15.0/24 | 10.10.12.0/22 | Exact, four networks joined |
| 10.10.16.0/24 to 10.10.19.0/24 | 10.10.16.0/22 | Exact, four networks joined |
| 10.10.32.0/24 to 10.10.35.0/24 | 10.10.32.0/22 | Exact, four networks joined |
| 10.10.64.0/24 to 10.10.67.0/24 | 10.10.64.0/22 | Exact, four networks joined |
| 10.10.128.0/24 to 10.10.131.0/24 | 10.10.128.0/22 | Exact, four networks joined |
| 192.168.0.0/24 and 192.168.1.0/24 | 192.168.0.0/23 | Exact, two networks joined |
| 192.168.2.0/24 and 192.168.3.0/24 | 192.168.2.0/23 | Exact, two networks joined |
| 192.168.4.0/24 and 192.168.5.0/24 | 192.168.4.0/23 | Exact, two networks joined |
| 192.168.6.0/24 and 192.168.7.0/24 | 192.168.6.0/23 | Exact, two networks joined |
| 192.168.8.0/24 and 192.168.9.0/24 | 192.168.8.0/23 | Exact, two networks joined |
| 192.168.10.0/24 and 192.168.11.0/24 | 192.168.10.0/23 | Exact, two networks joined |
| 192.168.20.0/24 and 192.168.21.0/24 | 192.168.20.0/23 | Exact, two networks joined |
| 192.168.100.0/24 and 192.168.101.0/24 | 192.168.100.0/23 | Exact, two networks joined |

For a penetration tester, summaries explain why a route exists for a large block while only part of it answers. A summary route may point to a site router, but some subnets inside may be unused, filtered, or down. Do not assume every address in a summary is in scope. Scope is what the client wrote and approved. A routing summary is not permission.

### Drill 7: Supernetting

1. Summarize 192.168.8.0/24 and 192.168.9.0/24.
2. Summarize 10.0.16.0/24, 10.0.17.0/24, 10.0.18.0/24, and 10.0.19.0/24.
3. Can 192.168.1.0/24 and 192.168.2.0/24 be summarized exactly as one prefix? Explain.
4. What risk comes from a summary that covers extra space?
5. How many /24 networks fit in a /20?

### Answers to Drill 7

| Question | Answer |
| --- | --- |
| 1 | 192.168.8.0/23 |
| 2 | 10.0.16.0/22 |
| 3 | No. The smallest single cover is 192.168.0.0/22, which also includes 192.168.0.0/24 and 192.168.3.0/24. |
| 4 | Traffic for extra addresses may be attracted and dropped or sent to the wrong place. |
| 5 | Sixteen /24 networks, because four bits are returned and 2 to power 4 equals 16. |

![chapter visual](images/ipv6-header.png)

## Chapter 8: ARP, the Link Between IP and MAC

![diagram](images/arp.png)


ARP means Address Resolution Protocol. It answers one question on a local network: which MAC address belongs to this IPv4 address? A MAC address is the hardware address of a network interface, written in hexadecimal, for example 00:1A:2B:3C:4D:5E. Switches forward frames by MAC address inside a local network. Routers forward packets by IP address between networks. ARP connects the two worlds on each local link.

When a host wants to send to a local IPv4 address and does not know the MAC address, it sends an ARP request as a broadcast frame. Every host on the local network receives it. The host that owns the target IP address replies with its MAC address in a unicast ARP reply. The sender stores the mapping in its ARP cache for a short time, then sends the real packet inside an Ethernet frame addressed to that MAC address.

| Step | Sender | Message | Destination | Result |
| --- | --- | --- | --- | --- |
| 1 | Host A | ARP request: who has 192.168.1.20? | Broadcast MAC FF:FF:FF:FF:FF:FF | All local hosts hear the question |
| 2 | Host B | ARP reply: 192.168.1.20 is at my MAC address | Host A MAC address | Only Host A needs the answer |
| 3 | Host A | Stores IP to MAC mapping in cache | Local cache table | Next packets are fast |
| 4 | Host A | Sends IP packet inside Ethernet frame | Host B MAC address | Switch delivers the frame |

For a remote destination, the host does not ARP for the remote IP address. It ARPs for the gateway MAC address, then sends the frame to the gateway. The IP destination stays as the remote host, but the Ethernet destination is the gateway. At each router hop, the Ethernet header is removed and a new one is built for the next link. The IP source and destination normally stay the same across the path, unless NAT changes them. This is a key idea for packet capture reading.

| Field | Local delivery | Remote delivery through gateway |
| --- | --- | --- |
| IP source | Host A address | Host A address |
| IP destination | Host B local address | Remote host address |
| Ethernet source | Host A MAC | Host A MAC on first link, then router MAC on next link |
| Ethernet destination | Host B MAC | Gateway MAC on first link |
| ARP target | Host B IP address | Gateway IP address |

ARP has no authentication. A host generally trusts replies it receives. In an authorized lab, this weakness allows ARP spoofing, where an attacker sends false replies to redirect traffic through the attacker machine. Defenses include dynamic ARP inspection on switches, static ARP entries for critical systems in small cases, port security, segmentation, and encryption so redirected traffic cannot be read or changed easily. As a tester, you must only demonstrate this in scope, with care, because it can disrupt real users. Prefer a lab proof or a controlled test window.

Gratuitous ARP is an ARP message a host sends about its own address, often when it starts up or when an address moves to a new device. It updates caches and helps detect duplicate addresses. If two hosts claim the same IP address, traffic becomes unstable. Duplicate address problems can look like random outages. Check ARP tables and switch MAC tables when a host is reachable only sometimes.

| ARP cache state | Meaning | What to check |
| --- | --- | --- |
| Complete or reachable | Mapping is known and recent | Normal state |
| Incomplete | Request sent, no reply yet | Target down, wrong subnet, VLAN issue, or filtering |
| Stale | Mapping is old but may still work | Host will recheck when traffic is sent |
| Static or permanent | Mapping was set by an administrator | Useful for critical systems, risky if hardware changes |
| Duplicate or flapping | Same IP appears with changing MAC addresses | Duplicate IP, spoofing in scope, or a moving virtual machine |

Proxy ARP is when a router answers ARP requests for addresses on another network, making remote hosts look local. It can help in odd designs but can also confuse troubleshooting and security rules. If a host has a mask that is too wide, it may ARP for remote addresses directly and a proxy ARP router may answer, hiding the mask error. Correct masks and clear gateway design are better than relying on proxy ARP.

### Drill 8: ARP

1. What question does ARP answer?
2. Is an ARP request broadcast or unicast in normal local resolution?
3. For a remote destination, which IP address does the host ARP for?
4. Why is ARP spoofing possible? Name two defenses.
5. What does an incomplete ARP entry suggest?
6. What is gratuitous ARP used for?

### Answers to Drill 8

| Question | Answer |
| --- | --- |
| 1 | Which MAC address belongs to a given local IPv4 address. |
| 2 | Broadcast, so the owner can hear and reply. |
| 3 | The default gateway IP address. |
| 4 | ARP has no authentication and hosts trust replies. Defenses: dynamic ARP inspection, segmentation, static entries for critical hosts, encryption. |
| 5 | No reply was received. Check target state, subnet, VLAN, and filtering. |
| 6 | Announcing or updating its own mapping and helping detect duplicate addresses. |

![chapter visual](images/ndp.png)

## Chapter 9: The IPv4 Header, Field by Field

![diagram](images/ipv6-header.png)


![diagram](images/ipv4-header.png)


The IPv4 header is at least 20 bytes long. Options can make it longer, up to 60 bytes. Every field has a job. When you read a packet capture, do not only look at addresses and ports. Read the header fields. They explain fragmentation, routing limits, protocol type, and sometimes the operating system or tool that created the packet. Header knowledge also helps you craft test packets in a lab and understand why a firewall dropped a packet.

| Field | Size | Simple meaning | Tester note |
| --- | --- | --- | --- |
| Version | 4 bits | IP version, value 4 for IPv4 | Confirms you are reading an IPv4 packet |
| IHL | 4 bits | Header length in 32 bit words | 5 means 20 bytes, larger means options are present |
| DSCP and ECN | 8 bits | Quality of service marking and congestion signal | Markings can affect queues and priority |
| Total Length | 16 bits | Whole packet size in bytes, header plus data | Maximum value is 65535 bytes |
| Identification | 16 bits | ID used with fragmentation | Fragments of one packet share this value |
| Flags | 3 bits | Reserved, Do Not Fragment, More Fragments | DF and MF control fragmentation behavior |
| Fragment Offset | 13 bits | Position of this fragment in the original data | Measured in units of 8 bytes |
| Time to Live | 8 bits | Hop limit, reduced by each router | Traceroute uses this field. Starting values can hint at the system type |
| Protocol | 8 bits | What is inside: 1 ICMP, 6 TCP, 17 UDP | Firewall rules often match this field |
| Header Checksum | 16 bits | Error check for the header only | Routers recalculate it because TTL changes |
| Source Address | 32 bits | Sender IPv4 address | Can be spoofed in some UDP and ICMP cases where replies are not needed |
| Destination Address | 32 bits | Receiver IPv4 address | Routing and firewall decisions use this field |
| Options | Variable | Extra features such as record route | Rare today and often blocked for security |
| Padding | Variable | Zeros to align header to 32 bit boundary | Present only when options need alignment |

Time to Live, or TTL, prevents packets from looping forever. Each router reduces TTL by at least one. When TTL reaches zero, the router drops the packet and usually sends an ICMP Time Exceeded message back to the source. Traceroute uses this behavior. It sends packets with TTL 1, then 2, then 3, and learns each router from the ICMP replies. Common starting TTL values are 64 for many Linux and Unix systems, 128 for Windows, and 255 for many network devices. These are hints only. An administrator or tool can change the value, and NAT or tunnels can affect what you see. Never report an operating system from TTL alone.

| Protocol number | Protocol | Common use | Example |
| --- | --- | --- | --- |
| 1 | ICMP | Errors and diagnostics | Ping echo, destination unreachable, time exceeded |
| 2 | IGMP | Multicast group management | Joining a multicast group |
| 6 | TCP | Reliable byte stream | Web, SSH, mail transfer |
| 17 | UDP | Simple datagrams | DNS, DHCP, voice, video |
| 41 | IPv6 encapsulation | IPv6 inside IPv4 tunnel | Transition tunnels |
| 47 | GRE | Generic routing encapsulation tunnel | Site to site tunnel |
| 50 | ESP | IPsec encrypted payload | VPN data |
| 51 | AH | IPsec authentication header | VPN integrity, less common now |
| 89 | OSPF | Routing protocol | Router to router route exchange |

The header checksum covers only the header, not the data. TCP and UDP have their own checksums that cover their headers and data. This separation keeps router work light, because routers change TTL and must update the IP header checksum at each hop. In captures, checksum errors can be false alarms when checksum offload is used. The capture may be taken before the network card fills in the correct checksum. Check the capture point before reporting a checksum fault.

IP options are rare in modern production traffic. Source routing options were abused in the past because they let the sender influence the path. Many firewalls drop packets with options. If you see options in a capture during authorized testing, note the exact option, source, destination, and time. Do not assume it is an attack without context. Some diagnostics and old systems still use options for valid reasons.

### Drill 9: Header fields

1. What is the minimum IPv4 header size in bytes?
2. What does IHL value 5 mean?
3. Which field limits hop count?
4. Which protocol numbers mean ICMP, TCP, and UDP?
5. What does the header checksum cover?
6. Why do routers recalculate the header checksum?
7. What is the maximum Total Length value?
8. Why are IP options often blocked?

### Answers to Drill 9

| Question | Answer |
| --- | --- |
| 1 | 20 bytes |
| 2 | Header length is 5 times 4 bytes, which is 20 bytes, so no options |
| 3 | Time to Live |
| 4 | ICMP is 1, TCP is 6, UDP is 17 |
| 5 | The IPv4 header only, not the data |
| 6 | Because TTL changes at each router hop |
| 7 | 65535 bytes |
| 8 | They are rare and source routing was abused to influence paths |

![chapter visual](images/slaac-dhcpv6.png)

## Chapter 10: Fragmentation, MTU, and Path MTU Discovery

![diagram](images/mtu-fragment.png)


MTU means Maximum Transmission Unit. It is the largest packet size a link can carry without splitting it. Standard Ethernet MTU is 1500 bytes for the IP packet. Some links support larger jumbo frames, often 9000 bytes, inside a controlled data center. Tunnels reduce the usable MTU because tunnel headers take space. A packet that is fine on a local Ethernet link may be too large for a tunnel or a PPPoE link later in the path.

Fragmentation is splitting one IP packet into smaller pieces so each piece fits the next link. The destination host reassembles the pieces. Routers can fragment IPv4 packets when the Do Not Fragment flag is not set. When DF is set and the packet is too large, the router drops it and sends ICMP Fragmentation Needed, also called Packet Too Big in related messages. The source should then send smaller packets. This process is Path MTU Discovery, or PMTUD.

| Item | Size or rule | Note |
| --- | --- | --- |
| Standard Ethernet IP MTU | 1500 bytes | Header plus data for the IP packet |
| Ethernet frame overhead | 14 bytes header plus 4 bytes trailer, plus preamble and gap on the wire | Do not confuse frame size with IP MTU |
| TCP header, no options | 20 bytes | Plus IP header 20 bytes equals 40 bytes overhead |
| Typical TCP MSS on Ethernet | 1460 bytes | 1500 minus 20 IP minus 20 TCP |
| PPPoE MTU | Often 1492 bytes | PPPoE and PPP headers take 8 bytes |
| Tunnel MTU | Lower than the physical MTU | Depends on tunnel header size and encryption overhead |
| Fragment offset unit | 8 bytes | All fragments except the last carry a multiple of 8 bytes of data |

Worked example: a host sends a 2000 byte IP packet with DF not set, and the next link MTU is 1500 bytes. The IP header is 20 bytes, so data is 1980 bytes. The first fragment can carry at most 1480 bytes of data, because 1500 minus 20 header equals 1480, and 1480 is divisible by 8. The remaining data is 500 bytes. The second fragment has a 20 byte header plus 500 bytes data, total 520 bytes. Both fragments share the same Identification value. The first fragment has More Fragments set. The second fragment has offset 185, because 1480 divided by 8 equals 185, and More Fragments is not set.

| Fragment | Total length | Header | Data carried | MF flag | Offset value | Offset in bytes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1500 | 20 | 1480 | Set | 0 | 0 |
| 2 | 520 | 20 | 500 | Not set | 185 | 1480 |

| Original packet | Link MTU | Fragment count | Fragment detail |
| --- | --- | --- | --- |
| 2000 | 1500 | 2 | frag total 1500, data 1480, offset 0; frag total 520, data 500, offset 185 |
| 3000 | 1500 | 3 | frag total 1500, data 1480, offset 0; frag total 1500, data 1480, offset 185; frag total 40, data 20, offset 370 |
| 1500 | 1400 | 2 | frag total 1396, data 1376, offset 0; frag total 124, data 104, offset 172 |
| 4000 | 1500 | 3 | frag total 1500, data 1480, offset 0; frag total 1500, data 1480, offset 185; frag total 1040, data 1020, offset 370 |
| 9000 | 1500 | 7 | frag total 1500, data 1480, offset 0; frag total 1500, data 1480, offset 185; frag total 1500, data 1480, offset 370; frag total 1500, data 1480, offset 555; frag total 1500, data 1480, offset 740; frag total 1500, data 1480, offset 925; frag total 120, data 100, offset 1110 |
| 1400 | 1280 | 2 | frag total 1276, data 1256, offset 0; frag total 144, data 124, offset 157 |
| 2000 | 1492 | 2 | frag total 1492, data 1472, offset 0; frag total 528, data 508, offset 184 |
| 5000 | 1400 | 4 | frag total 1396, data 1376, offset 0; frag total 1396, data 1376, offset 172; frag total 1396, data 1376, offset 344; frag total 872, data 852, offset 516 |

Fragmentation has costs. It adds headers, uses router and host resources, and can break when firewalls drop fragments or ICMP messages. If ICMP Fragmentation Needed messages are blocked, PMTUD can fail. The symptom is classic: small packets work, such as ping with small size and the start of a TCP connection, but large transfers hang. This is called a PMTUD black hole. A tester or engineer should test with controlled packet sizes and DF set, in scope, and compare results. Do not flood a production link to prove an MTU point.

Security notes: tiny fragments and overlapping fragments were used in old attacks to hide data from filters or crash reassembly code. Modern systems and firewalls handle fragments more safely, but fragment handling still matters in firewall and intrusion detection design. A security device must reassemble or normalize fragments before inspection, or an attacker may split a signature across fragments. In authorized testing, note whether fragments are allowed, dropped, or reassembled by the control device. Keep tests controlled and agreed.

### Drill 10: MTU and fragmentation

1. What is the standard Ethernet IP MTU?
2. What is the typical TCP MSS on standard Ethernet with no options?
3. A 2000 byte packet crosses a 1500 byte MTU link with DF not set. How many fragments and what data sizes?
4. What happens when DF is set and the packet is too large?
5. What symptom suggests a PMTUD black hole?
6. Why is fragment offset measured in units of 8 bytes? Give the offset value for byte position 1480.

### Answers to Drill 10

| Question | Answer |
| --- | --- |
| 1 | 1500 bytes |
| 2 | 1460 bytes |
| 3 | Two fragments. Data sizes 1480 bytes and 500 bytes, with a 20 byte header on each fragment. |
| 4 | The router drops the packet and sends ICMP Fragmentation Needed. The source should reduce packet size. |
| 5 | Small packets work but large transfers hang, often because ICMP messages are blocked. |
| 6 | The offset field is small, so it counts in 8 byte units. 1480 divided by 8 equals 185. |

![chapter visual](images/nat64.png)

## Chapter 11: Routing and Longest Prefix Match

![diagram](images/routing.png)


A router forwards packets by looking up the destination address in its routing table. Each route has a prefix, a next hop or outgoing interface, and often a metric or administrative distance that helps choose between routes from different sources. The router chooses the longest matching prefix. Longest means most network bits, which means the most specific route. This rule is simple and strict. It decides the path even when a shorter route looks more attractive by metric.

| Destination prefix | Next hop | Meaning |
| --- | --- | --- |
| 0.0.0.0/0 | 203.0.113.1 | Default route for all IPv4 destinations |
| 10.0.0.0/8 | 10.255.0.1 | All private 10 space through a core router |
| 10.10.0.0/16 | 10.255.0.2 | Site network through a site router |
| 10.10.5.0/24 | 10.255.0.3 | One department subnet |
| 10.10.5.50/32 | 10.255.0.4 | One exact host route |

Worked lookup: a packet arrives for 10.10.5.50. The default route matches because /0 matches everything. The /8 matches because the first octet is 10. The /16 matches because the first two octets are 10.10. The /24 matches because the first three octets are 10.10.5. The /32 matches exactly. The longest match is /32, so the packet goes to next hop 10.255.0.4. If the /32 route is removed, the /24 wins. If the /24 is removed, the /16 wins. Metric is compared only among routes with the same prefix length from competing sources, after administrative distance rules in many systems.

| Packet destination | Matching prefixes | Winning route | Reason |
| --- | --- | --- | --- |
| 10.10.5.50 | /0, /8, /16, /24, /32 | 10.10.5.50/32 | Longest match, exact host |
| 10.10.5.51 | /0, /8, /16, /24 | 10.10.5.0/24 | Longest match for that host |
| 10.10.9.1 | /0, /8, /16 | 10.10.0.0/16 | No /24 route for subnet 9 |
| 10.20.1.1 | /0, /8 | 10.0.0.0/8 | Only the large private block matches |
| 198.51.100.7 | /0 | 0.0.0.0/0 | Default route only |

Hosts also have routing tables. A typical host has a connected route for its local subnet, maybe a loopback route, and a default route to the gateway. When you troubleshoot, check the host route table before blaming the network. A wrong default gateway, a missing route, or an extra host route can send traffic to the wrong place. In authorized testing, route output from a compromised lab host or from provided configuration can reveal hidden segments. Treat routing data as sensitive client information.

Static routes are set by an administrator. Dynamic routing protocols such as OSPF, EIGRP, and BGP learn routes from other routers. OSPF is common inside organizations. BGP is used between organizations and on the internet. A penetration tester does not need to configure these protocols in this chapter, but must understand that routing can change. A scan result at one time may differ later if routes change or a failover link becomes active. Record time, source address, and path evidence in your notes.

| Destination | All matching routes | Winner by longest prefix | Next hop |
| --- | --- | --- | --- |
| 10.1.2.99 | 0.0.0.0/0, 10.0.0.0/8, 10.1.0.0/16, 10.1.2.0/24 | 10.1.2.0/24 | 10.0.0.3 |
| 10.1.3.99 | 0.0.0.0/0, 10.0.0.0/8, 10.1.0.0/16 | 10.1.0.0/16 | 10.0.0.2 |
| 10.9.9.9 | 0.0.0.0/0, 10.0.0.0/8 | 10.0.0.0/8 | 10.0.0.1 |
| 172.20.1.1 | 0.0.0.0/0, 172.16.0.0/12 | 172.16.0.0/12 | 172.16.0.1 |
| 192.168.5.5 | 0.0.0.0/0, 192.168.0.0/16 | 192.168.0.0/16 | 192.168.0.1 |
| 203.0.113.10 | 0.0.0.0/0 | 0.0.0.0/0 | 192.168.1.1 |

### Drill 11: Routing

1. A table has 10.0.0.0/8 and 10.1.0.0/16. Which route wins for 10.1.2.3 and why?
2. What route matches every IPv4 destination?
3. When is metric used in route choice?
4. Name one static route risk and one dynamic routing benefit.
5. A host can reach local hosts but not remote hosts. Name two route related checks.

### Answers to Drill 11

| Question | Answer |
| --- | --- |
| 1 | 10.1.0.0/16 wins because it is the longer, more specific match. |
| 2 | The default route 0.0.0.0/0. |
| 3 | Among competing routes to the same prefix, after source preference rules such as administrative distance. |
| 4 | Static risk: it does not adapt when a link fails. Dynamic benefit: routers learn new paths automatically. |
| 5 | Check the default gateway address and the host default route. Also check mask correctness. |

![chapter visual](images/wireshark.png)

## Chapter 12: DHCP, DORA, Options, and Relay

DHCP means Dynamic Host Configuration Protocol. It gives a host an IPv4 address and other settings automatically when the host joins a network. Without DHCP, an administrator would type addresses by hand on every device. Manual addressing is slow and error prone. DHCP also lets the network change DNS servers, gateways, or time servers in one place. For a tester, DHCP is important because address assignment, rogue servers, and option abuse can affect trust on a local network. Test DHCP only in scope and with care, because breaking address assignment can take many users offline.

![x](images/dhcp.png)

The basic exchange is called DORA: Discover, Offer, Request, Acknowledge. The client starts with no address, so it broadcasts a Discover message from 0.0.0.0 to 255.255.255.255 using UDP source port 68 and destination port 67. A server replies with an Offer that contains a proposed address and settings. The client broadcasts a Request to accept one offer and to tell other servers it did not choose them. The server sends an Acknowledge that confirms the lease. The client then configures its interface and checks for address conflicts.

| Step | Name | From | To | Purpose |
| --- | --- | --- | --- | --- |
| 1 | Discover | Client 0.0.0.0, UDP 68 | Broadcast 255.255.255.255, UDP 67 | Find DHCP servers |
| 2 | Offer | Server, UDP 67 | Client, broadcast or unicast by flags | Propose address and options |
| 3 | Request | Client, UDP 68 | Broadcast, UDP 67 | Accept one offer and name the chosen server |
| 4 | Acknowledge | Server, UDP 67 | Client, UDP 68 | Confirm lease and settings |

A lease has a time limit. The client renews before the lease ends, commonly at half the lease time, by unicast to the server. If renewal fails, it later rebroadcasts to find any server. If the lease expires, the client must stop using the address. Short leases help in busy guest networks where devices come and go. Long leases reduce traffic and keep addresses stable in office networks. Reservations bind a MAC address to a fixed IP address through DHCP, giving stability with central control. Servers and printers often use reservations or static addresses outside the dynamic pool.

| DHCP option | Number | What it gives the client | Note |
| --- | --- | --- | --- |
| Subnet mask | 1 | The mask for the subnet | Must match the design or local decisions break |
| Router or default gateway | 3 | Gateway address list | Wrong gateway breaks remote access |
| DNS server | 6 | DNS resolver addresses | Wrong DNS can redirect name lookups |
| Domain name | 15 | Local DNS suffix | Helps short name resolution |
| Broadcast address | 28 | Subnet broadcast address | Usually calculated, but can be given |
| NTP server | 42 | Time server addresses | Time matters for logs, Kerberos, and certificates |
| Vendor specific | 43 | Vendor data such as controller addresses | Check what devices trust this data |
| Requested IP address | 50 | Client asks for a previous address | Used in renewal and reboot cases |
| Lease time | 51 | Seconds the lease lasts | Client renews before expiry |
| DHCP message type | 53 | Discover, Offer, Request, Ack, Nak, Release, Inform | Core of DORA |
| Server identifier | 54 | Which server the client chose | Important when many servers answer |
| Parameter request list | 55 | Options the client wants | Fingerprinting can hint at device type |
| Renewal time T1 | 58 | When to renew by unicast | Often half the lease |
| Rebinding time T2 | 59 | When to broadcast for any server | Often seven eighths of the lease |
| Client identifier | 61 | Client identity, often based on MAC | Used for reservations in some systems |
| Boot file name | 67 | File to load for network boot | PXE boot uses this with next server data |
| TFTP server name | 66 | Server for boot file download | PXE and phone provisioning use this |

DHCP relay solves a simple problem: broadcasts do not cross routers, but the DHCP server may be in another subnet. A relay agent on the router or switch listens for client broadcasts, forwards them as unicast to the configured server, and adds the relay address so the server knows which subnet the client is on. The server chooses an address from the correct pool and replies through the relay. Relay is also called IP helper in some vendor language. Without relay, each subnet would need its own DHCP server.

| Case | Client subnet | Server location | Relay needed | How the server picks the pool |
| --- | --- | --- | --- | --- |
| Small office | 192.168.1.0/24 | Same subnet | No | Broadcast reaches server directly |
| Branch office | 10.20.30.0/24 | Data center 10.0.0.10 | Yes | Relay address 10.20.30.1 identifies the client subnet |
| Guest WiFi | 172.16.99.0/24 | Central server | Yes | Relay address points to guest pool with short lease |
| Server VLAN | 10.10.5.0/24 | Central server | Often yes, or reservations only | Pool may be small or fully reserved |

Security notes: a rogue DHCP server can give clients a false gateway or false DNS server and redirect traffic. Defenses include DHCP snooping on switches, which trusts only approved ports for server messages, plus port security and monitoring for unexpected servers. DHCP starvation attacks try to exhaust the pool with many fake requests. Defenses include port security limits, rate limiting, and enough pool size with alerts. In authorized testing, prove rogue DHCP risk in a lab or controlled window. Never race a production DHCP server without explicit agreement, because real clients may receive bad settings.

### Drill 12: DHCP

1. Expand DORA and give the purpose of each step.
2. Which UDP ports does DHCP use for client and server?
3. Why does a client broadcast the Request instead of sending it only to the chosen server?
4. What is DHCP relay and why is it needed?
5. Name three options that can harm clients if a rogue server controls them.
6. What is a DHCP reservation?

### Answers to Drill 12

| Question | Answer |
| --- | --- |
| 1 | Discover finds servers. Offer proposes an address. Request accepts one offer. Acknowledge confirms the lease. |
| 2 | Client uses UDP 68, server uses UDP 67. |
| 3 | So other servers learn their offers were not chosen and can release those addresses. |
| 4 | A relay forwards client broadcasts across a router to a central server and marks the client subnet so the correct pool is used. |
| 5 | Router option, DNS server option, and domain name or NTP or boot options can redirect traffic, names, time, or boot files. |
| 6 | A fixed IP address assigned by DHCP to a known client identity, often its MAC address. |

![chapter visual](images/private-ip.png)

## Chapter 13: NAT and PAT, Worked Tables and Timeouts

NAT means Network Address Translation. It changes the source or destination address of packets as they pass through a router or firewall. PAT means Port Address Translation, also called NAT overload. PAT changes the source port as well, so many private hosts can share one public address. NAT was created to slow IPv4 address exhaustion, and it also hides internal addressing from the outside. NAT is not a firewall by itself, although the state table it keeps can block unsolicited inbound traffic in practice. A real firewall policy is still needed.

![x](images/nat.png)

Inside local is the private address of the internal host. Inside global is the public address that represents the host outside. Outside global is the public address of the remote server. Outside local is how the remote address appears inside, which is often the same as outside global in simple designs. Learn these four terms slowly. Vendor documents and exam questions use them, and confusion here makes NAT troubleshooting hard.

| Term | Meaning | Example |
| --- | --- | --- |
| Inside local | Private address inside the network | 192.168.1.10 |
| Inside global | Public address seen outside | 203.0.113.5 |
| Outside global | Real public address of remote server | 198.51.100.20 |
| Outside local | Remote address as seen inside | 198.51.100.20 in simple NAT |

Worked PAT example: two internal hosts open web connections to the same server. Host A is 192.168.1.10 with source port 50001. Host B is 192.168.1.11 with source port 50001. Both cannot be represented outside with the same public address and same port to the same server, because replies would be ambiguous. The NAT device keeps one mapping as 203.0.113.5 port 50001 and changes the other to 203.0.113.5 port 50002, or another free port. The server sees two different source ports and replies to each. The NAT device uses its table to send each reply back to the correct internal host.

| Flow | Inside local source | Destination server | Inside global source after PAT | Reply goes to |
| --- | --- | --- | --- | --- |
| 1 | 192.168.1.10:50001 | 198.51.100.20:443 | 203.0.113.5:50001 | 192.168.1.10:50001 |
| 2 | 192.168.1.11:50001 | 198.51.100.20:443 | 203.0.113.5:50002 | 192.168.1.11:50001 |
| 3 | 192.168.1.10:50002 | 198.51.100.20:443 | 203.0.113.5:50003 | 192.168.1.10:50002 |
| 4 | 192.168.1.12:53000 | 192.0.2.53:53 UDP | 203.0.113.5:53000 | 192.168.1.12:53000 |

| Entry | Inside local | Destination | Inside global | Protocol | State note |
| --- | --- | --- | --- | --- | --- |
| 1 | 192.168.1.11:40001 | 198.51.100.20:443 | 203.0.113.5:40001 | TCP | Established example |
| 2 | 192.168.1.12:40002 | 198.51.100.20:443 | 203.0.113.5:40002 | TCP | Established example |
| 3 | 192.168.1.13:40003 | 198.51.100.20:443 | 203.0.113.5:60003 | TCP | Established example |
| 4 | 192.168.1.14:40004 | 198.51.100.20:443 | 203.0.113.5:40004 | TCP | Established example |
| 5 | 192.168.1.15:40005 | 198.51.100.20:443 | 203.0.113.5:40005 | TCP | Established example |
| 6 | 192.168.1.16:40006 | 198.51.100.20:443 | 203.0.113.5:60006 | TCP | Established example |
| 7 | 192.168.1.17:40007 | 198.51.100.20:443 | 203.0.113.5:40007 | TCP | Established example |
| 8 | 192.168.1.18:40008 | 198.51.100.20:443 | 203.0.113.5:40008 | TCP | Established example |
| 9 | 192.168.1.19:40009 | 198.51.100.20:443 | 203.0.113.5:60009 | TCP | Established example |
| 10 | 192.168.1.20:40010 | 198.51.100.20:443 | 203.0.113.5:40010 | TCP | Established example |
| 11 | 192.168.1.21:40011 | 198.51.100.20:443 | 203.0.113.5:40011 | TCP | Established example |
| 12 | 192.168.1.22:40012 | 198.51.100.20:443 | 203.0.113.5:60012 | TCP | Established example |
| 13 | 192.168.1.23:40013 | 198.51.100.20:443 | 203.0.113.5:40013 | TCP | Established example |
| 14 | 192.168.1.24:40014 | 198.51.100.20:443 | 203.0.113.5:40014 | TCP | Established example |
| 15 | 192.168.1.25:40015 | 198.51.100.20:443 | 203.0.113.5:60015 | TCP | Established example |
| 16 | 192.168.1.26:40016 | 198.51.100.20:443 | 203.0.113.5:40016 | TCP | Established example |
| 17 | 192.168.1.27:40017 | 198.51.100.20:443 | 203.0.113.5:40017 | TCP | Established example |
| 18 | 192.168.1.28:40018 | 198.51.100.20:443 | 203.0.113.5:60018 | TCP | Established example |
| 19 | 192.168.1.29:40019 | 198.51.100.20:443 | 203.0.113.5:40019 | TCP | Established example |
| 20 | 192.168.1.30:40020 | 198.51.100.20:443 | 203.0.113.5:40020 | TCP | Established example |
| 21 | 192.168.1.31:40021 | 198.51.100.20:443 | 203.0.113.5:60021 | TCP | Established example |
| 22 | 192.168.1.32:40022 | 198.51.100.20:443 | 203.0.113.5:40022 | TCP | Established example |
| 23 | 192.168.1.33:40023 | 198.51.100.20:443 | 203.0.113.5:40023 | TCP | Established example |
| 24 | 192.168.1.34:40024 | 198.51.100.20:443 | 203.0.113.5:60024 | TCP | Established example |
| 25 | 192.168.1.35:40025 | 198.51.100.20:443 | 203.0.113.5:40025 | TCP | Established example |
| 26 | 192.168.1.36:40026 | 198.51.100.20:443 | 203.0.113.5:40026 | TCP | Established example |
| 27 | 192.168.1.37:40027 | 198.51.100.20:443 | 203.0.113.5:60027 | TCP | Established example |
| 28 | 192.168.1.38:40028 | 198.51.100.20:443 | 203.0.113.5:40028 | TCP | Established example |
| 29 | 192.168.1.39:40029 | 198.51.100.20:443 | 203.0.113.5:40029 | TCP | Established example |
| 30 | 192.168.1.40:40030 | 198.51.100.20:443 | 203.0.113.5:60030 | TCP | Established example |

Static NAT maps one inside address to one outside address all the time. It is used for a server that must be reachable from outside. Port forwarding, also called destination NAT or virtual server in some products, maps one outside port to an inside server port. For example, public 203.0.113.5 port 443 can forward to private 192.168.1.50 port 443. Dynamic NAT maps inside hosts to a pool of public addresses without port overload. PAT is the common home and office form because one public address serves many hosts.

| NAT type | Mapping rule | Typical use | Limit |
| --- | --- | --- | --- |
| Static NAT | One inside address to one outside address | Public server with private address | Uses one public address per server |
| Dynamic NAT | Inside host gets a free address from a pool | Temporary outside access for a group | Pool can run out |
| PAT or overload | Many inside hosts share one outside address by port | Home, office, branch internet access | Port space and state table size limit flows |
| Port forwarding | Outside port maps to inside server port | Publish one service | Only mapped ports are reachable |
| Hairpin NAT | Inside host reaches another inside host by public address | Same server name inside and outside | Not all devices support it well |

NAT timeouts decide how long a mapping stays in the table when no traffic flows. TCP mappings often last longer because connections can be idle. UDP mappings are shorter because UDP has no connection close signal. ICMP mappings are shortest. Exact values depend on the device and its configuration, so always check the device documentation or the live configuration before reporting a number as fact. The table below gives common example ranges for learning, not a promise for every product.

| Protocol | Example timeout range | Why | Tester or engineer note |
| --- | --- | --- | --- |
| TCP established | From 1 hour to 24 hours on many devices | Idle connections may still be valid | Long timeouts hold state table entries |
| TCP transient or closing | From 30 seconds to 5 minutes | Connection is ending | Frees ports after close |
| UDP | From 30 seconds to 5 minutes | No close signal exists | Voice and DNS flows may need keepalives or longer values |
| ICMP | From 30 seconds to 60 seconds | Short request and reply pattern | Ping mappings expire quickly |
| DNS over UDP | Often short, sometimes special handling | One question and one answer | Check device behavior for DNS inspection |

NAT breaks some assumptions. End to end addressing is lost. A server log shows the NAT public address, not the true internal host. Many users can share one public address, so blocking that address can block innocent users. Protocols that embed IP addresses inside the payload, such as old FTP modes and some voice protocols, may need helpers or may fail. IPsec and other security protocols need NAT traversal methods. For penetration testing, NAT explains why an external scan sees only forwarded ports while internal hosts may run many more services. Report the view you tested from: outside, inside user subnet, server subnet, or management network. The view changes the result.

CGNAT adds a second layer of translation at the provider. The home router does PAT from private LAN to CGNAT space, and the provider does PAT again from CGNAT space to a shared public address. Inbound port forwarding usually fails because the customer does not control the provider NAT. Logs at a remote server show the shared public address. Attribution needs provider records with time and port. A tester must not claim that a shared public address identifies one person or one house without provider evidence.

### Drill 13: NAT and PAT

1. What is the difference between NAT and PAT?
2. Define inside local and inside global with an example.
3. Two hosts use the same source port to the same server through PAT. How does the device keep replies separate?
4. What is port forwarding? Give an example.
5. Why are UDP NAT timeouts usually shorter than TCP established timeouts?
6. Why is NAT not a complete firewall by itself?
7. How does CGNAT affect inbound port forwarding and log attribution?

### Answers to Drill 13

| Question | Answer |
| --- | --- |
| 1 | NAT changes addresses. PAT also changes ports so many inside hosts can share one outside address. |
| 2 | Inside local is the private host address, such as 192.168.1.10. Inside global is the public form, such as 203.0.113.5. |
| 3 | It assigns different outside source ports and stores each mapping in its state table. |
| 4 | An outside port maps to an inside server port. Example: 203.0.113.5 port 443 forwards to 192.168.1.50 port 443. |
| 5 | UDP has no connection state or close signal, so the device expires idle mappings sooner. |
| 6 | NAT hides addressing and tracks flows, but policy rules are still needed to decide what is allowed. |
| 7 | The customer does not control provider NAT, so inbound forwarding usually fails. Server logs show a shared public address, so time and port plus provider records are needed for attribution. |

![chapter visual](images/nat.png)

## Chapter 14: Mixed Review and Field Checklist

This review joins the chapters together. In real work, you do not meet one topic at a time. You receive a scope, read a route table, check DHCP settings, look at NAT, and decide what a scan result means. Use the checklist below before testing, during testing, and while writing the report. It will keep your work inside scope and make your evidence clear.

| Check | Question to answer | Evidence to keep |
| --- | --- | --- |
| Scope | Which exact prefixes and hosts are approved? | Signed scope, converted ranges, date and time |
| Address type | Private, public, CGNAT, loopback, or special? | Classification notes |
| Mask | What prefix is configured on the host and gateway? | Interface output or configuration |
| Gateway | Which router is used for remote networks? | Route table output |
| DNS | Which resolver does the host use? | DHCP options or host settings |
| NAT view | Am I testing from outside, inside, or through a tunnel? | Source address and path notes |
| MTU | Could large packet failure be an MTU problem? | Controlled size tests with DF where agreed |
| ARP | Is the local mapping correct and stable? | ARP table and switch data if provided |
| Time | Are clocks in sync for logs? | NTP state and time zone notes |
| Report | Can another tester repeat my finding from my notes? | Exact source, destination, port, time, and result |

Mixed drill set: answer each question in writing. Then check the answer table. If you miss a question, return to that chapter and redo its drill. Speed comes after accuracy. Accuracy protects scope, clients, and your own professional record.

1. Find network and broadcast for 10.7.8.9/24.
2. Find network and broadcast for 10.7.8.9/25.
3. Find network and broadcast for 172.16.44.55/22.
4. Find network and broadcast for 192.168.9.200/27.
5. Find network and broadcast for 10.100.200.30/20.
6. Find network and broadcast for 192.168.50.60/28.
7. Find network and broadcast for 172.31.1.2/12.
8. Find network and broadcast for 100.90.80.70/10.
9. Classify 172.31.255.1.
10. Classify 100.127.0.1.
11. Convert 240 to binary.
12. Convert binary 10101010 to decimal.
13. Summarize 10.5.0.0/24 and 10.5.1.0/24.
14. Which route wins for 10.1.2.3: 10.0.0.0/8 or 10.1.2.0/24?
15. Expand DORA.
16. What does PAT change besides the address?
17. What is the typical TCP MSS with 1500 byte MTU?
18. For a remote packet, which MAC address is the Ethernet destination on the first link?

### Answers to Mixed Review

| Question | Answer |
| --- | --- |
| 1 | Network 10.7.8.0, broadcast 10.7.8.255. |
| 2 | Network 10.7.8.0, broadcast 10.7.8.127. |
| 3 | Network 172.16.44.0, broadcast 172.16.47.255. |
| 4 | Network 192.168.9.192, broadcast 192.168.9.223. |
| 5 | Network 10.100.192.0, broadcast 10.100.207.255. |
| 6 | Network 192.168.50.48, broadcast 192.168.50.63. |
| 7 | Network 172.16.0.0, broadcast 172.31.255.255. |
| 8 | Network 100.64.0.0, broadcast 100.127.255.255. |
| 9 | Private, because the second octet 31 is inside 16 to 31. |
| 10 | CGNAT shared space, because 100.64.0.0/10 covers 100.64 to 100.127 in the first two octets. |
| 11 | 11110000, which is 128 plus 64 plus 32 plus 16. |
| 12 | 170, which is 128 plus 32 plus 8 plus 2. |
| 13 | 10.5.0.0/23. |
| 14 | 10.1.2.0/24, longest prefix match. |
| 15 | Discover, Offer, Request, Acknowledge. |
| 16 | The source port, so many hosts can share one public address. |
| 17 | 1460 bytes. |
| 18 | The default gateway MAC address. |

End of Part 1. You now have the IPv4 base: addresses, classes and special ranges, binary, subnetting, CIDR, VLSM, supernetting, ARP, the header, fragmentation and MTU, routing, DHCP, and NAT with PAT. Keep the tables near you while you practice. In the next part, IPv6 will reuse the same careful method with a larger address space, new notation, and new neighbor discovery ideas. The habit stays the same: confirm the address, confirm the prefix, confirm the scope, and prove every claim with evidence.



# Part 2: IPv6 Complete

Author: Md Esrafil Hossen

Book: IPv4 and IPv6 Complete for Penetration Testers

This part teaches IPv6 from the first idea to real testing work. Read it in order the first time. Later, use the tables and drills for fast revision before a lab, an interview, or an authorized test. Every example uses documentation addresses such as 2001:db8::/32 unless a real special prefix is the topic. Documentation addresses are for learning and writing. They are not for live traffic. Never test a network without written permission, a clear scope, and a clear stop rule. IPv6 makes some old habits unsafe. A scan that was small in IPv4 can be huge in IPv6. A firewall rule that looks complete in IPv4 can leave IPv6 open. A host that looks quiet can still answer on a link local address. This part shows you how to see those facts early, prove them with small safe checks, and write them in a report that a client can act on.

How to study this part. First read the idea in plain words. Then study the table. Then do the drill without looking at the answer. Then check the answer and say the reason out loud in your own words. If you cannot say the reason, you do not know it yet. Repeat that small section. Speed is not the goal. Clear thinking under pressure is the goal. A penetration tester who can explain why a packet went to one address and not another will find real faults faster than a tester who only runs tools.

A note on words. A host is a device that uses the network but does not forward packets for others. A router forwards packets between links. A link is one local network segment where nodes can reach each other directly at layer 2, for example one VLAN or one Wi-Fi network. A prefix is the first part of an address that names the network. An interface identifier, short form IID, is the last part that names one interface inside that network. A scope tells you how far an address is valid. Scope is a core IPv6 idea. If you ignore scope, you will misread almost every IPv6 capture.

![chapter visual](images/dhcp.png)

## Chapter: IPv6 Why and Addressing

### Why IPv6 exists

IPv4 uses 32 bits for an address. That gives about 4.3 billion addresses. That sounds large until you count phones, laptops, servers, cameras, cars, sensors, virtual machines, and cloud services. The free IPv4 pool ran out at the global level years ago. Networks survived by sharing addresses with NAT, by buying and selling old blocks, and by careful reuse. NAT helped, but it also broke the simple end to end model. With NAT, an inside host can start a connection to the outside, but an outside host often cannot start a connection to the inside host. Applications then need relays, hole punching, or central servers. Troubleshooting also becomes harder because the address you see on one side is not the address you see on the other side.

IPv6 uses 128 bits. The number is 2 to the power 128. You do not need to memorize the full number. You need to feel the scale. IPv4 space is like a small town map. IPv6 space is so large that we can give every normal LAN a huge block and still have space left. That changes design. We stop saving addresses like coins. We plan addresses for clarity, routing, and security. A normal LAN gets a /64. That one LAN has 2 to the power 64 possible interface identifiers. No normal LAN needs that many hosts. The point is not host count. The point is a clean split: first 64 bits for the network, last 64 bits for the interface. Autoconfiguration depends on that split.

IPv6 is not just IPv4 with longer addresses. Several design choices changed at the same time. There is no broadcast. Multicast does the jobs that broadcast did, but with better targeting. There is no ARP. Neighbor Discovery uses ICMPv6 messages. Routers do not fragment packets. The sending host must learn a safe packet size or use smaller packets. The base header is fixed at 40 bytes and has no checksum. Options moved to extension headers. Every interface has a link local address even before it gets a global address. A host normally has several IPv6 addresses at once. That last point surprises many learners. In IPv4, one interface often had one main address. In IPv6, one interface can have a link local address, a stable global address, one or more temporary global addresses, a unique local address, and several multicast groups. All of them can be valid at the same time. The system picks a source address for each connection by rules, not by luck.

For a penetration tester, these changes matter in daily work. First, you cannot scan a whole /64 the way you scanned a /24. A /64 has far too many addresses. You must discover live hosts by smarter means: DNS names, router tables if you have access, neighbor caches, multicast queries in an authorized lab, DHCPv6 logs, certificates, web logs, and passive listening where scope allows it. Second, IPv6 may be on even when the team thinks it is off. Many operating systems enable IPv6 by default. A server may listen on IPv6 while the firewall review only checked IPv4. Third, link local traffic can reveal hosts and services on the same link even when global routing is broken. Fourth, router advertisements control host behavior. A rogue router advertisement can change the default route, add a prefix, or add DNS servers. That is a first hop security problem, and later chapters cover it in depth.

### The shape of an IPv6 address

An IPv6 address is 128 bits. We write it as eight groups. Each group is 16 bits. Each group is written in hexadecimal, also called hex. Hex uses digits 0 to 9 and letters a to f. One hex digit is 4 bits. Four hex digits make 16 bits. Eight groups of 16 bits make 128 bits. Colons separate the groups.

Example full form: 2001:0db8:0000:0000:0000:0000:0000:0001

Read it group by group. Group 1 is 2001. Group 2 is 0db8. Groups 3 to 7 are 0000. Group 8 is 0001. The full form is clear but long. We shorten it with two rules. Those rules are the next chapter. The short form of this address is 2001:db8::1. Both forms mean the same 128 bits. A tool may show one form and a log may show another form. You must be able to see that they are the same address.

![x](images/ipv6-address.png)

Figure note: the picture shows the split between prefix and interface identifier, the eight groups, and the common address types. Study the split until you can draw it from memory.

### Bits, hex, and nibbles

A nibble is 4 bits, which is one hex digit. Prefix lengths in IPv6 often fall on nibble borders, such as /32, /48, /56, /64. That is not a law of physics. A prefix can be any length from /0 to /128. But nibble borders make human planning easy because each hex digit is either fully inside the prefix or fully outside it. When a prefix ends inside a hex digit, such as /49 or /63, you must work in binary for that digit. Good address plans avoid that pain unless there is a strong reason.

Learn these hex values until they are automatic. 0 is 0000. 1 is 0001. 2 is 0010. 3 is 0011. 4 is 0100. 5 is 0101. 6 is 0110. 7 is 0111. 8 is 1000. 9 is 1001. a is 1010. b is 1011. c is 1100. d is 1101. e is 1110. f is 1111. When you read a prefix such as fe80::/10, the /10 means the first 10 bits are fixed. The first group fe80 in binary starts with 1111111010. The first 10 bits are 1111111010. That pattern defines link local unicast. You do not need to do this for every address. You need it when a prefix length is not a multiple of 4, and when you check if an address falls inside a block.

### Prefix length in plain words

A prefix length tells you how many bits from the left name the network. The rest of the bits can vary. In 2001:db8:1:2::/64, the first 64 bits are fixed: 2001, db8, 1, and 2. The last 64 bits name the interface. In 2001:db8::/32, the first 32 bits are fixed: 2001 and db8. The rest can be split into many subnets and hosts. A shorter prefix is a larger block. A longer prefix is a smaller block. /32 is larger than /48. /48 is larger than /64. /128 is one single address. /0 is the whole space, and ::/0 is the default route that matches every IPv6 destination.

| Prefix | Fixed bits | Free bits | Common use |
| --- | --- | --- | --- |
| ::/0 | 0 | 128 | Default route |
| 2000::/3 | 3 | 125 | Global unicast space now in use |
| /32 | 32 | 96 | Large provider block, example size |
| /48 | 48 | 80 | Site block, common enterprise size |
| /56 | 56 | 72 | Home or small site delegation, common size |
| /64 | 64 | 64 | One normal LAN |
| /127 | 127 | 1 | Router to router point to point link |
| /128 | 128 | 0 | One host address, loopback, or host route |

Do not treat these sizes as strict rules for every network. They are common practice. A provider may give a home a /56 or a /64. A company may get a /48 or larger. A cloud network may use different sizes inside its own design. Your job in a test is to read what is really there, not what a slide said should be there.

### Why address abundance changes security work

In IPv4, scarcity forced NAT and private addressing almost everywhere. Many people learned a false lesson: private address plus NAT equals safety. That lesson was never fully true, but it hid many hosts from direct inbound traffic. In IPv6, a host can have a global address and still be safe if the firewall blocks inbound traffic. The address being global does not mean the host is open. It means the host is reachable if policy allows it. Policy must be explicit. Testers must check the IPv6 firewall policy with the same care as IPv4. If the team wrote rules only for IPv4, IPv6 can be a side door.

Abundance also changes discovery. In IPv4, scanning a /24 is 256 addresses. In IPv6, scanning a /64 is not a plan. It is a denial of service against your own time. Good testers use names, logs, and protocol behavior to find hosts. They also check for predictable addresses. Servers often use low IIDs such as ::1, ::2, ::10, or an IID that matches the IPv4 last octet. Some hosts still use EUI-64, which embeds the MAC address. That makes the IID predictable if you know or guess the MAC. Privacy addresses make client IIDs hard to guess, but servers usually need stable addresses, so they stay findable by DNS.

### Standards you will meet again and again

RFC means Request for Comments. In the IETF, an RFC can be a standard, a best practice, or an informational note. The number alone does not tell you the status. Learn the core set.

| RFC | Topic | Why you care |
| --- | --- | --- |
| RFC 8200 | IPv6 specification, Internet Standard | Header format, extension headers, packet rules. It replaced RFC 2460. |
| RFC 4291 | Addressing architecture | Address types, scopes, special addresses. |
| RFC 5952 | Text representation | One clean way to write addresses in logs and reports. |
| RFC 4861 | Neighbor Discovery | Router and neighbor messages, redirects. |
| RFC 4862 | Stateless autoconfiguration, SLAAC | How hosts build addresses from router advertisements. |
| RFC 4443 | ICMPv6 | Error and information messages, packet too big. |
| RFC 8201 | Path MTU discovery | How hosts learn safe packet size. |
| RFC 8415 | DHCPv6, later replaced by RFC 9915 in January 2026 as Internet Standard STD 102 | Stateful and stateless DHCPv6, prefix delegation. Know both numbers. Old books say 8415. New work should note 9915. |
| RFC 6724 | Default address selection | Which source and destination address a host prefers. |
| RFC 7217 | Stable opaque IIDs | Stable per network address without MAC leakage. |
| RFC 8981 | Temporary addresses | Rotating privacy addresses for outbound traffic. It replaced RFC 4941. |
| RFC 8064 | IID guidance | Says do not embed MAC by default, prefer stable opaque. |
| RFC 8106 | DNS options in router advertisements | RDNSS and DNSSL, DNS without DHCPv6. |
| RFC 8504 | IPv6 node requirements, Best Current Practice 220 | Checklist of what a node should support. |
| RFC 9431 | Not an IPv6 document. It is an MQTT and TLS profile for constrained environments, July 2023 | Verification lesson: a nearby number is not proof of topic. Check title and status before you cite any RFC as IPv6 guidance. |
| RFC 9637 | Documentation prefix 3fff::/20 | A second documentation block reserved in 2024, beside 2001:db8::/32. |

A careful tester checks the current status before quoting a standard in a report. Search results and old slides can be stale. The DHCPv6 case is a good example. For years RFC 8415 was the DHCPv6 specification. In January 2026 RFC 9915 replaced it and raised DHCPv6 to Internet Standard. If you write only 8415 in a new report, an informed reader may think your knowledge is old. If you write 9915 and note that it replaced 8415, you show current care. The same habit applies to privacy addresses: RFC 8981 replaced RFC 4941. And the base IPv6 specification is RFC 8200, not the older RFC 2460.

### Penetration tester view of this chapter

When you start an authorized IPv6 review, ask five questions. One, is IPv6 enabled on hosts, routers, and firewalls, or only on some of them. Two, what prefixes are in use, and who owns each prefix. Three, how do hosts get addresses: SLAAC, DHCPv6, static, or a mix. Four, what does the firewall allow on IPv6 compared with IPv4. Five, how will you discover live hosts without a blind scan of a /64. Write the answers down before you send traffic. If you cannot answer them, your first task is discovery by reading configuration, DNS, and logs, not by flooding the link.

Common mistake: treating IPv6 as disabled because the team does not use it. Default on is the normal state in modern systems. Another mistake: testing only the global address and missing the link local service. Another mistake: copying an IPv4 scan plan into IPv6. Another mistake: reporting a global address as a finding by itself. A global address with a correct firewall is normal design. The finding is open policy, weak service, or missing monitoring, not the mere presence of IPv6.

### Quick check

1. How many bits are in an IPv6 address, and how are they written.
2. Why is a normal LAN a /64.
3. Why can one interface have many IPv6 addresses at once.
4. Why is scanning a full /64 a bad plan.
5. Which RFC is the current base IPv6 specification, and which RFC replaced RFC 8415 for DHCPv6.

Answers. 1: 128 bits, eight groups of 16 bits in hex, separated by colons. 2: The first 64 bits name the network and the last 64 bits are the interface identifier, which SLAAC needs. 3: Different scopes and purposes coexist, such as link local, stable global, and temporary global. 4: It has 2 to the power 64 possible IIDs, far too many to probe one by one. 5: RFC 8200. RFC 9915 replaced RFC 8415 in January 2026.

![chapter visual](images/ipv6-address.png)

## Chapter: Compression Rules Drills Answers

### The two shortening rules

Rule one: drop leading zeros in each group. 0db8 becomes db8. 0042 becomes 42. 0000 becomes 0. 0001 becomes 1. You may not drop trailing zeros. 2000 stays 2000. db80 stays db80. Dropping a trailing zero changes the value.

Rule two: replace one run of all zero groups with a double colon, written ::. You may use :: only once in an address. If you used it twice, a reader could not know how many zero groups each :: stands for. Choose the longest run of zero groups. If two runs tie for longest, choose the first run. Do not use :: for a single zero group in clean writing. Write 2001:db8:0:1:1:1:1:1, not 2001:db8::1:1:1:1:1 with a hidden single zero, because that form misleads the eye and breaks the clean style of RFC 5952.

RFC 5952 gives the clean text form. Use lower case letters. Drop leading zeros. Use :: for the longest run of two or more zero groups, first run if tied. Do not use :: for one zero group. Write the loopback as ::1. Write the unspecified address as ::. In a URL, wrap an IPv6 literal in square brackets, for example http://[2001:db8::1]/ and add a port after the bracket, for example http://[2001:db8::1]:8080/. Without brackets, a reader cannot tell where the address ends and the port begins.

### Expanding a short address

Expansion is the reverse skill. Count the groups you can see. The full address must have eight groups. The :: stands for enough zero groups to make the total eight. Example: 2001:db8::1 has visible groups 2001, db8, and 1. That is three groups. You need five more groups. All five are zero. Full form: 2001:0db8:0000:0000:0000:0000:0000:0001. Example: fe80::1ff:fe23:4567 has visible groups fe80, 1ff, fe23, and 4567. That is four groups. Eight minus four is four zero groups. Place them where the double colon is, between fe80 and 1ff. Result: fe80:0000:0000:0000:0000:01ff:fe23:4567. That is eight groups. Count out loud every time. Most expansion errors are counting errors, not hex errors.

Edge cases matter. :: alone is all zero groups: 0000:0000:0000:0000:0000:0000:0000:0000. ::1 is seven zero groups and a final 1. 1:: is a first group 1 and seven zero groups. 1::1 is 1, six zero groups, and 1. An address with :: at the start or end still has eight groups in full form.

Invalid forms to reject. 2001:db8::1::1 is invalid because :: appears twice. 2001:db8:12345::1 is invalid because a group has five hex digits. 2001:db8:gggg::1 is invalid because g is not a hex digit. 2001.db8.1.1 is not an IPv6 address. 2001:db8::1/64 is an address with a prefix length, which is valid notation for a prefix or an interface address, but the /64 is not part of the address itself.

### Mixed form with IPv4 at the end

Some addresses carry an IPv4 address in the last 32 bits. The classic example is the IPv4 mapped address ::ffff:192.0.2.128. The first 80 bits are zero, the next 16 bits are ffff, and the last 32 bits are the IPv4 address. In pure hex that is ::ffff:c000:280. You will see mapped addresses in logs and in socket APIs when a program listens on IPv6 but accepts IPv4 traffic. A tester must know this form, because a service that looks IPv6 only may still accept IPv4 through a mapped address, and access control that checks only one form can be bypassed in logic, even if the packet path is normal.

NAT64 uses a similar idea. With the well known prefix 64:ff9b::/96, the IPv4 address 192.0.2.33 becomes 64:ff9b::c000:221, also written 64:ff9b::192.0.2.33 in mixed form. Later chapters explain NAT64 in full. For now, train your eye: when you see 64:ff9b::, decode the last 32 bits as IPv4.

### Why clean form matters in a report

Logs, firewall rules, and DNS records must match. If you write 2001:0DB8:0000:0000:0000:FF00:0042:8329 in one place and 2001:db8::ff00:42:8329 in another, a client search may miss one of them. Pick the RFC 5952 clean form and use it everywhere. Lower case. No leading zeros. One :: for the longest zero run. This small discipline prevents large confusion in a long report.

### Worked examples step by step

Example A. Full: 2001:0db8:0000:0000:0001:0000:0000:0001. Drop leading zeros: 2001:db8:0:0:1:0:0:1. Zero runs: groups 3 to 4 are zero, length two. Groups 6 to 7 are zero, length two. Tie, so compress the first run. Result: 2001:db8::1:0:0:1. Note that the second run stays as 0:0. Using :: twice would be invalid.

Example B. Full: fe80:0000:0000:0000:0000:0000:0000:0001. Drop leading zeros: fe80:0:0:0:0:0:0:1. Longest zero run is groups 2 to 7, length six. Result: fe80::1.

Example C. Full: 2001:db8:0000:0001:0000:0000:0000:0001. Drop leading zeros: 2001:db8:0:1:0:0:0:1. Zero runs: group 3 alone, length one. Groups 5 to 7, length three. Compress the longer run. Result: 2001:db8:0:1::1.

Example D. Short: 2001:db8:abcd::10. Visible groups: 2001, db8, abcd, 10. Four visible, need four zero groups. Full: 2001:0db8:abcd:0000:0000:0000:0000:0010.

Example E. Short: ::ffff:192.0.2.1. This is a mapped address. In hex groups: 0000:0000:0000:0000:0000:ffff:c000:0201. Check the IPv4 part: 192 is c0, 0 is 00, 2 is 02, 1 is 01. So c000:0201 is correct.

### Drills with answers

Do each drill on paper first. The answer section after the drill list gives the result and the reason. In this book, drills and answers stay together so you can check at once and repeat the weak ones.

Drill set 1, compress these addresses. 1) 2001:0db8:0000:0000:0000:0000:0000:0005. 2) fe80:0000:0000:0000:0202:b3ff:fe1e:8329. 3) 2001:db8:0000:0001:0000:0000:0000:0001. 4) 0000:0000:0000:0000:0000:0000:0000:0001. 5) 0000:0000:0000:0000:0000:0000:0000:0000. 6) ff02:0000:0000:0000:0000:0001:ff00:0001. 7) 2001:db8:0001:0000:0000:0000:0000:0000. 8) fd00:0000:0000:0000:0000:0000:0000:0001.

Answers set 1. 1) 2001:db8::5, longest zero run groups 3 to 7. 2) fe80::202:b3ff:fe1e:8329, drop leading zeros and compress groups 2 to 4. 3) 2001:db8:0:1::1, compress the run of three, not the single zero. 4) ::1, loopback. 5) ::, unspecified. 6) ff02::1:ff00:1, solicited node style group. 7) 2001:db8:1::, trailing zero run compressed, note the final ::. 8) fd00::1, unique local example.

Drill set 2, expand these addresses to eight groups. 1) 2001:db8::10. 2) fe80::1. 3) ::1. 4) 2001:db8:1:2::. 5) ff02::2. 6) fd12:3456:789a::1.

Answers set 2. 1) 2001:0db8:0000:0000:0000:0000:0000:0010. 2) fe80:0000:0000:0000:0000:0000:0000:0001. 3) 0000:0000:0000:0000:0000:0000:0000:0001. 4) 2001:0db8:0001:0002:0000:0000:0000:0000. 5) ff02:0000:0000:0000:0000:0000:0000:0002. 6) fd12:3456:789a:0000:0000:0000:0000:0001.

Drill set 3, valid or invalid, and why. 1) 2001:db8::1::2. 2) 2001:db8:12345::1. 3) 2001:DB8::ABCD. 4) 2001:db8::g. 5) [2001:db8::1]:443. 6) 2001:db8:0:0:1:0:0:1.

Answers set 3. 1) Invalid, :: used twice. 2) Invalid, group too long. 3) Valid address, but clean form is lower case: 2001:db8::abcd. 4) Invalid, g is not hex. 5) Valid URL host and port form with brackets. 6) Valid, and clean form is 2001:db8::1:0:0:1 because the first zero run wins the tie.

More practice drills follow later in this part. They are generated in sets so you can repeat until the skill is automatic. Do not skip them. Address reading is a daily skill. Slow address reading makes every capture hard. Fast, correct address reading makes the rest of IPv6 much easier.

![chapter visual](images/ipv6-slaac.png)

## Chapter: Address Types Global Unique Local Link Local Multicast Anycast Loopback Unspecified

![diagram](images/address-types.png)


### One interface, many addresses

Forget the IPv4 habit of one address per interface. An IPv6 interface normally holds a set of addresses. Each address has a type and a scope. Type tells you what kind of delivery it is: unicast to one interface, multicast to a group, anycast to the nearest of a group. Scope tells you how far it is valid: one link, one site, or the whole Internet. When a packet leaves a host, the system chooses a source address whose scope fits the destination. A link local source cannot talk to a global destination. A global source is needed for a global destination. This choice is address selection, covered later with RFC 6724.

| Type | Prefix | Scope | Routed on Internet | Main use |
| --- | --- | --- | --- | --- |
| Global unicast | 2000::/3 | Global | Yes | Public services and clients |
| Unique local | fc00::/7, in practice fd00::/8 | Site or organization | No | Private internal addressing |
| Link local | fe80::/10 | One link | No, never forwarded | Neighbor Discovery, routing, local talk |
| Multicast | ff00::/8 | Set by scope field | Only if scope and routing allow | Group delivery, no broadcast |
| Loopback | ::1/128 | Inside host | No | Talk to self |
| Unspecified | ::/128 | No address yet | No | Source while setting up, or bind to all |
| Documentation | 2001:db8::/32 and 3fff::/20 | Examples only | No | Books, labs, reports |
| IPv4 mapped | ::ffff:0:0/96 | Inside host API | No as wire form | IPv4 traffic in IPv6 socket API |
| NAT64 well known | 64:ff9b::/96 | Translation | Through translator | Reach IPv4 server from IPv6 client |

### Global unicast

Global unicast addresses are the public addresses of IPv6. Today they come from 2000::/3, which means the first three bits are 001. In hex, the first digit is 2 or 3. Examples: 2001:db8::1 is documentation, but its shape is global. A real address might start with 2400, 2600, 2800, or 2a00. Do not judge by the first digit alone in a report. Check the registry and the prefix owner if ownership matters.

Structure inside a global address is a plan, not a fixed law. A common plan is: provider prefix, then site subnet bits, then the /64 LAN, then the IID. Example: an organization gets 2001:db8:abcd::/48 for a site in a lab plan. It splits the next 16 bits into subnets: 2001:db8:abcd:0001::/64 for users, 2001:db8:abcd:0002::/64 for servers, 2001:db8:abcd:0003::/64 for voice, and so on. Each /64 is one LAN. The IID names the host inside the LAN. Clear subnet numbering helps firewall rules and logs. Random subnet numbering hurts the defender and helps no one.

For testing, global addresses are where public exposure lives. Check DNS AAAA records, certificate names, and firewall policy for each global address. Remember that one host can have several global addresses. A web server may answer on a stable address for inbound traffic and use a temporary address for outbound traffic. If you test only the DNS address, you may miss a second address that runs a management service.

### Unique local addresses

Unique local addresses, short form ULA, are the IPv6 private addresses. The block is fc00::/7. In practice you see fd00::/8, because the local bit is set to 1. The next 40 bits should be random, to make collision between two organizations unlikely if they later connect networks. Then come 16 bits of subnet, then the 64 bit IID. Example: fd7a:3b1c:9e02:0001::1. Here fd is the marker, 7a3b1c9e02 is the random global ID part in this made up example, 0001 is the subnet, and the IID is ::1 in short view.

ULA is routable inside an organization but must not be routed on the public Internet. It is useful for internal services that should never be public, for lab networks, and for stable internal addressing that does not depend on a provider prefix. It is not a security control by itself. If a firewall or a tunnel leaks ULA traffic, or if a host has both ULA and global addresses, policy must still be clear. A common design error is to allow ULA to ULA traffic with no checks because it feels private. Inside traffic still needs segmentation. A tester in scope should check whether a user VLAN with ULA can reach a server VLAN that should be isolated.

Do not copy the IPv4 habit of using the same private block everywhere. If every site uses fd00::/64, merging networks or setting up VPNs becomes painful. Generate a random 40 bit ID once, document it, and use it for the whole organization. Tools and simple random generation are fine. What matters is that the value is not zero, not sequential, and not copied from a tutorial.

### Link local addresses

Every IPv6 interface must have a link local address. The block is fe80::/10. In practice addresses start with fe80:: and the next bits are zero, so you see fe80:: plus the IID. Example: fe80::1ff:fe23:4567:890a. Link local addresses are valid only on one link. Routers must not forward packets with a link local source or destination to another link. Because the same fe80::1 can exist on many links, you must name the interface when you use a link local address. That name is the zone identifier. On Linux you write fe80::1%eth0. On Windows you write fe80::1%12, where 12 is the interface index. In a browser URL, link local literals are painful and often blocked. In tools such as ping and ssh, the zone form works well.

Link local is not a minor detail. Neighbor Discovery uses link local addresses. Router advertisements come from the router link local address. The default gateway you see in a host route table is often a link local address, for example default via fe80::1 dev eth0. That is normal and correct. It means the gateway is the neighbor on this link, even if the router also has global addresses.

For a tester, link local is a discovery and attack surface on the local link. Hosts answer neighbor solicitations for their addresses. Services may listen on link local even when global access is filtered. In an authorized local test, checking what listens on link local can reveal management interfaces that the team forgot. At the same time, link local reach proves only local reach. Do not report it as Internet exposure. Scope in the report must match scope in reality.

### Multicast

IPv6 has no broadcast. Multicast replaces it. A multicast address starts with ff. The block is ff00::/8. The second hex digit pair holds flags and scope. Write it as ff, then one digit of flags, then one digit of scope. Example ff02::1: flags 0, scope 2, which is link local scope. The rest names the group.

| Multicast address | Meaning |
| --- | --- |
| ff01::1 | All nodes, interface local scope |
| ff02::1 | All nodes on the link |
| ff02::2 | All routers on the link |
| ff02::5 | OSPFv3 all routers |
| ff02::6 | OSPFv3 designated routers |
| ff02::9 | RIPng routers |
| ff02::a | EIGRP routers |
| ff02::1:2 | DHCPv6 servers and relay agents on the link |
| ff02::1:ff00:0/104 | Solicited node groups for Neighbor Discovery |
| ff05::2 | All routers, site local scope |

Scope values to know: 1 is interface local, 2 is link local, 4 is admin local, 5 is site local, 8 is organization local, e is global. A packet to ff02::1 stays on the link. A packet to a global scope group can be routed if multicast routing is set up, which is rare on the public Internet today.

Ethernet mapping is clean. An IPv6 multicast address maps to a MAC address that starts with 33:33, followed by the last 32 bits of the multicast address. Example: ff02::1:ff23:4567 maps to 33:33:ff:23:45:67. A switch with MLD snooping can send multicast only to ports that joined the group. Without snooping, multicast may flood like broadcast on that VLAN. That affects both performance and test design. A multicast ping to ff02::1 in a lab can reveal many hosts at once, but on a production network it can also create noise and alerts. Use it only when scope and rules allow it, and prefer quieter methods first.

Multicast Listener Discovery, short form MLD, is how hosts tell routers and switches which groups they join. MLD is part of ICMPv6. MLDv2 is RFC 3810. A tester should know MLD exists because group membership can reveal services. A host that joins a group for a discovery protocol is telling the link what it runs.

### Anycast

Anycast uses a normal unicast address assigned to more than one node. Routing delivers the packet to the nearest node, by routing cost. The address looks like unicast. There is no special prefix that says anycast. You know it is anycast by design, not by reading the bits. DNS root servers and large content networks use anycast so a user reaches a nearby instance. If one site fails, routing sends traffic to another site with the same address.

For testing, anycast means the same IP can be different machines in different places. A result from your location may not match a result from the client location. Note your test location and time in the report. Also note that anycast works well for UDP and for short TCP flows with careful routing, but a route change mid connection can break a TCP session if it lands on a different node that has no state.

The subnet router anycast address is a special case. In a /64, the address with IID all zero, for example 2001:db8:1:2::, is the subnet router anycast address. Routers on that subnet may answer it. Do not assign it to a normal host.

### Loopback and unspecified

Loopback is ::1/128. It is the host talking to itself, like 127.0.0.1 in IPv4. Traffic to ::1 never leaves the host. A service bound only to ::1 is local only. A service bound to :: may accept on all IPv6 addresses. That difference matters in a review. Check bind addresses with care. Many tools show [::]:443 for all IPv6, and [::1]:443 for loopback only.

Unspecified is ::/128. It means no address. A host uses it as source while it is still setting up an address, for example in duplicate address detection and in some DHCPv6 steps. It must never be a destination for normal traffic, and it must never appear as a source in routed traffic. In programming, binding to :: means listen on all IPv6 interfaces. That is a different use of the same written form. Context tells you which meaning applies.

### Deprecated and special forms you may still see

Site local fec0::/10 is deprecated. Do not use it in new design. IPv4 compatible addresses such as ::192.0.2.1 are deprecated. 6to4 addresses start with 2002::/16. Teredo addresses start with 2001::/32. Both transition methods are deprecated for new use, but old hosts and old rules may still reference them. A tester should recognize the prefixes and ask whether the feature is still enabled. An enabled but forgotten tunnel can bypass a firewall that only inspects native traffic.

Documentation prefixes deserve respect. 2001:db8::/32 is for examples. 3fff::/20 was reserved in 2024 as a second documentation block. If you see these in a live capture, something is wrong: a lab leaked, a config was copied from a book, or a test packet escaped. In your own writing, use documentation addresses so readers do not attack a real host by copying your example.

### Classification drills

Classify each address by type and scope. Answers follow the list. 1) 2606:4700:4700::1111. 2) fd3a:9c1e:44b0:2::5. 3) fe80::a634:d9ff:fe07:c5a8. 4) ff02::1. 5) ::1. 6) ::. 7) 2001:db8:85a3::8a2e:370:7334. 8) ff05::2. 9) 64:ff9b::cb00:7101. 10) ::ffff:192.0.2.9.

Answers. 1) Global unicast shape, public DNS style address. 2) Unique local, site scope. 3) Link local, one link only, needs zone to use. 4) Multicast all nodes, link scope. 5) Loopback. 6) Unspecified. 7) Documentation address, example only, global shape. 8) Multicast all routers, site scope. 9) NAT64 well known prefix, embeds 203.0.113.1. Check: cb is 203, 00 is 0, 71 is 113, 01 is 1. 10) IPv4 mapped address for 192.0.2.9.

![chapter visual](images/ipv6-transition.png)

## Chapter: Prefixes and Subnetting /64

### The /64 rule and why it exists

A normal IPv6 LAN is a /64. This is the single most important subnetting fact in IPv6. SLAAC needs 64 bits for the IID. Privacy addresses need 64 bits. Stable opaque IIDs need 64 bits. If you make a LAN smaller, such as a /80 or a /96, SLAAC breaks or behaves in odd ways, and many hosts will not form addresses as expected. Some point to point links use /127. Some loopback and host routes use /128. Some special designs use other sizes with full knowledge of the cost. A general user LAN, server LAN, or Wi-Fi LAN should be /64.

Learners from IPv4 often ask: why waste so many addresses. The answer is that addresses are not scarce, and the clean split is worth more than saving bits. With /64 everywhere, every LAN looks the same shape. Firewall rules are simpler. Address plans are readable. Host behavior is predictable. The cost is that you must not scan the LAN by brute force. That cost is real, and testers must adapt.

### Splitting a site block

Suppose a site gets a /48. The first 48 bits name the site. The next 16 bits can name subnets. That gives 65536 possible /64 subnets. You will not use all of them. You will use a clear numbering plan. Example plan for a lab site 2001:db8:abcd::/48. Subnet 0000 for network devices. Subnet 0001 for wired users. Subnet 0002 for Wi-Fi users. Subnet 0010 for servers. Subnet 0020 for voice. Subnet 00ff for management. Notice the use of hex friendly numbers. A human reading a log can tell the purpose from the subnet ID.

Suppose a home gets a /56. The first 56 bits name the home. The next 8 bits name subnets. That gives 256 possible /64 LANs. A home router might use subnet 00 for main LAN, 01 for guest Wi-Fi, 02 for IoT devices. Even a home has enough space for segmentation. Suppose a provider gives only a /64. Then there is one LAN and no room to split into routed subnets without breaking SLAAC. That is a weak delegation. Good practice for a home or small site is at least a /56. For an enterprise site, a /48 is common. These are practice points, not guarantees. Always read the real delegation.

### Counting subnets and hosts

Counting in IPv6 is powers of two. If you split a /48 into /64 subnets, subnet bits are 64 minus 48, which is 16. Number of subnets is 2 to the power 16, which is 65536. If you split a /56 into /64 subnets, subnet bits are 8, subnets are 256. If you split a /52 into /64 subnets, subnet bits are 12, subnets are 4096. Hosts per /64 are 2 to the power 64 IIDs. Do not try to write that as a host plan. No LAN has that many hosts. The number tells you scanning is futile and IID choice can be random.

There is no broadcast address to reserve in IPv6. There is no network address in the IPv4 sense, though the IID zero address is subnet router anycast and should not be given to a host. In practice, servers often take low IIDs such as ::1 for the gateway in a documentation plan, ::10 for a server, ::53 for DNS in a cute plan. Cute plans help humans but also help an attacker guess. That trade is usually fine for servers because DNS already names them. For clients, random or opaque IIDs are better.

### Prefix delegation

Prefix delegation, short form PD, is how a router gets a block to split for its LANs. A home router asks the provider with DHCPv6 PD and receives a /56 or similar. It then assigns /64s to its LAN interfaces and advertises them. An enterprise router may receive a block for a branch site the same way. PD is part of DHCPv6, now RFC 9915, earlier RFC 8415. A tester who sees PD should check what size is delegated, whether it is stable across reboots, and whether firewall rules follow the prefix if it changes. A changing prefix with static firewall rules is a classic outage and a classic security gap.

### On link and off link

A prefix in a router advertisement can be marked on link or not. On link means hosts on this link can reach addresses in that prefix directly, with Neighbor Discovery, without going through a router. Off link means send traffic to a router even if the prefix was advertised here. The L flag in the prefix information option controls this. The A flag controls whether hosts may use the prefix for SLAAC. These two flags are independent. A prefix can be on link but not for autoconfiguration. A prefix can be for autoconfiguration but, in rare designs, not on link. Read both flags in a capture. Do not assume.

Hosts keep a prefix list and a default router list. When a packet destination matches an on link prefix, the host resolves the neighbor directly. When it does not match, the host sends the packet to a default router. If there is no default router and the destination is not on link, the host has no route. That failure looks like a service problem but is really a routing problem. Check the route table before you blame the application.

### Subnetting drills

Drill 1. A site has 2001:db8:1234::/48. Write the /64 for subnet ID 00a0. Answer: 2001:db8:1234:00a0::/64, clean form 2001:db8:1234:a0::/64. The subnet ID is the fourth group.

Drill 2. A home has 2001:db8:5678:1200::/56 in a lab plan. How many /64 LANs can it make. Answer: subnet bits 8, so 256 LANs. The /64s vary in the fourth group low byte, from 1200 to 12ff in this example shape. Careful reading matters: a /56 ends in the middle of the fourth group. The first two hex digits of group four are fixed, the last two vary.

Drill 3. Is 2001:db8:1:2:3:4:5:6 inside 2001:db8:1:2::/64. Answer: yes. First 64 bits match: 2001, db8, 1, 2. The rest is IID.

Drill 4. Is 2001:db8:1:3::1 inside 2001:db8:1:2::/64. Answer: no. Fourth group differs, 3 is not 2. It is in a different /64.

Drill 5. A team proposes a /96 for user LANs to save addresses and make scanning easy. Give two problems. Answer: SLAAC and privacy IIDs need 64 bits, so hosts may fail to autoconfigure. Scanning ease is not a design goal that should break host behavior. Use /64 and discover hosts by logs, DNS, and neighbor data.

Drill 6. A router to router link uses 2001:db8:ffff::/127. How many addresses are in it. Answer: two addresses, ::0 and ::1 in IID terms for that block. RFC 6164 explains why /127 is used on point to point links instead of /64, to avoid neighbor discovery exhaustion attacks on a link with only two routers. Do not use /127 for a user LAN.

### Address planning for security

Good plans group similar trust levels into known subnet ranges. Then firewall rules can be short and readable. Example: user subnets 0100 to 01ff, server subnets 1000 to 10ff, management 00ff only, IoT 0200 to 02ff with no access to servers except named ports. When a new subnet is added outside its range, the rule review catches it. Bad plans scatter subnets with no meaning. Then rules grow long, and long rules hide mistakes.

For a tester, the address plan is a map of trust. Read it before testing. If the plan says IoT cannot reach servers, test that claim from an IoT address in scope. If the plan says management is only from a jump host, test from a user address. The finding is the gap between plan and reality, proved with a small check and a clear capture or log line.

![chapter visual](images/address-types.png)

## Chapter: EUI-64 Privacy Addresses

### What an interface identifier is

In a /64, the last 64 bits are the interface identifier. The IID must be unique on the link for that prefix. It does not need to be unique in the whole world by itself, because the prefix plus IID is the full address. How the IID is chosen affects privacy, predictability, and tracking. Three methods matter: modified EUI-64 from the MAC address, stable opaque IIDs from RFC 7217, and temporary addresses from RFC 8981. Manual and DHCPv6 assignment are a fourth path, common for servers.

### Modified EUI-64 step by step

A MAC address is 48 bits, written as six bytes, for example 00:1a:2b:3c:4d:5e. Modified EUI-64 turns it into a 64 bit IID in three steps. Step one: split the MAC in the middle: 001a2b and 3c4d5e. Step two: insert fffe in the middle: 001a2b fffe 3c4d5e, grouped as 001a:2bff:fe3c:4d5e. Step three: flip the universal local bit, which is the seventh bit of the first byte, value 02. First byte 00 becomes 02. Result IID: 021a:2bff:fe3c:4d5e. With prefix 2001:db8:1:2::/64, the full address is 2001:db8:1:2:21a:2bff:fe3c:4d5e. Note the leading zero drop in 021a to 21a in clean form.

Work another example. MAC aa:bb:cc:dd:ee:ff. Split: aabbcc and ddeeff. Insert fffe: aabb:ccff:fedd:eeff. Flip bit 02 in first byte aa. aa is 10101010. Flip the 02 bit: 10101000, which is a8. Result IID: a8bb:ccff:fedd:eeff. Link local form: fe80::a8bb:ccff:fedd:eeff.

The privacy problem is clear. The IID contains the MAC in a reversible way. The same IID appears on every network. A website, a tracker, or an attacker who sees the address on one network can recognize the same device on another network. The MAC also reveals the vendor from the first bytes. RFC 8064 says nodes should not embed the link layer address by default. Modern systems moved away from EUI-64 as the default for global addresses. Some systems and some settings still use it, especially for link local or in simple lab setups. A tester should check: if the IID contains ff:fe in the middle pattern, suspect EUI-64 and decode the MAC for the report, with scope care.

Predictability is the second problem. If you know a host MAC from one place, you can compute its EUI-64 address on another prefix. If you know the vendor and can guess the rest, scanning a small range may find hosts. This is one reason server and client IID policy matters.

### Stable opaque IIDs, RFC 7217

RFC 7217 makes an IID that is stable on one network but different on every network, and does not reveal the MAC. The host hashes inputs that include the prefix, the interface, a network identifier if available, and a secret key stored on the host. Same prefix gives same IID, so DNS, firewall rules, and logs stay stable. Different prefix gives a different IID, so tracking across networks is hard. This is the right default for the stable address of a client or a host that needs a consistent address on that LAN.

Stable does not mean guessable. Without the secret, an attacker cannot compute the IID from the MAC. That blocks the EUI-64 prediction trick. The address can still be learned from DNS, logs, or local discovery, which is normal. Security does not depend on hiding a server address. It depends on firewall and service hardening.

### Temporary addresses, RFC 8981

RFC 8981 temporary addresses are random IIDs that change over time. A host forms a temporary address beside its stable address and prefers the temporary one for outbound connections. The preferred lifetime is short, often about a day in default settings, with a longer valid lifetime so old connections can finish. When the preferred lifetime ends, new connections use a new temporary address. Old addresses are deprecated, then removed.

Why: even a stable per network address lets a website track a household device over months by its full address. Rotating the IID limits that tracking. It does not hide the prefix. The /64 prefix still names the household or site subnet. Privacy addresses reduce device tracking. They do not make a user anonymous. Say that plainly in training and in reports. Overclaiming privacy is a common error.

Operational effects matter. Logs will show many client addresses over time. Correlation needs time stamps and, where lawful and in scope, neighbor or DHCP data. Firewall rules that allow a client by its temporary address will break when it rotates. Allow by subnet or by authenticated identity, not by a temporary IID. For outbound allow lists to a partner, a stable address or a NAT64 or proxy egress may be needed. Design for rotation instead of fighting it.

Some systems enable temporary addresses by default. Some Linux setups need an explicit setting. The setting value matters: generating temporary addresses but not preferring them gives little privacy. A reviewer should check both generation and preference, and should check the actual source address in a capture, not only the config file.

### Which address is used for what

Inbound connections usually arrive on the stable address named in DNS. Outbound connections from a client usually leave from a temporary address. Replies to an inbound connection leave from the address that received it. A server that makes outbound calls to a partner may need a stable source, so it may disable temporary addresses or bind to its stable address. There is no single right setting for all hosts. There is a right setting for each role. Clients: stable plus temporary, prefer temporary outbound. Servers: stable, well documented, temporary off or not preferred, unless there is a clear reason. Network devices: stable, often manual, with link local also documented.

### EUI-64 and privacy drills

Drill 1. MAC 52:54:00:12:34:56. Make the modified EUI-64 IID. Answer: split 525400 and 123456, insert fffe to get 5254:00ff:fe12:3456, flip 02 in 52. 52 is 01010010, flip gives 01010000, which is 50. IID: 5054:00ff:fe12:3456, clean 5054:ff:fe12:3456 in group form with leading zero dropped in the second group. Full link local: fe80::5054:ff:fe12:3456.

Drill 2. Address fe80::21a:2bff:fe3c:4d5e. Is this likely EUI-64. If yes, what MAC. Answer: yes, ff:fe pattern in the middle. IID groups 021a:2bff:fe3c:4d5e. Remove fffe, flip 02 back: 02 becomes 00. MAC: 00:1a:2b:3c:4d:5e.

Drill 3. A client has stable address 2001:db8:1:2:8f3a:91bc:44d0:77e1 and temporary address 2001:db8:1:2:19c4:aa02:5e88:901f. It browses a website. Which source is expected if temporary preference is on. Answer: the temporary address. The stable address remains for inbound and for identification on the LAN.

Drill 4. True or false: a temporary address hides the household prefix. Answer: false. The prefix stays the same. Only the IID rotates.

Drill 5. True or false: RFC 7217 gives the same IID on every network. Answer: false. Same network, same IID. Different prefix, different IID. That is the point.

![chapter visual](images/subnetting.png)

## Chapter: IPv6 Header Extension Headers

### The fixed 40 byte header

The IPv6 base header is always 40 bytes. That fixed size lets routers process packets fast. There are no variable options in the base header. Extra features go in extension headers that follow the base header in a chain. Each header names the next header. The last extension header names the upper layer protocol, such as TCP number 6, UDP number 17, or ICMPv6 number 58.

| Field | Size | Meaning |
| --- | --- | --- |
| Version | 4 bits | Value 6 |
| Traffic class | 8 bits | QoS marking, similar role to IPv4 type of service, includes DSCP and ECN bits |
| Flow label | 20 bits | Labels a flow for special handling, RFC 6437 |
| Payload length | 16 bits | Length after the base header, in bytes |
| Next header | 8 bits | Type of the next header, extension or upper layer |
| Hop limit | 8 bits | Like IPv4 TTL, decremented by each router, packet dropped at zero |
| Source address | 128 bits | Sender address |
| Destination address | 128 bits | Receiver address |

There is no header checksum. Link layers and upper layers check integrity. TCP and UDP checksums in IPv6 are mandatory in practice and cover a pseudo header that includes source and destination addresses. There is no fragmentation fields in the base header. Fragmentation, when needed, uses a fragment extension header and is done only by the sending host. Routers never fragment IPv6 packets. If a packet is too big for the next link, the router drops it and sends an ICMPv6 Packet Too Big message. The sender then sends smaller packets. This is path MTU discovery, RFC 8201.

Minimum MTU for IPv6 links is 1280 bytes. Every IPv6 link must support 1280, or the layer below must present it. Hosts must not send packets larger than the path MTU they have learned. A tester who blocks all ICMPv6 will break path MTU discovery and cause strange failures: small packets pass, large packets vanish, TLS handshakes stall. RFC 4890 gives guidance on filtering ICMPv6 without breaking the protocol. Learn it before writing firewall rules.

Jumbograms are payloads larger than 65535 bytes, using a jumbo payload option in the hop by hop header. They are rare outside special high performance networks. Know the term, do not expect it in normal enterprise traffic.

### Extension headers in order

RFC 8200 recommends an order for extension headers when more than one is present. A sender should follow it. A receiver must handle headers in the order they appear and should not assume a fixed order beyond the rules. Firewalls that only look at the first next header value and give up will miss the real upper layer protocol. That is a classic filter bypass in logic: hide TCP behind a chain of extension headers that the firewall does not parse, while the end host does parse it. Modern firewalls parse the chain. Old or simple filters may not. Test this in a lab with permission, and report the exact chain that passed.

| Next header value | Header | Purpose |
| --- | --- | --- |
| 0 | Hop by hop options | Options for every router on the path, rare, often rate limited |
| 43 | Routing | Source routing style path control, type 0 deprecated by RFC 5095, segment routing uses type 4 |
| 44 | Fragment | Host fragmentation, identification and offset |
| 50 | ESP | IPsec encrypted payload |
| 51 | AH | IPsec authentication, now rare |
| 60 | Destination options | Options for the destination, or for intermediate nodes before a routing header |
| 135 | Mobility | Mobile IPv6 |
| 139 | Host identity | HIP, rare |
| 140 | Shim6 | Multihoming shim, rare |
| 253 and 254 | Experimentation | Private experiments |

Recommended order: base header, hop by hop, destination options for intermediate nodes, routing, fragment, AH, ESP, destination options for final destination, then upper layer. You do not need to memorize every rare header. You need to recognize the chain idea and know that hop by hop and routing headers get special attention from routers and security devices.

### Fragmentation rules and attacks

Only the source fragments. The fragment header carries an identification value, an offset in units of 8 bytes, and a more fragments flag. The receiver reassembles. Overlapping fragments are a known attack and evasion tool. RFC 5722 says overlapping fragments must be dropped. Tiny fragments that hide the upper layer header in a later fragment are another evasion. A good firewall reassembles or drops fragments it cannot inspect, according to policy. A tester should check fragment handling in a lab: does the firewall pass fragments it cannot parse, does the host accept overlaps, do logs show the real upper layer ports.

Neighbor Discovery must not be fragmented. RFC 6980 explains security problems if ND messages are fragmented, and hosts should drop fragmented ND. If a capture shows fragmented router advertisements, treat it as suspicious or broken.

### Flow label and traffic class

Traffic class carries DSCP for QoS and ECN for congestion signaling. A tester rarely attacks these fields directly, but QoS marking can reveal application type, and wrong marking can starve or flood a queue. Flow label is 20 bits chosen by the sender to label a flow. Routers may use it for load balancing hash, with addresses and ports. It must not be used as a security identity. A host can choose any flow label. Do not write a rule that trusts it.

### Header drills

Drill 1. A packet has next header 44, then next header 6. What is the structure. Answer: base header, fragment header, then TCP. The fragment header is the first extension header.

Drill 2. Why do routers not fragment IPv6. Answer: to keep router forwarding simple and fast, and to push packet size control to the sender with path MTU discovery.

Drill 3. A firewall allows ICMPv6 type 1 and 2 nowhere, and large TLS packets fail. What is likely broken. Answer: Packet Too Big is type 2. Blocking it breaks path MTU discovery. Small packets pass, large packets are dropped with no signal to the sender.

Drill 4. What is the minimum IPv6 MTU. Answer: 1280 bytes.

Drill 5. A capture shows hop limit 255 on a neighbor solicitation. Is that normal. Answer: yes. Neighbor Discovery messages must have hop limit 255, to prove the sender is on the same link. A router would decrement the value, so 255 proves no router forwarded it.

![chapter visual](images/cidr-vlsm.png)

## Chapter: ICMPv6 NDP Neighbor Solicitation Advertisement Router Solicitation Advertisement DAD

![diagram](images/ndp.png)


### ICMPv6 is not optional

In IPv4, many teams blocked ICMP and the network still mostly worked. In IPv6, ICMPv6 is part of the core protocol. Neighbor Discovery, duplicate address detection, router discovery, path MTU discovery, and error reporting all use ICMPv6. Block it all and IPv6 breaks in confusing ways. Filter it with knowledge. RFC 4443 defines ICMPv6. RFC 4890 guides firewall filtering.

ICMPv6 messages divide into error messages, types 0 to 127, and information messages, types 128 to 255. Errors include destination unreachable type 1, packet too big type 2, time exceeded type 3, and parameter problem type 4. Information includes echo request type 128, echo reply type 129, and the Neighbor Discovery types 133 to 137. Multicast Listener Discovery uses types 130, 131, 132, and 143 for version 2 reports.

| Type | Name | Use |
| --- | --- | --- |
| 1 | Destination unreachable | No route, admin prohibited, port unreachable and other codes |
| 2 | Packet too big | Path MTU discovery signal |
| 3 | Time exceeded | Hop limit zero, fragment reassembly timeout |
| 4 | Parameter problem | Bad header field, unrecognized next header or option |
| 128 | Echo request | Ping |
| 129 | Echo reply | Ping reply |
| 133 | Router solicitation | Host asks routers to advertise now |
| 134 | Router advertisement | Router announces prefixes, flags, lifetime, options |
| 135 | Neighbor solicitation | Resolve address, check reachability, duplicate detection |
| 136 | Neighbor advertisement | Answer solicitation, announce link layer address |
| 137 | Redirect | Router tells host a better first hop on same link |
| 143 | MLDv2 report | Multicast group membership |

Codes refine the type. Destination unreachable code 0 is no route. Code 1 is communication administratively prohibited, which often means firewall. Code 3 is address unreachable. Code 4 is port unreachable, common for UDP to a closed port. Reading type and code together tells you where the packet died. A tester who only says ping failed has not done the work. Say which message came back, from which address, and what that proves.

### Neighbor Discovery replaces ARP

Neighbor Discovery Protocol, short form NDP or ND, is RFC 4861. It does jobs that ARP, ICMP router discovery, and ICMP redirect did in IPv4, and more. It resolves an IPv6 address to a link layer address. It finds routers. It learns prefixes and parameters. It checks that a neighbor is still reachable. It detects duplicate addresses. It also handles redirects.

The key improvement over ARP broadcast is targeting. To resolve an address, a host sends a neighbor solicitation to the solicited node multicast group for that address, not to everyone. Only hosts that joined that group process it at layer 3. The Ethernet destination is the multicast MAC for that group. Less noise, better scaling, still unauthenticated by default. That last point is the security core: ND trusts the local link. First hop security features exist because ND trust can be abused.

### Solicited node multicast

For a unicast address, the solicited node multicast address is ff02::1:ff plus the last 24 bits of the unicast address. Example: resolve 2001:db8:1:2:3c4d:5e6f:7788:99aa. Last 24 bits are 8899aa in hex terms from the final groups: the address ends with 7788:99aa, last 24 bits are 88:99aa, written 8899aa. Solicited node group: ff02::1:ff88:99aa. Ethernet MAC: 33:33:ff:88:99:aa. Every host joins the solicited node group for each unicast address it holds. If two addresses share the last 24 bits, they share a group, and both hosts may receive the solicitation. Only the owner of the full target address answers. Collisions are rare and handled by checking the target field.

### Neighbor solicitation and advertisement

A neighbor solicitation, type 135, carries a target address field: the address being resolved or checked. It may carry a source link layer address option with the sender MAC. For normal resolution, source is the sender address, destination is the solicited node group. For duplicate address detection, source is the unspecified address ::, destination is the solicited node group of the tentative address, and there is no source link layer option. Hop limit must be 255.

A neighbor advertisement, type 136, answers. It carries the target address, flags, and often a target link layer address option. Flags: R means sender is a router. S means solicited, sent in answer to a solicitation. O means override, update cached link layer address even if different. An unsolicited advertisement announces a change, for example after a failover or a MAC change. Hosts update the neighbor cache: a table mapping IPv6 address to MAC, with a reachability state.

Neighbor cache states include incomplete while resolution is in progress, reachable when recently confirmed, stale when time passed without confirmation, delay and probe while checking. A stale entry is not wrong. It means the host will confirm reachability when traffic needs it, first with hints from upper layers, then with unicast solicitations. A tester reading a neighbor table must note state and age, not only the MAC.

Neighbor unreachability detection is how a host learns a neighbor or gateway died. If traffic gets no answer and no upper layer hint confirms reachability, the host probes with solicitations. If probes fail, it may try another default router. This is why a dead gateway is eventually abandoned even without a routing protocol on the host.

### Router solicitation and advertisement

When a host interface comes up, it forms a link local address, checks it with DAD, joins all nodes multicast ff02::1, and sends router solicitations, type 133, to all routers ff02::2. Source is usually the link local address. The solicitation says: routers, please advertise now, do not make me wait for the periodic timer. A host may send a few solicitations with delay. If no router answers, the host may still use link local and may try DHCPv6 for other configuration, but it has no default route from ND.

A router advertisement, type 134, is sent periodically to ff02::1 and in answer to solicitations, sometimes unicast to the soliciting host. Source is the router link local address. Hop limit 255. Contents include: current hop limit for hosts to use, flags M and O, router lifetime, reachable time, retransmit timer, and options. Options include source link layer address, MTU, prefix information, route information, recursive DNS server RDNSS, DNS search list DNSSL, and others.

Router lifetime is critical. A lifetime above zero means this router can be a default router for that many seconds. A lifetime of zero means this router is not a default router, though it may still advertise prefixes. Default router preference, RFC 4191, lets a router signal high, medium, or low preference. Hosts pick among default routers by preference and reachability.

Prefix information option carries: prefix, prefix length, L flag for on link, A flag for autoconfiguration, valid lifetime, preferred lifetime. Valid lifetime is how long the prefix and addresses from it remain valid. Preferred lifetime is how long addresses stay preferred for new connections. After preferred lifetime, address is deprecated: existing connections continue, new connections prefer other addresses. After valid lifetime, address is removed. Renumbering a network uses these lifetimes: advertise new prefix, deprecate old prefix by setting preferred lifetime to zero, wait, then remove old. Done well, hosts move without a hard break. Done badly, hosts keep dead addresses and fail.

### Redirect

A redirect, type 137, tells a host that a better first hop exists on the same link for a destination. Example: host sends to default router R1, but the best next hop is R2 on the same link, or the destination is actually on link. R1 forwards the packet and sends a redirect naming the better target. Hosts should only accept redirects from a current default router, with hop limit 255, for a destination they are using. Redirects can be abused by a local attacker who spoofs the router. Many networks disable redirect acceptance on hosts or filter redirects at the first hop. Servers often ignore redirects. Know the setting before you judge a capture.

### Duplicate address detection

Duplicate address detection, short form DAD, checks that a tentative address is not already in use on the link. The host sends a neighbor solicitation with source ::, destination solicited node group of the tentative address, target set to the tentative address. If another host already uses that address, it answers with a neighbor advertisement. If another host is also testing the same address, it sends its own solicitation and both see conflict. If no answer after the set number of probes, the address is unique and becomes assigned.

DAD is not authentication. An attacker on the link can answer every DAD probe and block hosts from forming addresses. That is a denial of service. Optimistic DAD, RFC 4429, lets a host use an address sooner while still checking, with care. Some addresses skip DAD in special cases, such as anycast or certain point to point setups, but normal unicast addresses must be checked. RFC 4862 section 5.4 and RFC 8504 both stress DAD for all unicast addresses, however they were obtained: SLAAC, DHCPv6, or manual.

For testing, DAD behavior reveals address formation timing and can reveal a host that is about to use an address. In a lab, watching DAD shows you the exact moment a host joins. In production scope, passive observation may be allowed while active spoofing is not. Know the line. Spoofing DAD answers to block a production host is disruption, not a harmless probe.

### NDP attack surface in plain words

NDP trusts local senders. A local attacker can send a rogue router advertisement and become the default gateway, add a prefix, or add DNS servers. A local attacker can answer neighbor solicitations with a false MAC and intercept traffic, similar to ARP spoofing. A local attacker can flood solicitations or advertisements and fill neighbor caches. A local attacker can block DAD. None of this needs Internet access. It needs link access: same VLAN, same Wi-Fi, compromised host, or rogue device plugged into a port.

Defenses live at the first hop: RA guard, DHCPv6 guard, ND inspection, port security, 802.1X, segmentation, and monitoring for new routers. Later chapter covers them. Secure Neighbor Discovery, SEND, RFC 3971, adds cryptographic protection with certificates. It is rarely deployed because of complexity. Know it exists. Do not expect it in a normal enterprise LAN.

### NDP drills

Drill 1. Host wants MAC for 2001:db8:1:2::abcd:1234. What solicited node group and MAC. Answer: last 24 bits cd1234. Group ff02::1:ffcd:1234. MAC 33:33:ff:cd:12:34.

Drill 2. A solicitation has source :: and target fe80::1. What is happening. Answer: duplicate address detection for tentative link local fe80::1, or a conflict check. Source unspecified is the DAD sign.

Drill 3. Router advertisement has router lifetime 0 but carries a prefix with A flag set. What can hosts do. Answer: they may form SLAAC addresses from the prefix, but this router is not a default router. They need another router for off link traffic.

Drill 4. Advertisement flags R set, S set, O set. Meaning. Answer: sender is a router, this answers a solicitation, override cached MAC if different.

Drill 5. Why must ND hop limit be 255. Answer: to prove the packet was not forwarded by a router. A forwarded packet would have a lower hop limit. ND is link local only.

![chapter visual](images/arp.png)

## Chapter: SLAAC DHCPv6 Stateful Stateless

![diagram](images/slaac-dhcpv6.png)


![x](images/ipv6-slaac.png)

Figure note: the picture shows link local formation, DAD, router solicitation, router advertisement, global address formation, and DNS learning. Trace it with a finger until the order is automatic.

### Two ways to get configuration, plus static

Hosts get IPv6 configuration by SLAAC, by DHCPv6, by static manual setting, or by a mix. SLAAC is stateless: no server keeps a lease table. The router advertises a prefix, the host builds its own address. DHCPv6 stateful is server based: a server leases an address and keeps state. DHCPv6 stateless gives other settings, such as DNS, while addresses come from SLAAC. Static is manual, common for servers, routers, and network devices.

The router advertisement flags guide the host. M flag, managed address configuration: addresses are available from stateful DHCPv6. O flag, other configuration: other settings are available from DHCPv6. A flag in the prefix option: hosts may use this prefix for SLAAC. These flags are hints with real effects that vary by operating system. Some systems, notably Android, do not implement DHCPv6 client at all and rely on SLAAC plus RDNSS for DNS. A network that offers only stateful DHCPv6 with A flag off will break such clients. Design must match the client fleet.

| RA flags | Address method | DNS method |
| --- | --- | --- |
| A on, M off, O off, RDNSS present | SLAAC | From RA RDNSS option |
| A on, M off, O on | SLAAC | Stateless DHCPv6, or RDNSS if present |
| A on, M on, O on | SLAAC and DHCPv6 both possible, host dependent | DHCPv6 or RDNSS |
| A off, M on, O on | Stateful DHCPv6 | DHCPv6 |
| A off, M off, O off | Static only, or no global address | Static or none |

DHCPv6 never gives the default gateway. There is no DHCPv6 gateway option. The default router always comes from router advertisements, or from static config. A host with a DHCPv6 address but no RA has an address and no default route. That split surprises IPv4 trained staff. In IPv4, DHCP gave address, mask, gateway, and DNS in one bundle. In IPv6, RA gives router and prefix, DHCPv6 may give address and options. Troubleshooting must check both sources.

### SLAAC step by step

Step 1: interface up. Host forms link local address, often with stable opaque IID or EUI-64 depending on system and settings. Step 2: DAD for link local. Step 3: join all nodes and solicited node groups. Step 4: send router solicitation to ff02::2. Step 5: receive router advertisement from router link local address. Learn default router, hop limit, MTU, prefixes, flags, DNS if RDNSS present. Step 6: for each prefix with A flag on, form global address: prefix plus IID. IID method may be stable opaque, temporary, or both: one stable and one temporary per prefix is common. Step 7: DAD for each new global address. Step 8: address becomes preferred, timers run from prefix lifetimes. Step 9: host may also start DHCPv6 if M or O flag says to, or if local policy says to.

Lifetimes control change. Preferred lifetime counts down. When it hits zero, address is deprecated. Valid lifetime counts down. When it hits zero, address is invalid and removed. A new RA refreshes lifetimes. If RAs stop, addresses age out and the default router expires. That is correct behavior. It also means a broken RA process slowly breaks hosts, not always at once. Monitor RA presence.

### DHCPv6 step by step

DHCPv6 uses UDP. Client port 546, server and relay port 547. Client multicasts to ff02::1:2, all DHCPv6 servers and relays on the link. If the server is on another link, a relay agent forwards the message and adds link information so the server picks the right pool.

Stateful flow is often called SARR: Solicit, Advertise, Request, Reply. Client sends Solicit with its DUID, DHCP unique identifier, and IA_NA option asking for an address. Servers send Advertise with an offered address. Client picks a server and sends Request. Server sends Reply confirming the lease, lifetimes, and options such as DNS servers, domain search list, NTP, and others. Later the client renews with Renew, rebinds if needed, releases on shutdown if it can, and may send Decline if DAD finds the leased address already in use, or Confirm after moving to a new link.

Rapid commit can shorten the flow to Solicit and Reply when both sides support it. Stateless DHCPv6 uses Information Request and Reply: no address lease, only options. Prefix delegation uses IA_PD: the client, often a router, asks for a prefix block, not a single address. The server delegates a prefix with lifetimes, and the router splits it for LANs.

DUID identifies the client. It may be based on link layer address plus time, on a vendor ID, or on a UUID. DUID is stable across reboots in good implementations, which helps lease stability. It can also be a tracking identifier inside the network. Treat DHCPv6 logs as sensitive. They map identity, address, and time.

RFC history matters for reading. DHCPv6 was RFC 3315, then consolidated in RFC 8415, then replaced by RFC 9915 in January 2026 as Internet Standard STD 102. RFC 9915 removed temporary address leases IA_TA and the server unicast option. If a lab guide tells you to configure IA_TA, it is old. If a capture shows server unicast, note it as legacy behavior.

### SLAAC versus DHCPv6: honest trade

SLAAC strengths: simple, no server to fail, works for huge numbers of clients, privacy addresses natural, Android friendly. SLAAC limits: no central lease table, harder to know which host had which address at a past time without neighbor and log correlation, less control over exact address, DNS needs RDNSS or stateless DHCPv6.

Stateful DHCPv6 strengths: central pool control, lease logs, reservations by DUID, options in one place, prefix delegation. Limits: server and relay must be reliable, Android clients do not use it, privacy temporary addresses may still appear beside the lease on some systems, default route still needs RA, rogue server risk needs guard.

Many enterprises run SLAAC plus stateless DHCPv6 or RDNSS for workstations, stateful or static for servers, and PD for branches and homes. Some run stateful everywhere for audit and accept client limits. Neither choice is secure by itself. Security comes from first hop guards, segmentation, logging, and monitoring. A tester should report the real method in use, the flags seen in captures, and the gap between policy and behavior. Example finding shape: policy says stateful only, but RA A flag is on, so clients also form SLAAC addresses outside the lease table, and firewall logs miss them. That is a concrete, provable gap.

### Address selection, RFC 6724

When a host has many addresses and a name returns many addresses, which pair is used. RFC 6724 gives rules for source and destination selection. In plain words: prefer matching scope, prefer global over smaller scope for global destinations, prefer addresses that are not deprecated, prefer temporary over stable for outbound when privacy is on, prefer the prefix that matches longest, and use policy table labels to prefer IPv6 over IPv4 or the reverse in special cases. Happy Eyeballs, RFC 8305, races IPv6 and IPv4 connections so a broken IPv6 path does not stall the user. The host tries IPv6 first or in parallel, and falls back quickly if it fails.

For testing, address selection explains odd results. A ping to a name may use IPv4 while a browser uses IPv6. A service may be reachable by one address and not another. Always note the exact address used, not only the name. Tools that show the resolved address and the source address save hours.

### SLAAC and DHCPv6 drills

Drill 1. RA has A on, M off, O on, no RDNSS. How does a host get address and DNS. Answer: address by SLAAC, DNS by stateless DHCPv6 information request.

Drill 2. RA has A off, M on. Android client gets no global address. Why. Answer: Android does not use DHCPv6 client, and SLAAC is off because A flag is off. Fix design: turn A on and provide RDNSS, or accept that such clients cannot join.

Drill 3. Host has DHCPv6 address but no default route. First check. Answer: router advertisements. DHCPv6 does not give gateway. Check RA presence, router lifetime, and host default router list.

Drill 4. Client sends Solicit to which address and port. Answer: multicast ff02::1:2, UDP destination port 547, source port 546.

Drill 5. Prefix preferred lifetime expires but valid lifetime remains. What happens. Answer: address deprecated. Existing connections continue. New connections prefer other addresses. Address still valid until valid lifetime ends.

![chapter visual](images/ipv4-header.png)

## Chapter: DNS AAAA

### A and AAAA

DNS maps names to addresses. An A record holds an IPv4 address. An AAAA record holds an IPv6 address. The name AAAA is a joke on size: IPv6 is four times the bits of IPv4, so four As. A name can have A, AAAA, both, or neither. A dual stack client asks for both, often in parallel, and picks by address selection and Happy Eyeballs racing.

Reverse DNS for IPv6 uses ip6.arpa. The address is expanded to 32 hex digits, reversed digit by digit, with dots between. Example: 2001:db8::1 expands to digits 2 0 0 1 0 d b 8 followed by many zeros and a final 1. Reverse form ends with 1.0.0.0 and so on, ending in 8.b.d.0.1.0.0.2.ip6.arpa. You will rarely type this by hand. Tools do it. A tester reads reverse names in logs and must know they encode the address, not a host name chosen by a human.

### How hosts learn DNS servers

Three paths: RDNSS option in router advertisement, RFC 8106; DHCPv6 option; static config. RDNSS lets a SLAAC only network give DNS with no DHCPv6 server. DNSSL gives search domains. A rogue RA can give rogue RDNSS and point victims to a false resolver. That is why RA guard matters for DNS integrity, not only for routing. A rogue DHCPv6 server can do the same with DNS options. DHCPv6 guard matters for the same reason.

DNS over HTTPS and DNS over TLS encrypt the query path to the resolver. They do not fix a rogue resolver choice if the host is told to use the rogue resolver with a valid certificate for its name. Policy must control resolver choice. In a test, note which resolver the host uses, how it learned it, and whether a local attacker could change it.

### AAAA problems that look like network problems

A name with a broken AAAA record causes delay or failure for IPv6 clients while IPv4 works. A firewall that allows DNS over IPv4 but blocks the AAAA answer path, or a resolver that strips AAAA, creates partial reachability. A server that listens on IPv4 only but publishes AAAA will refuse or time out on IPv6. A server that listens on IPv6 only but publishes only A will be missed by name. Each case has a different fix. Test by name and by literal address, on both families, and record which pair worked.

Happy Eyeballs hides some faults by falling back to IPv4 fast. That is good for users and bad for detection. A network can have broken IPv6 for months while users notice nothing, until an IPv6 only service or a client without fallback fails. Monitoring must test IPv6 explicitly, not only user experience. A tester should force IPv6, for example with ping -6, curl -6, or dig AAAA, and report the forced result beside the normal result.

### DNS as discovery for testers

AAAA records are a host discovery source that avoids scanning a /64. Certificate transparency logs, passive DNS where lawful, and the client own DNS zone files in scope all name real hosts. A name that resolves to a global address is a candidate for service checks. A name that resolves only inside, to ULA or to a private IPv4, tells you about split horizon DNS: inside and outside answers differ. Test from the position the scope defines. An outside test that uses inside names will mislead.

Zone transfer, AXFR, if open, gives the whole zone. That is a finding when it exposes internal names to unauthorized parties. Check with permission and care. DNS enumeration tools can generate many queries. Rate and scope matter. A quiet, targeted check beats a noisy brute force that alerts and still misses the real hosts.

DNS64 is covered in transition. For now, note the sign: a synthesized AAAA record that embeds an IPv4 address in a NAT64 prefix, often 64:ff9b::/96. If you see AAAA answers in that prefix for names that have only A records in public DNS, a DNS64 resolver is at work. DNSSEC validation interacts with synthesis, because the synthesized record is not signed by the zone owner. Designs handle this by validating before synthesis at the resolver. A tester should not claim DNSSEC is broken only because synthesis exists. Check where validation happens.

### DNS drills

Drill 1. Name has A 192.0.2.10 and AAAA 2001:db8::10. Dual stack browser connects. Which family is tried. Answer: both may be tried with Happy Eyeballs racing, IPv6 often preferred if it works. Note the actual address used in evidence.

Drill 2. Host learns DNS only from RDNSS. Rogue RA advertises rogue RDNSS with high preference. Risk. Answer: victims may use rogue resolver, leading to false answers, tracking, or phishing. Defense is RA guard and monitoring, plus resolver policy.

Drill 3. dig shows AAAA 64:ff9b::c000:20a for a name with public A 192.0.2.10 only. What happened. Answer: DNS64 synthesized AAAA by embedding 192.0.2.10, hex c000:020a, in NAT64 well known prefix. Traffic will go to NAT64 translator.

Drill 4. Service works by IPv4 literal, fails by name on IPv6 client, AAAA points to address where nothing listens. Finding shape. Answer: published AAAA does not match listening service. Fix DNS or service bind, and monitor forced IPv6 checks.

![chapter visual](images/mtu-fragment.png)

## Chapter: Transition Dual Stack Tunneling 6to4 Teredo NAT64 DNS64 464XLAT

![diagram](images/nat64.png)


![x](images/ipv6-transition.png)

Figure note: the picture compares dual stack, tunneling, and translation. For each method ask: where is IPv4, where is IPv6, who translates or wraps, and what breaks.

### Why transition exists

The Internet will not flip from IPv4 to IPv6 on one day. For years, networks run both, or run IPv6 only inside and reach IPv4 services through translation, or carry one protocol inside the other across a part of the network that lacks it. Transition methods fall into three families: dual stack, tunneling, and translation. Each family has a right use and a failure mode. Old automatic tunnels that helped early adopters are now deprecated and can be security holes. Modern provider methods are controlled and monitored.

### Dual stack

Dual stack means a host, router, or service runs IPv4 and IPv6 at the same time. RFC 4213 describes basic transition mechanisms including dual stack. A dual stack host has IPv4 and IPv6 addresses, routes, DNS answers for both, and applications that can use either. This is the simplest mental model and the common enterprise path. It is also double the policy work. Firewall rules, monitoring, logging, and patching must cover both families. The classic finding is IPv4 hardened, IPv6 forgotten: same server, same service, open on IPv6, closed on IPv4. Dual stack without parity is a side door.

Address selection and Happy Eyeballs decide which family a connection uses. If IPv6 is broken, fallback to IPv4 hides it. If IPv6 is open and IPv4 is filtered, an attacker who can use IPv6 walks in. Test both families for every in scope service. Report parity gaps as findings with evidence from both sides.

### Tunneling: one protocol inside another

Tunneling wraps a packet of one protocol inside a packet of another. IPv6 in IPv4 uses IP protocol number 41. The outer IPv4 header carries the packet across an IPv4 network. The inner IPv6 packet emerges at the tunnel end. Overhead is at least 20 bytes for the outer IPv4 header, so MTU shrinks. Troubleshooting must look at both layers. A firewall that inspects only outer IPv4 may miss inner IPv6 traffic entirely. That is why unmanaged tunnels are a security concern.

Configured tunnels are set up by operators with known endpoints, for example GRE, IPsec, or plain IPv6 in IPv4 between two routers. They can be safe when monitored and filtered at both ends. Automatic tunnels create endpoints from addresses with little operator control. Those are the deprecated ones.

6to4, RFC 3056, maps a public IPv4 address into prefix 2002::/16. Example: IPv4 192.0.2.1 becomes 2002:c000:0201::/48 for the site. Traffic to other 6to4 sites goes direct. Traffic to native IPv6 goes through a relay. Relays were unreliable, return paths were asymmetric, and abuse was hard to trace. RFC 7526 deprecated 6to4 anycast relay use. Do not deploy 6to4 in new design. If you find 2002:: addresses in a modern network, ask why and whether the tunnel is still active.

Teredo, RFC 4380, tunnels IPv6 over UDP over IPv4, port 3544, to pass through NAT. Teredo prefix is 2001::/32. The address encodes server, flags, external port, and external IPv4 with obfuscation. Teredo was built for a world where hosts behind NAT had no IPv6. Modern systems disable it by default. Security concern: Teredo traffic can bypass IPv6 firewall policy if the firewall only checks native IPv6 and the host accepts tunneled traffic. In a review, check whether Teredo, 6to4, and ISATAP interfaces exist and whether they are enabled. Disabled by default is not the same as disabled by policy. Prove the state.

ISATAP, RFC 5214, treats an IPv4 network as a link layer for IPv6 inside an organization. IID contains 0:5efe plus the IPv4 address. Example: fe80::5efe:192.0.2.1 style form. It helped early enterprise deployment. It also creates a flat IPv6 overlay that may bypass segmentation. Treat found ISATAP as legacy to remove or to control with strict filtering.

6rd, RFC 5969, is provider managed rapid deployment. The provider embeds customer IPv4 bits into its own IPv6 prefix and runs its own border relays. Unlike 6to4, it stays inside one provider and is operated as a product. It can be a valid step for a provider with IPv4 access network. A tester will see it as customer IPv6 that depends on IPv4 access and provider relays. MTU and relay capacity matter.

DS-Lite, RFC 6333, carries IPv4 inside IPv6 to a provider NAT. The home gets IPv6 native, IPv4 is tunneled to a carrier grade NAT. MAP and lightweight 4over6 are related provider methods to share IPv4 addresses. These are IPv4 as a service methods. The customer may have no public IPv4 at all. Inbound IPv4 hosting from home then fails, while outbound works. Note that limit in design reviews.

### Translation: NAT64, DNS64, 464XLAT

Translation converts packet headers between IPv6 and IPv4. Stateful NAT64, RFC 6146, lets IPv6 only clients reach IPv4 only servers. The client sends to a synthesized IPv6 address that embeds the server IPv4 address in a NAT64 prefix. The translator creates state, maps to a pool IPv4 address and port, and forwards as IPv4. Replies are translated back. Only client initiated sessions work without static mappings, like IPv4 NAT. Logging at the translator is essential for abuse tracing, because many clients share pool addresses.

Address embedding is RFC 6052. Well known prefix is 64:ff9b::/96. With /96, the last 32 bits are the IPv4 address. Example: 203.0.113.80 becomes 64:ff9b::cb00:7150. Check: cb is 203, 00 is 0, 71 is 113, 50 is 80. The well known prefix must not be used for private IPv4 addresses. A network may use its own NAT64 prefix instead, for example from its ULA or global space, with RFC 8215 local use guidance. A tester must learn the local prefix from DNS64 answers or config, not assume the well known one.

DNS64, RFC 6147, synthesizes AAAA records for names that have only A records, by embedding the A address in the NAT64 prefix. Client asks AAAA, resolver asks A and AAAA upstream, if no AAAA exists, resolver builds one. Client connects to synthesized address, NAT64 translates. Limits: applications that use IPv4 literals never ask DNS, so DNS64 cannot help. DNSSEC synthesis needs care. Protocols that embed addresses in payload, such as some FTP modes or SIP, may break. Happy Eyeballs and dual stack hosts should not use DNS64 synthesis when they have real IPv4. DNS64 is for IPv6 only or IPv6 mostly clients.

464XLAT, RFC 6877, combines a client side translator CLAT with provider side NAT64 PLAT. CLAT on the host or home router gives applications a local IPv4 face, translates IPv4 to IPv6 statelessly, sends across IPv6 network to PLAT, which does stateful NAT64 to IPv4 Internet. This handles IPv4 literals and IPv4 only applications on an IPv6 only network. Mobile networks use 464XLAT widely. A phone on IPv6 only carrier network still runs IPv4 applications because CLAT is present. For testing, presence of CLAT means an IPv4 literal test may succeed through translation even with no native IPv4. Note the path. Do not claim native IPv4 exists when translation carried it.

SIIT, RFC 7915, is stateless translation with algorithmic mapping. It is a building block for CLAT and for data center translation designs. Know the name and the stateless versus stateful difference. Stateless maps addresses one to one by rule, no session table. Stateful NAT64 shares pool addresses with a session table.

### Choosing a method

| Need | Method | Watch out |
| --- | --- | --- |
| Enterprise LAN, both families available | Dual stack | Policy parity IPv4 and IPv6 |
| IPv6 only clients to IPv4 servers | NAT64 plus DNS64 | Literals fail, logging, DNSSEC handling |
| IPv6 only network, IPv4 applications and literals | 464XLAT | CLAT presence, MTU, translation logs |
| Provider IPv6 over IPv4 access | 6rd or native upgrade | Relay capacity, MTU |
| Provider sharing scarce IPv4 | DS-Lite, MAP, 464XLAT | No inbound public IPv4, CGNAT logging |
| Legacy automatic tunnel found | Remove 6to4, Teredo, ISATAP | Firewall bypass, unmanaged path |

### Transition drills

Drill 1. Decode 64:ff9b::c000:221 to IPv4. Answer: c0 is 192, 00 is 0, 02 is 2, 21 is 33. IPv4 192.0.2.33.

Drill 2. Encode 198.51.100.7 in 64:ff9b::/96. Answer: 198 is c6, 51 is 33, 100 is 64, 7 is 07. Address 64:ff9b::c633:6407.

Drill 3. Host has Teredo interface enabled, firewall reviews only native IPv6. Risk in one sentence. Answer: tunneled IPv6 over UDP may reach the host outside native IPv6 policy, creating an unmanaged inbound or outbound path.

Drill 4. IPv6 only client cannot connect to IPv4 literal 192.0.2.50, but name based connections work through DNS64. Why, and what fixes literals. Answer: DNS64 needs a DNS query, literal bypasses DNS. 464XLAT CLAT handles literals.

Drill 5. Dual stack server closed on IPv4 port 445, open on IPv6 port 445 to Internet. Finding. Answer: policy parity gap. Same service exposed on IPv6. Evidence must show both family results.

![chapter visual](images/routing.png)

## Chapter: IPv6 Security RA Guard DHCPv6 Guard First Hop

### First hop is the trust boundary

The first hop is the link between host and its first router or switch port. IPv6 host configuration trusts messages on that link: router advertisements, neighbor advertisements, DHCPv6 replies, redirects. An attacker who gains link access, through a rogue device, a compromised host, an open wall port, or weak Wi-Fi, can lie in those messages. First hop security features in switches and wireless controllers check those messages and drop lies from ports that should not send them.

This is not theory. Rogue RA is one of the oldest IPv6 attacks and still works on flat networks with no guard. A laptop with router software, or a misconfigured home router plugged in backwards, can advertise itself as default gateway for a whole VLAN. Hosts may prefer it, especially if it advertises high preference or a more specific route. Traffic then flows through the rogue device. It can drop traffic, delay it, or intercept it if it forwards to the real gateway. Even without interception, a rogue RA that advertises a dead prefix or zero lifetimes can break connectivity for many hosts at once.

### RA guard

RA guard is a switch feature that drops router advertisements arriving on host ports, and allows them only on router ports. It inspects ICMPv6 type 134. Good implementations also handle extension header chains that try to hide the RA from simple inspection, and fragmented RA that should be dropped. RFC 6105 describes RA guard. RFC 7113 discusses RA guard evasion with extension headers and the need to parse the chain or drop packets that cannot be inspected.

Configure RA guard with a clear port role map: which ports are routers, which are hosts, which are uplinks to other switches that may carry RA from a router beyond. Test it in a lab: send RA from a host port, confirm drop and log. Send RA from router port, confirm hosts still learn gateway. A guard that breaks real RA is an outage. A guard that is configured but not applied to a VLAN is a false comfort. Verify per VLAN.

Wireless networks need equivalent control in the controller or access point: block RA from clients, allow from infrastructure. Client isolation also limits neighbor spoofing between Wi-Fi clients. Guest networks should isolate clients by default.

### DHCPv6 guard and DHCPv6 snooping

DHCPv6 guard drops DHCPv6 server messages, such as Advertise and Reply, from host ports. Only trusted server or relay ports may send them. This blocks rogue DHCPv6 servers that give false DNS, false NTP, or addresses in a wrong prefix. DHCPv6 snooping goes further and builds a binding table of client address, DUID, MAC, port, and VLAN, similar to DHCP snooping in IPv4. That table can feed ND inspection and source guard features that check whether a host is using an address it was given.

If the network uses SLAAC only and no DHCPv6 server, consider blocking DHCPv6 server messages entirely on host ports and alerting on any seen. If the network uses stateless DHCPv6 for DNS, rogue replies still matter. Guard applies in both cases.

### ND inspection, source guard, and neighbor limits

ND inspection validates neighbor solicitation and advertisement messages against known bindings. It can drop advertisements that claim a MAC that does not match the binding for that address and port. Source guard checks data packets: source address must match binding for that port. Together they limit neighbor spoofing and address theft on the link. They need a reliable binding source: DHCPv6 snooping, SLAAC learning with care, or static entries for servers. SLAAC learning must handle privacy address rotation, or legitimate clients will be blocked when temporary addresses change. Design and test with real client behavior.

Neighbor cache exhaustion is another first hop risk. An attacker can send many solicitations for nonexistent addresses, forcing a router to create incomplete neighbor entries and send probes. Or send many advertisements with false entries. Defenses include neighbor cache limits, rate limiting ND, and /127 on point to point router links to remove the huge target space. RFC 6164 covers /127. On a user /64, a router should rate limit resolution for unknown addresses and protect its control plane.

### Other first hop and edge controls

Port security limits MAC count per port. 802.1X authenticates devices before they join. Dynamic ARP inspection has an IPv6 cousin in ND inspection. IP source guard has an IPv6 form. BPDU guard stops rogue switches. Storm control limits multicast flood. Each control covers a slice. No single control covers all.

At the network edge, filter bogon and special prefixes that should never arrive from Internet: ULA, link local, documentation, loopback, unspecified, multicast with wrong scope, and your own prefixes arriving from outside as source. Egress filter source addresses to your own prefixes, so compromised hosts cannot spoof others. Ingress filter packets with source in your prefix from outside. These are basic hygiene and still often missing for IPv6 when IPv4 rules exist.

ICMPv6 filtering at edge must allow needed errors, especially packet too big, destination unreachable, time exceeded, and parameter problem, with rate limits. Echo request policy is a choice. Blocking echo does not make a host invisible, because other probes and DNS reveal it. Allow or block by policy, log by need, and do not break path MTU.

Extension header filtering at edge should drop or inspect chains that hide upper layer, drop routing header type 0, limit hop by hop options to what is needed, and handle fragments by policy. Segment routing headers need explicit policy where SRv6 is used. Do not accept source routed packets from untrusted networks by default.

### Monitoring for first hop attacks

Log and alert on: new router advertisement source MAC or address, RA on a VLAN that should have none, DHCPv6 server message from host port, neighbor advertisement storms, DAD conflict bursts, default gateway change on critical hosts, RDNSS change. A simple sensor that listens for RA and compares sender to an allow list catches rogue routers fast. Tools in labs can do this. In production, switch guard logs plus a monitoring host per VLAN give good coverage.

For a tester, first hop checks must be in scope and safe. Sending a rogue RA on production can hijack real hosts. That is disruption and interception risk. Do it only in a lab VLAN, or with explicit written approval, a small test segment, a rollback plan, and a time window. Safer evidence: read switch config for RA guard per VLAN, check logs, send RA from a test port in a maintenance window with approval, and confirm drop. Report config gap plus lab proof. Do not hijack production users to prove a point that config already proves.

### Security drills

Drill 1. Switch has RA guard on VLAN 10, not on VLAN 20. Users on VLAN 20 report gateway changes. First check. Answer: RA guard coverage gap on VLAN 20, look for rogue RA source, check port roles.

Drill 2. Rogue DHCPv6 server gives DNS 2001:db8::53 style false resolver in a lab. Which guard blocks it. Answer: DHCPv6 guard on host ports, allow server messages only from trusted ports.

Drill 3. Host port sends neighbor advertisement claiming gateway address with attacker MAC. Which features help. Answer: ND inspection with bindings, source guard, port security, client isolation. RA guard alone does not stop neighbor spoofing.

Drill 4. Firewall blocks all ICMPv6 at edge. Name two breakages. Answer: path MTU discovery fails when packet too big blocked. Error reporting fails, causing hangs instead of fast failure. Inside, ND must not be blocked on link.

Drill 5. Why test RA guard with extension headers. Answer: simple inspection may miss RA hidden behind extension chain. Good guard parses chain or drops uninspectable packets, per RFC 7113 lessons.

![chapter visual](images/ipv6-header.png)

## Chapter: IPv6 for Penetration Testers Workflow

### Start with scope and safety

Write scope in addresses and names. Which prefixes, which VLANs, which hosts, which families, IPv4, IPv6, or both. What methods are allowed: passive listening, DNS queries, service probes, first hop tests in lab only, or production with window. What is forbidden: rogue RA on production, DAD blocking, multicast flood, scanning a /64, tunnel creation to outside. Stop rules: if a production host loses gateway, stop and roll back. Contact person and window. IPv6 tests can affect many hosts at once through multicast and RA. Respect that blast radius.

### Discovery without scanning a /64

Use names first. DNS AAAA, certificate names, web virtual hosts, mail records, and client provided inventory name real services. Use logs: firewall, web, DNS resolver, DHCPv6 leases, neighbor tables from routers if access is granted. Use passive observation where allowed: router advertisements reveal prefixes and gateway, neighbor solicitations reveal active addresses, MLD reveals groups. Use targeted probes to known addresses: ping, TCP connect to named ports, UDP probes with care. Use multicast discovery only where allowed and rate limited, for example all nodes ping in a lab VLAN to inventory hosts, with awareness that some hosts ignore multicast echo.

Predictable IID checks have a place. Servers at low IIDs, EUI-64 derived addresses from known MACs, and addresses that embed IPv4 last octet are worth a small targeted check list. Build the list from evidence, keep it small, log it. A list of fifty smart guesses is professional. A blind scan of a /64 is not.

### Service checks with parity

For each service, test IPv4 and IPv6, by name and by literal, from outside and inside as scope defines. Record address, port, protocol, result, banner where allowed, TLS certificate name, and whether the service binds to loopback, link local, ULA, or global. Parity gaps, management ports on IPv6, and test services on ULA reachable from user VLANs are common findings. A service bound to :: may accept both families through mapped addresses. Note that behavior. Access control that allows only IPv4 localhost may behave differently with ::1 and mapped forms. Test the exact forms the application uses.

### Writing findings

A good IPv6 finding has five parts. Observation: what you saw, with address, prefix, VLAN, time. Evidence: capture summary, config line, DNS answer, or log line. Impact: who can reach what, from where, with what effect. Cause: missing guard, parity gap, wrong flag, stale prefix, or other root. Fix: exact change, such as enable RA guard on VLAN 20 host ports, set A flag off where stateful only is policy and clients support it, add IPv6 firewall rule matching IPv4 rule, remove Teredo interface by policy, publish correct AAAA or remove it. Vague advice to secure IPv6 helps no one. Exact change with verification step helps the client close the finding.

Severity must match scope. Link local reach from same VLAN is not Internet exposure. ULA reach from user VLAN to server VLAN is segmentation failure. Global reach to management port from Internet is high. Rogue RA possible on user VLAN is high for local attacker, medium if port authentication limits who can join. State attacker position in every finding. Without attacker position, severity is guesswork.

### Lab practice plan

Build a small lab: one router, one switch with guard features if available, two hosts, one server. Practice in order. One, capture SLAAC from interface up to global address. Label each message type. Two, turn A flag off and M flag on, watch DHCPv6 SARR. Three, add RDNSS, remove DHCPv6, confirm DNS. Four, send rogue RA in lab, watch host gateway change, then enable RA guard and repeat. Five, set up NAT64 and DNS64 or use a known test setup, decode synthesized addresses. Six, break path MTU by blocking packet too big, observe large packet failure, then fix filter. Seven, compare IPv4 and IPv6 firewall parity on the server. Write each lab as a short report with evidence and fix. That writing practice is as valuable as the packet skill.

Tools to know by function, not by hype: packet capture with display filters for icmpv6 type, DNS query tools for AAAA, ping with family force, traceroute with family force, socket listing to see bind addresses, neighbor table display, route table display, and a scriptable packet tool for lab only first hop tests. Learn the native operating system tools first. They are present during an incident when custom tools are not.

### Common false findings to avoid

Do not report global address alone as exposure. Do not report link local address as Internet reachable. Do not report temporary address rotation as instability. Do not report ICMPv6 echo reply alone as high severity. Do not report documentation prefix in a book example as live host. Do not claim DNSSEC broken only because DNS64 synthesis exists. Do not claim NAT64 hides clients in a bad way without noting logging design. Accuracy builds trust. A tester who cries wolf on IPv6 basics will not be believed on the real rogue RA finding.

![chapter visual](images/ndp.png)

## Chapter: Latest Standards and How to Verify Them

### A short history that explains the numbers

IPv6 base specification began as RFC 2460 and became Internet Standard RFC 8200 in 2017, with a later update in RFC 9673 in 2024 noted in current references. Addressing architecture is RFC 4291. Neighbor Discovery RFC 4861 and SLAAC RFC 4862 replaced earlier RFC 2461 and RFC 2462. ICMPv6 is RFC 4443. DHCPv6 moved from RFC 3315 to RFC 8415, then to RFC 9915 in January 2026 as STD 102. Privacy temporary addresses moved from RFC 4941 to RFC 8981 in 2021. Stable opaque IIDs are RFC 7217, with guidance RFC 8064. Address selection is RFC 6724. Node requirements are RFC 8504, Best Current Practice 220, with update work in progress in recent years, so check status before quoting a draft as standard. Text representation is RFC 5952. DNS in RA is RFC 8106. First hop guard documents include RFC 6105 for RA guard and related operational guidance. Transition documents include RFC 4213 dual stack basics, RFC 6146 NAT64, RFC 6147 DNS64, RFC 6877 464XLAT, RFC 5969 6rd, RFC 6333 DS-Lite, and deprecation RFC 7526 for 6to4 anycast. Documentation prefixes are RFC 3849 for 2001:db8::/32 and RFC 9637 for 3fff::/20.

Recent deployment guidance should be read for operational advice, with status checked at reading time. For example, RFC 9431 is sometimes listed by mistake near IPv6 numbers, but verification shows it is an MQTT and TLS profile for constrained environments from July 2023, not an IPv6 document. Do not cite it for IPv6. Guidance changes faster than packet formats. A report should cite packet format RFCs for protocol claims and guidance RFCs for design advice, and should not mix the two. If a guidance document is informational, say so. If a document is a draft, say draft, not standard.

### How to verify before you quote

Step one: search the RFC number on the RFC Editor site or IETF datatracker. Step two: read status, obsoletes, and updated by lines. Step three: check errata if exact behavior matters. Step four: check whether your device vendor implements the current version or the old one. Step five: in the report, give number, title in short form, and status if it affects the claim. Example: DHCPv6, RFC 9915, Internet Standard STD 102, replaced RFC 8415. That one line prevents a long argument.

Web search is a starting point, not proof. Search snippets can mix old and new. A blog may still say RFC 8415 because it was written before 2026. A slide may say RFC 4941 for privacy because it predates RFC 8981. Your job is to be current. Date your knowledge. When you learn a replacement, update your notes and your templates.

### Standards table for revision

| Topic | Current reference to cite | Older reference you may see |
| --- | --- | --- |
| IPv6 base | RFC 8200 | RFC 2460 |
| Addressing | RFC 4291 | RFC 3513 and earlier |
| Neighbor Discovery | RFC 4861 | RFC 2461 |
| SLAAC | RFC 4862 | RFC 2462 |
| ICMPv6 | RFC 4443 | RFC 2463 |
| DHCPv6 | RFC 9915, STD 102 | RFC 8415, RFC 3315 |
| Temporary addresses | RFC 8981 | RFC 4941 |
| Stable opaque IID | RFC 7217, guidance RFC 8064 | EUI-64 default in old stacks |
| Address selection | RFC 6724 | RFC 3484 |
| DNS in RA | RFC 8106 | RFC 6106 |
| Node requirements | RFC 8504, BCP 220 | RFC 6434 |
| Text form | RFC 5952 | Mixed local styles |
| NAT64 | RFC 6146, embedding RFC 6052 | NAT-PT, historic RFC 4966 |
| DNS64 | RFC 6147 | Local hacks |
| 464XLAT | RFC 6877 | Carrier local designs |
| 6to4 | Deprecated, RFC 7526 | RFC 3056 as active method |
| Documentation | RFC 3849 and RFC 9637 | Only 2001:db8 known |

### Final advice on standards

Memorize the core numbers: 8200, 4291, 4861, 4862, 4443, 9915 with 8415 history, 6724, 7217, 8981, 5952, 8106. Know what each one governs in one sentence. That is enough to read captures, write findings, and answer interview questions with confidence. For deep design, read the RFC itself. Summaries, including this book, are a map. The RFC is the territory.

![chapter visual](images/slaac-dhcpv6.png)

## Chapter: Practice Drills With Answers

Do these drills in writing. Cover the answer, write your answer, then check. Repeat wrong items after one day and after one week. Each drill gives the reason, not only the result. Reasons build judgment.

### Drill Set A: Compression and Expansion Practice

1. Compress 2001:0db8:0000:0000:0000:0000:0000:0001. Answer: 2001:db8::1. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

2. Compress fe80:0000:0000:0000:0202:b3ff:fe1e:832a. Answer: fe80::202:b3ff:fe1e:832a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

3. Compress 2001:0db8:abcd:0000:0000:0000:0000:0012. Answer: 2001:db8:abcd::12. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

4. Compress fd00:0000:0003:0001:0000:0000:0000:0004. Answer: fd00:0:3:1::4. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

5. Compress ff02:0000:0000:0000:0000:0001:ffab:cdf3. Answer: ff02::1:ffab:cdf3. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

6. Compress 2001:0db8:0001:0000:0000:0004:0005:000b. Answer: 2001:db8:1::4:5:b. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

7. Compress 2001:0db8:0006:0001:0000:0000:0000:0007. Answer: 2001:db8:6:1::7. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

8. Compress 3fff:0000:0000:0000:0000:0000:0000:0008. Answer: 3fff::8. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

9. Compress 2001:0db8:0000:0000:0001:0000:0000:0009. Answer: 2001:db8::1:0:0:9. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

10. Compress fe80:0000:0009:0000:0202:b3ff:fe1e:8332. Answer: fe80:0:9:0:202:b3ff:fe1e:8332. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

11. Compress 2001:0db8:abcd:0000:0000:0000:0000:001a. Answer: 2001:db8:abcd::1a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

12. Compress fd00:0000:0000:0001:0000:0000:0000:000c. Answer: fd00:0:0:1::c. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

13. Compress ff02:0000:000c:0000:0000:0001:ffab:cdfb. Answer: ff02:0:c::1:ffab:cdfb. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

14. Compress 2001:0db8:0001:0002:0003:0004:0005:0013. Answer: 2001:db8:1:2:3:4:5:13. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

15. Compress 2001:0db8:0000:0001:0000:0000:0000:000f. Answer: 2001:db8:0:1::f. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

16. Compress 3fff:0000:000f:0000:0000:0000:0000:0010. Answer: 3fff:0:f::10. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

17. Compress 2001:0db8:0000:0000:0001:0000:0000:0011. Answer: 2001:db8::1:0:0:11. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

18. Compress fe80:0000:0000:0000:0202:b3ff:fe1e:833a. Answer: fe80::202:b3ff:fe1e:833a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

19. Compress 2001:0db8:0012:0000:0000:0000:0000:0022. Answer: 2001:db8:12::22. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

20. Compress fd00:0000:0000:0001:0000:0000:0000:0014. Answer: fd00:0:0:1::14. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

21. Compress ff02:0000:0000:0000:0000:0001:ffab:ce03. Answer: ff02::1:ffab:ce03. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

22. Compress 2001:0db8:0015:0002:0003:0004:0005:001b. Answer: 2001:db8:15:2:3:4:5:1b. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

23. Compress 2001:0db8:0000:0001:0000:0000:0000:0017. Answer: 2001:db8:0:1::17. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

24. Compress 3fff:0000:0000:0000:0000:0000:0000:0018. Answer: 3fff::18. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

25. Compress 2001:0db8:0018:0000:0001:0000:0000:0019. Answer: 2001:db8:18:0:1::19. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

26. Compress fe80:0000:0000:0000:0000:b3ff:fe1e:8342. Answer: fe80::b3ff:fe1e:8342. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

27. Compress 2001:0db8:abcd:0000:0000:0000:0000:002a. Answer: 2001:db8:abcd::2a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

28. Compress fd00:0000:001b:0001:0000:0000:0000:001c. Answer: fd00:0:1b:1::1c. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

29. Compress ff02:0000:0000:0000:0000:0001:ffab:ce0b. Answer: ff02::1:ffab:ce0b. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

30. Compress 2001:0db8:0001:0002:0003:0004:0005:0023. Answer: 2001:db8:1:2:3:4:5:23. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

31. Compress 2001:0db8:001e:0000:0000:0000:0000:001f. Answer: 2001:db8:1e::1f. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

32. Compress 3fff:0000:0000:0000:0000:0000:0000:0020. Answer: 3fff::20. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

33. Compress 2001:0db8:0000:0000:0001:0000:0000:0021. Answer: 2001:db8::1:0:0:21. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

34. Compress fe80:0000:0021:0000:0202:b3ff:fe1e:834a. Answer: fe80:0:21:0:202:b3ff:fe1e:834a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

35. Compress 2001:0db8:abcd:0000:0000:0000:0000:0032. Answer: 2001:db8:abcd::32. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

36. Compress fd00:0000:0000:0000:0000:0000:0000:0024. Answer: fd00::24. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

37. Compress ff02:0000:0024:0000:0000:0001:ffab:ce13. Answer: ff02:0:24::1:ffab:ce13. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

38. Compress 2001:0db8:0001:0002:0003:0004:0005:002b. Answer: 2001:db8:1:2:3:4:5:2b. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

39. Compress 2001:0db8:0000:0001:0000:0000:0000:0027. Answer: 2001:db8:0:1::27. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

40. Compress 3fff:0000:0027:0000:0000:0000:0000:0028. Answer: 3fff:0:27::28. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

41. Compress 2001:0db8:0000:0000:0000:0000:0000:0029. Answer: 2001:db8::29. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

42. Compress fe80:0000:0000:0000:0202:b3ff:fe1e:8352. Answer: fe80::202:b3ff:fe1e:8352. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

43. Compress 2001:0db8:002a:0000:0000:0000:0000:003a. Answer: 2001:db8:2a::3a. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

44. Compress fd00:0000:0000:0001:0000:0000:0000:002c. Answer: fd00:0:0:1::2c. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

45. Compress ff02:0000:0000:0000:0000:0001:ffab:ce1b. Answer: ff02::1:ffab:ce1b. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

46. Compress 2001:0db8:002d:0000:0000:0004:0005:0033. Answer: 2001:db8:2d::4:5:33. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

47. Compress 2001:0db8:0000:0001:0000:0000:0000:002f. Answer: 2001:db8:0:1::2f. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

48. Compress 3fff:0000:0000:0000:0000:0000:0000:0030. Answer: 3fff::30. Reason: drop leading zeros in each group, then replace the longest run of two or more all zero groups with a double colon once. If two runs tie, the first run wins. Check by expanding your answer back to eight groups and comparing group by group with the question. This reverse check catches counting errors before they enter a report or a firewall rule.

### Drill Set B: Address Type Classification Practice

1. Classify 2001:db8:10:20::5 and state scope and tester action. Answer: documentation address with global unicast shape, example only, not for live traffic. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

2. Classify fd9a:1234:5678:1::9 and state scope and tester action. Answer: unique local address, site scope, routable inside the organization and not on the public Internet. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

3. Classify fe80::1234:5678 and state scope and tester action. Answer: link local address, one link only, needs a zone identifier such as percent eth0 when used as a destination. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

4. Classify ff02::2 and state scope and tester action. Answer: multicast all routers, link scope, scope digit 2 means it stays on the link. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

5. Classify ff05::1:3 and state scope and tester action. Answer: multicast with site scope, scope digit 5, used only where site multicast is designed. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

6. Classify ::1 and state scope and tester action. Answer: loopback, traffic stays inside the host. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

7. Classify :: and state scope and tester action. Answer: unspecified, no address yet, or bind to all in programming context. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

8. Classify 64:ff9b::a00:1 and state scope and tester action. Answer: NAT64 well known prefix embedding IPv4 10.0.0.1 in form, though well known prefix must not be used for private IPv4 in real design, so treat this as a decoding drill. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

9. Classify 2002:c000:201::1 and state scope and tester action. Answer: 6to4 form embedding IPv4 192.0.2.1, deprecated method, investigate if found live. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

10. Classify 2001:0:4136:e378:8000:63bf:3fff:fdd2 and state scope and tester action. Answer: Teredo style prefix 2001:0000::/32 shape, deprecated tunnel, check whether Teredo is enabled. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

11. Classify 2001:db8:10:20::5 and state scope and tester action. Answer: documentation address with global unicast shape, example only, not for live traffic. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

12. Classify fd9a:1234:5678:1::9 and state scope and tester action. Answer: unique local address, site scope, routable inside the organization and not on the public Internet. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

13. Classify fe80::1234:5678 and state scope and tester action. Answer: link local address, one link only, needs a zone identifier such as percent eth0 when used as a destination. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

14. Classify ff02::2 and state scope and tester action. Answer: multicast all routers, link scope, scope digit 2 means it stays on the link. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

15. Classify ff05::1:3 and state scope and tester action. Answer: multicast with site scope, scope digit 5, used only where site multicast is designed. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

16. Classify ::1 and state scope and tester action. Answer: loopback, traffic stays inside the host. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

17. Classify :: and state scope and tester action. Answer: unspecified, no address yet, or bind to all in programming context. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

18. Classify 64:ff9b::a00:1 and state scope and tester action. Answer: NAT64 well known prefix embedding IPv4 10.0.0.1 in form, though well known prefix must not be used for private IPv4 in real design, so treat this as a decoding drill. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

19. Classify 2002:c000:201::1 and state scope and tester action. Answer: 6to4 form embedding IPv4 192.0.2.1, deprecated method, investigate if found live. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

20. Classify 2001:0:4136:e378:8000:63bf:3fff:fdd2 and state scope and tester action. Answer: Teredo style prefix 2001:0000::/32 shape, deprecated tunnel, check whether Teredo is enabled. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

21. Classify 2001:db8:10:20::5 and state scope and tester action. Answer: documentation address with global unicast shape, example only, not for live traffic. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

22. Classify fd9a:1234:5678:1::9 and state scope and tester action. Answer: unique local address, site scope, routable inside the organization and not on the public Internet. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

23. Classify fe80::1234:5678 and state scope and tester action. Answer: link local address, one link only, needs a zone identifier such as percent eth0 when used as a destination. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

24. Classify ff02::2 and state scope and tester action. Answer: multicast all routers, link scope, scope digit 2 means it stays on the link. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

25. Classify ff05::1:3 and state scope and tester action. Answer: multicast with site scope, scope digit 5, used only where site multicast is designed. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

26. Classify ::1 and state scope and tester action. Answer: loopback, traffic stays inside the host. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

27. Classify :: and state scope and tester action. Answer: unspecified, no address yet, or bind to all in programming context. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

28. Classify 64:ff9b::a00:1 and state scope and tester action. Answer: NAT64 well known prefix embedding IPv4 10.0.0.1 in form, though well known prefix must not be used for private IPv4 in real design, so treat this as a decoding drill. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

29. Classify 2002:c000:201::1 and state scope and tester action. Answer: 6to4 form embedding IPv4 192.0.2.1, deprecated method, investigate if found live. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

30. Classify 2001:0:4136:e378:8000:63bf:3fff:fdd2 and state scope and tester action. Answer: Teredo style prefix 2001:0000::/32 shape, deprecated tunnel, check whether Teredo is enabled. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

31. Classify 2001:db8:10:20::5 and state scope and tester action. Answer: documentation address with global unicast shape, example only, not for live traffic. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

32. Classify fd9a:1234:5678:1::9 and state scope and tester action. Answer: unique local address, site scope, routable inside the organization and not on the public Internet. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

33. Classify fe80::1234:5678 and state scope and tester action. Answer: link local address, one link only, needs a zone identifier such as percent eth0 when used as a destination. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

34. Classify ff02::2 and state scope and tester action. Answer: multicast all routers, link scope, scope digit 2 means it stays on the link. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

35. Classify ff05::1:3 and state scope and tester action. Answer: multicast with site scope, scope digit 5, used only where site multicast is designed. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

36. Classify ::1 and state scope and tester action. Answer: loopback, traffic stays inside the host. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

37. Classify :: and state scope and tester action. Answer: unspecified, no address yet, or bind to all in programming context. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

38. Classify 64:ff9b::a00:1 and state scope and tester action. Answer: NAT64 well known prefix embedding IPv4 10.0.0.1 in form, though well known prefix must not be used for private IPv4 in real design, so treat this as a decoding drill. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

39. Classify 2002:c000:201::1 and state scope and tester action. Answer: 6to4 form embedding IPv4 192.0.2.1, deprecated method, investigate if found live. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

40. Classify 2001:0:4136:e378:8000:63bf:3fff:fdd2 and state scope and tester action. Answer: Teredo style prefix 2001:0000::/32 shape, deprecated tunnel, check whether Teredo is enabled. Tester action: record type and scope in evidence, test only from a position that matches scope, and never report a link local or unique local result as Internet exposure. If the address came from DNS, note the name and the resolver. If it came from a capture, note interface and VLAN. Scope errors are report errors, even when packet work is correct.

### Drill Set C: Prefix and Subnet Practice

1. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0000 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:0::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

2. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0007 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:7::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

3. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 000e in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:e::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

4. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0015 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:15::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

5. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 001c in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:1c::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

6. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0023 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:23::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

7. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 002a in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:2a::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

8. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0031 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:31::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

9. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0038 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:38::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

10. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 003f in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:3f::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

11. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0046 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:46::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

12. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 004d in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:4d::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

13. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0054 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:54::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

14. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 005b in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:5b::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

15. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0062 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:62::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

16. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0069 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:69::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

17. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0070 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:70::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

18. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0077 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:77::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

19. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 007e in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:7e::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

20. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0085 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:85::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

21. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 008c in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:8c::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

22. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 0093 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:93::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

23. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 009a in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:9a::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

24. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00a1 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:a1::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

25. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00a8 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:a8::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

26. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00af in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:af::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

27. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00b6 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:b6::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

28. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00bd in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:bd::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

29. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00c4 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:c4::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

30. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00cb in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:cb::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

31. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00d2 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:d2::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

32. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00d9 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:d9::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

33. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00e0 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:e0::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

34. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00e7 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:e7::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

35. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00ee in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:ee::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

36. Site block is 2001:db8:abcd::/48. Write the /64 with subnet ID 00f5 in hex, and state how many /64 subnets the /48 can hold. Answer: 2001:db8:abcd:f5::/64 in clean form, with subnet ID as the fourth group. The /48 can hold 65536 subnets of size /64, because subnet bits are 64 minus 48, which is 16, and 2 to the power 16 is 65536. In a real plan you will use only a few of them, with clear numbering by trust level, so firewall rules and logs stay readable.

### Drill Set D: EUI-64 Practice

1. MAC is 00:1a:2b:3c:4d:5e. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d5e. Link local address is fe80::21a:2bff:fe3c:4d5e. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

2. MAC is 00:1a:2b:3c:4d:5f. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d5f. Link local address is fe80::21a:2bff:fe3c:4d5f. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

3. MAC is 00:1a:2b:3c:4d:60. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d60. Link local address is fe80::21a:2bff:fe3c:4d60. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

4. MAC is 00:1a:2b:3c:4d:61. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d61. Link local address is fe80::21a:2bff:fe3c:4d61. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

5. MAC is 00:1a:2b:3c:4d:62. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d62. Link local address is fe80::21a:2bff:fe3c:4d62. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

6. MAC is 00:1a:2b:3c:4d:63. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d63. Link local address is fe80::21a:2bff:fe3c:4d63. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

7. MAC is 00:1a:2b:3c:4d:64. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d64. Link local address is fe80::21a:2bff:fe3c:4d64. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

8. MAC is 00:1a:2b:3c:4d:65. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d65. Link local address is fe80::21a:2bff:fe3c:4d65. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

9. MAC is 00:1a:2b:3c:4d:66. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d66. Link local address is fe80::21a:2bff:fe3c:4d66. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

10. MAC is 00:1a:2b:3c:4d:67. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d67. Link local address is fe80::21a:2bff:fe3c:4d67. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

11. MAC is 00:1a:2b:3c:4d:68. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d68. Link local address is fe80::21a:2bff:fe3c:4d68. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

12. MAC is 00:1a:2b:3c:4d:69. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d69. Link local address is fe80::21a:2bff:fe3c:4d69. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

13. MAC is 00:1a:2b:3c:4d:6a. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6a. Link local address is fe80::21a:2bff:fe3c:4d6a. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

14. MAC is 00:1a:2b:3c:4d:6b. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6b. Link local address is fe80::21a:2bff:fe3c:4d6b. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

15. MAC is 00:1a:2b:3c:4d:6c. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6c. Link local address is fe80::21a:2bff:fe3c:4d6c. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

16. MAC is 00:1a:2b:3c:4d:6d. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6d. Link local address is fe80::21a:2bff:fe3c:4d6d. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

17. MAC is 00:1a:2b:3c:4d:6e. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6e. Link local address is fe80::21a:2bff:fe3c:4d6e. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

18. MAC is 00:1a:2b:3c:4d:6f. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d6f. Link local address is fe80::21a:2bff:fe3c:4d6f. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

19. MAC is 00:1a:2b:3c:4d:70. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d70. Link local address is fe80::21a:2bff:fe3c:4d70. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

20. MAC is 00:1a:2b:3c:4d:71. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d71. Link local address is fe80::21a:2bff:fe3c:4d71. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

21. MAC is 00:1a:2b:3c:4d:72. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d72. Link local address is fe80::21a:2bff:fe3c:4d72. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

22. MAC is 00:1a:2b:3c:4d:73. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d73. Link local address is fe80::21a:2bff:fe3c:4d73. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

23. MAC is 00:1a:2b:3c:4d:74. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d74. Link local address is fe80::21a:2bff:fe3c:4d74. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

24. MAC is 00:1a:2b:3c:4d:75. Build the modified EUI-64 IID and the link local address. Answer: split the MAC in the middle, insert fffe, flip the 02 bit in the first byte. IID is 21a:2bff:fe3c:4d75. Link local address is fe80::21a:2bff:fe3c:4d75. Reason: the ff fe pattern in the middle is the visible sign of EUI-64. A tester who sees that pattern can decode the MAC and should note tracking and predictability risk. Modern hosts should prefer stable opaque IIDs for global addresses.

### Drill Set E: NDP and SLAAC Scenario Practice

1. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

2. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

3. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

4. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

5. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

6. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

7. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

8. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

9. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

10. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

11. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

12. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

13. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

14. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

15. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

16. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

17. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

18. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

19. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

20. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

21. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

22. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

23. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

24. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

25. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

26. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

27. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

28. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

29. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

30. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

31. Scenario: Host sends router solicitation to ff02::2 and gets no advertisement. It has link local only. What is missing and what do you check first. Answer: No default router and no global prefix are learned. Check router RA process, VLAN, switch RA guard port roles, and whether the host interface is in the right VLAN. Link local alone proves local stack is up, not that routing works. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

32. Scenario: Router advertisement carries prefix with A flag on, M flag on, O flag on. Client forms SLAAC address and also asks DHCPv6. Is that a fault by itself. Answer: Not by itself. Both methods are offered. Host behavior decides. Fault exists only if policy said one method only and logs or firewall rules miss the other method addresses. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

33. Scenario: Neighbor solicitation source is unspecified address and target is a tentative global address. What process is this. Answer: Duplicate address detection. Host is checking the tentative address before assigning it. An advertisement in reply means conflict. No reply after probes means the address can be used. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

34. Scenario: Default gateway in host table is fe80::1. Junior staff say gateway must be global. Correct them. Answer: Link local gateway is normal. RA source is router link local address, and default route points to that neighbor on the link. Global router address may also exist, but ND uses link local. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

35. Scenario: Host receives redirect from an address that is not its default router. Should it accept. Answer: No. Redirects should only be accepted from a current default router, with hop limit 255, for a destination in use. Other redirects are suspicious or broken and should be logged. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

36. Scenario: Prefix preferred lifetime is zero, valid lifetime is one hour. New connections fail to use old address but old sessions continue. Explain. Answer: Address is deprecated. Existing sessions may continue until valid lifetime ends. New connections prefer other addresses. This is normal renumbering behavior. Evidence to collect: capture with ICMPv6 type, source and destination addresses, flags, lifetimes, interface, VLAN, and time. Write the attacker position or fault position clearly. A scenario answer without evidence is an opinion. With evidence it becomes a finding or a closed false alarm.

### Drill Set F: Transition and Security Scenario Practice

1. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

2. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

3. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

4. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

5. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

6. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

7. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

8. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

9. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

10. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

11. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

12. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

13. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

14. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

15. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

16. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

17. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

18. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

19. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

20. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

21. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

22. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

23. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

24. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

25. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

26. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

27. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

28. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

29. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

30. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

31. Scenario: IPv6 only client resolves name to synthesized AAAA in 64:ff9b::/96 and connects. Name the two functions at work. Answer: DNS64 synthesized the AAAA record and NAT64 translates packets. Decode the last 32 bits to learn the IPv4 server address. Check translator logging for abuse tracing. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

32. Scenario: Application uses IPv4 literal on IPv6 only mobile network and still works. What likely helps. Answer: 464XLAT CLAT on the device translates IPv4 application traffic to IPv6, then provider NAT64 PLAT translates to IPv4. Note translation path in evidence. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

33. Scenario: Server is closed on IPv4 management port and open on IPv6 management port from Internet. Name the finding. Answer: Dual stack policy parity gap. Same service, different family policy. Fix IPv6 firewall to match IPv4 intent, or close service bind, then retest both families. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

34. Scenario: User VLAN has no RA guard and a test laptop in lab VLAN sends RA that hosts accept. What production risk does lab proof show. Answer: Rogue router risk on any VLAN without guard. Production test needs approval and window. Fix is RA guard on host ports per VLAN, plus monitoring for new RA sources. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

35. Scenario: Rogue DHCPv6 reply gives false DNS. Which guard and which log prove control. Answer: DHCPv6 guard blocks server messages from host ports. Switch log of dropped server message from test port proves control. Also check RDNSS path, because rogue RA can give false DNS too. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

36. Scenario: Firewall blocks packet too big messages and large transfers stall. Name the broken mechanism. Answer: Path MTU discovery. Sender never learns to reduce packet size. Allow ICMPv6 type 2 with rate limit, and test with large packets after fix. Report shape: observation, evidence, impact with attacker position, cause, exact fix, and retest step. Keep scope words exact: Internet, site, VLAN, or link. Do not upgrade a local result into a global claim. Do not downgrade a global exposure into a local note. Precision is the skill clients pay for.

![chapter visual](images/nat64.png)

## Chapter: Cheat Sheet and Final Revision

### One page memory table

| Question | Answer |
| --- | --- |
| Address size | 128 bits, eight hex groups |
| Normal LAN | /64 |
| Global unicast | 2000::/3 |
| Unique local | fc00::/7, in practice fd00::/8 |
| Link local | fe80::/10, every interface, zone needed to use |
| Multicast | ff00::/8, no broadcast in IPv6 |
| All nodes | ff02::1 |
| All routers | ff02::2 |
| DHCPv6 servers | ff02::1:2, UDP 547, client 546 |
| Loopback | ::1 |
| Unspecified | :: |
| Documentation | 2001:db8::/32, 3fff::/20 |
| NAT64 well known | 64:ff9b::/96 |
| Base header | 40 bytes fixed, RFC 8200 |
| ND messages | RS 133, RA 134, NS 135, NA 136, Redirect 137 |
| SLAAC | RFC 4862, A flag |
| DHCPv6 | RFC 9915, replaced RFC 8415, M and O flags, no gateway option |
| Privacy | RFC 7217 stable opaque, RFC 8981 temporary |
| Address selection | RFC 6724, Happy Eyeballs RFC 8305 |
| First hop guards | RA guard, DHCPv6 guard, ND inspection, source guard |

### Final self test

Answer without looking. Then check against chapters. One, expand 2001:db8:1::10 to eight groups. Two, classify fd00::1, fe80::1, ff02::1, ::1. Three, split a /56 into /64 count. Four, build EUI-64 IID from MAC 00:11:22:33:44:55. Five, name ND types 133 to 137. Six, explain A, M, and O flags. Seven, decode 64:ff9b::cb00:7101. Eight, state why DHCPv6 does not give gateway. Nine, state two first hop guards and what each drops. Ten, state current DHCPv6 RFC and what it replaced.

Answers. One: 2001:0db8:0001:0000:0000:0000:0000:0010. Two: unique local, link local, multicast all nodes link scope, loopback. Three: 256 LANs. Four: split 001122 and 334455, insert fffe, flip 02 in 00 to 02, IID 0211:22ff:fe33:4455, clean 211:22ff:fe33:4455. Five: router solicitation, router advertisement, neighbor solicitation, neighbor advertisement, redirect. Six: A allows SLAAC from prefix, M says stateful DHCPv6 addresses available, O says other DHCPv6 configuration available. Seven: 203.0.113.1. Eight: no gateway option exists in DHCPv6, default router comes from RA or static config. Nine: RA guard drops router advertisements from host ports, DHCPv6 guard drops DHCPv6 server messages from host ports. Ten: RFC 9915, replaced RFC 8415 in January 2026.

### Closing words

IPv6 rewards clear thinking. Scope, prefix, flags, lifetimes, and attacker position decide almost every case. Learn to read an address at sight. Learn to trace SLAAC and DHCPv6 from capture. Learn to test both families with parity. Learn to prove first hop control without harming production. That set of skills will serve you in labs, in interviews, and in authorized client work. Keep your notes current, check RFC status before you quote, and write findings that a busy engineer can fix without guessing. That is the standard this book asks of you.

End of Part 2.


# IPv4 and IPv6 Complete for Penetration Testers

## Part 3: Pentester Practice, Labs, Findings, Reports and Drills

Author: Md Esrafil Hossen

Penetration Tester

This part turns address knowledge into daily pentester work. Earlier parts explained what IPv4 and IPv6 are. This part shows how to read a network like a tester, how to prove what you saw, how to write it in a report, and how to explain it to a client and to an interviewer. The language is simple on purpose. A pentester who cannot explain a finding in simple words does not yet fully understand the finding.

### How to use this part

Read one chapter, then do the small task at the end of that chapter in your own lab. Do not only read. Network skill grows when your eyes see real packets and your hands type real filters. Keep a notebook beside you. For every lab, write four lines: what you expected, what you saw, what it means, and what could go wrong if the same thing happened in a client network.

| Step | What you do | What you write down |
|---|---|---|
| 1 | Read the chapter | Three new words in your own words |
| 2 | Run the lab step | The exact command or filter you used |
| 3 | Look at the result | Source, destination, protocol and time |
| 4 | Explain the result | One simple sentence a client can understand |
| 5 | Repeat next day | What you remembered without looking |

### The safety rule for every page in this part

Only test systems you own or systems where you have clear written permission. A lab on your own computer is safe. A virtual machine you built is safe. A training network made for learning is safe. A company network is not safe to test just because you can reach it. Reachable does not mean allowed. Open does not mean allowed. Weak does not mean allowed.

Before any test, answer these five questions in writing.

| Question | Why it matters |
|---|---|
| Who gave permission? | You must know the owner or the authorised person |
| What addresses are in scope? | One wrong address can mean testing a stranger |
| What time window is allowed? | Tests can slow a busy network |
| What actions are not allowed? | Some tests can break old or fragile systems |
| Who do you call if something breaks? | Fast contact limits harm |

If you cannot answer all five, stop. Study in your lab instead. This rule protects clients, protects other people, and protects your career. A good pentester is trusted because of skill and because of discipline.

![chapter visual](images/wireshark.png)

## Chapter 1: Pentester Network Reading

### 1.1 What network reading means

Network reading means looking at addresses, routes, names and packets, and building a clear picture of how systems talk to each other. A normal user sees a website open. A pentester sees a chain: a device got an address, asked for a name, found a route, crossed a gateway, maybe crossed NAT, reached a server, and got an answer. Every link in that chain can be correct, weak, or wrong.

Think of a network like a city. An IP address is like a house number. A subnet is like a street or a district. A gateway is like the main gate out of the district. DNS is like a phone book that turns a name into a number. NAT is like a front desk that sends letters out with the building address and remembers who each reply belongs to. A firewall is like a guard who checks rules. A pentester walks the city with permission, reads the signs, and reports where a stranger could walk in, listen, or pretend to be someone else.

### 1.2 The five questions for every packet

When you see a packet in Wireshark, do not rush. Ask five questions in order.

| Question | Where to look | Example answer |
|---|---|---|
| Who sent it? | Source IP and source MAC | 192.168.10.25 sent it |
| Who should get it? | Destination IP and destination MAC | 192.168.10.1 should get it |
| What kind of talk is it? | Protocol and ports | DNS question on UDP port 53 |
| Is it local or remote? | Compare subnet and gateway | Remote, so it goes to the gateway first |
| Is the answer normal? | Next packets in the same flow | Yes, one answer came back fast |

These five questions stop many mistakes. For example, a packet to a public IP address still has the gateway MAC address as its Ethernet destination when the sender is on a local network. New students often say the packet goes directly to the server. It does not. At Layer 2 it goes to the next hop. At Layer 3 the final destination stays the server. Both facts are true at the same time, at different layers.

### 1.3 Reading an IPv4 address like a tester

An IPv4 address has 32 bits, written as four numbers from 0 to 255. The prefix length tells you which part is the network and which part is the host. In 192.168.10.25/24, the first 24 bits name the network 192.168.10.0, and the last 8 bits name the host. The broadcast address is 192.168.10.255. Usable host addresses run from 192.168.10.1 to 192.168.10.254 in a normal subnet.

A tester reads more than the number. Ask these questions.

1. Is it private or public? Private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Private addresses should not be routed on the public internet.
2. Is it loopback? 127.0.0.0/8 means the device talks to itself. Traffic to 127.0.0.1 never leaves the device.
3. Is it link local? 169.254.0.0/16 often means DHCP failed and the device gave itself an address. That is a clue, not a normal design.
4. Is it multicast? 224.0.0.0/4 sends to a group, not to one host.
5. Is it the network or broadcast address? A normal host should not use those as its own address in a classic subnet.
6. Does the gateway sit inside the same subnet? If not, routing may fail or a special design must explain it.

| Address seen | First thought | Next check |
|---|---|---|
| 10.20.30.40 | Private, large company range possible | Which subnet and gateway? |
| 172.16.5.9 | Private, inside 172.16.0.0/12 | Confirm it is not 172.32 or higher, which is public |
| 192.168.1.50 | Private, home or small office style | Is this inside a company that should use a planned range? |
| 169.254.10.20 | DHCP problem likely | Check DHCP server, relay and switch port |
| 127.0.0.1 | Loopback | Which local service is listening? |
| 8.8.8.8 style public address | Public destination | Is this approved DNS or unknown outside talk? |
| 224.0.0.251 | Multicast group | Which local service uses group talk? |

The 172 range causes many errors. Only 172.16.0.0 to 172.31.255.255 is private. 172.15.x.x and 172.32.x.x are public. A tester who calls every 172 address private will write a wrong report.

### 1.4 Reading an IPv6 address like a tester

An IPv6 address has 128 bits, written in hexadecimal groups separated by colons. A double colon means one run of zero groups was shortened. For example, 2001:db8:10::25 is short writing. The full form has eight groups. The prefix length still tells you the network part. A very common LAN size is /64, where the first 64 bits name the network and the last 64 bits name the interface.

A tester asks these questions.

1. Is it global unicast? Addresses starting with 2 or 3 in the first hex digit are normally global. 2001:db8::/32 is for documentation examples and should not appear as a real client production range.
2. Is it link local? fe80::/10 works only on the local link. Routers do not forward it. Many IPv6 services use it for neighbour talk and gateway talk.
3. Is it unique local? fc00::/7, often fd00::/8 in practice, is private style addressing for internal use.
4. Is it loopback? ::1 is the device itself.
5. Is it multicast? ff00::/8 is group talk. IPv6 has no broadcast. Multicast and neighbour discovery replace broadcast jobs.
6. Is it unspecified? :: means no address yet, often seen at the start of address setup.
7. How was it made? SLAAC, DHCPv6, static setting, or privacy temporary address each tell a different story.

| IPv6 address seen | Meaning | Tester note |
|---|---|---|
| fe80::1 | Link local, often a gateway | Normal on a LAN, never routed away |
| fd00:10::25 | Unique local private style | Check if design wanted private only or also global |
| 2001:db8:10::25 | Documentation example | Good for books and labs, not proof of real internet reach |
| ::1 | Loopback | Local service only |
| ff02::1 | All nodes multicast on link | Normal neighbour and router talk |
| ff02::1:ff00:25 | Solicited node multicast | Used to find a neighbour with less noise than broadcast |
| :: | Unspecified | Seen before an address is ready, for example in DAD checks |

One device often has several IPv6 addresses at the same time: one link local, one global stable, and maybe one or more temporary privacy addresses. This is normal. Do not report it as three devices until you check MAC addresses, neighbour cache and timing.

### 1.5 Subnets, gateways and routes

A subnet is a group of addresses that can talk directly at Layer 2 through a switch, without a router. If the destination is outside the subnet, the host sends the packet to its default gateway. The gateway is a router interface inside the host subnet.

Worked example. Host A is 192.168.10.25/24 with gateway 192.168.10.1. Host B is 192.168.10.60/24. Same network, so A asks ARP for the MAC of B and sends directly. Server C is 198.51.100.20. Different network, so A asks ARP for the MAC of the gateway 192.168.10.1, sends the frame to the gateway MAC, but keeps the IP destination as 198.51.100.20. The router then forwards the packet toward C, maybe after NAT.

A route table tells a device where to send packets for each network. The default route, written 0.0.0.0/0 for IPv4 and ::/0 for IPv6, means send it to the gateway when no better route matches. Longest prefix wins. A /24 route beats a /16 route for the same destination because it is more exact. A /32 host route beats both.

| Route | Meaning | When it wins |
|---|---|---|
| 192.168.10.0/24 direct | Local subnet | Destination inside 192.168.10.0/24 |
| 10.0.0.0/8 via 192.168.10.1 | Big private range through gateway | Destination in 10.x but no closer route |
| 10.20.30.0/24 via 192.168.10.254 | One exact subnet through another router | Beats 10.0.0.0/8 for 10.20.30.x |
| 0.0.0.0/0 via 192.168.10.1 | Default route | Nothing else matches |

Missing routes, wrong gateway, and two gateways with unclear rules are common causes of half working networks. A tester should record the route table before blaming a server.

### 1.6 DNS, DHCP, ARP and NDP in one picture

Four helper protocols make daily network life work. If one is weak, users feel pain and attackers may find a door.

| Helper | Job | IPv4 form | IPv6 form | Risk if abused |
|---|---|---|---|---|
| Address giving | Give host an address and options | DHCP | DHCPv6 or SLAAC | Rogue server gives wrong gateway or DNS |
| Name lookup | Turn name into address | DNS A record | DNS AAAA record | Fake answer sends user to wrong server |
| Neighbour finding | Find MAC for next hop | ARP | NDP with ICMPv6 | Fake reply diverts local traffic |
| Router finding | Learn gateway and prefix | DHCP option | Router Advertisement | Rogue router changes path or DNS |

![x](images/web-request.png)

The picture above shows the normal order for a web request. First the device needs an address. Then it needs a name answer. Then it needs the MAC of the next hop. Then TCP opens a connection. Then TLS protects the talk if HTTPS is used. Then HTTP asks for the page. A tester checks each step. If the page fails, find the first step that broke. Do not guess from the last step.

### 1.7 Ports and services

An IP address finds the device. A port finds the program on the device. TCP ports and UDP ports are separate spaces, so TCP 53 and UDP 53 are different doors, even when both are used by DNS in different cases.

| Port | Common service | Tester question |
|---|---|---|
| 22 TCP | SSH | Who may log in, and is password login allowed? |
| 23 TCP | Telnet | Why is clear text login still present? |
| 25 TCP | SMTP mail sending | Is it open relay or only for trusted systems? |
| 53 UDP and TCP | DNS | Does it answer strangers or only own users? |
| 67 and 68 UDP | DHCP | Is there more than one DHCP server? |
| 80 TCP | HTTP | Does it redirect to HTTPS? |
| 443 TCP | HTTPS | Is the certificate valid and for the right name? |
| 445 TCP | SMB file sharing | Should this be reachable from user networks? |
| 3389 TCP | Remote Desktop | Is it exposed too widely? |
| 546 and 547 UDP | DHCPv6 client and server | Is DHCPv6 planned or a surprise? |

An open port is not by itself a finding. A needed service with strong login, patching and limited reach can be fine. An unneeded service, a weak login, old software, or reach from the wrong network is where risk grows. Context turns a scan line into a finding.

### 1.8 Evidence habits from day one

Good evidence has time, source, destination, protocol, and a saved file or screenshot that another person can check. Write times with time zone. Save packet captures with clear names. Note the tool version when it matters. Keep raw output and your cleaned table both. Raw output proves. Cleaned table explains.

| Weak note | Strong evidence note |
|---|---|
| DNS looked bad | At 10:05 Asia time zone noted in report, host 192.168.10.25 asked 192.168.10.1 for example name, answer gave 198.51.100.20, capture file dns-check.pcapng packet 14 |
| Port open | TCP 445 open on 10.20.5.15 from test host 10.20.9.10, scan file and time saved, banner recorded |
| IPv6 present | Router Advertisement from fe80::1 on lab link gave prefix fd00:10::/64, capture packet 3, host formed address by SLAAC |

Chapter task: In your lab, write your own address, mask or prefix, gateway, DNS server, and route table in a table. Mark each address private, public, link local, loopback or multicast. Explain in five simple sentences how your device would reach a server in another subnet.

![chapter visual](images/private-ip.png)

## Chapter 2: Wireshark and tshark Filters for IPv4, IPv6, ARP, NDP, DHCP and NAT Evidence

![diagram](images/wireshark.png)


### 2.1 Capture filter and display filter are not the same

Wireshark has two filter kinds. A capture filter decides what is saved while capturing. It uses libpcap style, for example host 192.168.10.25 or port 53. A display filter decides what you see from saved packets. It uses Wireshark field names, for example ip.addr == 192.168.10.25 or dns. Mixing the two syntaxes is a common beginner error. If Wireshark rejects your filter, first ask which box you typed it in.

For pentest evidence, capture wide enough to prove context, then display narrow to read. If you capture only one port, you may lose the ARP, DNS or DHCP packets that explain the story. Storage is cheap compared with a missing proof packet. Still, on a busy link, a smart capture filter keeps files usable. Record which filter you used in your notes.

tshark is the command line form of Wireshark. It is useful on servers, in labs without a screen, and for repeatable evidence commands. A display filter in tshark goes after -Y. A capture filter goes after -f. Reading a saved file uses -r.

| Goal | Wireshark display filter | tshark idea |
|---|---|---|
| One IPv4 host | ip.addr == 192.168.10.25 | tshark -r file.pcapng -Y "ip.addr == 192.168.10.25" |
| One IPv6 host | ipv6.addr == fd00:10::25 | tshark -r file.pcapng -Y "ipv6.addr == fd00:10::25" |
| DNS only | dns | tshark -r file.pcapng -Y dns |
| ARP only | arp | tshark -r file.pcapng -Y arp |
| DHCPv4 | dhcp or bootp | tshark -r file.pcapng -Y dhcp |
| DHCPv6 | dhcpv6 | tshark -r file.pcapng -Y dhcpv6 |
| ICMPv6 neighbour talk | icmpv6 | tshark -r file.pcapng -Y icmpv6 |

Always quote filters in a shell so symbols like ==, && and || are not changed by the shell.

### 2.2 Core IPv4 filters

| Need | Display filter | Reading tip |
|---|---|---|
| Source is one host | ip.src == 192.168.10.25 | What did this host send? |
| Destination is one host | ip.dst == 192.168.10.25 | What was sent to this host? |
| Either direction | ip.addr == 192.168.10.25 | Full talk for one host |
| One subnet | ip.addr == 192.168.10.0/24 | All talk touching that subnet |
| Between two hosts | ip.addr == 192.168.10.25 && ip.addr == 192.168.10.1 | Talk pair only |
| Private source | ip.src == 10.0.0.0/8 or ip.src == 192.168.0.0/16 | Check internal talk leaving |
| Broadcast | ip.dst == 255.255.255.255 | DHCP start and old broadcast noise |
| Fragmented packets | ip.flags.mf == 1 or ip.frag_offset > 0 | Fragments need care in firewalls and reassembly |
| Low TTL | ip.ttl < 5 | Possible loops, traceroute, or crafted packets |
| TCP reset | tcp.flags.reset == 1 | Refused, closed, or middlebox reset |
| TCP SYN only | tcp.flags.syn == 1 && tcp.flags.ack == 0 | New connection tries and scans |
| Retransmission | tcp.analysis.retransmission | Loss, delay, or wrong path |

The word or and the symbol || both work in display filters. The word and and the symbol && both work. Pick one style per report so readers stay calm. Parentheses control order when you mix and with or.

### 2.3 Core IPv6 filters

| Need | Display filter | Reading tip |
|---|---|---|
| Either direction | ipv6.addr == fd00:10::25 | Full talk for one IPv6 address |
| Source prefix | ipv6.src == fd00:10::/64 | Who sent from this prefix? |
| Link local talk | ipv6.addr == fe80::/10 | Neighbour and router talk on link |
| Multicast | ipv6.dst == ff00::/8 | Group talk, normal in IPv6 |
| All nodes group | ipv6.dst == ff02::1 | Router Advertisements often go here |
| Router Advertisement | icmpv6.type == 134 | Learn prefix, gateway and flags |
| Router Solicitation | icmpv6.type == 133 | Host asks routers to speak |
| Neighbour Solicitation | icmpv6.type == 135 | Who has this address? |
| Neighbour Advertisement | icmpv6.type == 136 | I have this address, here is my MAC |
| Redirect | icmpv6.type == 137 | Router tells host a better next hop |
| Echo request | icmpv6.type == 128 | Ping6 request |
| Echo reply | icmpv6.type == 129 | Ping6 reply |
| Hop limit low | ipv6.hlim < 5 | Loops or special checks, note RA should be 255 |

Router Advertisements should arrive with hop limit 255. This helps hosts reject advertisements that came from far away, because a routed packet would have a lower hop limit. If you see an RA with a low hop limit on a lab link, ask why before you trust it.

### 2.4 ARP reading

ARP maps an IPv4 address to a MAC address on the local link. A request asks who has an address. A reply answers with a MAC. ARP has no strong proof of identity. That is why fake ARP replies can divert local traffic in an attack, and why switches may use Dynamic ARP Inspection where supported.

| Filter | Shows |
|---|---|
| arp.opcode == 1 | ARP requests |
| arp.opcode == 2 | ARP replies |
| arp.src.proto_ipv4 == 192.168.10.1 | Claims about gateway address |
| arp.dst.proto_ipv4 == 192.168.10.25 | Requests asking for one host |
| eth.addr == aa:bb:cc:dd:ee:ff | All frames for one MAC, replace with lab MAC |

Evidence table for ARP work should list time, sender IP, sender MAC, target IP, opcode, and whether the mapping later changed. One reply is normal. A gateway IP that flips between two MAC addresses again and again is not normal. It may be attack, failover, a virtual machine move, or a broken device. Your job is to prove which one, not to shout the scariest word first.

| Time | Sender IP | Sender MAC | Target IP | Type | Note |
|---|---|---|---|---|---|
| 09:01:02 | 192.168.10.25 | 02:00:00:00:10:25 | 192.168.10.1 | Request | Host seeks gateway |
| 09:01:02 | 192.168.10.1 | 02:00:00:00:10:01 | 192.168.10.25 | Reply | Gateway answers |
| 09:04:10 | 192.168.10.1 | 02:00:00:00:10:99 | 192.168.10.25 | Reply | New MAC claims gateway, investigate |

The MAC addresses in this book are example values for labs and reports. In a real report, copy exact values from your capture.

### 2.5 NDP reading

Neighbour Discovery Protocol does for IPv6 much of what ARP did for IPv4, and more. It uses ICMPv6. Neighbour Solicitation asks who has an address, often sent to a solicited node multicast group. Neighbour Advertisement answers. Router Solicitation asks routers to identify themselves. Router Advertisement gives prefix, default router, flags for DHCPv6, MTU and sometimes DNS options. Duplicate Address Detection checks that a new address is not already used.

| Message | Type | Normal source | Normal destination | What to record |
|---|---|---|---|---|
| Router Solicitation | 133 | Host link local or unspecified | ff02::2 all routers | Which host asked, and when |
| Router Advertisement | 134 | Router link local | ff02::1 or one host | Prefix, lifetime, flags, DNS option |
| Neighbour Solicitation | 135 | Host address or unspecified for DAD | Solicited node multicast or target | Target address being sought |
| Neighbour Advertisement | 136 | Owner of address | Asker or ff02::1 | Target address and MAC |
| Redirect | 137 | Router link local | Host | Better next hop claimed |

Flags in a Router Advertisement matter. The M flag says use DHCPv6 for addresses. The O flag says use DHCPv6 for other options such as DNS. If neither flag is set, SLAAC plus DNS from RA option may be the design. If flags and server behaviour disagree, hosts may get half a setup and users report strange faults.

### 2.6 DHCP and DHCPv6 reading

DHCPv4 uses four main steps often called DORA: Discover, Offer, Request, Acknowledge. The client starts with no address, broadcasts a Discover, a server Offers an address, the client Requests it, and the server Acknowledges with lease time and options such as gateway and DNS.

| Step | Direction | Key fields to record |
|---|---|---|
| Discover | Client broadcast | Client MAC, transaction ID, requested options |
| Offer | Server to client | Offered IP, server IP, lease, gateway, DNS |
| Request | Client broadcast | Chosen server and requested IP |
| Acknowledge | Server to client | Final IP, lease time, options |
| Release | Client to server | Address given back |
| Decline | Client to server | Address refused, possible conflict |

Filters: dhcp.option.dhcp == 1 for Discover in many Wireshark versions, and similar values for other message types. Field names can change a little between versions, so check the packet details pane and copy the field name from your own Wireshark when a filter fails. That habit saves time and avoids copying a wrong filter from memory.

DHCPv6 uses UDP port 547 on servers and relays, and 546 on clients. Messages include Solicit, Advertise, Request, Reply, Renew and Release. Hosts use multicast ff02::1:2 to reach DHCPv6 servers and relays on the link. Record DUID, IAID, offered address, prefix delegation if present, DNS servers, and lease lifetimes.

A rogue DHCP server is a serious finding because it can give a wrong gateway or wrong DNS and quietly move user traffic. Proof needs more than one Offer packet. Show the server IP and MAC, show that it is not in the approved server list, show a test client accepting its options in a lab or authorised test, and show the effect, such as DNS answers coming from the rogue address.

### 2.7 NAT evidence

Network Address Translation rewrites addresses, and often ports, as packets cross a boundary. A home or office router usually does many to one NAT, also called PAT or NAT overload. Many private hosts share one public address. The router keeps a table so replies return to the right inside host.

![x](images/nat-table.png)

Read the table from left to right. Inside local is the private host and port. Inside global is the public address and port seen outside. Outside global is the server address and port. Protocol and time complete the record. Without the port and time, NAT logs are hard to match to a user or device. With exact time, protocol, inside address and port, and outside address and port, matching becomes strong.

| Field | Example | Why it matters |
|---|---|---|
| Inside local | 192.168.10.25:51000 | Which internal host started the flow |
| Inside global | 198.51.100.5:62001 | What the server saw as source |
| Outside global | 203.0.113.20:443 | Server and service |
| Protocol | TCP | TCP and UDP ports are separate |
| Start time | 11:20:31 with time zone | Logs match by time |
| End time or timeout | 11:25:10 | Shows how long mapping lived |

Example public addresses in this book use documentation ranges such as 192.0.2.0/24, 198.51.100.0/24 and 203.0.113.0/24. They are safe for teaching. In client work, use exact observed addresses.

NAT evidence steps in a lab:

1. Start capture inside the lab network.
2. Start capture outside the NAT router if your lab allows it, or read the router NAT table.
3. Make one clear connection, for example open one HTTPS page from one lab host.
4. Record inside source IP and port before NAT.
5. Record outside source IP and port after NAT.
6. Record server IP and port, protocol, and exact time.
7. Match the reply flow back to the inside host.
8. Write one sentence: NAT changed source from X to Y so the server replied to Y and the router delivered it to X.

Common NAT mistakes in reports: calling NAT a firewall, saying private addresses are hidden so they are safe, forgetting that inbound port forwarding can expose a server, and logging only the public address without port and time. NAT can reduce direct inbound reach by default in many designs, but it is not a security policy by itself. Firewall rules still decide what may pass.

### 2.8 DNS evidence

DNS turns names into addresses and also carries other records. A records give IPv4. AAAA records give IPv6. CNAME points one name to another. MX points to mail servers. TXT carries text used for verification and mail policy.

| Filter | Shows |
|---|---|
| dns.flags.response == 0 | Questions |
| dns.flags.response == 1 | Answers |
| dns.qry.name contains "example" | Names with a word, replace example with lab name |
| dns.a | Answers with IPv4 records |
| dns.aaaa | Answers with IPv6 records |
| dns.flags.rcode != 0 | Errors such as name not found or server failure |

For each DNS check record: asking host, DNS server asked, name, record type, answer, TTL, and time. TTL tells how long the answer may be cached. A very low TTL can be normal for failover designs. A sudden change in answer for a known name needs checking against change records before you call it attack.

### 2.9 Building an evidence table from a capture

A capture file alone is not a report. Build a small table that a busy manager can read and a technical reader can verify.

| No | Time | Source | Destination | Protocol | What happened | Packet |
|---|---|---|---|---|---|---|
| 1 | 09:00:01 | 0.0.0.0 | 255.255.255.255 | DHCP Discover | Host asked for address | 1 |
| 2 | 09:00:01 | 192.168.10.1 | 192.168.10.25 | DHCP Offer | Server offered address and DNS | 2 |
| 3 | 09:00:03 | 192.168.10.25 | 192.168.10.1 | DNS question | Host asked for web server name | 5 |
| 4 | 09:00:03 | 192.168.10.1 | 192.168.10.25 | DNS answer | Name gave 198.51.100.20 | 6 |
| 5 | 09:00:03 | 192.168.10.25 | 198.51.100.20 | TCP SYN | Connection started via gateway MAC | 7 |

Add file name, capture point, filter used, and time zone under the table. Capture point matters. A capture on the host, on a switch mirror port, and on the router can show different packets. State where you stood when you watched.

### 2.10 tshark field extraction for repeatable proof

When you need the same fields many times, tshark can print them as columns. Example pattern:

tshark -r lab.pcapng -Y dns -T fields -e frame.number -e frame.time_epoch -e ip.src -e ip.dst -e dns.qry.name -e dns.a

For IPv6 neighbour talk:

tshark -r lab6.pcapng -Y icmpv6 -T fields -e frame.number -e ipv6.src -e ipv6.dst -e icmpv6.type

Field names must match your tshark version. Use tshark -G fields to search field names when unsure. Keep the exact command in your notes. Another tester should be able to run the same command on the same file and get the same lines.

Chapter task: Capture two minutes of your own lab traffic. Make one table with DHCP or SLAAC, one DNS question and answer, one ARP or NDP exchange, and one TCP connection. Write the filter you used for each row.

![chapter visual](images/nat.png)

## Chapter 3: Nmap Interpretation, Host Discovery and IPv6 Scan Limits

### 3.1 What Nmap can and cannot prove

Nmap sends probes and reads answers. It can suggest that a host is up, a port is open, closed or filtered, and a service banner looks like a known program. It cannot prove that a service is safe. It cannot prove that no other host exists. It cannot prove business need. A scan result is a starting point for checking, not the final finding.

Use Nmap only inside written scope. Even a light scan can wake old systems, fill logs, or trigger alarms. Agree timing, source address, target list, excluded systems, and stop conditions before you start. Keep the exact command, start time, end time, and output files.

### 3.2 Host discovery in IPv4

Host discovery asks which addresses answer. On a local IPv4 network, ARP discovery is fast and reliable because hosts must answer ARP to talk locally. Across routers, Nmap may use ICMP echo, TCP SYN to common ports, TCP ACK, UDP probes, or a mix, depending on options and privilege.

| Method | Good for | Limit |
|---|---|---|
| ARP scan on local link | Finding live IPv4 hosts on same subnet | Does not cross router |
| ICMP echo ping | Quick up check where allowed | Many firewalls drop it, host may still be up |
| TCP SYN to port 443 | Hosts that run web service | Misses hosts with no such service |
| TCP ACK probe | Seeing firewall behaviour | Answer does not mean port open |
| UDP probe | Some UDP services | Slow, many silent answers |
| No discovery, treat all as up | Small known target list | Slow on large empty ranges |

A host that does not answer discovery may still exist. It may drop ICMP, sit behind a firewall, sleep, or use an address you did not include. Write no answer to probes used, not does not exist, unless other evidence proves absence.

Example lab commands, for your own lab only:

nmap -sn 192.168.10.0/24

nmap -sn -PR 192.168.10.0/24

The first does host discovery without port scan. The second asks for ARP discovery where suitable. Read the output line by line. Note MAC address and vendor hint when shown, but do not trust vendor hint as identity proof. Virtual machines and privacy MAC settings can mislead.

### 3.3 Port states in plain words

| State | Meaning | Typical cause | Next step |
|---|---|---|---|
| open | A program accepted the probe | Service listening and reachable | Identify service, version, login and need |
| closed | Host answered but no program listens | Port not in use | Usually low risk, still note host is up |
| filtered | No clear answer, probe may be dropped | Firewall or packet loss | Check rules and path, do not claim service absent |
| unfiltered | ACK probe got answer, open or closed unknown | Firewall lets ACK through | Use SYN scan for clearer state |
| open or filtered | UDP silence or ICMP unreachable unclear | UDP service may not answer | Send proper service probe |
| closed or filtered | Idle scan style uncertainty | Special scan limits | Confirm with direct authorised check |

TCP SYN scan sends SYN. SYN ACK back suggests open. RST back suggests closed. No answer or ICMP unreachable suggests filtered. A full connect scan completes the TCP handshake and is easier to log. UDP scan is slower because many UDP services stay silent when they get a packet they do not like.

### 3.4 Service and version detection

With permission, service detection sends probes and reads banners. It helps you know whether port 80 is a web server, a printer page, a router page, or something else. Version output is a guess based on answers. A banner can be changed by an admin. A service can also lie. Confirm important versions by approved login, package list, vendor page, or safe service behaviour.

| Scan line | Weak report sentence | Stronger sentence |
|---|---|---|
| 22 open ssh | SSH is a vulnerability | SSH on 10.20.5.15 is reachable from user subnet 10.20.9.0/24, password login state and user list still need owner confirmation |
| 445 open microsoft-ds | File sharing hacked | SMB reachable from test host, share list not checked without credentials, owner should confirm need and access rules |
| 80 open http | Website insecure | HTTP answers and does not redirect to HTTPS in test at stated time, login page seen over HTTP, see evidence |

Do not run aggressive scripts on client systems without clear agreement. Some scripts send many probes or try logins. Default safe scripts still need scope and timing agreement. Read script help before use. A tool option you do not understand does not belong in a client test.

### 3.5 Timing, rate and fragile systems

Fast scans save time and can break weak systems, fill state tables, or look like attack to defenders who were not informed. Slow scans are kinder and can miss short lived hosts. Agree a rate. Start with a small target group. Watch for errors. Stop when the agreed stop condition appears.

| Setting idea | Effect | Caution |
|---|---|---|
| Lower timing template | Slower, gentler | Long run time |
| Higher timing template | Faster | More loss and more load |
| Limit max rate | Caps packets per second | Still needs target agreement |
| Exclude fragile hosts | Protects known weak systems | Record exclusions in report limits |
| Scan from agreed source | Defenders can recognise test | Do not change source without telling them |

Report limits honestly. If you scanned only TCP top ports, say so. If UDP was not scanned, say so. If IPv6 was out of scope, say so. A clear limit builds trust. A silent limit creates false safety.

### 3.6 IPv6 discovery is different

IPv6 subnets are huge. A /64 has about 18 quintillion addresses. You cannot scan every address like a small IPv4 /24. Brute force address scanning is not a plan. Good IPv6 discovery uses neighbour talk, router information, DNS, DHCPv6 logs, switch neighbour tables, and known address patterns from the design.

| Source | What it gives | Caution |
|---|---|---|
| Router Advertisement capture | Prefix, gateway, flags | One link only |
| Neighbour cache on router or host | Active neighbours and MACs | Only recent talk |
| DNS AAAA records | Named servers | Unnamed hosts missed |
| DHCPv6 lease list | Assigned addresses | SLAAC hosts may not appear |
| Switch MAC and neighbour tables | Ports and link local addresses | Needs admin access |
| Multicast ping to ff02::1 in lab | Answers from nodes on link | Some hosts ignore it, use only where allowed |
| Known static pattern | Servers often use low numbers like ::10 | Pattern is a hint, not proof of full list |

Nmap needs -6 for IPv6 targets. Example for your own lab host only:

nmap -6 -sn fd00:10::25

nmap -6 -sV fd00:10::25

Link local targets need a zone or interface name in many tools, for example fe80::1%eth0, because the same link local address can exist on many links. Record interface name in evidence. Without it, another tester cannot repeat your check.

IPv6 scan limits to state in reports:

1. Full /64 brute force was not done and is not practical.
2. Discovery used listed sources only.
3. Temporary privacy addresses may change, so a host seen today may use a new address later.
4. A host with only link local address may still talk on the local link and matter for local attack paths.
5. Firewall rules for IPv4 do not prove IPv6 rules are the same. Test both families where both are in scope.
6. If IPv6 is present but out of scope, report that as a limit and a risk note, because attackers do not respect scope papers.

### 3.7 Dual stack reading

Dual stack means a device uses IPv4 and IPv6 at the same time. Happy Eyeballs style behaviour tries both and uses the one that works fast. A service may be protected on IPv4 and open on IPv6, or the reverse. DNS may give A and AAAA answers that point to different systems during a change.

| Check | IPv4 result | IPv6 result | Meaning |
|---|---|---|---|
| Web port 443 | Open, valid certificate | Open, expired certificate | Users may see warnings or fail on IPv6 |
| SSH port 22 | Filtered from user net | Open from user net | IPv6 rule gap |
| DNS answer | Points to new server | Points to old server | Change half finished |
| Firewall log | Deny logged | No log seen | Logging gap for IPv6 |

Always ask: is IPv6 planned, or did it turn itself on? Many systems enable IPv6 by default. A network team may think they run IPv4 only while hosts quietly use link local IPv6 and accept Router Advertisements. That gap is a classic finding.

### 3.8 Reading scan output like an auditor

For each host, record address family, address, discovery method, open ports, service guess, evidence file, and owner question. Group hosts by role: servers, user devices, printers, network devices, unknown. Unknown devices deserve attention. A printer with open file sharing, a camera with default login page, or a test server forgotten for a year can matter more than a patched main server.

| Group | Ask |
|---|---|
| Servers | Is each open service needed, patched and logged? |
| User devices | Should they accept inbound connections from each other? |
| Printers and cameras | Default password changed, firmware current, network separated? |
| Network devices | Management only from admin network? |
| Unknown | Who owns it, why is it here, can it be removed? |

Chapter task: Scan only your lab subnet. Make a table of live hosts, open ports, service guess, and one owner question per host. Write scan limits in three lines: what you scanned, what you did not scan, and why.

![chapter visual](images/dhcp.png)

## Chapter 4: Authorised Labs Only, Step by Step

### 4.1 Build a safe lab

A safe lab is separate from real users and real data. Use virtual machines on your own computer with a host only or internal network. A Metasploitable style target is an old, weak virtual machine made for learning. It is useful because services answer and mistakes are visible. It is also dangerous if placed on a real network. Keep it isolated. Never bridge a weak lab target to a home or office network. Never put real passwords or real files in it.

Basic lab layout:

| Machine | Role | Example IPv4 | Example IPv6 |
|---|---|---|---|
| Tester VM | Your tools, Wireshark, Nmap | 192.168.56.10/24 | fd00:56::10/64 |
| Target VM | Weak training target | 192.168.56.20/24 | fd00:56::20/64 |
| Router VM or host NAT | Gateway and NAT practice | 192.168.56.1/24 | fd00:56::1/64 |
| Second client VM | Normal user behaviour | 192.168.56.30/24 | fd00:56::30/64 |

Snapshot virtual machines before changes. A snapshot lets you return to a clean state. Label snapshots with date and purpose. Turn lab machines off when not in use. Use strong passwords on your real computer. The lab is for learning defence and authorised testing skill. Skill without permission on real systems is not professional work.

Safety checklist before each lab:

1. Lab network is internal or host only, not bridged to real LAN.
2. Target is your own virtual machine.
3. No real data inside target.
4. Snapshot taken or target can be rebuilt.
5. Capture file name and date ready.
6. One clear learning goal written.

### 4.2 Lab 1: Address audit of your own machine

Goal: prove you can read your own setup.

Steps:

1. Show interfaces and addresses. On Linux, ip addr. On Windows, ipconfig /all.
2. Show routes. On Linux, ip route and ip -6 route. On Windows, route print.
3. Show neighbour table. On Linux, ip neigh. On Windows, arp -a and netsh interface ipv6 show neighbors.
4. Show DNS servers from system settings.
5. Fill the table below from real output.
6. Mark each address type.
7. Explain gateway and DNS in two sentences each.

| Item | Your value | Type or role | Proof command |
|---|---|---|---|
| IPv4 address and prefix |  | Private or public |  |
| IPv4 gateway |  | Router inside subnet |  |
| DNS server IPv4 |  | Name lookup |  |
| IPv6 link local |  | Local link only |  |
| IPv6 global or unique local |  | Routed or private style |  |
| IPv6 gateway |  | Often link local |  |
| MAC address |  | Layer 2 identity on link |  |

Common surprises: a second IPv6 address you did not know, a DNS server from VPN, a gateway that is not .1, a route through a tunnel, or a 169.254 address on an unused interface. Each surprise is a lesson. Write why it exists or mark it unknown and investigate.

### 4.3 Lab 2: Subnet design on paper, then in VMs

Goal: design before you configure.

A fictional small office needs 50 user devices, 10 servers, 20 printers and cameras, and a guest network for 100 short term devices. Design IPv4 with room to grow. One clean answer uses 10.20.0.0/16 as the big private block and carves /24 subnets for each group. A /24 gives 254 usable addresses, enough for each group here with growth. Guest gets its own subnet so firewall rules can block guest to server talk.

| Group | Subnet | Gateway | Usable range | Rule idea |
|---|---|---|---|---|
| Users | 10.20.10.0/24 | 10.20.10.1 | 10.20.10.2 to 10.20.10.254 | May reach servers on needed ports |
| Servers | 10.20.20.0/24 | 10.20.20.1 | 10.20.20.2 to 10.20.20.254 | Only needed services open |
| Printers and cameras | 10.20.30.0/24 | 10.20.30.1 | 10.20.30.2 to 10.20.30.254 | Users may print, cameras may not start talk to users |
| Guests | 10.20.40.0/24 | 10.20.40.1 | 10.20.40.2 to 10.20.40.254 | Internet only, no internal reach |
| Management | 10.20.50.0/24 | 10.20.50.1 | 10.20.50.2 to 10.20.50.254 | Admin devices only |

Now design IPv6 beside it. Use unique local fd00:20::/48 for the site in a lab, then /64 per group. In real life, global addresses from an ISP or provider independent block would be planned with the provider. The pattern lesson stays the same: one /64 per LAN segment is normal and keeps SLAAC simple.

| Group | IPv6 prefix | Gateway style | Note |
|---|---|---|---|
| Users | fd00:20:10::/64 | fe80::1 on router link | SLAAC or DHCPv6 by policy |
| Servers | fd00:20:20::/64 | fe80::1 on router link | Static addresses for servers |
| Devices | fd00:20:30::/64 | fe80::1 on router link | Limit inbound rules |
| Guests | fd00:20:40::/64 | fe80::1 on router link | Internet only if global added |
| Management | fd00:20:50::/64 | fe80::1 on router link | Admin only |

Then build two subnets in virtual machines and prove talk works through the router and fails where rules block it. Paper design plus packet proof is strong learning.

### 4.4 Lab 3: Capture analysis, one web request

Goal: follow one request from name to page.

Steps:

1. Start Wireshark on tester VM lab interface.
2. Clear DNS cache if your lab system allows it, so you see a fresh question.
3. Open one HTTP page on your lab target, for example its home page by name if you set a lab DNS entry, or by address if not.
4. Stop capture after page loads.
5. Filter dns and record question and answer. If you used an address directly, note that no DNS was needed.
6. Filter arp or icmpv6 and record neighbour finding for gateway or target.
7. Filter tcp.port == 80 and follow the TCP stream.
8. Find SYN, SYN ACK, ACK, HTTP GET, and server answer.
9. Build evidence table with packet numbers.
10. Repeat with HTTPS if target offers it. Note that page content is encrypted, but addresses, ports, timing and certificate details may still be visible in handshake metadata.

Questions to answer in writing: Who was the Layer 2 destination of the first TCP packet? Who was the Layer 3 destination? Why are they different when target is in another subnet? What port did the client choose? How do you know the server accepted?

### 4.5 Lab 4: DHCP and SLAAC observation

Goal: see how hosts get addresses.

DHCPv4 steps in lab: start capture, release and renew address on a lab client, filter dhcp, record DORA steps, options, lease time, gateway and DNS. Change one option on lab DHCP server, renew again, and prove client received the change. Restore original setting.

SLAAC steps in lab: use a router VM that sends Router Advertisements for fd00:56::/64. Capture icmpv6.type == 134. Record prefix, lifetime, flags, and DNS option if present. On client, list IPv6 addresses before and after. Record link local address, new global or unique local address, and default route. Send a Router Solicitation by reconnecting interface in lab and capture the reply.

Safety note: rogue DHCP and rogue RA tests belong only in isolated labs or in client tests with explicit written agreement, tight time window, and a rollback plan. A rogue server test on a production LAN can break many users fast. In most client reports, proving that protection features are off by configuration review is safer than breaking the network to prove it.

### 4.6 Lab 5: NAT log correlation

Goal: match inside flow to outside flow.

Steps:

1. Place tester VM behind lab router NAT. Place a simple server VM outside NAT, or use router logs if outside capture is hard.
2. Note exact time and time zone.
3. From inside host, open one connection to outside server on a known port.
4. Capture inside. Record inside source IP and port, destination IP and port, protocol, time.
5. Capture outside or read NAT table. Record translated source IP and port.
6. Match reply packets.
7. Close connection. Watch how long NAT entry stays.
8. Repeat with UDP DNS question. Note UDP mapping timeout may differ from TCP.
9. Write correlation table.

| Time | Inside source | Translated source | Destination | Protocol | Match proof |
|---|---|---|---|---|---|
|  | 192.168.56.10:51000 | 198.51.100.5:62001 | 203.0.113.20:443 | TCP | Same destination and timing, reply returns |

Then answer: If an outside server log shows only public address, port and time, what extra records do you need to name the inside device? Answer in your notebook: NAT log with mapping and time, DHCP lease log for that time, and maybe switch or wireless log to tie address to device. Time sync matters. If clocks differ by ten minutes, matching becomes weak. NTP is evidence infrastructure, not a luxury.

### 4.7 Lab 6: IPv6 discovery in a lab

Goal: find IPv6 hosts without brute force.

Steps:

1. List your own IPv6 addresses and routes.
2. Capture for one minute with filter icmpv6. Record RA prefix and gateway link local.
3. Read neighbour cache after pinging known lab hosts by name or address.
4. If lab policy allows, ping all nodes multicast ff02::1 from tester VM and record replies. Some systems ignore it. Silence is not proof of absence.
5. Query DNS for AAAA records of lab server names.
6. Read DHCPv6 leases if DHCPv6 is used.
7. Build host list with source of discovery for each host.
8. Scan one known lab IPv6 host with nmap -6 and compare open ports with IPv4 scan of same host.
9. Write limits: which hosts could exist but stay hidden from your methods?

| Host | IPv6 address | Found by | MAC if known | Services checked |
|---|---|---|---|---|
| Tester | fd00:56::10 | Own interface |  | Not scanned |
| Target | fd00:56::20 | DNS AAAA and neighbour cache |  | TCP scan with -6 |
| Gateway | fe80::1 | Router Advertisement |  | Management reach checked |

### 4.8 Lab 7: Firewall rule proof

Goal: prove a rule works for both address families.

Design rule: guests may not reach servers. Test from guest VM to server IPv4 on port 443. Expect block. Test from guest VM to server IPv6 on port 443. Expect block. Test from user VM to server on port 443. Expect allow. Test from user VM to server on port 22. Expect block unless admin. Record source, destination, port, family, result, time, and log line if available.

| From | To | Port | Family | Expected | Seen | Log proof |
|---|---|---|---|---|---|---|
| Guest | Server | 443 | IPv4 | Block |  |  |
| Guest | Server | 443 | IPv6 | Block |  |  |
| User | Server | 443 | IPv4 | Allow |  |  |
| User | Server | 443 | IPv6 | Allow |  |  |
| User | Server | 22 | IPv4 | Block |  |  |
| User | Server | 22 | IPv6 | Block |  |  |

A rule that works in IPv4 and fails in IPv6 is not a small detail. It is an open side door with a locked front door.

### 4.9 Lab 8: Broken network diagnosis

Goal: find first broken step.

Create one fault at a time in lab, then diagnose: wrong gateway, wrong mask, DNS server down, duplicate IP address, cable or interface down in VM settings, firewall block, expired DHCP lease, RA prefix changed. For each fault, write symptom, first test, result, fix, and proof after fix.

Diagnosis order that saves time:

1. Link up? Interface state and cable or virtual switch.
2. Address correct? IP, prefix, gateway, DNS.
3. Neighbour found? ARP or NDP for gateway.
4. Gateway answers? Ping gateway, while remembering ping may be blocked by policy.
5. Route correct? Route table and traceroute style check where allowed.
6. Name resolves? DNS question and answer.
7. Port answers? TCP connection test to service.
8. Application works? Login, page, certificate, error message.

Do not jump to step 8 when step 2 is broken. Most network pain lives in early steps.

Chapter task: Complete Lab 1 and Lab 3. Save captures with clear names. Write a one page lab report using the evidence table style from Chapter 2.

![chapter visual](images/ipv6-address.png)

## Chapter 5: Common Misconfigurations and Findings

### 5.1 How to judge a misconfiguration

A misconfiguration is a setting that does not match need or safe practice. Judge it by reach, impact, and ease of abuse. Who can reach it? What can they do if they abuse it? How hard is abuse? What data or service is at risk? Is there logging? A weak setting on an isolated lab box is a lesson. The same setting reachable from guest WiFi or internet is a finding.

Severity words must match evidence. Do not call every open port critical. Do not call a real internet exposed admin page low because no attack was seen during the test. Absence of attack in a short test proves very little.

### 5.2 Finding catalogue

| No | Misconfiguration | Why it matters | Proof to collect | Fix direction |
|---|---|---|---|---|
| 1 | IPv6 enabled but not managed | Hosts get addresses and rules may be missing | RA capture, host IPv6 list, rule review | Manage IPv6 fully or disable by policy where truly not needed |
| 2 | Rogue RA possible, no RA Guard | Fake router can change gateway or DNS | Switch config review, lab proof | RA Guard, port security, monitoring |
| 3 | Rogue DHCP possible, no DHCP snooping | Fake server gives wrong gateway or DNS | Switch config, approved server list | DHCP snooping, trusted ports only |
| 4 | ARP spoofing possible, no Dynamic ARP Inspection | Local traffic diversion | Switch features review, lab proof | DAI with DHCP snooping bindings |
| 5 | Guest network can reach servers | Visitor device reaches internal systems | Test from guest to server both families | Firewall deny guest to internal |
| 6 | Flat network, all devices together | One weak device can attack all | Subnet map, reach tests | Segment users, servers, devices, guests, management |
| 7 | Management ports open to user network | SSH, RDP or device pages reachable widely | Scan from user subnet, login page proof | Management network and jump host |
| 8 | Telnet or HTTP admin still used | Passwords and data in clear text | Capture in lab or service proof, no real password capture needed | SSH and HTTPS, disable clear text |
| 9 | Default password on printer or camera | Easy login to device | Vendor default check only with permission, or config review | Change password, unique per device |
| 10 | SMB reachable from wrong networks | File sharing attack surface | Port reach, share policy review | Limit to needed servers and users |
| 11 | DNS answers strangers on internet | Open resolver abuse and amplification risk | Query from outside with permission | Limit recursion to own users |
| 12 | Zone transfer allowed to strangers | Full name list leaks internal style names | AXFR test with permission | Restrict transfer to secondary servers |
| 13 | Internal names in public DNS | Helps attacker map systems | Public record list | Split DNS, remove internal records |
| 14 | NAT port forward forgotten | Old server exposed to internet | Router forward table, outside scan with permission | Remove forward, use VPN or reverse proxy with auth |
| 15 | Firewall rule any to any | No real filtering | Rule export review | Least privilege rules with logging |
| 16 | IPv4 rules strong, IPv6 rules weak | Side door open | Dual stack reach tests | Same policy both families |
| 17 | DHCP pool overlaps static addresses | Duplicate IP and random outages | Pool list vs static list | Reserve static range outside pool |
| 18 | Duplicate IP address in use | Two hosts fight for one address | ARP flips, logs, capture | Fix assignment, monitor conflicts |
| 19 | Wrong subnet mask | Host treats remote as local or local as remote | Interface config vs design | Correct mask, DHCP option fix |
| 20 | Gateway in wrong subnet | No route out or strange path | Route table, gateway ping, capture | Correct gateway or design special route |
| 21 | DNS server is unknown outside address | Name answers may be controlled by stranger | DHCP options, host config | Approved DNS only, block rogue DNS where policy says |
| 22 | No NTP or clocks far apart | Log matching fails | Time check on devices | NTP from trusted source, monitor drift |
| 23 | Logs missing for IPv6 or NAT | Incident cannot be traced | Log sample review | Log both families, NAT port and time |
| 24 | Old TLS or expired certificate | Users warned, trust broken, possible downgrade | Certificate details, service test | Renew, modern TLS settings |
| 25 | Broadcast and multicast noise excessive | Performance and information leak | Capture statistics | Fix chatty device, segment network |
| 26 | Link local management exposed | Local attacker reaches device page | Reach test from user link | ACL management to admin hosts |
| 27 | Unique local IPv6 routed to internet by mistake | Private style traffic leaks or fails | Route review, outside check | Filter fc00::/7 at border |
| 28 | Private IPv4 routed or leaked in DNS | Internal map leak | Public DNS and route review | Border filters, split DNS |
| 29 | VPN split tunnel unclear | Traffic path differs from policy | Route table while VPN on | Clear policy, test both families |
| 30 | Test server forgotten online | Unpatched system with old data | Owner search, patch state | Remove or bring under management |

### 5.3 Deep look: unmanaged IPv6

Many offices plan IPv4 carefully and forget IPv6. Host operating systems still enable IPv6. A router may send Router Advertisements by default. Hosts form addresses. DNS may return AAAA answers. Firewall rules written only for IPv4 may not match IPv6 traffic in the same way, depending on product and rule design. The result is a second network living inside the first, with no owner.

Proof plan: capture RA on user link with permission, list IPv6 addresses on a sample host, test reach from guest or user network to server IPv6 management port, review firewall IPv6 policy, and ask network owner for IPv6 design document. If no design exists, that is part of finding.

Fix plan: decide. Either adopt IPv6 properly with addressing plan, RA control, DHCPv6 or SLAAC policy, DNS, firewall parity, logging and monitoring, or disable IPv6 by central policy where business truly does not need it and vendor guidance supports disabling. Half on and half managed is the worst state.

### 5.4 Deep look: flat network

In a flat network, user laptops, servers, printers, cameras and guests share one subnet. Any device can try to talk to any other device. A compromised laptop can scan servers. A camera with weak firmware sits beside finance server. Broadcast noise reaches everyone.

Segmentation does not need to be complex to help. Separate at least users, servers, guest, devices such as printers and cameras, and management. Put firewall or router ACL rules between segments. Allow only needed flows: users to server app port, users to printer print port, admin to management ports, guests to internet only. Log denies. Review rules every few months.

### 5.5 Deep look: DNS weaknesses

DNS is trusted by almost every application. Weak DNS control means weak control of where users go. Check who may query recursive DNS, who may transfer zones, whether internal names leak, whether DNS servers are patched, whether responses are validated where DNSSEC is expected, and whether DHCP gives only approved DNS servers.

A tester should not poison a client DNS cache as a casual proof. That can harm users. Configuration review, safe query tests, and lab demonstration usually prove the point with less risk. If active proof is agreed, use a test name and test client, tight window, and rollback plan.

### 5.6 Deep look: NAT and port forwarding

NAT tables and port forwards age badly. A forward made for a one week project may stay for years. The server behind it may be unpatched or replaced by another device that inherits the address. Outside scan with permission plus router config review finds these. For each forward record outside port, inside address and port, owner, business need, last review date, and authentication in front of service.

Fix choices: remove forward, restrict source addresses, put service behind VPN, use reverse proxy with strong login and TLS, or move service to managed cloud with proper controls. The right choice depends on need. Keeping a forward because nobody remembers why it exists is not a need.

### 5.7 Risk rating in simple words

| Rating | Plain meaning | Example |
|---|---|---|
| Critical | Easy abuse, severe impact, urgent fix | Internet exposed admin with default password |
| High | Serious abuse path or sensitive reach | Guest network reaches server management |
| Medium | Real weakness, some limits on abuse | Internal HTTP admin on user network |
| Low | Small weakness or hardening gap | Missing log detail, minor info leak |
| Info | Observation, no direct risk proven | IPv6 present and managed, note for asset list |

Rating must consider reach. Same weak printer page is low on isolated device network with strong password, medium on user network, high if forwarded to internet. Write reach in the finding title or first line so rating makes sense.

Chapter task: Pick five rows from the catalogue. For each, write proof you would collect in a lab and proof you would avoid on production because it could cause harm.

![chapter visual](images/ipv6-slaac.png)

## Chapter 6: Report Language Templates

### 6.1 Report shape that readers trust

A good finding has title, severity, affected systems, evidence, impact, recommendation, and references or test limits. Title should name weakness and reach. Example: Guest network can reach server management ports over IPv6. That title tells manager and engineer what is wrong before they read details.

Use past tense for what you did, present tense for current risk, and clear action verbs for fixes. Avoid drama words. Avoid blaming people. State facts, then meaning.

### 6.2 Template: one finding

Title: [Weakness] on [system or network] reachable from [source network]

Severity: [Critical, High, Medium, Low or Info] because [reach plus impact in one line].

Affected: [addresses, host names, address family, ports, time window].

Evidence: On [date and time with time zone], from test host [address] on [network], I tested [target address and port] using [method]. Result was [open, answer, page, packet]. Evidence file is [file name], packet or line [number]. Screenshot shows [what reader should see].

Impact: A person or malware on [source network] could [specific action], which may lead to [data, service or trust impact]. This was [proven in lab, proven on test host, or inferred from configuration] and was not used to access real data.

Recommendation: [First fix step]. Then [second step]. Owner should confirm [business need] and retest from [source network] for both IPv4 and IPv6. Close finding only after retest evidence shows [expected block or safe service].

Limits: [What was not tested and why].

### 6.3 Ready sentences you may adapt

Copy the pattern, not blind words. Change every bracket to your evidence.

1. The service is reachable, but reach alone is not the finding. The finding is reach from a network that has no business need.
2. IPv4 rules block this path. IPv6 rules do not. The side door is open while the front door is locked.
3. No real user data was accessed during this test. Proof used a test host and a safe check.
4. The address belongs to documentation range in this example. In the client report, exact observed addresses are listed in the evidence table.
5. The host did not answer the probes used. This does not prove the host does not exist.
6. The banner suggests version X. Version should be confirmed from asset records before patch decisions.
7. NAT hides inside addresses from outside view, but NAT alone is not a firewall policy.
8. Logs do not record translated port, so matching an outside complaint to an inside device will be weak.
9. Clocks differed by about N minutes between systems, so time matching in this report allows that gap.
10. Retest should cover both address families, because the first test showed different results for IPv4 and IPv6.

### 6.4 Executive summary template

We tested [scope] between [dates] from [test positions]. The network has [strength one] and [strength two]. The main risks are [risk one], [risk two] and [risk three]. The most urgent fix is [fix] because [reach and impact]. No [real data access, service outage, password guessing] was done. Limits were [limits]. After fixes, retest should focus on [retest list].

Keep executive summary short. Managers need decision, risk and cost direction. Engineers need evidence later in report. Do not hide a high risk in soft words. Do not inflate a low risk to look busy.

### 6.5 Recommendation writing

A recommendation should be doable. Name owner type, action, and proof of done.

| Weak recommendation | Strong recommendation |
|---|---|
| Improve firewall | Add deny rule guest subnet to server subnet for both families, log denies, retest from guest test host, attach log and scan result |
| Fix IPv6 | Decide IPv6 policy, document prefix plan, enable RA Guard on access switches, align firewall rules, monitor RA sources |
| Update DNS | Restrict recursion to internal subnets, restrict zone transfer to secondary servers, remove internal records from public zone, retest from outside |
| Secure printer | Change default password, move printer to device subnet, allow print port from users only, block printer initiated talk to users |

Add priority and effort hint when you know it: quick win, planned change, or project. Do not promise exact cost or time for client systems you do not manage. Say owner should estimate after change review.

### 6.6 Words to avoid and words to use

| Avoid | Why | Use instead |
|---|---|---|
| Hacked | Claims success you may not have proven | Reached, answered, accepted login on test account |
| Secure | Absolute claim | No weakness found in tested scope |
| Insecure | Vague | Reachable from guest network without login |
| Just a printer | Hides pivot risk | Device on flat network with management page |
| Obviously | Insults reader | Evidence shows |
| All hosts | Rarely proven | Hosts listed in table, discovery limits stated |
| No IPv6 | Often false | No managed IPv6 design found, link local present |

Chapter task: Write one finding from your lab using the template. Read it aloud. If a non technical friend cannot say what is wrong and what to fix, rewrite first three lines.

![chapter visual](images/ipv6-transition.png)

## Chapter 7: Client Explanation

### 7.1 Explain like a trusted guide

Clients do not need a lecture on every header field. They need to know what you found, why it matters to their work, what fix comes first, and how they will know it is fixed. Use city, building and front desk analogies carefully. Analogy helps start understanding, then return to exact facts.

| Technical idea | Simple explanation | Exact follow up |
|---|---|---|
| Subnet | One district of the city | 10.20.10.0/24 for users |
| Gateway | Main gate out of district | 10.20.10.1 router interface |
| NAT | Front desk sends letters with building address | Public address and port mapping table |
| Firewall rule | Guard instruction list | Deny guest to server, allow user to app port |
| DNS | Phone book for names | A and AAAA answers recorded |
| ARP or NDP | Asking who lives at a house number on this street | MAC mapping evidence |
| IPv6 unmanaged | Second road system built but no guards assigned | RA seen, rules missing |
| Port | Door number for a program | TCP 443 for HTTPS |

### 7.2 Three minute client talk

Minute one, scope and strength: We checked user, guest and server networks for both IPv4 and IPv6. Basic internet access and name lookup worked. Server patching process looks active based on versions you confirmed.

Minute two, main risk: Guest devices can reach server management over IPv6, even though IPv4 blocks it. That means a visitor laptop or malware on guest WiFi has a path that should not exist. We proved reach to login page only. We did not log in or touch data.

Minute three, fix and proof: Add matching IPv6 deny rules, turn on RA Guard, and log denies. Then we retest from guest network for both families. Finding closes when retest shows block and logs show deny.

This talk respects time and still carries evidence. Offer detail after. Some clients want packet tables. Some want cost and downtime. Ask what decision they must make, then give detail that supports that decision.

### 7.3 Answer hard client questions

Question: Are we hacked? Answer: This test found a path that could be abused. It did not prove past attack. To check past attack, review logs for stated period, look for unknown logins, and preserve evidence before changes erase it.

Question: Can we just turn IPv6 off? Answer: Maybe, if no service needs it and vendor guidance supports it. Safer long term is usually to manage IPv6 properly, because modern systems and services expect it. Short term, central policy plus monitoring is better than each user changing settings alone.

Question: NAT protects us, right? Answer: NAT changes addresses and can reduce direct inbound reach in many setups. It does not decide who should reach management pages inside the network, and port forwards can expose services. Firewall rules and segmentation still matter.

Question: Why did our scanner miss this? Answer: Scanner may have checked IPv4 only, or from server network instead of guest network, or top ports only. Test position changes result. That is why scope and source network are written in report.

Question: How fast must we fix? Answer: Fix internet exposed and guest reachable management first. Plan segmentation as project. Quick rule change may be hours including change approval, but owner must judge downtime risk.

### 7.4 Cost and effort honesty

Do not invent price. Separate tool cost, staff time, downtime, and retest. Many fixes are configuration: rules, passwords, DNS restrictions, logging. Segmentation may need switch and firewall work, testing, and user communication. IPv6 adoption may need provider prefix, router changes, and training.

Give options when real options exist: quick containment, proper fix, long term design. Example: today block guest to server IPv6, this month enable RA Guard and DHCP snooping, this quarter segment devices and management. Client chooses with eyes open.

Chapter task: Explain NAT, subnet and unmanaged IPv6 to a friend in two minutes each without reading. Note where friend got lost. Rewrite that part in simpler words.

![chapter visual](images/address-types.png)

## Chapter 8: Interview Questions and Answers

Use these answers as a base, then say them in your own words. Interviewers trust clear simple answers with example and limit. If you do not know, say what you know, what you would check, and how you would prove it. Do not invent experience. A honest method answer beats a false expert claim.

### Q1. What is the difference between IPv4 and IPv6 address size?

IPv4 uses 32 bits and about 4.3 billion addresses. IPv6 uses 128 bits and a vastly larger space. The bigger space removes address shortage as a design pressure, but it does not remove the need for firewall rules, logging, segmentation or careful planning.

### Q2. What does /24 mean in 192.168.10.25/24?

It means the first 24 bits name the network. The network is 192.168.10.0, broadcast is 192.168.10.255, and normal usable hosts are .1 to .254. The last 8 bits identify the host inside that subnet.

### Q3. How many usable hosts are in a /26?

A /26 leaves 6 host bits, so total addresses are 64. In a normal subnet, subtract network and broadcast, giving 62 usable host addresses. Block size is 64, so subnets start at multiples of 64 in the last octet.

### Q4. Why is 172.32.1.1 not private?

Private 172 space is only 172.16.0.0/12, which covers 172.16 to 172.31 in the second octet. 172.32 is outside that range, so it is public address space. Calling every 172 address private is a common report error.

### Q5. What is a default gateway?

It is the router interface inside the host subnet that receives packets for other networks. The host sends remote packets to the gateway MAC address at Layer 2, while keeping the final server as IP destination at Layer 3.

### Q6. What happens when destination is in same subnet?

The host finds the destination MAC directly with ARP for IPv4 or NDP for IPv6, then sends the frame straight through the switch. No router is needed because both hosts share the same local network.

### Q7. What is ARP and why is it weak?

ARP maps IPv4 address to MAC address on a local link. It has no strong identity proof, so a fake reply can claim to be the gateway. Switch features such as Dynamic ARP Inspection help where supported.

### Q8. What replaces ARP in IPv6?

Neighbour Discovery Protocol using ICMPv6. Neighbour Solicitation asks who has an address, Neighbour Advertisement answers with MAC information, and multicast groups reduce noise compared with broadcast.

### Q9. What is a Router Advertisement?

It is an ICMPv6 type 134 message from a router. It can give prefix, default router, lifetime, flags for DHCPv6, MTU and DNS options. Hosts use it for SLAAC and gateway learning.

### Q10. What is SLAAC?

Stateless Address Autoconfiguration lets a host build its own IPv6 address from a router prefix plus an interface identifier. It is stateless because the router does not keep a lease for each host like DHCP does.

### Q11. What is DHCP DORA?

Discover, Offer, Request and Acknowledge. Client broadcasts Discover, server Offers address and options, client Requests the chosen offer, and server Acknowledges lease, gateway, DNS and other options.

### Q12. What is a rogue DHCP server risk?

A fake server can give wrong gateway or DNS, moving user traffic through attacker control or to fake name answers. DHCP snooping with trusted ports and approved server list reduces this risk.

### Q13. What is NAT?

Network Address Translation rewrites source or destination address, and often port, at a boundary. Many private hosts can share one public address. The router keeps a table so replies return to the right inside host.

### Q14. Is NAT a firewall?

No. NAT changes addresses and may reduce direct inbound reach in some designs, but it does not express a full security policy. Firewall rules, segmentation, authentication and patching are still required.

### Q15. What is port forwarding risk?

A forward exposes an inside service to outside reach. Forgotten forwards can expose old or unpatched systems. Each forward needs owner, business need, authentication, source limits where possible, and regular review.

### Q16. What is DNS A and AAAA?

A record gives IPv4 address for a name. AAAA record gives IPv6 address. A dual stack host may receive both and choose the path that works, so both answers must be correct and protected.

### Q17. What is link local IPv6?

fe80::/10 addresses work only on the local link and are not routed. They are normal for neighbour talk and often for gateway address. A link local target in tools often needs interface zone name.

### Q18. What is unique local IPv6?

fc00::/7, often fd00::/8 in practice, is private style IPv6 for internal use. It should not be routed on the public internet. Border filters should stop leaks.

### Q19. What is IPv6 multicast?

ff00::/8 sends to a group. IPv6 has no broadcast. Groups such as ff02::1 all nodes and ff02::2 all routers support neighbour and router discovery on a link.

### Q20. Why can one host have many IPv6 addresses?

It may have link local, global stable, unique local and temporary privacy addresses at the same time. This is normal. Check MAC, neighbour cache and timing before counting devices.

### Q21. What is duplicate address detection?

Before using a new IPv6 address, a host checks that no neighbour already uses it, using Neighbour Solicitation from unspecified address. If another host answers, the address is duplicate and should not be used.

### Q22. What does TTL or hop limit do?

It limits how many routers a packet may cross. Each router reduces it by one. When it reaches zero, packet is dropped. This stops routing loops from living forever.

### Q23. What is MTU?

Maximum Transmission Unit is the largest packet size a link can carry without fragmentation at that layer. Wrong MTU can cause some sites or VPN traffic to hang while small packets work.

### Q24. What is PMTUD problem?

Path MTU Discovery needs ICMP messages to learn smaller path size. If ICMP is blocked badly, large packets may vanish and connections stall. IPv6 routers do not fragment forwarded packets, so PMTUD matters greatly.

### Q25. TCP versus UDP in one answer?

TCP is connection based, reliable and ordered, used for web, SSH and mail. UDP is simpler and faster with no delivery promise, used for DNS questions, DHCP, voice and streaming where application handles loss.

### Q26. What is a TCP SYN scan?

Nmap sends SYN. SYN ACK suggests open, RST suggests closed, and silence or ICMP unreachable suggests filtered. It is a probe result, not proof that service is safe or unsafe by itself.

### Q27. What does filtered port mean?

No clear answer reached the scanner, often because firewall drops probes. Filtered does not prove no service exists. It proves the probe path did not get a clear open or closed answer.

### Q28. Why is UDP scanning slow and unclear?

Many UDP services stay silent to wrong packets. Silence can mean open or filtered. Proper service probes help, but timeouts make UDP scans slower than TCP scans.

### Q29. Why is IPv6 scanning hard?

A /64 subnet is too large for brute force address scanning. Discovery uses RA capture, neighbour cache, DNS AAAA, DHCPv6 leases, switch tables and known patterns. Report those limits clearly.

### Q30. What is dual stack risk?

Device uses IPv4 and IPv6 together. Rules may protect one family and miss the other. Test both families from same source network before saying a path is blocked.

### Q31. What is a flat network?

Users, servers, guests and devices share one subnet with wide reach. One weak device can attack many others. Segmentation into user, server, guest, device and management networks reduces blast radius.

### Q32. What is segmentation?

Splitting network into zones and allowing only needed flows between them. Example: guests to internet only, users to app port, admins to management. Rules should cover IPv4 and IPv6.

### Q33. What is DHCP snooping?

Switch feature that trusts DHCP server messages only on trusted ports and builds binding table of address, MAC, port and lease. It helps stop rogue DHCP and supports ARP inspection.

### Q34. What is RA Guard?

Switch feature that blocks Router Advertisements from ports that should not send them. It helps stop rogue router attacks where fake RA changes gateway, prefix or DNS.

### Q35. What is Dynamic ARP Inspection?

Switch checks ARP messages against DHCP snooping bindings and drops fake mappings. It reduces ARP spoofing on local network when designed and tested carefully.

### Q36. What evidence should a finding include?

Time with time zone, source host and network, target address family and port, method, result, capture or scan file, packet or line number, impact, fix and retest condition.

### Q37. How do you explain unmanaged IPv6 to a client?

Say a second road system is active but guards were not assigned. Hosts get IPv6 addresses, while rules and logs were built for IPv4 only. Fix is manage IPv6 fully or disable by policy.

### Q38. What is an open resolver?

DNS server that answers recursive questions from strangers. It can be abused for amplification and hides attacker queries. Recursion should be limited to own users.

### Q39. What is zone transfer risk?

AXFR can give full DNS zone list to unauthorised requester, revealing host names and addresses. Restrict transfers to secondary servers and monitor attempts.

### Q40. What is split DNS?

Internal users get internal answers, public users get public answers for same or related names. It stops internal addresses and names leaking in public DNS while keeping internal access working.

### Q41. How do you find live hosts on local IPv4 subnet?

With permission, ARP discovery is reliable on same link because hosts answer ARP to communicate. Record IP, MAC, time and method. Across routers, use agreed ICMP or TCP probes and state limits.

### Q42. What if ping fails but port answers?

Host is up and service reachable, but ICMP echo is blocked or ignored. Ping failure alone never proves host is down. Report each probe result separately.

### Q43. What is longest prefix match?

Router chooses most exact route that matches destination. A /24 beats /16, and /32 host route beats both. Default route /0 is used only when nothing better matches.

### Q44. What is a host route?

IPv4 /32 or IPv6 /128 route for one exact address. It is useful for special paths, VPN and troubleshooting, but many host routes can make design hard to read.

### Q45. What is CGNAT?

Carrier Grade NAT shares public IPv4 addresses among many customers, often using 100.64.0.0/10 shared address space. It can break inbound access and makes log matching need port and exact time.

### Q46. What is 100.64.0.0/10?

Shared address space for carrier grade NAT, from 100.64.0.0 to 100.127.255.255. It is not normal private LAN range and not public internet space for end hosts.

### Q47. What is loopback used for?

127.0.0.1 and ::1 talk to same device. Local services may listen only on loopback for safety. If a service should be private, loopback binding plus reverse proxy can help.

### Q48. What does 169.254 address suggest?

Link local IPv4 self assignment, often after DHCP failure. Check DHCP server, relay, switch port, VLAN and cable. It is a clue of fault, not a planned company subnet.

### Q49. How do you read a NAT log?

Match protocol, inside local address and port, translated public address and port, destination address and port, and start and end time with time zone. Port and time are essential for shared public address.

### Q50. Why does NTP matter in security?

Logs from firewall, NAT, DHCP, server and switch must share accurate time. If clocks drift, matching user to flow becomes weak and incident timeline may be wrong.

### Q51. What is VLAN role in segmentation?

VLAN separates Layer 2 broadcast domains on switches. Router or firewall controls talk between VLANs. VLAN alone without rules is separation of traffic, not full security policy.

### Q52. What is a trunk port risk?

Trunk carries many VLANs. If an access port is wrongly set as trunk or allowed VLANs are too wide, a device may reach networks it should not. Review switch port settings.

### Q53. What is port security?

Switch control limiting which or how many MAC addresses may use a port. It can reduce rogue device plug in risk, but needs process for moves and replacements.

### Q54. What is 802.1X?

Port based network access control. Device or user proves identity before full network access. It helps stop unknown devices, but design must handle printers, phones and guests.

### Q55. How do you test guest isolation?

From guest test host, try server, user and management addresses on needed ports for IPv4 and IPv6. Expect block. Also test internet allowed path. Record logs and results.

### Q56. What is a jump host?

Hardened admin system used as single path to management network. Admins log in there with strong authentication, then reach devices. It reduces direct management exposure.

### Q57. Why change default passwords?

Default credentials are public knowledge. Printers, cameras and routers with defaults can be taken over easily. Use unique strong passwords and store them in approved vault.

### Q58. What is banner grabbing limit?

Banner suggests service and version, but admin can change banner and service can lie. Confirm important version from asset record, package list or approved login.

### Q59. When is open port not a finding?

When service is needed, patched, authenticated, logged and reachable only from approved networks. Context decides. Open port line alone is observation, not full finding.

### Q60. How do you rate severity?

Consider reach, ease of abuse, impact, data sensitivity, logging and compensating controls. Internet or guest reach raises severity. Isolated lab weakness is lower than production exposure.

### Q61. What do you do before scanning client network?

Confirm written scope, target list, exclusions, source address, time window, rate, stop condition, contact person and evidence handling. Start small and watch for problems.

### Q62. What do you do if scan causes problem?

Stop scan, contact agreed person, preserve logs and times, help identify affected system, and do not restart until owner agrees. Honesty and speed protect trust.

### Q63. How do you prove firewall rule works?

Test allowed flow succeeds, denied flow fails, both address families checked, logs show deny, and rule export matches design. One ping test is not enough proof.

### Q64. What is ICMP role in IPv6?

ICMPv6 is essential for neighbour discovery, router discovery, error messages and PMTUD. Blocking all ICMPv6 breaks IPv6. Filter carefully by type and source instead.

### Q65. Which ICMPv6 types matter most?

133 Router Solicitation, 134 Router Advertisement, 135 Neighbour Solicitation, 136 Neighbour Advertisement, 137 Redirect, plus error types such as Packet Too Big type 2.

### Q66. What is solicited node multicast?

Group address formed from target IPv6 address, used for neighbour solicitation. It limits question to hosts likely to care, instead of waking every node like broadcast.

### Q67. How is IPv6 interface identifier formed?

Methods include SLAAC with modified EUI-64 in older designs, stable privacy method, DHCPv6 assignment, static setting and temporary privacy addresses. Method affects tracking and asset records.

### Q68. What are temporary IPv6 addresses?

Short lived privacy addresses used for outbound talk so stable address is less exposed. They are normal, but asset tracking must use logs and neighbour data with time.

### Q69. What is prefix delegation?

Router receives a prefix, often from ISP by DHCPv6 PD, and assigns /64 subnets to LANs. It lets site design scale without manual address giving for each network.

### Q70. What is DNS64 and NAT64?

Transition tools that help IPv6 only hosts reach IPv4 services. DNS64 creates synthetic AAAA answers, NAT64 translates traffic. They need careful logging and testing because path is translated.

### Q71. What is 6to4 or Teredo risk today?

Old transition tunnels can bypass intended path and firewall view if enabled without plan. Modern design usually prefers native dual stack or controlled translation. Disable unused tunnels by policy.

### Q72. How do you audit address plan?

Compare design document, DHCP pools, static list, DNS records, router interfaces and live discovery. Look for overlaps, duplicates, unknown subnets, expired ranges and undocumented forwards.

### Q73. What is IPAM?

IP Address Management system or disciplined register tracking subnets, assignments, owners and purpose. Good IPAM stops overlap, duplicate use and forgotten systems.

### Q74. How do you explain subnetting to a junior?

Prefix tells network size. More prefix bits means smaller network and more subnets. Host bits decide addresses per subnet. Always calculate network, broadcast or range, usable hosts and gateway place.

### Q75. What is VLSM?

Variable Length Subnet Masking uses different subnet sizes for different needs. Big user network gets larger block, point to point link gets tiny block. It saves addresses and keeps design tidy.

### Q76. What size for point to point IPv4 link?

Traditionally /30 gives two usable addresses. /31 can be used on true point to point links where both ends support it, per RFC 3021. Confirm device support before design.

### Q77. Why /64 for IPv6 LAN?

SLAAC expects /64 for normal LAN autoconfiguration. Smaller prefixes can break SLAAC and some features. Use /64 per segment unless special design with DHCPv6 only is fully understood.

### Q78. What is anycast?

Same address announced from many places, routing sends user to nearest instance. DNS root and large services use it. Troubleshooting must identify which instance answered.

### Q79. What is your first step in network incident?

Preserve evidence and confirm scope: what changed, who is affected, exact times, addresses and logs. Do not reboot everything first, because that can erase proof and widen outage.

### Q80. How do you keep learning as pentester?

Lab weekly, capture packets, read RFC summaries, practise calculations, write findings, and explain topics aloud. Skill grows by proof and repetition, not by collecting tool names.

Interview practice method: answer one question aloud in under one minute. Then answer again with one lab example. Then answer a third time with one limit or risk. This three layer method shows knowledge, practice and judgement.

![chapter visual](images/subnetting.png)

## Chapter 9: Calculation Drill Bank, 100 Questions with Answers

Do each group without calculator first, then check answers. Write network, broadcast or range, usable count and method. Speed comes after accuracy. In interview and client work, one wrong subnet can send tests to wrong systems, so slow correct work is professional work.

### Group A: IPv4 subnet identity, Questions 1 to 20

**1. Host 192.168.10.25/24. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.10.0/24. Broadcast or last address 192.168.10.255. Total addresses 256. Usable hosts 254. Range 192.168.10.1 to 192.168.10.254. Method: keep first 24 bits as network, set host bits to zero for network and to one for broadcast.

**2. Host 192.168.10.130/25. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.10.128/25. Broadcast or last address 192.168.10.255. Total addresses 128. Usable hosts 126. Range 192.168.10.129 to 192.168.10.254. Method: keep first 25 bits as network, set host bits to zero for network and to one for broadcast.

**3. Host 10.20.30.40/16. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.20.0.0/16. Broadcast or last address 10.20.255.255. Total addresses 65536. Usable hosts 65534. Range 10.20.0.1 to 10.20.255.254. Method: keep first 16 bits as network, set host bits to zero for network and to one for broadcast.

**4. Host 172.16.5.200/26. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 172.16.5.192/26. Broadcast or last address 172.16.5.255. Total addresses 64. Usable hosts 62. Range 172.16.5.193 to 172.16.5.254. Method: keep first 26 bits as network, set host bits to zero for network and to one for broadcast.

**5. Host 192.168.1.77/27. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.1.64/27. Broadcast or last address 192.168.1.95. Total addresses 32. Usable hosts 30. Range 192.168.1.65 to 192.168.1.94. Method: keep first 27 bits as network, set host bits to zero for network and to one for broadcast.

**6. Host 10.0.5.9/30. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.0.5.8/30. Broadcast or last address 10.0.5.11. Total addresses 4. Usable hosts 2. Range 10.0.5.9 to 10.0.5.10. Method: keep first 30 bits as network, set host bits to zero for network and to one for broadcast.

**7. Host 172.31.250.10/20. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 172.31.240.0/20. Broadcast or last address 172.31.255.255. Total addresses 4096. Usable hosts 4094. Range 172.31.240.1 to 172.31.255.254. Method: keep first 20 bits as network, set host bits to zero for network and to one for broadcast.

**8. Host 192.168.50.200/28. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.50.192/28. Broadcast or last address 192.168.50.207. Total addresses 16. Usable hosts 14. Range 192.168.50.193 to 192.168.50.206. Method: keep first 28 bits as network, set host bits to zero for network and to one for broadcast.

**9. Host 10.10.10.10/8. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.0.0.0/8. Broadcast or last address 10.255.255.255. Total addresses 16777216. Usable hosts 16777214. Range 10.0.0.1 to 10.255.255.254. Method: keep first 8 bits as network, set host bits to zero for network and to one for broadcast.

**10. Host 192.168.100.55/29. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.100.48/29. Broadcast or last address 192.168.100.55. Total addresses 8. Usable hosts 6. Range 192.168.100.49 to 192.168.100.54. Method: keep first 29 bits as network, set host bits to zero for network and to one for broadcast.

**11. Host 172.20.8.33/22. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 172.20.8.0/22. Broadcast or last address 172.20.11.255. Total addresses 1024. Usable hosts 1022. Range 172.20.8.1 to 172.20.11.254. Method: keep first 22 bits as network, set host bits to zero for network and to one for broadcast.

**12. Host 10.5.6.7/31. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.5.6.6/31. Broadcast or last address 10.5.6.7. Total addresses 2. Usable hosts 2. Range 10.5.6.6 to 10.5.6.7 on a true point to point link. Method: keep first 31 bits as network, set host bits to zero for network and to one for broadcast.

**13. Host 192.168.0.1/32. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.0.1/32. Broadcast or last address 192.168.0.1. Total addresses 1. Usable hosts 1. Range 192.168.0.1 only, a host route. Method: keep first 32 bits as network, set host bits to zero for network and to one for broadcast.

**14. Host 10.1.2.3/23. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.1.2.0/23. Broadcast or last address 10.1.3.255. Total addresses 512. Usable hosts 510. Range 10.1.2.1 to 10.1.3.254. Method: keep first 23 bits as network, set host bits to zero for network and to one for broadcast.

**15. Host 172.16.0.100/18. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 172.16.0.0/18. Broadcast or last address 172.16.63.255. Total addresses 16384. Usable hosts 16382. Range 172.16.0.1 to 172.16.63.254. Method: keep first 18 bits as network, set host bits to zero for network and to one for broadcast.

**16. Host 192.168.7.190/26. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.7.128/26. Broadcast or last address 192.168.7.191. Total addresses 64. Usable hosts 62. Range 192.168.7.129 to 192.168.7.190. Method: keep first 26 bits as network, set host bits to zero for network and to one for broadcast.

**17. Host 10.99.88.77/12. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.96.0.0/12. Broadcast or last address 10.111.255.255. Total addresses 1048576. Usable hosts 1048574. Range 10.96.0.1 to 10.111.255.254. Method: keep first 12 bits as network, set host bits to zero for network and to one for broadcast.

**18. Host 192.168.200.9/24. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 192.168.200.0/24. Broadcast or last address 192.168.200.255. Total addresses 256. Usable hosts 254. Range 192.168.200.1 to 192.168.200.254. Method: keep first 24 bits as network, set host bits to zero for network and to one for broadcast.

**19. Host 172.25.13.14/27. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 172.25.13.0/27. Broadcast or last address 172.25.13.31. Total addresses 32. Usable hosts 30. Range 172.25.13.1 to 172.25.13.30. Method: keep first 27 bits as network, set host bits to zero for network and to one for broadcast.

**20. Host 10.3.3.200/25. Find network address, broadcast or last address, usable host count and usable range.**

Answer: Network 10.3.3.128/25. Broadcast or last address 10.3.3.255. Total addresses 128. Usable hosts 126. Range 10.3.3.129 to 10.3.3.254. Method: keep first 25 bits as network, set host bits to zero for network and to one for broadcast.

### Group B: Prefix size and subnet count, Questions 21 to 40

**21. A subnet must hold at least 2 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /30. Host bits are 2. Total addresses are 4. Usable hosts are 2, which is the smallest normal subnet size that meets 2. A longer prefix would give too few hosts.

**22. A subnet must hold at least 6 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /29. Host bits are 3. Total addresses are 8. Usable hosts are 6, which is the smallest normal subnet size that meets 6. A longer prefix would give too few hosts.

**23. A subnet must hold at least 14 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /28. Host bits are 4. Total addresses are 16. Usable hosts are 14, which is the smallest normal subnet size that meets 14. A longer prefix would give too few hosts.

**24. A subnet must hold at least 30 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /27. Host bits are 5. Total addresses are 32. Usable hosts are 30, which is the smallest normal subnet size that meets 30. A longer prefix would give too few hosts.

**25. A subnet must hold at least 50 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /26. Host bits are 6. Total addresses are 64. Usable hosts are 62, which is the smallest normal subnet size that meets 50. A longer prefix would give too few hosts.

**26. A subnet must hold at least 62 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /26. Host bits are 6. Total addresses are 64. Usable hosts are 62, which is the smallest normal subnet size that meets 62. A longer prefix would give too few hosts.

**27. A subnet must hold at least 100 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /25. Host bits are 7. Total addresses are 128. Usable hosts are 126, which is the smallest normal subnet size that meets 100. A longer prefix would give too few hosts.

**28. A subnet must hold at least 126 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /25. Host bits are 7. Total addresses are 128. Usable hosts are 126, which is the smallest normal subnet size that meets 126. A longer prefix would give too few hosts.

**29. A subnet must hold at least 200 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /24. Host bits are 8. Total addresses are 256. Usable hosts are 254, which is the smallest normal subnet size that meets 200. A longer prefix would give too few hosts.

**30. A subnet must hold at least 254 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /24. Host bits are 8. Total addresses are 256. Usable hosts are 254, which is the smallest normal subnet size that meets 254. A longer prefix would give too few hosts.

**31. A subnet must hold at least 500 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /23. Host bits are 9. Total addresses are 512. Usable hosts are 510, which is the smallest normal subnet size that meets 500. A longer prefix would give too few hosts.

**32. A subnet must hold at least 1000 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /22. Host bits are 10. Total addresses are 1024. Usable hosts are 1022, which is the smallest normal subnet size that meets 1000. A longer prefix would give too few hosts.

**33. A subnet must hold at least 2000 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /21. Host bits are 11. Total addresses are 2048. Usable hosts are 2046, which is the smallest normal subnet size that meets 2000. A longer prefix would give too few hosts.

**34. A subnet must hold at least 5000 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /19. Host bits are 13. Total addresses are 8192. Usable hosts are 8190, which is the smallest normal subnet size that meets 5000. A longer prefix would give too few hosts.

**35. A subnet must hold at least 10000 usable hosts. What is the longest IPv4 prefix that fits, and how many usable hosts does it give?**

Answer: Use /18. Host bits are 14. Total addresses are 16384. Usable hosts are 16382, which is the smallest normal subnet size that meets 10000. A longer prefix would give too few hosts.

**36. How many /24 subnets fit inside 10.20.0.0/16?**

Answer: Borrow 8 bits, from /16 to /24. Subnet count is 2 to the power 8, which is 256 subnets. Each /24 has 254 usable hosts in normal design.

**37. How many /26 subnets fit inside 192.168.10.0/24? List network addresses.**

Answer: Borrow 2 bits, so 4 subnets. Networks are 192.168.10.0/26, 192.168.10.64/26, 192.168.10.128/26 and 192.168.10.192/26. Each gives 62 usable hosts.

**38. A /20 network is split into /24 subnets. How many subnets and usable hosts each?**

Answer: Borrow 4 bits, so 16 subnets. Each /24 gives 254 usable hosts. Total usable across subnets is 16 times 254, which is 4064, less than one big /20 because each subnet loses network and broadcast.

**39. What mask matches /27 and what is block size?**

Answer: Mask is 255.255.255.224. Host bits are 5, block size is 32. Subnets in last octet start at 0, 32, 64, 96, 128, 160, 192 and 224. Usable hosts per subnet are 30.

**40. Two hosts are 192.168.10.10/25 and 192.168.10.140/25. Same subnet or not?**

Answer: Not same. First is in 192.168.10.0/25, range .1 to .126. Second is in 192.168.10.128/25, range .129 to .254. They need a router or gateway path to talk, unless mask is wrong.

### Group C: IPv6 prefix and address form, Questions 41 to 60

**41. How many /64 LAN subnets fit inside a /48 site prefix?**

Answer: Borrow 16 bits, from /48 to /64. Count is 2 to the power 16, which is 65536 LAN subnets. This is why IPv6 design gives one /64 per segment without fear.

**42. How many /64 subnets fit inside a /56 prefix from an ISP?**

Answer: Borrow 8 bits. Count is 256 subnets of /64. That is enough for many home and small office segment designs.

**43. Expand 2001:db8:10::25 to full form.**

Answer: 2001:0db8:0010:0000:0000:0000:0000:0025. Double colon replaced four zero groups. Leading zeros in each group may be dropped in normal short writing.

**44. Shorten fd00:0000:0000:0010:0000:0000:0000:0025 correctly.**

Answer: fd00:0:0:10::25 is valid short form. You may use double colon only once. Do not shorten a single zero group with double colon in best practice writing.

**45. Is fe80::1 global, link local or multicast?**

Answer: Link local. fe80::/10 stays on local link and is not routed. It is often used as gateway address seen in Router Advertisements.

**46. Is ff02::1 unicast or multicast, and what group is it?**

Answer: Multicast. ff02::1 is all nodes on the local link. Router Advertisements are often sent there so every host can learn prefix and gateway.

**47. Is fd00:20:10::5 private style or public?**

Answer: Unique local private style, inside fc00::/7. It is for internal use and should not be routed on public internet. Border filters should block leaks.

**48. Host uses fd00:10::25/64. What is network prefix and interface identifier part?**

Answer: First 64 bits are network fd00:10:0:0::/64 in expanded view, commonly written fd00:10::/64. Last 64 bits hold interface identifier, here ending in 25.

**49. How many addresses are in one IPv6 /64?**

Answer: 2 to the power 64, about 18.4 quintillion addresses. Brute force scanning a full /64 is not practical, so discovery must use neighbour, DNS, DHCPv6 and switch sources.

**50. A site has fd00:20::/48. Give /64 prefixes for users, servers and guests using third group 10, 20 and 40 in hex style plan.**

Answer: Users fd00:20:10::/64, servers fd00:20:20::/64, guests fd00:20:40::/64. Pattern is clear, growth room is large, and firewall rules can match prefix per zone.

**51. What prefix length is loopback ::1 normally treated as?**

Answer: /128, one exact host address. It means the device itself and traffic does not leave the device.

**52. Solicited node multicast for target ending in ff3a style: what prefix pattern is used?**

Answer: Pattern is ff02::1:ff00:0/104 plus last 24 bits of target address. Example target ending 12:3456 gives ff02::1:ff12:3456 style group. Exact copying from capture matters.

**53. Router Advertisement gives prefix fd00:30::/64 with lifetime. Host forms address by SLAAC. What else must host learn for internet style routing?**

Answer: Default router, usually router link local address, plus DNS server from RA option or DHCPv6, plus route ::/0 through that router. Address alone is not full setup.

**54. M flag set and O flag set in RA. What should host do?**

Answer: Use DHCPv6 for address and for other options such as DNS. If DHCPv6 server is missing, host may get link local only or incomplete setup, which is a design fault to report.

**55. Neither M nor O flag set, RA has DNS option. What design is this?**

Answer: SLAAC for address and gateway, DNS learned from Router Advertisement option. This can be valid if planned, monitored and protected by RA Guard.

**56. How many bits in IPv6 address and in each hex digit?**

Answer: 128 bits total. Each hex digit is 4 bits. Each group of four hex digits is 16 bits. Eight groups make 128 bits.

**57. Write documentation prefix for IPv6 examples and why use it.**

Answer: 2001:db8::/32 is for documentation. Use it in books and labs so examples do not point to real systems. In client evidence, use exact observed addresses.

**58. Is 2001:db8::1 proof of public internet server?**

Answer: No. It is documentation space. Seeing it in production capture suggests lab traffic, example config copied to real system, or test setup. Investigate before reporting exposure.

**59. Gateway is fe80::1 and host is fd00:10::25/64. Is gateway inside host /64 prefix?**

Answer: Not by global prefix, but IPv6 default router is normally link local on same link. Host reaches fe80::1 through interface, often written with zone name in tools.

**60. Split fd00:40::/62 into /64 subnets. How many and which?**

Answer: Borrow 2 bits, so 4 subnets: fd00:40::/64, fd00:40:0:1::/64, fd00:40:0:2::/64 and fd00:40:0:3::/64 in clear expanded pattern. Each LAN still gets full /64.

### Group D: NAT, DHCP, ARP, NDP, DNS and ports, Questions 61 to 80

**61. DHCP pool 192.168.10.100 to 192.168.10.199. How many addresses in pool?**

Answer: 199 minus 100 plus 1 equals 100 addresses. Static servers should sit outside this pool or use reservations, to avoid duplicate assignment.

**62. Lease time is 86400 seconds. How many hours and days?**

Answer: 86400 divided by 3600 equals 24 hours, which is one day. Clients usually try renew at half lease, about 12 hours, depending on implementation.

**63. NAT public address has ports 1024 to 65535 for one protocol to one destination style limit. Roughly how many mappings maximum?**

Answer: 65535 minus 1024 plus 1 equals 64512 ports. Real limits vary by router, destination, timeout and implementation. Port exhaustion is possible with many users and long timeouts.

**64. Inside host 192.168.10.25:51000 talks to server 203.0.113.20:443 through NAT public 198.51.100.5:62001. What source does server see?**

Answer: Server sees 198.51.100.5:62001. Reply goes to that public address and port. Router table maps it back to 192.168.10.25:51000.

**65. TTL starts 64 and arrives 61. How many router hops likely crossed, if no rewriting?**

Answer: 64 minus 61 equals 3 hops. TTL is reduced by each router. Starting TTL varies by system, so compare with known start value before claiming hop count.

**66. Packet capture shows ARP request broadcast. What destination MAC is used?**

Answer: ff:ff:ff:ff:ff:ff, Ethernet broadcast. Every device on local link receives frame, only owner of target IPv4 address should reply with its MAC.

**67. Neighbour Solicitation is sent to solicited node multicast. Why not broadcast?**

Answer: IPv6 has no broadcast. Multicast group limits waking hosts and is more efficient. Only hosts in that group process the question deeply.

**68. DNS TTL is 300 seconds. How long may resolver cache answer?**

Answer: 300 seconds equals 5 minutes. After that, resolver should ask again. Low TTL helps fast change but increases query load.

**69. TCP client chooses source port 51000 to server port 443. Which port identifies web service?**

Answer: Destination port 443 identifies HTTPS service on server. Source port 51000 identifies this client flow so replies return to right program socket.

**70. UDP DNS question from port 53000 to port 53. Reply source and destination ports should be what?**

Answer: Reply source port 53, destination port 53000. Ports swap direction. NAT and firewall state use this flow pattern to allow reply.

**71. DHCP Discover source IP is 0.0.0.0 and destination 255.255.255.255. Why?**

Answer: Client has no address yet and does not know server. It broadcasts request. Offer and later steps give address, gateway, DNS and lease.

**72. DHCPv6 client uses UDP port 546 and server port 547. Client sends to which multicast group?**

Answer: ff02::1:2, all DHCPv6 servers and relays on link. Source is usually link local address. Relay can forward to server on another subnet.

**73. RA hop limit is 255. Why does that help security?**

Answer: Host can check RA came from local link, because routed packet would have lower hop limit. It does not stop rogue RA from same link, so RA Guard still matters.

**74. ICMPv6 type 134, 135 and 136 mean what?**

Answer: 134 Router Advertisement, 135 Neighbour Solicitation, 136 Neighbour Advertisement. Record these types in capture evidence with source, destination and target address.

**75. Firewall allows user subnet to server TCP 443 but blocks TCP 22. User can open website but not SSH. Is that expected?**

Answer: Yes, if policy is app access only. Port based rules separate services on same server. Management should come from admin network or jump host.

**76. NAT timeout for UDP is 30 seconds in a lab router. DNS reply arrives after 45 seconds. What may happen?**

Answer: Mapping may be gone, reply may be dropped or not matched to inside host. Short timeout can break slow services. Record timeout in NAT evidence.

**77. Two inside hosts use same destination server and port. Can NAT give both same public source port at same time for same protocol and destination?**

Answer: Normally no, mapping must stay unique enough to match replies. Router chooses different public ports, for example 62001 and 62002, for the two inside hosts.

**78. ARP table shows gateway IP with two MAC addresses flipping. Name three possible causes.**

Answer: ARP spoofing attack, gateway failover or virtual machine move, duplicate IP or broken device. Prove with capture timing, switch logs and owner change records.

**79. DNS answer gives A record but no AAAA for a server that should support IPv6. What user effect may occur?**

Answer: Dual stack clients use IPv4 path only for that name. IPv6 service may exist but stay unused, or change is half finished. Check authoritative zone and server readiness.

**80. Capture shows many TCP retransmissions to one server. Name three network causes to check.**

Answer: Packet loss, wrong MTU or PMTUD failure, congested link, routing loop or asymmetric path, server overload. Check capture point, interface errors and path before blaming application.

### Group E: Mixed design and pentester judgement, Questions 81 to 100

**81. Office needs users 120, servers 20, guests 80, devices 40. Design IPv4 /24 plan inside 10.30.0.0/16.**

Answer: Users 10.30.10.0/24, servers 10.30.20.0/24, guests 10.30.30.0/24, devices 10.30.40.0/24. Each /24 gives 254 usable hosts, growth room exists, firewall rules separate zones.

**82. Same office IPv6 plan with fd00:30::/48. Give four /64 prefixes.**

Answer: Users fd00:30:10::/64, servers fd00:30:20::/64, guests fd00:30:30::/64, devices fd00:30:40::/64. Matching pattern with IPv4 third octet helps staff read rules.

**83. Guest can reach server IPv6 port 22 but not IPv4 port 22. Severity and first fix?**

Answer: High if management login is exposed to untrusted guest network. First fix add IPv6 deny guest to server, log it, retest both families, then review all IPv6 rules.

**84. Scanner finds 200 live IPv4 hosts in /24 and no IPv6 hosts because IPv6 scan was skipped. What limit must report state?**

Answer: IPv6 discovery was not done, so IPv6 hosts and services are unknown. Full /64 brute force is not practical. Recommend RA capture, neighbour, DNS and DHCPv6 source review.

**85. Host address 192.168.10.25/24, gateway set 192.168.11.1. What fault is likely?**

Answer: Gateway is outside host subnet. Host cannot ARP for gateway as local next hop in normal design, so remote talk fails. Correct gateway to router address inside 192.168.10.0/24.

**86. Host mask wrongly /16 in a /24 design. It tries direct ARP for 192.168.11.50. Why?**

Answer: With /16, host thinks 192.168.11.50 is local, so it ARPs directly instead of using gateway. If no device answers or proxy ARP differs, talk fails or behaves strangely.

**87. Static server 192.168.10.150 sits inside DHCP pool .100 to .199 with no reservation. Risk?**

Answer: DHCP may give .150 to another client, causing duplicate IP and random outage. Move static outside pool or create reservation and document in IPAM.

**88. Printer on user subnet has open management page and default password. Give fix order.**

Answer: Change password now, move printer to device subnet, allow print ports from users, block printer initiated talk to users and servers, update firmware, log management access.

**89. Outside complaint gives public NAT address, port 62001, time 11:20 with time zone. What records identify inside device?**

Answer: NAT mapping log for that port and time, DHCP lease for inside address then, plus switch or wireless log tying MAC to port or user. Clock accuracy must be checked.

**90. DNS public zone lists internal server names with 10.x addresses. Finding and fix?**

Answer: Information leak helps attacker map internal network. Remove internal records from public zone, use split DNS, audit zone transfer, and check if names reveal sensitive project words.

**91. Router forwards public TCP 3389 to office desktop. Safer design?**

Answer: Remove direct forward. Use VPN or managed remote access with multifactor authentication, restrict source where possible, patch desktop, log logins, and retest outside reach.

**92. User network can reach camera management, camera can start talk to server. What segmentation change helps?**

Answer: Put cameras in device subnet. Allow admin to camera management, allow recorder to camera stream as designed, deny camera initiated talk to users and servers except needed service.

**93. Capture shows RA from unknown link local address giving new prefix and DNS. First actions in client test?**

Answer: Preserve capture, note time, source MAC, switch port if available, inform owner, do not trust new DNS, check RA Guard and approved router list, plan removal with owner.

**94. Two DHCP servers answer, one approved and one unknown. Proof needed for rogue finding?**

Answer: Offer packets with server IP and MAC, approved server list, test client accepting wrong gateway or DNS in controlled way, switch port location, and impact statement without harming users.

**95. Server has IPv4 10.20.20.15 and IPv6 fd00:20:20::15. Firewall rule written only for IPv4. What test proves gap?**

Answer: From user or guest test host, try same management port on both addresses. If IPv6 answers while IPv4 blocks, rule parity gap is proven with time and evidence.

**96. Branch needs 500 hosts now, growth to 900. Choose IPv4 subnet size inside private block.**

Answer: /22 gives 1022 usable hosts, enough for 900 with some room. /23 gives 510, too small for growth. Consider splitting users into two /24 zones for segmentation instead of one big flat subnet.

**97. Point to point router link needs two addresses. Choose /30 or /31 and state condition.**

Answer: /30 gives two usable addresses in classic design. /31 also works on true point to point links if both devices support RFC 3021 behaviour. Confirm support and monitoring tools.

**98. Management network has 10 admins. Design small subnet and rule.**

Answer: Example 10.20.50.0/28 gives 14 usable hosts, enough for 10 plus gateway and growth small. Better use /27 for 30 usable if growth expected. Allow jump host to device management only.

**99. Report says no hosts found because ping sweep got no replies. Why is sentence weak?**

Answer: Ping may be blocked while TCP services answer. Correct sentence: no hosts answered ICMP echo probes used, from stated source, at stated time. TCP or ARP discovery limits must be listed.

**100. Final drill: host 172.20.35.200/20. Find network, broadcast, usable count.**

Answer: /20 block size in third octet is 16. Third octet 35 falls in 32 to 47 block. Network 172.20.32.0, broadcast 172.20.47.255, total 4096 addresses, usable 4094 in normal subnet.

Drill scoring: give yourself one mark for correct network or prefix, one for correct range or count, and one for clear method. Below 80 percent, repeat group next day. Above 90 percent, teach one question aloud to another learner or record your voice explaining it.

![chapter visual](images/cidr-vlsm.png)

## Chapter 10: Capstone, Fictional Company Network with IPv4 and IPv6 Design

### 10.1 The fictional company

Northbridge Studio is a fictional company made for this book. It has 90 staff, 20 servers and virtual machines, 35 printers, cameras and meeting room devices, guest WiFi for up to 80 visitors, and a small admin team of 6. It uses cloud mail and cloud file storage. It has one office, one firewall router, managed switches, and wireless access points that support separate guest network.

Needs stated by owner: staff must reach file, print and internal web app. Guests must reach internet only. Cameras must send video to recorder only. Admins must manage switches, firewall and servers from admin devices only. IPv6 should be planned properly, not left half on. Logs must help answer who used NAT public address at a given time.

### 10.2 Address plan

IPv4 private block: 10.40.0.0/16. IPv6 unique local lab style block for internal design example: fd00:40::/48. In real deployment, global IPv6 prefix from provider would replace or sit beside unique local plan according to provider and policy. Pattern stays readable: third group matches zone number.

| Zone | VLAN idea | IPv4 subnet | IPv4 gateway | IPv6 prefix | Address method |
|---|---|---|---|---|---|
| Staff users | 10 | 10.40.10.0/24 | 10.40.10.1 | fd00:40:10::/64 | DHCP and SLAAC with DNS option, or DHCPv6 by policy |
| Servers | 20 | 10.40.20.0/24 | 10.40.20.1 | fd00:40:20::/64 | Static, documented in IPAM |
| Devices | 30 | 10.40.30.0/24 | 10.40.30.1 | fd00:40:30::/64 | DHCP reservations |
| Guests | 40 | 10.40.40.0/24 | 10.40.40.1 | fd00:40:40::/64 | DHCP, short lease |
| Management | 50 | 10.40.50.0/27 | 10.40.50.1 | fd00:40:50::/64 | Static or reservations, admin only |
| Voice or meeting | 60 | 10.40.60.0/24 | 10.40.60.1 | fd00:40:60::/64 | DHCP with options |
| Spare | 70 | 10.40.70.0/24 | 10.40.70.1 | fd00:40:70::/64 | Reserved, no hosts until approved |

DHCP pools leave room for static and reservations. Example staff pool 10.40.10.100 to 10.40.10.220 gives 121 addresses for 90 staff plus growth. Server static range 10.40.20.10 to 10.40.20.80, no DHCP pool on server subnet except controlled build network if needed. Device reservations by MAC. Guest pool 10.40.40.50 to 10.40.40.220 with four hour lease.

| Server role | IPv4 | IPv6 | Service | Allowed from |
|---|---|---|---|---|
| Internal web app | 10.40.20.15 | fd00:40:20::15 | TCP 443 | Staff |
| File server | 10.40.20.16 | fd00:40:20::16 | SMB TCP 445 | Staff, named groups |
| DNS internal | 10.40.20.53 | fd00:40:20::53 | UDP and TCP 53 | Staff, devices, servers as needed |
| Camera recorder | 10.40.20.60 | fd00:40:20::60 | Vendor stream ports | Cameras in device zone |
| Jump host | 10.40.50.10 | fd00:40:50::10 | SSH or RDP with MFA | Admin devices |
| Backup server | 10.40.20.70 | fd00:40:20::70 | Backup agent ports | Servers only, no staff |

### 10.3 Firewall policy

Default deny between zones. Allow only listed flows. Rules written for IPv4 and IPv6 with same meaning. Log denies for guest to internal, user to management, and device initiated talk to servers.

| From | To | Service | Action | Reason |
|---|---|---|---|---|
| Staff | Servers | TCP 443, 445, 53 | Allow | Work apps, files, DNS |
| Staff | Devices | Print ports | Allow | Printing |
| Staff | Management | Any | Deny and log | Admin path only |
| Guests | Internet | Web and DNS via approved resolver | Allow | Visitor access |
| Guests | Staff, servers, devices, management | Any | Deny and log | Isolation |
| Devices | Recorder | Stream ports | Allow | Camera video |
| Devices | Staff and servers | Any other | Deny and log | Weak devices contained |
| Management jump host | Servers and network devices | SSH, HTTPS admin, RDP as needed | Allow | Admin work |
| Servers | Internet | Patch and update destinations | Allow limited | Maintenance |
| Internet | Internal | Any new inbound | Deny | No direct exposure |

Outbound DNS from staff and guests should go to approved resolvers. Direct DNS to unknown outside resolvers can be blocked by policy, with care for guest devices and privacy expectations stated in guest terms. DNS over HTTPS is harder to control by port rules, so policy, endpoint settings and monitoring must align.

### 10.4 Switch protections

Access switches enable DHCP snooping with trusted uplink ports, Dynamic ARP Inspection where tested, RA Guard on user and guest ports, port security or 802.1X where staff process supports it, and storm control for broadcast and multicast. Management interfaces listen only on management VLAN. Unused ports are disabled or placed in dead VLAN with no route.

Wireless: staff SSID maps to staff VLAN with strong authentication, guest SSID maps to guest VLAN with client isolation, device SSID if needed maps to device VLAN with unique passphrase or certificate method. WPS disabled. Admin page of access points reachable only from management.

### 10.5 NAT and logging design

Firewall does NAT for IPv4 internet access. Public address pool and port allocation logged with inside address and port, translated address and port, destination, protocol, start and end time. DHCP logs kept with lease start, end, MAC and hostname if given. Firewall deny logs kept. DNS query logs handled under privacy policy and retention limit. All devices use NTP. Log storage is separate from firewall so device failure does not erase history.

For IPv6 global traffic, NAT is usually not needed. Firewall state and rules provide control. Logging still records source, destination, port, protocol, time and rule action. Unique local traffic must not leak to internet. Border filter blocks fc00::/7, link local, loopback, multicast and documentation ranges in wrong direction.

### 10.6 Test plan for capstone

Pentester test positions: guest WiFi, staff wired, device VLAN test port, management jump host with test admin account, and outside internet if owner authorises external check.

| Test | From | Target | Expected |
|---|---|---|---|
| Guest isolation IPv4 | Guest | 10.40.20.15 TCP 443 | Block and log |
| Guest isolation IPv6 | Guest | fd00:40:20::15 TCP 443 | Block and log |
| Staff app IPv4 | Staff | 10.40.20.15 TCP 443 | Allow |
| Staff app IPv6 | Staff | fd00:40:20::15 TCP 443 | Allow |
| Staff to management | Staff | 10.40.50.10 TCP 22 | Block and log |
| Admin path | Jump host | Server TCP 22 | Allow with MFA login |
| Camera containment | Device | Staff host any port | Block |
| DNS control | Guest | Unknown outside resolver UDP 53 | Block or redirect by policy |
| Rogue RA protection | Staff lab port | Send test RA only if explicitly agreed | Switch drops, alert seen |
| NAT log match | Staff | Outside test server | Log matches inside host, port and time |

Report must state discovery limits for IPv6, scan rate, excluded systems, and whether rogue DHCP or RA active tests were done or only configuration reviewed.

### 10.7 Capstone findings example

Finding one, High: Guest network reaches server management over IPv6. Evidence table shows guest test host address, server IPv6, port 22 open, IPv4 blocked. Fix matching IPv6 deny and retest.

Finding two, Medium: Printer management page reachable from staff network with default password changed but HTTP only. Fix HTTPS, move to device zone rules already planned, limit management to jump host.

Finding three, Medium: NAT logs lack translated port for UDP. Fix logging format, test DNS flow correlation, keep retention aligned with policy.

Finding four, Low: Internal host names appear in public DNS TXT or old A records. Fix split DNS cleanup.

Positive notes: segmentation design is clear, guest IPv4 isolation works, jump host uses MFA, NTP is consistent, DHCP snooping enabled on most switches. Positive notes matter. Client should know what to keep while fixing gaps.

### 10.8 Your capstone task

Design a fictional clinic, school or small factory with at least five zones. Give IPv4 and IPv6 plan, DHCP pools, static ranges, firewall table, switch protections, logging plan, test plan and three sample findings. Keep fictional data only. Present in ten minutes aloud. If listener can draw your network from your words, design is clear.

![chapter visual](images/arp.png)

## Chapter 11: Glossary

| Term | Simple meaning |
|---|---|
| Address | Number that identifies interface for IP talk |
| Anycast | Same address in many places, nearest answers |
| ARP | IPv4 local mapping from IP to MAC |
| Broadcast | Send to all hosts in IPv4 subnet |
| CIDR | Prefix writing such as /24 |
| Default gateway | Router for packets to other networks |
| Default route | Route used when no better route matches |
| DHCP | Protocol giving address and options |
| DHCPv6 | IPv6 form of address and option giving |
| DNS | Name to address and other record system |
| Dual stack | IPv4 and IPv6 used together |
| Dynamic ARP Inspection | Switch check against fake ARP |
| Firewall | Rule based traffic control |
| Fragmentation | Splitting packet into smaller pieces |
| Global unicast | Public routable IPv6 style address |
| Host bits | Address part identifying host in subnet |
| ICMP | Error and control messages for IP |
| ICMPv6 | IPv6 control, neighbour and router messages |
| Interface identifier | Host part of IPv6 address in /64 |
| IPAM | Address register and management process |
| Lease | Time a DHCP address is given for |
| Link local | Address valid only on local link |
| Longest prefix match | Most exact route wins |
| MAC address | Layer 2 hardware style address on link |
| Multicast | Send to group of interested hosts |
| NAT | Address and often port rewriting at boundary |
| NDP | IPv6 neighbour and router discovery |
| Neighbour cache | Table of neighbour IP to MAC mappings |
| Network address | First address naming subnet |
| NTP | Time sync protocol |
| PAT | Many to one NAT using ports |
| Port | Number identifying program or flow endpoint |
| Port forwarding | Outside port mapped to inside service |
| Prefix | Network part length, such as /64 |
| Private address | Internal IPv4 range not routed publicly |
| RA Guard | Switch block on rogue Router Advertisements |
| Resolver | DNS client or server that finds answers |
| Router Advertisement | IPv6 router message with prefix and options |
| Segmentation | Splitting network into controlled zones |
| SLAAC | Host builds IPv6 address from prefix |
| Subnet | Group of addresses sharing prefix and link |
| TCP | Reliable ordered connection protocol |
| TTL | Hop limit counter in IPv4 |
| UDP | Simple datagram protocol without delivery promise |
| Unique local | Private style IPv6 range fc00::/7 |
| VLAN | Virtual LAN separation on switches |
| VLSM | Different subnet sizes for different needs |
| Zone transfer | DNS copy of full zone to another server |

Add your own glossary lines as you study. Write meaning in your words and one example. A copied definition you cannot explain is not yet knowledge.

![chapter visual](images/ipv4-header.png)

## Chapter 12: References and RFC List

Read RFC titles first, then summary, then only sections you need. RFC language is exact and can feel heavy. Use this book for simple meaning, then check RFC when a detail matters for design or report.

| RFC | Topic | Why pentester cares |
|---|---|---|
| RFC 791 | Internet Protocol, IPv4 | Header, fragmentation, TTL basics |
| RFC 792 | ICMP | Error messages and ping behaviour |
| RFC 826 | ARP | Local IPv4 to MAC mapping |
| RFC 1918 | Private IPv4 addressing | 10/8, 172.16/12, 192.168/16 |
| RFC 3021 | /31 point to point links | Two address link design |
| RFC 3927 | IPv4 link local | 169.254 self assignment |
| RFC 6598 | Shared address space | 100.64/10 carrier NAT |
| RFC 5737 | IPv4 documentation ranges | Safe example addresses |
| RFC 8200 | IPv6 specification | Header, hop limit, no router fragmentation |
| RFC 4291 | IPv6 addressing architecture | Address types and prefixes |
| RFC 4861 | Neighbour Discovery | NDP messages and behaviour |
| RFC 4862 | SLAAC | Host address autoconfiguration |
| RFC 4443 | ICMPv6 | Error and information messages |
| RFC 8415 | DHCPv6 | Address and option giving |
| RFC 8106 | DNS options in RA | RDNSS and search list |
| RFC 6724 | Default address selection | Which source and destination chosen |
| RFC 3849 | IPv6 documentation prefix | 2001:db8::/32 examples |
| RFC 4193 | Unique local IPv6 | fc00::/7 private style |
| RFC 5952 | IPv6 text representation | Correct shortening rules |
| RFC 8201 | Path MTU Discovery for IPv6 | Packet too big handling |
| RFC 1034 and 1035 | DNS concepts and implementation | Names, records, resolver behaviour |
| RFC 2131 | DHCP | DORA and lease behaviour |
| RFC 3022 | Traditional NAT | NAT behaviour and limits |
| RFC 4787 | NAT UDP behaviour | Mapping and filtering behaviour |
| RFC 5382 | NAT TCP behaviour | TCP mapping behaviour |
| RFC 6888 | CGNAT common requirements | Shared public address logging needs |
| RFC 2827 and 3704 | Ingress filtering | Anti spoofing at borders |
| RFC 6092 | Simple security for IPv6 CPE | Home router IPv6 firewall ideas |
| RFC 4890 | ICMPv6 filtering recommendations | Do not block all ICMPv6 blindly |
| RFC 7112 | Implications of oversized IPv6 header chains | Fragment and extension header caution |
| RFC 8021 | Generation of stable IPv6 interface identifiers | Privacy and stability balance |
| RFC 8981 | Temporary IPv6 addresses | Privacy address behaviour |

Tool references to read in official docs: Wireshark display filter reference, tshark manual, Nmap reference guide, and your operating system network commands manual. Tool options change between versions. Check local help with man page or help flag before client use.

### Final word for this part

A penetration tester earns trust by reading carefully, testing only with permission, proving with evidence, and explaining in simple words. IPv4 and IPv6 are not exam topics only. They are the roads every packet travels. Learn the roads, watch the traffic in your lab, write what you saw, and fix paths that should not exist. Repeat weekly. Skill becomes calm, and calm skill becomes professional work.

Author: Md Esrafil Hossen

Penetration Tester


![chapter visual](images/mtu-fragment.png)

## Chapter: IPv4 Subnet Atlas for Practice

![diagram](images/subnetting.png)

Use this atlas to check subnet work fast. Each table gives network, first host, last host and broadcast for common private blocks.

### 192.168.0.0/24 split into /25 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 192.168.0.0/25 | 192.168.0.1 | 192.168.0.126 | 192.168.0.127 | 126 |
| 192.168.0.128/25 | 192.168.0.129 | 192.168.0.254 | 192.168.0.255 | 126 |

### 192.168.0.0/24 split into /26 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 192.168.0.0/26 | 192.168.0.1 | 192.168.0.62 | 192.168.0.63 | 62 |
| 192.168.0.64/26 | 192.168.0.65 | 192.168.0.126 | 192.168.0.127 | 62 |
| 192.168.0.128/26 | 192.168.0.129 | 192.168.0.190 | 192.168.0.191 | 62 |
| 192.168.0.192/26 | 192.168.0.193 | 192.168.0.254 | 192.168.0.255 | 62 |

### 192.168.0.0/24 split into /27 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 192.168.0.0/27 | 192.168.0.1 | 192.168.0.30 | 192.168.0.31 | 30 |
| 192.168.0.32/27 | 192.168.0.33 | 192.168.0.62 | 192.168.0.63 | 30 |
| 192.168.0.64/27 | 192.168.0.65 | 192.168.0.94 | 192.168.0.95 | 30 |
| 192.168.0.96/27 | 192.168.0.97 | 192.168.0.126 | 192.168.0.127 | 30 |
| 192.168.0.128/27 | 192.168.0.129 | 192.168.0.158 | 192.168.0.159 | 30 |
| 192.168.0.160/27 | 192.168.0.161 | 192.168.0.190 | 192.168.0.191 | 30 |
| 192.168.0.192/27 | 192.168.0.193 | 192.168.0.222 | 192.168.0.223 | 30 |
| 192.168.0.224/27 | 192.168.0.225 | 192.168.0.254 | 192.168.0.255 | 30 |

### 192.168.0.0/24 split into /28 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 192.168.0.0/28 | 192.168.0.1 | 192.168.0.14 | 192.168.0.15 | 14 |
| 192.168.0.16/28 | 192.168.0.17 | 192.168.0.30 | 192.168.0.31 | 14 |
| 192.168.0.32/28 | 192.168.0.33 | 192.168.0.46 | 192.168.0.47 | 14 |
| 192.168.0.48/28 | 192.168.0.49 | 192.168.0.62 | 192.168.0.63 | 14 |
| 192.168.0.64/28 | 192.168.0.65 | 192.168.0.78 | 192.168.0.79 | 14 |
| 192.168.0.80/28 | 192.168.0.81 | 192.168.0.94 | 192.168.0.95 | 14 |
| 192.168.0.96/28 | 192.168.0.97 | 192.168.0.110 | 192.168.0.111 | 14 |
| 192.168.0.112/28 | 192.168.0.113 | 192.168.0.126 | 192.168.0.127 | 14 |
| 192.168.0.128/28 | 192.168.0.129 | 192.168.0.142 | 192.168.0.143 | 14 |
| 192.168.0.144/28 | 192.168.0.145 | 192.168.0.158 | 192.168.0.159 | 14 |
| 192.168.0.160/28 | 192.168.0.161 | 192.168.0.174 | 192.168.0.175 | 14 |
| 192.168.0.176/28 | 192.168.0.177 | 192.168.0.190 | 192.168.0.191 | 14 |
| 192.168.0.192/28 | 192.168.0.193 | 192.168.0.206 | 192.168.0.207 | 14 |
| 192.168.0.208/28 | 192.168.0.209 | 192.168.0.222 | 192.168.0.223 | 14 |
| 192.168.0.224/28 | 192.168.0.225 | 192.168.0.238 | 192.168.0.239 | 14 |
| 192.168.0.240/28 | 192.168.0.241 | 192.168.0.254 | 192.168.0.255 | 14 |

### 10.0.0.0/24 split into /25 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 10.0.0.0/25 | 10.0.0.1 | 10.0.0.126 | 10.0.0.127 | 126 |
| 10.0.0.128/25 | 10.0.0.129 | 10.0.0.254 | 10.0.0.255 | 126 |

### 10.0.0.0/24 split into /26 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 10.0.0.0/26 | 10.0.0.1 | 10.0.0.62 | 10.0.0.63 | 62 |
| 10.0.0.64/26 | 10.0.0.65 | 10.0.0.126 | 10.0.0.127 | 62 |
| 10.0.0.128/26 | 10.0.0.129 | 10.0.0.190 | 10.0.0.191 | 62 |
| 10.0.0.192/26 | 10.0.0.193 | 10.0.0.254 | 10.0.0.255 | 62 |

### 10.0.0.0/24 split into /27 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 10.0.0.0/27 | 10.0.0.1 | 10.0.0.30 | 10.0.0.31 | 30 |
| 10.0.0.32/27 | 10.0.0.33 | 10.0.0.62 | 10.0.0.63 | 30 |
| 10.0.0.64/27 | 10.0.0.65 | 10.0.0.94 | 10.0.0.95 | 30 |
| 10.0.0.96/27 | 10.0.0.97 | 10.0.0.126 | 10.0.0.127 | 30 |
| 10.0.0.128/27 | 10.0.0.129 | 10.0.0.158 | 10.0.0.159 | 30 |
| 10.0.0.160/27 | 10.0.0.161 | 10.0.0.190 | 10.0.0.191 | 30 |
| 10.0.0.192/27 | 10.0.0.193 | 10.0.0.222 | 10.0.0.223 | 30 |
| 10.0.0.224/27 | 10.0.0.225 | 10.0.0.254 | 10.0.0.255 | 30 |

### 10.0.0.0/24 split into /28 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 10.0.0.0/28 | 10.0.0.1 | 10.0.0.14 | 10.0.0.15 | 14 |
| 10.0.0.16/28 | 10.0.0.17 | 10.0.0.30 | 10.0.0.31 | 14 |
| 10.0.0.32/28 | 10.0.0.33 | 10.0.0.46 | 10.0.0.47 | 14 |
| 10.0.0.48/28 | 10.0.0.49 | 10.0.0.62 | 10.0.0.63 | 14 |
| 10.0.0.64/28 | 10.0.0.65 | 10.0.0.78 | 10.0.0.79 | 14 |
| 10.0.0.80/28 | 10.0.0.81 | 10.0.0.94 | 10.0.0.95 | 14 |
| 10.0.0.96/28 | 10.0.0.97 | 10.0.0.110 | 10.0.0.111 | 14 |
| 10.0.0.112/28 | 10.0.0.113 | 10.0.0.126 | 10.0.0.127 | 14 |
| 10.0.0.128/28 | 10.0.0.129 | 10.0.0.142 | 10.0.0.143 | 14 |
| 10.0.0.144/28 | 10.0.0.145 | 10.0.0.158 | 10.0.0.159 | 14 |
| 10.0.0.160/28 | 10.0.0.161 | 10.0.0.174 | 10.0.0.175 | 14 |
| 10.0.0.176/28 | 10.0.0.177 | 10.0.0.190 | 10.0.0.191 | 14 |
| 10.0.0.192/28 | 10.0.0.193 | 10.0.0.206 | 10.0.0.207 | 14 |
| 10.0.0.208/28 | 10.0.0.209 | 10.0.0.222 | 10.0.0.223 | 14 |
| 10.0.0.224/28 | 10.0.0.225 | 10.0.0.238 | 10.0.0.239 | 14 |
| 10.0.0.240/28 | 10.0.0.241 | 10.0.0.254 | 10.0.0.255 | 14 |

### 172.16.0.0/24 split into /25 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 172.16.0.0/25 | 172.16.0.1 | 172.16.0.126 | 172.16.0.127 | 126 |
| 172.16.0.128/25 | 172.16.0.129 | 172.16.0.254 | 172.16.0.255 | 126 |

### 172.16.0.0/24 split into /26 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 172.16.0.0/26 | 172.16.0.1 | 172.16.0.62 | 172.16.0.63 | 62 |
| 172.16.0.64/26 | 172.16.0.65 | 172.16.0.126 | 172.16.0.127 | 62 |
| 172.16.0.128/26 | 172.16.0.129 | 172.16.0.190 | 172.16.0.191 | 62 |
| 172.16.0.192/26 | 172.16.0.193 | 172.16.0.254 | 172.16.0.255 | 62 |

### 172.16.0.0/24 split into /27 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 172.16.0.0/27 | 172.16.0.1 | 172.16.0.30 | 172.16.0.31 | 30 |
| 172.16.0.32/27 | 172.16.0.33 | 172.16.0.62 | 172.16.0.63 | 30 |
| 172.16.0.64/27 | 172.16.0.65 | 172.16.0.94 | 172.16.0.95 | 30 |
| 172.16.0.96/27 | 172.16.0.97 | 172.16.0.126 | 172.16.0.127 | 30 |
| 172.16.0.128/27 | 172.16.0.129 | 172.16.0.158 | 172.16.0.159 | 30 |
| 172.16.0.160/27 | 172.16.0.161 | 172.16.0.190 | 172.16.0.191 | 30 |
| 172.16.0.192/27 | 172.16.0.193 | 172.16.0.222 | 172.16.0.223 | 30 |
| 172.16.0.224/27 | 172.16.0.225 | 172.16.0.254 | 172.16.0.255 | 30 |

### 172.16.0.0/24 split into /28 subnets
| Network | First host | Last host | Broadcast | Usable hosts |
|---|---|---|---|---|
| 172.16.0.0/28 | 172.16.0.1 | 172.16.0.14 | 172.16.0.15 | 14 |
| 172.16.0.16/28 | 172.16.0.17 | 172.16.0.30 | 172.16.0.31 | 14 |
| 172.16.0.32/28 | 172.16.0.33 | 172.16.0.46 | 172.16.0.47 | 14 |
| 172.16.0.48/28 | 172.16.0.49 | 172.16.0.62 | 172.16.0.63 | 14 |
| 172.16.0.64/28 | 172.16.0.65 | 172.16.0.78 | 172.16.0.79 | 14 |
| 172.16.0.80/28 | 172.16.0.81 | 172.16.0.94 | 172.16.0.95 | 14 |
| 172.16.0.96/28 | 172.16.0.97 | 172.16.0.110 | 172.16.0.111 | 14 |
| 172.16.0.112/28 | 172.16.0.113 | 172.16.0.126 | 172.16.0.127 | 14 |
| 172.16.0.128/28 | 172.16.0.129 | 172.16.0.142 | 172.16.0.143 | 14 |
| 172.16.0.144/28 | 172.16.0.145 | 172.16.0.158 | 172.16.0.159 | 14 |
| 172.16.0.160/28 | 172.16.0.161 | 172.16.0.174 | 172.16.0.175 | 14 |
| 172.16.0.176/28 | 172.16.0.177 | 172.16.0.190 | 172.16.0.191 | 14 |
| 172.16.0.192/28 | 172.16.0.193 | 172.16.0.206 | 172.16.0.207 | 14 |
| 172.16.0.208/28 | 172.16.0.209 | 172.16.0.222 | 172.16.0.223 | 14 |
| 172.16.0.224/28 | 172.16.0.225 | 172.16.0.238 | 172.16.0.239 | 14 |
| 172.16.0.240/28 | 172.16.0.241 | 172.16.0.254 | 172.16.0.255 | 14 |

![chapter visual](images/routing.png)

## Chapter: IPv6 Prefix Atlas for Practice

![diagram](images/ipv6-address.png)

| Prefix | Meaning | Example | Pentester note |
|---|---|---|---|
| ::/0 | Default route | ::/0 | Last resort route |
| 2000::/3 | Global unicast | 2001:db8::1 | Documentation example only |
| fc00::/7 | Unique local | fd00::1 | Private IPv6 |
| fe80::/10 | Link local | fe80::1 | Never routed |
| ff00::/8 | Multicast | ff02::1 | All nodes on link |
| ::1/128 | Loopback | ::1 | Same host only |
| 64:ff9b::/96 | NAT64 well known | 64:ff9b::192.0.2.1 | Translation prefix |
| 2001:db8::/32 | Documentation | 2001:db8:1::1 | Examples only |

### IPv6 subnet example 1

Site prefix 2001:db8:1::/48 gives subnet 2001:db8:1:1::/64 for users, 2001:db8:1:2::/64 for servers, and 2001:db8:1:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 2

Site prefix 2001:db8:2::/48 gives subnet 2001:db8:2:1::/64 for users, 2001:db8:2:2::/64 for servers, and 2001:db8:2:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 3

Site prefix 2001:db8:3::/48 gives subnet 2001:db8:3:1::/64 for users, 2001:db8:3:2::/64 for servers, and 2001:db8:3:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 4

Site prefix 2001:db8:4::/48 gives subnet 2001:db8:4:1::/64 for users, 2001:db8:4:2::/64 for servers, and 2001:db8:4:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 5

Site prefix 2001:db8:5::/48 gives subnet 2001:db8:5:1::/64 for users, 2001:db8:5:2::/64 for servers, and 2001:db8:5:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 6

Site prefix 2001:db8:6::/48 gives subnet 2001:db8:6:1::/64 for users, 2001:db8:6:2::/64 for servers, and 2001:db8:6:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 7

Site prefix 2001:db8:7::/48 gives subnet 2001:db8:7:1::/64 for users, 2001:db8:7:2::/64 for servers, and 2001:db8:7:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 8

Site prefix 2001:db8:8::/48 gives subnet 2001:db8:8:1::/64 for users, 2001:db8:8:2::/64 for servers, and 2001:db8:8:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 9

Site prefix 2001:db8:9::/48 gives subnet 2001:db8:9:1::/64 for users, 2001:db8:9:2::/64 for servers, and 2001:db8:9:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 10

Site prefix 2001:db8:a::/48 gives subnet 2001:db8:a:1::/64 for users, 2001:db8:a:2::/64 for servers, and 2001:db8:a:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 11

Site prefix 2001:db8:b::/48 gives subnet 2001:db8:b:1::/64 for users, 2001:db8:b:2::/64 for servers, and 2001:db8:b:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 12

Site prefix 2001:db8:c::/48 gives subnet 2001:db8:c:1::/64 for users, 2001:db8:c:2::/64 for servers, and 2001:db8:c:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 13

Site prefix 2001:db8:d::/48 gives subnet 2001:db8:d:1::/64 for users, 2001:db8:d:2::/64 for servers, and 2001:db8:d:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 14

Site prefix 2001:db8:e::/48 gives subnet 2001:db8:e:1::/64 for users, 2001:db8:e:2::/64 for servers, and 2001:db8:e:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 15

Site prefix 2001:db8:f::/48 gives subnet 2001:db8:f:1::/64 for users, 2001:db8:f:2::/64 for servers, and 2001:db8:f:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 16

Site prefix 2001:db8:10::/48 gives subnet 2001:db8:10:1::/64 for users, 2001:db8:10:2::/64 for servers, and 2001:db8:10:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 17

Site prefix 2001:db8:11::/48 gives subnet 2001:db8:11:1::/64 for users, 2001:db8:11:2::/64 for servers, and 2001:db8:11:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 18

Site prefix 2001:db8:12::/48 gives subnet 2001:db8:12:1::/64 for users, 2001:db8:12:2::/64 for servers, and 2001:db8:12:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 19

Site prefix 2001:db8:13::/48 gives subnet 2001:db8:13:1::/64 for users, 2001:db8:13:2::/64 for servers, and 2001:db8:13:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 20

Site prefix 2001:db8:14::/48 gives subnet 2001:db8:14:1::/64 for users, 2001:db8:14:2::/64 for servers, and 2001:db8:14:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 21

Site prefix 2001:db8:15::/48 gives subnet 2001:db8:15:1::/64 for users, 2001:db8:15:2::/64 for servers, and 2001:db8:15:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 22

Site prefix 2001:db8:16::/48 gives subnet 2001:db8:16:1::/64 for users, 2001:db8:16:2::/64 for servers, and 2001:db8:16:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 23

Site prefix 2001:db8:17::/48 gives subnet 2001:db8:17:1::/64 for users, 2001:db8:17:2::/64 for servers, and 2001:db8:17:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 24

Site prefix 2001:db8:18::/48 gives subnet 2001:db8:18:1::/64 for users, 2001:db8:18:2::/64 for servers, and 2001:db8:18:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 25

Site prefix 2001:db8:19::/48 gives subnet 2001:db8:19:1::/64 for users, 2001:db8:19:2::/64 for servers, and 2001:db8:19:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 26

Site prefix 2001:db8:1a::/48 gives subnet 2001:db8:1a:1::/64 for users, 2001:db8:1a:2::/64 for servers, and 2001:db8:1a:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 27

Site prefix 2001:db8:1b::/48 gives subnet 2001:db8:1b:1::/64 for users, 2001:db8:1b:2::/64 for servers, and 2001:db8:1b:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 28

Site prefix 2001:db8:1c::/48 gives subnet 2001:db8:1c:1::/64 for users, 2001:db8:1c:2::/64 for servers, and 2001:db8:1c:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 29

Site prefix 2001:db8:1d::/48 gives subnet 2001:db8:1d:1::/64 for users, 2001:db8:1d:2::/64 for servers, and 2001:db8:1d:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 30

Site prefix 2001:db8:1e::/48 gives subnet 2001:db8:1e:1::/64 for users, 2001:db8:1e:2::/64 for servers, and 2001:db8:1e:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 31

Site prefix 2001:db8:1f::/48 gives subnet 2001:db8:1f:1::/64 for users, 2001:db8:1f:2::/64 for servers, and 2001:db8:1f:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 32

Site prefix 2001:db8:20::/48 gives subnet 2001:db8:20:1::/64 for users, 2001:db8:20:2::/64 for servers, and 2001:db8:20:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 33

Site prefix 2001:db8:21::/48 gives subnet 2001:db8:21:1::/64 for users, 2001:db8:21:2::/64 for servers, and 2001:db8:21:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 34

Site prefix 2001:db8:22::/48 gives subnet 2001:db8:22:1::/64 for users, 2001:db8:22:2::/64 for servers, and 2001:db8:22:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 35

Site prefix 2001:db8:23::/48 gives subnet 2001:db8:23:1::/64 for users, 2001:db8:23:2::/64 for servers, and 2001:db8:23:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 36

Site prefix 2001:db8:24::/48 gives subnet 2001:db8:24:1::/64 for users, 2001:db8:24:2::/64 for servers, and 2001:db8:24:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 37

Site prefix 2001:db8:25::/48 gives subnet 2001:db8:25:1::/64 for users, 2001:db8:25:2::/64 for servers, and 2001:db8:25:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 38

Site prefix 2001:db8:26::/48 gives subnet 2001:db8:26:1::/64 for users, 2001:db8:26:2::/64 for servers, and 2001:db8:26:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 39

Site prefix 2001:db8:27::/48 gives subnet 2001:db8:27:1::/64 for users, 2001:db8:27:2::/64 for servers, and 2001:db8:27:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 40

Site prefix 2001:db8:28::/48 gives subnet 2001:db8:28:1::/64 for users, 2001:db8:28:2::/64 for servers, and 2001:db8:28:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 41

Site prefix 2001:db8:29::/48 gives subnet 2001:db8:29:1::/64 for users, 2001:db8:29:2::/64 for servers, and 2001:db8:29:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 42

Site prefix 2001:db8:2a::/48 gives subnet 2001:db8:2a:1::/64 for users, 2001:db8:2a:2::/64 for servers, and 2001:db8:2a:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 43

Site prefix 2001:db8:2b::/48 gives subnet 2001:db8:2b:1::/64 for users, 2001:db8:2b:2::/64 for servers, and 2001:db8:2b:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 44

Site prefix 2001:db8:2c::/48 gives subnet 2001:db8:2c:1::/64 for users, 2001:db8:2c:2::/64 for servers, and 2001:db8:2c:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 45

Site prefix 2001:db8:2d::/48 gives subnet 2001:db8:2d:1::/64 for users, 2001:db8:2d:2::/64 for servers, and 2001:db8:2d:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 46

Site prefix 2001:db8:2e::/48 gives subnet 2001:db8:2e:1::/64 for users, 2001:db8:2e:2::/64 for servers, and 2001:db8:2e:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 47

Site prefix 2001:db8:2f::/48 gives subnet 2001:db8:2f:1::/64 for users, 2001:db8:2f:2::/64 for servers, and 2001:db8:2f:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 48

Site prefix 2001:db8:30::/48 gives subnet 2001:db8:30:1::/64 for users, 2001:db8:30:2::/64 for servers, and 2001:db8:30:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 49

Site prefix 2001:db8:31::/48 gives subnet 2001:db8:31:1::/64 for users, 2001:db8:31:2::/64 for servers, and 2001:db8:31:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 50

Site prefix 2001:db8:32::/48 gives subnet 2001:db8:32:1::/64 for users, 2001:db8:32:2::/64 for servers, and 2001:db8:32:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 51

Site prefix 2001:db8:33::/48 gives subnet 2001:db8:33:1::/64 for users, 2001:db8:33:2::/64 for servers, and 2001:db8:33:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 52

Site prefix 2001:db8:34::/48 gives subnet 2001:db8:34:1::/64 for users, 2001:db8:34:2::/64 for servers, and 2001:db8:34:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 53

Site prefix 2001:db8:35::/48 gives subnet 2001:db8:35:1::/64 for users, 2001:db8:35:2::/64 for servers, and 2001:db8:35:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 54

Site prefix 2001:db8:36::/48 gives subnet 2001:db8:36:1::/64 for users, 2001:db8:36:2::/64 for servers, and 2001:db8:36:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 55

Site prefix 2001:db8:37::/48 gives subnet 2001:db8:37:1::/64 for users, 2001:db8:37:2::/64 for servers, and 2001:db8:37:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 56

Site prefix 2001:db8:38::/48 gives subnet 2001:db8:38:1::/64 for users, 2001:db8:38:2::/64 for servers, and 2001:db8:38:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 57

Site prefix 2001:db8:39::/48 gives subnet 2001:db8:39:1::/64 for users, 2001:db8:39:2::/64 for servers, and 2001:db8:39:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 58

Site prefix 2001:db8:3a::/48 gives subnet 2001:db8:3a:1::/64 for users, 2001:db8:3a:2::/64 for servers, and 2001:db8:3a:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 59

Site prefix 2001:db8:3b::/48 gives subnet 2001:db8:3b:1::/64 for users, 2001:db8:3b:2::/64 for servers, and 2001:db8:3b:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 60

Site prefix 2001:db8:3c::/48 gives subnet 2001:db8:3c:1::/64 for users, 2001:db8:3c:2::/64 for servers, and 2001:db8:3c:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 61

Site prefix 2001:db8:3d::/48 gives subnet 2001:db8:3d:1::/64 for users, 2001:db8:3d:2::/64 for servers, and 2001:db8:3d:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 62

Site prefix 2001:db8:3e::/48 gives subnet 2001:db8:3e:1::/64 for users, 2001:db8:3e:2::/64 for servers, and 2001:db8:3e:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 63

Site prefix 2001:db8:3f::/48 gives subnet 2001:db8:3f:1::/64 for users, 2001:db8:3f:2::/64 for servers, and 2001:db8:3f:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

### IPv6 subnet example 64

Site prefix 2001:db8:40::/48 gives subnet 2001:db8:40:1::/64 for users, 2001:db8:40:2::/64 for servers, and 2001:db8:40:3::/64 for lab hosts. The first 48 bits name the site. The next 16 bits name the subnet. The last 64 bits name the host interface. A penetration tester records the site prefix, the subnet purpose, the gateway link local address, and whether router advertisements are expected on that link. If a host appears in the server subnet but should live in the user subnet, that is a segmentation finding to verify with evidence.

![chapter visual](images/ipv6-header.png)

## Chapter: Extra Calculation Drill Bank with Answers

![diagram](images/cidr-vlsm.png)

### Drill 1

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 2

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 3

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 4

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 5

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 6

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/8?

Answer: Network 10.0.0.0. Broadcast 10.255.255.255. Total addresses 16777216. Usable hosts 16777214 for a normal subnet. Method: keep 8 network bits, set host bits to zero for network and to one for broadcast.

### Drill 7

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/9?

Answer: Network 10.0.0.0. Broadcast 10.127.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 8

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/9?

Answer: Network 10.0.0.0. Broadcast 10.127.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 9

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/9?

Answer: Network 10.0.0.0. Broadcast 10.127.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 10

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/9?

Answer: Network 10.0.0.0. Broadcast 10.127.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 11

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/9?

Answer: Network 10.128.0.0. Broadcast 10.255.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 12

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/9?

Answer: Network 10.128.0.0. Broadcast 10.255.255.255. Total addresses 8388608. Usable hosts 8388606 for a normal subnet. Method: keep 9 network bits, set host bits to zero for network and to one for broadcast.

### Drill 13

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/10?

Answer: Network 10.0.0.0. Broadcast 10.63.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 14

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/10?

Answer: Network 10.0.0.0. Broadcast 10.63.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 15

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/10?

Answer: Network 10.0.0.0. Broadcast 10.63.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 16

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/10?

Answer: Network 10.64.0.0. Broadcast 10.127.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 17

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/10?

Answer: Network 10.128.0.0. Broadcast 10.191.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 18

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/10?

Answer: Network 10.192.0.0. Broadcast 10.255.255.255. Total addresses 4194304. Usable hosts 4194302 for a normal subnet. Method: keep 10 network bits, set host bits to zero for network and to one for broadcast.

### Drill 19

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/11?

Answer: Network 10.0.0.0. Broadcast 10.31.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 20

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/11?

Answer: Network 10.0.0.0. Broadcast 10.31.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 21

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/11?

Answer: Network 10.32.0.0. Broadcast 10.63.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 22

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/11?

Answer: Network 10.64.0.0. Broadcast 10.95.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 23

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/11?

Answer: Network 10.128.0.0. Broadcast 10.159.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 24

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/11?

Answer: Network 10.192.0.0. Broadcast 10.223.255.255. Total addresses 2097152. Usable hosts 2097150 for a normal subnet. Method: keep 11 network bits, set host bits to zero for network and to one for broadcast.

### Drill 25

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/12?

Answer: Network 10.0.0.0. Broadcast 10.15.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 26

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/12?

Answer: Network 10.16.0.0. Broadcast 10.31.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 27

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/12?

Answer: Network 10.32.0.0. Broadcast 10.47.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 28

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/12?

Answer: Network 10.64.0.0. Broadcast 10.79.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 29

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/12?

Answer: Network 10.128.0.0. Broadcast 10.143.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 30

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/12?

Answer: Network 10.192.0.0. Broadcast 10.207.255.255. Total addresses 1048576. Usable hosts 1048574 for a normal subnet. Method: keep 12 network bits, set host bits to zero for network and to one for broadcast.

### Drill 31

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/13?

Answer: Network 10.0.0.0. Broadcast 10.7.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 32

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/13?

Answer: Network 10.16.0.0. Broadcast 10.23.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 33

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/13?

Answer: Network 10.32.0.0. Broadcast 10.39.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 34

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/13?

Answer: Network 10.64.0.0. Broadcast 10.71.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 35

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/13?

Answer: Network 10.128.0.0. Broadcast 10.135.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 36

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/13?

Answer: Network 10.192.0.0. Broadcast 10.199.255.255. Total addresses 524288. Usable hosts 524286 for a normal subnet. Method: keep 13 network bits, set host bits to zero for network and to one for broadcast.

### Drill 37

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/14?

Answer: Network 10.0.0.0. Broadcast 10.3.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 38

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/14?

Answer: Network 10.16.0.0. Broadcast 10.19.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 39

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/14?

Answer: Network 10.32.0.0. Broadcast 10.35.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 40

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/14?

Answer: Network 10.64.0.0. Broadcast 10.67.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 41

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/14?

Answer: Network 10.128.0.0. Broadcast 10.131.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 42

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/14?

Answer: Network 10.192.0.0. Broadcast 10.195.255.255. Total addresses 262144. Usable hosts 262142 for a normal subnet. Method: keep 14 network bits, set host bits to zero for network and to one for broadcast.

### Drill 43

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/15?

Answer: Network 10.0.0.0. Broadcast 10.1.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 44

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/15?

Answer: Network 10.16.0.0. Broadcast 10.17.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 45

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/15?

Answer: Network 10.32.0.0. Broadcast 10.33.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 46

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/15?

Answer: Network 10.64.0.0. Broadcast 10.65.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 47

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/15?

Answer: Network 10.128.0.0. Broadcast 10.129.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 48

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/15?

Answer: Network 10.192.0.0. Broadcast 10.193.255.255. Total addresses 131072. Usable hosts 131070 for a normal subnet. Method: keep 15 network bits, set host bits to zero for network and to one for broadcast.

### Drill 49

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/16?

Answer: Network 10.0.0.0. Broadcast 10.0.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 50

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/16?

Answer: Network 10.16.0.0. Broadcast 10.16.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 51

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/16?

Answer: Network 10.32.0.0. Broadcast 10.32.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 52

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/16?

Answer: Network 10.64.0.0. Broadcast 10.64.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 53

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/16?

Answer: Network 10.128.0.0. Broadcast 10.128.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 54

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/16?

Answer: Network 10.192.0.0. Broadcast 10.192.255.255. Total addresses 65536. Usable hosts 65534 for a normal subnet. Method: keep 16 network bits, set host bits to zero for network and to one for broadcast.

### Drill 55

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/17?

Answer: Network 10.0.0.0. Broadcast 10.0.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 56

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/17?

Answer: Network 10.16.0.0. Broadcast 10.16.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 57

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/17?

Answer: Network 10.32.0.0. Broadcast 10.32.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 58

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/17?

Answer: Network 10.64.0.0. Broadcast 10.64.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 59

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/17?

Answer: Network 10.128.0.0. Broadcast 10.128.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 60

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/17?

Answer: Network 10.192.0.0. Broadcast 10.192.127.255. Total addresses 32768. Usable hosts 32766 for a normal subnet. Method: keep 17 network bits, set host bits to zero for network and to one for broadcast.

### Drill 61

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/18?

Answer: Network 10.0.0.0. Broadcast 10.0.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 62

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/18?

Answer: Network 10.16.0.0. Broadcast 10.16.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 63

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/18?

Answer: Network 10.32.0.0. Broadcast 10.32.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 64

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/18?

Answer: Network 10.64.0.0. Broadcast 10.64.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 65

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/18?

Answer: Network 10.128.0.0. Broadcast 10.128.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 66

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/18?

Answer: Network 10.192.0.0. Broadcast 10.192.63.255. Total addresses 16384. Usable hosts 16382 for a normal subnet. Method: keep 18 network bits, set host bits to zero for network and to one for broadcast.

### Drill 67

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/19?

Answer: Network 10.0.0.0. Broadcast 10.0.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 68

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/19?

Answer: Network 10.16.0.0. Broadcast 10.16.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 69

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/19?

Answer: Network 10.32.0.0. Broadcast 10.32.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 70

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/19?

Answer: Network 10.64.0.0. Broadcast 10.64.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 71

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/19?

Answer: Network 10.128.0.0. Broadcast 10.128.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 72

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/19?

Answer: Network 10.192.0.0. Broadcast 10.192.31.255. Total addresses 8192. Usable hosts 8190 for a normal subnet. Method: keep 19 network bits, set host bits to zero for network and to one for broadcast.

### Drill 73

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/20?

Answer: Network 10.0.0.0. Broadcast 10.0.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 74

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/20?

Answer: Network 10.16.0.0. Broadcast 10.16.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 75

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/20?

Answer: Network 10.32.0.0. Broadcast 10.32.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 76

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/20?

Answer: Network 10.64.0.0. Broadcast 10.64.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 77

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/20?

Answer: Network 10.128.0.0. Broadcast 10.128.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 78

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/20?

Answer: Network 10.192.0.0. Broadcast 10.192.15.255. Total addresses 4096. Usable hosts 4094 for a normal subnet. Method: keep 20 network bits, set host bits to zero for network and to one for broadcast.

### Drill 79

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/21?

Answer: Network 10.0.0.0. Broadcast 10.0.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 80

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/21?

Answer: Network 10.16.0.0. Broadcast 10.16.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 81

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/21?

Answer: Network 10.32.0.0. Broadcast 10.32.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 82

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/21?

Answer: Network 10.64.0.0. Broadcast 10.64.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 83

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/21?

Answer: Network 10.128.0.0. Broadcast 10.128.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 84

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/21?

Answer: Network 10.192.0.0. Broadcast 10.192.7.255. Total addresses 2048. Usable hosts 2046 for a normal subnet. Method: keep 21 network bits, set host bits to zero for network and to one for broadcast.

### Drill 85

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/22?

Answer: Network 10.0.0.0. Broadcast 10.0.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 86

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/22?

Answer: Network 10.16.0.0. Broadcast 10.16.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 87

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/22?

Answer: Network 10.32.0.0. Broadcast 10.32.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 88

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/22?

Answer: Network 10.64.0.0. Broadcast 10.64.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 89

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/22?

Answer: Network 10.128.0.0. Broadcast 10.128.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 90

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/22?

Answer: Network 10.192.0.0. Broadcast 10.192.3.255. Total addresses 1024. Usable hosts 1022 for a normal subnet. Method: keep 22 network bits, set host bits to zero for network and to one for broadcast.

### Drill 91

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/23?

Answer: Network 10.0.0.0. Broadcast 10.0.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 92

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/23?

Answer: Network 10.16.0.0. Broadcast 10.16.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 93

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/23?

Answer: Network 10.32.0.0. Broadcast 10.32.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 94

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/23?

Answer: Network 10.64.0.0. Broadcast 10.64.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 95

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/23?

Answer: Network 10.128.0.0. Broadcast 10.128.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 96

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/23?

Answer: Network 10.192.0.0. Broadcast 10.192.1.255. Total addresses 512. Usable hosts 510 for a normal subnet. Method: keep 23 network bits, set host bits to zero for network and to one for broadcast.

### Drill 97

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/24?

Answer: Network 10.0.0.0. Broadcast 10.0.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 98

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/24?

Answer: Network 10.16.0.0. Broadcast 10.16.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 99

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/24?

Answer: Network 10.32.0.0. Broadcast 10.32.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 100

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/24?

Answer: Network 10.64.0.0. Broadcast 10.64.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 101

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/24?

Answer: Network 10.128.0.0. Broadcast 10.128.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 102

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/24?

Answer: Network 10.192.0.0. Broadcast 10.192.0.255. Total addresses 256. Usable hosts 254 for a normal subnet. Method: keep 24 network bits, set host bits to zero for network and to one for broadcast.

### Drill 103

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/25?

Answer: Network 10.0.0.0. Broadcast 10.0.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 104

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/25?

Answer: Network 10.16.0.0. Broadcast 10.16.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 105

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/25?

Answer: Network 10.32.0.0. Broadcast 10.32.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 106

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/25?

Answer: Network 10.64.0.0. Broadcast 10.64.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 107

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/25?

Answer: Network 10.128.0.0. Broadcast 10.128.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 108

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/25?

Answer: Network 10.192.0.0. Broadcast 10.192.0.127. Total addresses 128. Usable hosts 126 for a normal subnet. Method: keep 25 network bits, set host bits to zero for network and to one for broadcast.

### Drill 109

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/26?

Answer: Network 10.0.0.0. Broadcast 10.0.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 110

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/26?

Answer: Network 10.16.0.0. Broadcast 10.16.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 111

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/26?

Answer: Network 10.32.0.0. Broadcast 10.32.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 112

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/26?

Answer: Network 10.64.0.0. Broadcast 10.64.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 113

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/26?

Answer: Network 10.128.0.0. Broadcast 10.128.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 114

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/26?

Answer: Network 10.192.0.0. Broadcast 10.192.0.63. Total addresses 64. Usable hosts 62 for a normal subnet. Method: keep 26 network bits, set host bits to zero for network and to one for broadcast.

### Drill 115

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/27?

Answer: Network 10.0.0.0. Broadcast 10.0.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 116

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/27?

Answer: Network 10.16.0.0. Broadcast 10.16.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 117

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/27?

Answer: Network 10.32.0.0. Broadcast 10.32.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 118

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/27?

Answer: Network 10.64.0.0. Broadcast 10.64.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 119

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/27?

Answer: Network 10.128.0.0. Broadcast 10.128.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 120

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/27?

Answer: Network 10.192.0.0. Broadcast 10.192.0.31. Total addresses 32. Usable hosts 30 for a normal subnet. Method: keep 27 network bits, set host bits to zero for network and to one for broadcast.

### Drill 121

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/28?

Answer: Network 10.0.0.0. Broadcast 10.0.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 122

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/28?

Answer: Network 10.16.0.0. Broadcast 10.16.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 123

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/28?

Answer: Network 10.32.0.0. Broadcast 10.32.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 124

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/28?

Answer: Network 10.64.0.0. Broadcast 10.64.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 125

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/28?

Answer: Network 10.128.0.0. Broadcast 10.128.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 126

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/28?

Answer: Network 10.192.0.0. Broadcast 10.192.0.15. Total addresses 16. Usable hosts 14 for a normal subnet. Method: keep 28 network bits, set host bits to zero for network and to one for broadcast.

### Drill 127

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/29?

Answer: Network 10.0.0.0. Broadcast 10.0.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 128

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/29?

Answer: Network 10.16.0.0. Broadcast 10.16.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 129

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/29?

Answer: Network 10.32.0.0. Broadcast 10.32.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 130

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/29?

Answer: Network 10.64.0.0. Broadcast 10.64.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 131

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/29?

Answer: Network 10.128.0.0. Broadcast 10.128.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 132

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/29?

Answer: Network 10.192.0.0. Broadcast 10.192.0.7. Total addresses 8. Usable hosts 6 for a normal subnet. Method: keep 29 network bits, set host bits to zero for network and to one for broadcast.

### Drill 133

Question: What is the network address, broadcast address and usable host count for 10.0.0.0/30?

Answer: Network 10.0.0.0. Broadcast 10.0.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

### Drill 134

Question: What is the network address, broadcast address and usable host count for 10.16.0.0/30?

Answer: Network 10.16.0.0. Broadcast 10.16.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

### Drill 135

Question: What is the network address, broadcast address and usable host count for 10.32.0.0/30?

Answer: Network 10.32.0.0. Broadcast 10.32.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

### Drill 136

Question: What is the network address, broadcast address and usable host count for 10.64.0.0/30?

Answer: Network 10.64.0.0. Broadcast 10.64.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

### Drill 137

Question: What is the network address, broadcast address and usable host count for 10.128.0.0/30?

Answer: Network 10.128.0.0. Broadcast 10.128.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

### Drill 138

Question: What is the network address, broadcast address and usable host count for 10.192.0.0/30?

Answer: Network 10.192.0.0. Broadcast 10.192.0.3. Total addresses 4. Usable hosts 2 for a normal subnet. Method: keep 30 network bits, set host bits to zero for network and to one for broadcast.

## Chapter: Visual Cheat Sheets

### IPv4 in one page

![cheat sheet](images/address-types.png)

Private ranges stay inside. Public addresses are routed. CGNAT is shared space. Loopback stays on the host. Link local works only on one link. Multicast reaches a group. Broadcast reaches the local subnet.

Private ranges stay inside. Public addresses are routed. CGNAT is shared space. Loopback stays on the host. Link local works only on one link. Multicast reaches a group. Broadcast reaches the local subnet.

### Subnetting in one page

![cheat sheet](images/subnetting.png)

Borrow one bit, double the subnets, halve the hosts. Network address has host bits zero. Broadcast has host bits one. First host is network plus one. Last host is broadcast minus one.

Borrow one bit, double the subnets, halve the hosts. Network address has host bits zero. Broadcast has host bits one. First host is network plus one. Last host is broadcast minus one.

### IPv6 in one page

![cheat sheet](images/ipv6-address.png)

Eight groups of four hex digits make 128 bits. Compress one run of zero groups with double colon. Link local starts fe80. Unique local starts fc or fd. Global unicast is in 2000::/3.

Eight groups of four hex digits make 128 bits. Compress one run of zero groups with double colon. Link local starts fe80. Unique local starts fc or fd. Global unicast is in 2000::/3.

### NDP in one page

![cheat sheet](images/ndp.png)

Neighbor Solicitation asks. Neighbor Advertisement answers. Router Solicitation finds routers. Router Advertisement gives prefix and gateway. Duplicate Address Detection checks uniqueness before use.

Neighbor Solicitation asks. Neighbor Advertisement answers. Router Solicitation finds routers. Router Advertisement gives prefix and gateway. Duplicate Address Detection checks uniqueness before use.

### NAT in one page

![cheat sheet](images/nat.png)

Inside private address and port become outside public address and mapped port. The NAT table remembers the mapping so replies return to the right host. Logs must record both sides with time.

Inside private address and port become outside public address and mapped port. The NAT table remembers the mapping so replies return to the right host. Logs must record both sides with time.

### Wireshark in one page

![cheat sheet](images/wireshark.png)

Filter first. Read source and destination. Read protocol fields. Save the packet number. Screenshot command and output together. Write the conclusion only from evidence you can show.

Filter first. Read source and destination. Read protocol fields. Save the packet number. Screenshot command and output together. Write the conclusion only from evidence you can show.
