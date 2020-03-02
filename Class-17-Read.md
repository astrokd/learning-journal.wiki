# TCP Servers
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-17/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-17/DISCUSSION.md)

## Event Queues


## OSI Model

| # | Layer | Protocol Data Unit | Function | Examples |
| --- | ---- | ----- | ----- | ----- |
| 7 | Application | Data | Height Level APIs | HTTP, IMAP, POP, SSH |
| 6 | Presentation | Data | Data translating, including encryption, character encoding, and compression | Strings encoded with null terminated strings vs Strings defined by an Integer Length |
| 5 | Session | Data | Manages a session though passing data back and fourth | NetBios and Remote Procedure Protocol (RPC) |
| 4 | **Transport** | Segment / Datagram | Reliable transmission of data between points on a network | TCP and UDP |
| 3 | Network | Packet | Managing the network through addressing, routing, and traffic control | IP and ICMP
| 2 | Data Link | Frame | Reliable transmission of frames between to physical layer nodes | Ethernet and IEEE 802.11 wireless LAN |
| 1 | Physical | bit | transmission and reception of raw data streams over a physical medium | USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem |

## Internet Protocol Suite

| Layer | Function | Examples |
| ---- | ---- | ---- |
| Application | Provides high level data exchange for use in user application development |  HTTP, SMTP, FTP, DHCP |
| Transport | Provides process to process data exchange | TCP, UDP, µTP|
| Internet | Maintains computer addressing and identification and manages packet routing | IPv4, IPv6, ICMP |
| Link layer | Used to move packets between two different hosts | MAC, ARP, DSL, Ethernet |
