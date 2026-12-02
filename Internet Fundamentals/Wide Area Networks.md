---
id: "Wide Area Networks"
aliases: []
tags: []
---
## Wan Essentials

- WAN traverses a significant distance
- Typically supports very high throughput
- Type of WAN needed depends on:
  - Traffic load
  - Budget
  - Geographical breadth
  - Commercially available technology

### WAN vs LAN

- Lan connects nodes - WAN connects networks (over wide geographical area)
- Differ at Layers 1 and 2 access methods, topologies, media
- Both use the same protocols for Layer 3 and higher
- LANs are typically privately owned
- WANs are typically owned and operated by telcos, aka NSP (network service providers)

### Entry Point Equipment

- **Data Terminal Equipment (DTE)** is customer's endpoint device for the WAN
- **Data Communications Equipment (DCE)** is the carrier's endpoint device for the WAN
  - Communicates on WAN, usually owned by ISP
  - For DSL or cable internet, often a **modem**, which converts between analog and digital signals
    - Often DTE and DCE are combined into one nowadays
- **Customer Premises Equipment (CPE)** is equipment located on the customer's premises
- **Demarc (demarcation point)** is the point where the carrier's responsibility ends and the customer's begins

![[Pasted image 20261116001548.png]]

#### Equipment often found near demarc

- **NIU (network interface unit)** connects the ISP's local loop to customer's network
- **Line driver** is a repeater that can boost the signal across greater distances
- **CSU/DSU (channel service unit/data service unit)** serves as endpoint for dedicated connection between ISP and customer
  - Mainly used for connecting to a digital circuit like a T1 line, not used much anymore

![[Pasted image 20261116001828.png]]

## WAN Connectivity

- **Broadband** - cables and bandwidth shared between multiple customers
  - ISP makes a best effort attempt to provide up to advertised bandwidth
  - Bandwidth is **asymmetrical** - download faster than upload speeds
- **DIA (dedicated internet access)** - bandwidth is dedicated to single customer
  - Bandwidth is **symmetrical** - same download and upload speeds
  - Important for businesses that back up large amounts of data online

### WAN Connection Methods

#### DSL (Digital Subscriber Line)

- WAN connection method operating over the **PTSN (public switched telephone network)**
- Supports multiple data and voice channels over a single line
  - Requires repeaters for longer distances
  - Distance between customer and CO affect throughput
- Nowadays uses digital transmission and fibre for backbone
- Uses advanced data modulation techniques
- Might use a modulation technique based on amplitude or phase modulation to alter waves at higher frequencies to carry data
- Different types that vary in throughput rates, modulation techniques, capacity, and distance limitations
  - xDSL refers to all DSL varieties, x is replaced by variety's name
  - Better-known varieties
    - ADSL (asymmetric DSL) - Faster download speeds than upload
      - Most common form
    - VDSL (very high bit rate DSL, variable DSL) - Faster than ADSL, also asymmetric
    - SDSL (symmetric DSL) - Equal download and upload speed, max around 2 Mbps

#### Cable Broadband

- Also called cable Internet or cable modem access
- Based on coaxial cable wiring used for TV signals
- Standardized by international cooperative effort
  - Suite of specifications called DOCSIS (Data Over Cable Service Interface Specifications)
- Typically asymmetric speeds
  - I.e. 70 Mbps download, 7 Mbps upload
- Highest DOCSIS standard 4.0 allows up to 10 Gbps down, 6 Gbps up
- **HFC (hybrid fibre coaxial)** networks use fibre-optic cabling to connect cable company's distribution center to distribution hubs, then to optical nodes near customers

![[Pasted image 20261116003421.png]]

- Requires a **cable modem** that modulates and demodulates signals
  - Operate at physical and data link layers
  - May connect to connectivity device like router or switch
  - Combo devices can combine modem functionality with a SOHO router
- Provides dedicated and continuous connection
- Requires many subscribers to share same local line
  - Raises concerns about security and actual throughput

#### Fibre

- ISP offerings for WAN connections using fibre:
  - FTTN (fibre-to-the-node or fibre-to-the-neighborhood)
    - Fibre to node serving a few hundred customers
    - Last portion of connection from node to customer is copper or coaxial
  - FTTC (fibre-to-the-curb)
    - Fibre to equipment cabinet serving a few customers
  - FTTB (fibre-to-the-building) or FTTH (fibre-to-the-home)
  - Fibre closer to premise = faster speeds
- MONs (metropolitan optical networks) bring fibre to the customer
  - Dense local network attempts to make direct connections available to more customers

![[Pasted image 20261116003814.png]]

#### Leased Lines

- Provide dedicated bandwidth on fibre optic connections
- Offers advantages:
  - Dedicated bandwidth
  - Symmetrical bandwidth
  - SLA-backed guarantee
- Ongoing monthly costs vary greatly depending on:
  - Required bandwidth
  - Distance to ISP's exchange or between company's own locations

![[Pasted image 20261116004216.png]]

## Wireless WANs

Specifically designed for high-throughput, long-range digital data exchange

### 802.16 (WiMAX)

- WiMAX (Worldwide Interoperability for Microwave Access)
- Line-of-sight transmission between two antennas for use with fixed clients
- Ability to transmit and receive signals up to 50 km
- Offers installation savings and benefits over other broadband services
- Well-suited for rural customers

![[Pasted image 20261116004920.png]]

### Cellular

- Initially designed for analog phone service
  - Today can deliver data and voice
- Generations include:
  - 1G (first generation) were analog
  - 2G used digital transmission up to 240 Kbps
  - 3G supported data rates up to 384 Kbps
    - Data communications use packet switching
  - 4G characterized by an all-IP network for data and voice
    - Throughputs of 100 Mbps to 1 Gbps
  - 5G require minimum speeds of 1 Gbps and max 20 Gbps, upload up to 10 Gbps
    - Some providers focus on high speeds at short distances
    - Others focus on more resilient connections over longer distances

![[Pasted image 20261116005621.png]]

- Cells can vary between 300m to 20km in diameter
- MSC controls switching

### Satellite

- Used for transmitting consumer voice, video, music, and data
- Satellite orbits:
  - Most satellites in geosynchronous orbit
    - GEO (geosynchronous earth orbit) satellites orbit at same rate the Earth turns
  - Information transmitted to satellite in uplink from Earth-based transmitter
  - Satellite transponder transmits signal to Earth-based transmitter in downlink
    - Unique frequencies used for downlink
    - Frequencies and satellite orbit locations operated by government departments
  - GEO satellites are the type used by most popular satellite data service providers
- Satellite service typically asymmetrical, bandwidth shared among many subscribers
- Throughputs vary and are controlled by service provider
- Need a line-of-sight path to satellite with unobstructed sky

![[Pasted image 20261116005952.png]]

