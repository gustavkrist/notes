- Suite of protocols including: TCP, IP(v4 and v6), UDP, ARP, many others
- Adds a header layer to data from layer above it

## TCP

- Transport layer protocol
- **Connection oriented**
    - TCP ensures a connection with a three-way handshake
- **Sequencing and checksums**
    - Sends a checksum with each segment so the host can check for corrupted segments
- **Flow control**
    - Gauges rate of transmission based on how fast recipient can accept data

### TCP Segment

![[Pasted image 20261206175505.png|462]]
- Source port
- Destination port
- Sequence number
    - Data segment's position in stream of segments being sent
- Acknowledgment number
    - Contains value of next sequence expected to be received
- Header length (can vary depending on options)
- Reserved (control bits reserved for later use)
- Flags:
    - URG (urgent)
    - ACK (data in acknowledgement number field)
    - PSH (data should be sent without buffering)
    - RST (sender is requesting connection reset)
    - SYN (sender requesting synchronization of sequence numbers between two nodes - no payload in segment)
    - FIN (last segment in sequence, connection should be closed)
- Sliding window size
    - Amount of bytes sender can issue receive before acknowledgement
    - Performs flow control
- Checksum
- Options
    - E.g. maximum segment size the network can handle
- Padding
    - Ensures segment is header is a multiple of 32 bits
- Data
    - Application layer data

### Three-way handshake

![[Pasted image 20261206180124.png|451]]
- Three transmissions are sent before data transmission:
    1. Request for connection (SYN)
    2. Response to the request (SYN/ACK)
    3. A connection is established (ACK)
- After initial three messages, payload is sent

## UDP

- Unreliable, connectionless protocol
    - No three-way handshake
    - No guarantee of data delivery
- No error checking, sequencing, or flow control
    - Makes UDP more efficient than TCP
- Useful for live audio or video transmission over the Internet
- More efficient for carrying out messages that fit in one data packet
- Four fields in UDP header:
    - Source port
    - Destination port
    - Length
    - Checksum
        - Optional in IPv4, required in IPv6

## IP

- Operates at Network layer
- Specifies where data should be delivered
- Identifies data's source and destination IP addresses
- Enables TCP/IP to interwork
    - To traverse more than one LAN segment and more than one type of network through a router
- Unreliable, connectionless protocol
    - Does not guarantee data delivery, no session is established before data transmission
- Depends on TCP to ensure messages are put back together in the right order and all reach the correct application on the host

### IPv4 packet

- Version
    - Always 4
- IHL (Internet header length)
    - Length of header in bytes, 20-60
- DiffServ (differentiated services)
    - Priority and quality of service levels
- Total length
    - Header + data length in bytes: max 65535
- Identification, flags, fragment offset
    - Used to identify fragments
- TTL (time to live)
    - Reduced by 1 each time packet is forwarded by a router
    - Packet is discarded when TTL reaches 0
- Protocol
    - Type of protocol contained in the data of the packet (ICMP, TCP, UDP)
- Source IP address
- Destination IP address
- Options
    - Optional routing and timing information
- Padding
    - Filler to ensure header is multiple of 32 bytes
- Header checksum
    - Error checking for the header
- Data
    - TCP segment, UDP datagram, ICMP message

### IPv6 packet

- Version
    - Always 6
- Traffic class
    - Packets priority, similar to DiffServ
- Flow label
    - Helps router ensure packets belonging to the same transmission arrive together
    - Also helps with traffic prioritization
- Payload length
- Next header (Like protocol field in IPv4)
- Hop limit (like TTL in IPv4)

### ICMP

- Core network layer protocol that reports success or failure of data delivery
- Can indicate the following:
    - When part of a network is congested
    - When data fails to reach its destination
    - When data has been discarded because the allotted TTL has expired
- Announces transmission failures to sender, but does not perform error correction
- Provides critical information for network troubleshooting
- ICMPv6 performs the role of ICMP and ARP on IPv4 networks

### ARP (Address Resolution Protocol) on IPv4 networks

- Works in conjunction with IPv4 to discover the MAC address of a host or node on the local network
    - And to maintain a database mapping IP addresses to MAC addresses on the local network
- Layer 2 protocol that uses IP in layer 3 and relies on broadcasting
    - Operates only within local network
- ARP table can contain two types of mappings:
    - Dynamic - created when a client makes a request that could not be satisfied by an existing entry in the table
    - Static - entered manually using the `arp` utility

### NDP (Neighbor Discovery Protocol)

- Used by IPv6 to learn about other devices on the network