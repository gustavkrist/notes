- Scrambles information so it requires reversing the cipher to read
- Evaluated by primarily three benchmarks:
    - Confidentiality
    - Integrity
    - Availability

## Key encryption

![[Pasted image 20261206182139.png|329]]

- Key is a random string of characters
    - Used with the data to create a ciphertext
- Two categories:
    - Public key encryption
        - For digital signature:
            - Data is encrypted with private key
            - Can be decrypted by anyone with a freely available public key
        - For confidential data transfer:
            - Data is encrypted with recipient's public key
            - Can only be decrypted by recipient with their private key
    - Private key encryption
        - Data is encrypted and decrypted with the same private key that must be securely communicated between the parties

## IPsec

- Encryption protocol suite that defines rules for encryption, authentication, and key management for TCP/IP transmissions
- Creates secure connections in five steps:
    1. IPsec initiation
    2. Key management
    3. Security negotiations
    4. Data transfer
    5. Termination
- Operates in two modes:
    - Transport mode
    - Tunnel mode

## SSL and TLS

- Both are methods for encrypting TCP/IP transmissions
- Work side by side, widely known as SSL/TLS or TLS/SSL
- When client and server establish an SSL/TLS connection, they establish a unique session which is an association between client and server
    - Session defined by an agreement on a specific set of encryption techniques
    - Session created by SSL handshake protocol
- Handshake protocol allows client and server to authenticate
    - Similar to TCP three-way handshake