- Service that allows a client to connect with an log on to a server, LAN, or WAN in a different geographical location
- Requires a RAS (remote access server)
- Two type of RAS:
     - Dedicated services
     - Software running on a server
- Types of remote access include:
    - Remote file access
    - Terminal emulation (aka virtual computing)
    - VPN

## Remote File Access

### FTP (File Transfer Protocol)

- FTP provides remote file access
- Three technologies related to FTP:
    - FTPS (FTP Secure / FTP over SSL) offers added layer of protection for FTP using SSL/TLS
    - SFTP (Secure FTP) is a file transfer version of SSH that includes encryption and authentication for sharing files
    - TFTP (Trivial FTP) is a simple protocol similar to FTP except it has no authentication or security for transferring files

## Terminal Emulation

- Software that allows a user on one computer (client) to control another computer (host or server)
- Examples of command line software: Telnet, SSH
- Examples of GUI-based software: RDP, join.me, VNC, Team Viewer
- **Telnet** allows remote control of a computer, but has little security for establishing a connection (poor authentication), and no security for transmitting data (no encryption)
- **SSH** (secure shell) is a collection of protocols that provide secure authentication and encryption
    - Guards against number of threats: IP spoofing, unauthorized access to host, interception of data in transit, DNS spoofing
    - Secure connection requires SSH running on both client and server
    - Allows for password authentication using public and private keys
- **RDP** is Microsoft's proprietary protocol used to connect to and control a remote Windows computer
- **VNC** (Virtual Network Computing) uses the cross-platform protocol RFB (remote frame buffer) to remotely control a host or server
    - Open source
- **Out-of-band management** relies on dedicated connection between client and each network device
    - Remote management card installed to network device's console port
    - A single device (i.e. console server, console router) provides centralized management of all linked devices

## VPNs (Virtual Private Network)

- Network connection encrypted from end to end that creates a private connection to a remote network
    - Sometimes referred to as a tunnel
- Can be classified according to three models:
    - Site-to-site VPN
    - Client-to-site VPN
        - Also called host-to-site VPN or remote-access VPN
    - Host-to-host VPN
- To ensure VPN can carry all types of data safely, special VPN protocols encapsulate higher-level protocols in a process called tunneling
- Many VPN tunneling protocols operate at data link layer to encapsulate the VPN frame into a network layer packet
- Some VPN tunneling protocols work at Layer 3, which enables additional features and options
![[Pasted image 20261206202913.png|457]]
## Remote Access Policies

- Common requirements for a good remote access policy:
    - Remote access devices must be up to date with patches, anti-malware software, and a firewall
    - Devices must be controlled by a strong password or biometric measures
    - Passwords must be strong and exchanged periodically
    - The device's internal and external storage devices must be encrypted
    - Company and customer data must be kept secure
    - The loss or theft of any devices used for remote access must be reported immediately
    - Encrypted VPN software must be used to remotely access company network resources
    - While remotely connected to the company network, the device must not be connected to the open Internet, or any other network not fully owned or controlled by the employee
    - Remote sessions must be terminated when not in use