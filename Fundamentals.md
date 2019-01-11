- [Encoding & Decoding](#Encoding--Decoding)
- [Encryption & Decryption](#Encryption--Decryption)
- [Hashing](#Hashing)
- [Message integrity functions](#message-integrity-functions)
- [Digital Certificates](#digital-certificates)
- [Cryptographic Services](#cryptographic-services)

## Encoding & Decoding
- makes it easier to store, transmit, read binary data
- textual representation of binary information
- provides no protection of information
- easily reversible process
- Examples: ASCII->Binary, Binary->Hex, Binary->Base64

------------------------------
## Encryption & Decryption
- protects confidentiality of information
- reversible with encryption key

### Symmetric cipher (Secret Key Cryptography)
  - advantages:
    - substantially faster than asymmetric cipher
    - hardware acceleration support
    - substantially shorter key length
  - drawbacks
    -  key destributions problem
#### Stream cipher
  - processes input 1 bit/byte at a time
  - combines the plaintext bit-by-bit/char-by-char to the stream of key
  - output based on the hidden internal state that changes as cipher operates
#### Block cipher
  - processes input in fixed-length blocks
  - can operate in a stream-cipher mode

### Asymmetric cipher (Public Key Cryptography)
  - advantages:
    - solves key distribution problem
    - ability to publish the key and still have secure encryption
  - common usage examples:
    - HTTPS: to establish encrypted connection through which secret key exchanged
    - HTTPS connections use Transport Layer Security (TLS) with both assymmetric & symmetric ciphers
        - TLS creates an encrypted connection using asymmetric ciphers and keys
        - TLS uses this connection to exchange a symmetric key between client & server 
        - TLS establishes new encrypted connection based on faster symmetric ciphers
        - Remainder of this TLS session uses the symmetric cipher-based connections
        - Subsequent encrypted connections will continue to use symmetric ciphers

### Relationship between Keys and Ciphers

#### Encryption
- using the same cipher algorithm and the same plaintext, but 2 different keys, even single bit variation, generate 2 different cipher-texts with big changes
- without having both of those keys and running the same algorithm twice, it would be impossible to predict those changes

    ```
                Key1                 -----> ciphertext1
    plaintext  ------->  [Encrypt] <
                Key2                 -----> ciphertext2
    ```

#### Decryption
-  decrypting the cipher-text with proper key and appropriate cipher results in original plaintext

    ```
                  Key1                  
    ciphertext1  ------>  [Decrypt] -----> plaintext

    ```                            
- decrypting the cipher-text with wrong key, results in cipher failure or an garbage text
    
    ```
                 Key2                  
    ciphertext1 ------>  [Decrypt] -----> Error/Garbage

    ```
#### Randomness
- encrypting the same plaintext using the same cipher and the same key results in the same cipher-text. 
- this is the problem that makes it easier for an atacker to compromise communications

    ```
                 Key1                  
    plaintext1  ------>  [Encrypt] -----> ciphertext1
                 Key1                                   > not unique | insecure
    plaintext1  ------>  [Encrypt] -----> ciphertext1

    ```
- to make every cipher-text to be unique, we add some randomness to the text before encryption
- one of the approaches is prepending unencrypted *initialization vector* to the plaintext

    ```
                        Key1                  
    IV1 + plaintext1  ------->  [Encrypt] -----> ciphertext1
                        Key1                                   > unique | secure
    IV2 + plaintext1  ------->  [Encrypt] -----> ciphertext2

    ```
- unencypted initialization vector can be used to decrypt the message to get the original plaintext

    ```
                   Key1                  
    ciphertext1  ------->  [Decrypt] -----> IV1 + plaintext
                   Key1                                     
    ciphertext2  ------->  [Decrypt] -----> IV2 + plaintext

    ```

### Relationship between Key Length and Ciphers
- ciphers can operate with different length keys
- changing the key length = changing keys
- finding the best key length is complex
- for a given cipher, using longer key:
  - usually, but not always, results in stronger encryption
  - decreases performance
  - performance impact may not worth the increase in security

### Cryptographic Performance Factors
  - Symmetric vs. Asymmetric ciphers
    > symmetric ciphers are much faster & require shorter key length for the same encryption strength
  - Cipher algorithm
    > different ciphers have different performance characteristics
  - Key length
    > the shorter the key, the faster the cipher
  - Parallel processing
    > ciphers designed for parallel processing are faster
  - Hardware acceleration
    > many CPUs have built-in instructions to accelerate AES encryption

------------------------------
## Hashing
- not reversible process

### Cryptographic Hash Function
- takes variable length input and produced unique fixed-length output called hash value
- mathematically impossible to recover the original input value knowing only the output value

| Input | Algorithm | Hash value, fixed-length 160 bits                 |
| ------| --------- | ------------------------------------------------- |
| Bat   | SHA-1     | 0xACDF41B2A87ACDF41b2A87ACDF41b2A87TR56U78        |
| Cat   | SHA-1     | 0xCEBE54C7626CEBE54C7626CEBE54C7626CEBE54C7626    |

- given hashing algorithm produces the same length hash value regardless of the size of the input

| Algorithm | Hash length |
| --------- | ----------- |
| SHA-1     | 160 bits    |
| SHA-224   | 224 bits    |
| SHA-256   | 256 bits    |
| SHA-384   | 384 bits    |
| SHA-512   | 512 bits    |

- same input with the same hash algorithm producesthe same hash value
```
    Input1 --->                 
                 [Hash algorithm 1]  ---> Hash1
    Input1 --->
```

- same input with different hash algorithms produce different hash values
```
    Input1 --->  [Hash algorithm 1]  ---> Hash1
                     same lengh          
    Input1 --->  [Hash algorithm 2]  ---> Hash2
```
#### Hashing Performance Factors
 - Hashing algorithm
 - Length of input
 - Hardware acceleration

------------------------------
## Message integrity functions
> a cryptographic algorithm that assures the message has not been <i>tampered</i> with. 

- Tampering
    > attack against the integrity, authenticity or availability, e.g. modifying the message, forgery, spoofing (creating or replaying message, pretending someone you are not), etc.
- Integrity
    > means that data remains unchanged while stored or transmitted; refers to protecting information from being modified by unauthorized parties.
- Authenticity
    > assurance that a message, transaction, or other exchange of information is from the source it claims to be from
- Authentication
    > the process or action of verifying the identity of a user or process
- Availability 
    > ensuring that authorized parties are able to access the information when needed.
- Non-repudiation
    > assurance that a party to a communication cannot deny the authenticity of their signature on a message that they originated.

There are 2 types of message integrity functions:
1. Symmetric key-based - __Message Authentication Code__. `Authenticity`, `Integrity`, ~~`Non-repudiation`~~
2. Asymmetric key-based - __Digital Signatures__ `Authenticity`, `Integrity`, `Non-repudiation`

|                             | Key        | Authenticity | Integrity | Non-repudiation |
|-----------------------------|------------|--------------|-----------|-----------------|
| Cryptographic Hash Function | None       |              |    Yes    |                 |
| Message Authentication Code | Symmetric  |     Yes      |    Yes    |                 |   
| Digital Signature           | Asymmetric |     Yes      |    Yes    |       Yes       |


### Message Authentication Code
To generate MAC Alice uses the secret key for verification of her message sent to Bob. Bob must have an access to the same secret key used to generate the MAC to verify the message hasn't been tampered. Because, Alice and Bob share the secret key, either of them could have generated the MAC.
```
                    sends [Message, MAC]
         ALICE  ------------------------------> BOB
 creates MAC of Message                    verifies Message
      [secret key]                            [secret key]      
```
### Digital Signature
If Alice uses her own **private key** to generate the **digital signature**, Bob only needs access to Alice's **public key** with **digital signature** generated by Alice to verify authenticity and integrity of the message. Unlike a MAC, digital signature assures non-repudiation. Because, every party on the communication posess unique signatures. This unequivocally identifies the signer, assuming the signing party's private key was kept confidential. 
```
                       sends [Message, Signature]
           ALICE   ------------------------------------>    BOB
       signs Message                                  verifies Message
    [Alice's Private Key]                            [Alice's Public Key]      
```
Digital signatures are more widely deployed than MACs, because of the simplicity of key distribution and advanced features such as non-repudiation.

### HMAC
One of the MAC schemes called HMAC (Hash-based Message Authentication Code). 
- The standard approach of bulding HMAC is defined in RFC 2104.
- HMAC uses any iterative cryptographic hash function with shared secret key to produce MAC
- Cryptographic strength of HMAC depends on the underlying iterative hash function
- Every iterative hash algorithm processes messages in blocks
  - block is a fixed-length portion of string
  - block size varies for different hash algorithms
  - symmetric key length >= block-size
- Don't create HMAC, use verified HMAC

### Creating HMAC
```
1.  [secret key] ----> [hash key 1], [hash key 2]

2.  [hash key 1] + [message] ---append----> [result 2]

3.  [result 2]  ----------hash------------> [result 3]

4.  [hash key 2] + [result 3] ---append---> [result 4]

5.  [result 4] ------------hash-----------> [ HMAC ]

```
### Creating Digital Signature
Alice signs the message and sends to Bob. But, before that, she has to create her own pair of **[public key]** & **[private key]**, then share only her [public key] with the world.
```
1.  [original message] ---------------hash-------------> [message hash]

                          [Alice's private key]
2.  [message hash] --------------encrypt-------------> [encrypted hash]

                            [Base64]
3.  [encrypted hash] -------encoding---------> [encoded encrypted hash]


4.  [original message]  +  [encoded encrypted hash] ---> [MESSAGE HASH]
```
Bob receives the **[message hash]** from Alice and verifies it.
```
1.  [MESSAGE HASH]  ----> [original message] + [encoded encrypted hash] 


2.  [original message] ----------------hash------------> [message hash]

                                      [Base64]
3.  [encoded encrypted hash] ----------decode--------> [encrypted hash] 

                           [alice's public key]
4.  [encrypted hash] -------------decrypt------------> [decrypted hash] 


5.  [message hash] <--------------compare----------->  [decrypted hash]

```
### Creating Encrypted and Signed Message
If Alice wants to keep contents of her message private (confidentiality), she has to encrypt and sign the message before sending to Bob. For this, she has to retrieve Bob's Public key, too. Alice's digital singature software processes the message as follows:
```
                                                           one-time
1.  [pseudo-random number generator]  -----------------> [session key]

                        [Bob's public key]
2.  [session key] -----------encrypt---------> [encrypted session key]


3.  [original message] --------------hash-------------> [message hash]

                          [Alice's private key]
4.  [message hash] -------------encrypt-------------> [encrypted hash]


5.  [original message]  +  [encrypted hash] ----------> [Message+Hash]

                          [session key]
6.  [Message + Hash] ---------encrypt-------> [encrypted Message+Hash]


7.  [encrypted session key] + [encrypted Message+Hash] ---> [encrypted K+M+H]

                                 [Base64]
8.  [encrypted K+M+H] -----------encoding---------> [encoded encrypted K+M+H]
```

When Bob receives his digital signature sofware processes the message as follows:
```
                                        [Base64]
1.  [encoded encrypted K+M+H]  ----------decode-------> [encrypted K+M+H] 


2.  [encrypted K+M+H]--split-> [encrypted session key] + [encrypted Message+Hash] 

                                        [Bob's private key]
3.  [encrypted session key]  -----------------decrypt-------------> [session key]

                                         [session key]
4.  [encrypted Message+Hash] --------------decrypt---------------> [Message+Hash] 


5.  [Message+Hash] ---------split-------> [original message]  +  [encrypted hash]

                                  [Alice's public key]
6.  [encrypted hash] -------------------decrypt----------------> [decrypted hash] 


7.  [original message] ---------------------hash-----------------> [message hash]


8.  [message hash]  <--------------------compare------------->   [decrypted hash]

```
In this case, Bob has assurance that only he can read the contents of the message he received from Alice (confidentiality), because message was encrypted using his private key. Bob, also has an assurence that message originated only from Alice (authenticity), and hasn't been tampered (integrity). 

### Other applications of Digital Signature
In addition to protecting messages from tampering, digital signatures are widely uses in:
- Signing contracts, legal documents - as an electronic equivalent of hand-written signature
- Protecting software - as software launchers validate software before allowing execution.
- Secure booting - as OS validates firmware during boot process.

## Digital Certificates
To sign her messages electronically, Alice shares her public key to the world; or, when she retrieves Bob's public key to encrypt her message addressed only to Bob.
 - how can she publish her public key in a format that others can understand?
 - how can Alice be sure that Bob's public key she retrieved is legitimate, and that it actually belongs to Bob?

The answer to these questions is Digital Certificates and Trent.

### Digital Certificate
> an electronic document used to prove the ownership of a public key.

Ideally, a trusted 3rd party issues the digital certificate. 

Information included in a digital certificate:
- owner's public key
- owner's verified identity
- expiration date
- the issuer's identity
- the issuer's digital signature(s)
 
 The issuer's digital signature(s) validates the integrity of the certificate and the authenticy of the issuer. 

### Trent 
> a fictious name, used in standard cryptographic model, of a trusted 3rd party who creates a digital certificate.

Alice and Bob must trust that Trent has used reasonable means to verify that owner of the public key is indeed who they claim to be.    

### Registrar
> a company that verifies identities and signs digital certificates. 

For public-facing digital certificates, a trusted 3rd party called a **Registrar**. Registrars are companies like Verisign, Thawte, Comodo, DigiCert, Entrust and others.

### Registration Authority
> internal trusted body within an organization that verifies identities and signs digital certificates. 

For company-wide digital certificates, a trust 3rd party called a **Registration Authority**. For brevity, the term registrar can be used interchangeably.

### Certificate Signing Request
> an electronic document that is sent to the registrar and used to create a digital certificate

The steps to create a CSR:
1. Create a pair private key and public key. 
2. Use registrar's CSR utlity to fill in the details
  - public key's location
  - organization's name, address, ISO country code
  - server's fully qualified domain name (FQDN)   
  - certificate administrator's email alias or mailing-list
3. Submit the CSR with payment and proof that you are authorized to create the certificates

### Common Types of Digital Certificates

| Certificate type                  |  Description                                       |
|-----------------------------------|----------------------------------------------------|
| Single Server (SSL Certificate)   | tied to a single, fully qualified domain name (FQDN), such as www.example.com |
| Unified Communications (UC)/ Subject Alternative Name (SAN) | tied to multiple FQDNs within single domain, such as www2.example.com, secure.example.com; registrar limits it to 20-30 names  |
| Wildcard                    | tied to a base FQDN, such as *.sample.com         |
| Extended Validation  (EV)   | variation of Single Server, UC, Wildcard; indicates that registrar extensively validated the owner  |
| Personal                    | asserts owner's identity for example for email signing and encrypting, smart cards such as employee badges, national identity cards, credit cards.  |
| Software-Signing            | used to digitally sign the software; issued by software vendors, such as Microsoft, Apple, etc.                |
| Hardware Identity           | contains make, model, serial #, manufacturer, device-specific info, such as media access control (MAC) address  |
| Certificate-Signing         | allows holder to issue and sign certificates within a scope |
| Root                        | allows holder to sign certificates of any scope; anyone create root certificate, but OS and browser vendors rigorously control which certificates they install and accept in their systems;   |
| Self-Signed  | signed by its creator, doesn't have recognized root certificates as its signer; used by small organizations to avoid complexity of in-house facility to issue unimportant certificates, such as those used in testing or internal host identification |

### Certificate Chain of Trust

The most important type of digital certificate is the **root certificate**. Because the registrar is the trusted 3rd party, the certificates it issues must be trusted. The digital certificate issued by the trusted registrar known as the **root certificate**. 

Every valid certificate has a **chain of trust** that starts from the root certificate. OS, browsers and other applications have a list of root certificates that trustes as valid.

Some registrars use their root certificate to sign all certificates they issue. Others use an intermediate certificate to sign the certificates that they issue.

When validating of an issued certificate, each certificate in the chain is checked, all the way back to the root. If any certificate in the chain fails validation, the entire chain is invalid.

```
    [Registrar's Root Certificate]
                |
            [Intermediate Certificate]
              (registrar's signature)
                            |
                        [ End-issued Certificate ]
                        (intermediate's signature)
                   

```
To validate the certificate:
1. extract the signature from the end-issued certificate and validate it using the intermediate's public key.
2. extract the signature from the intermediate certificate and validate it using the registrar's root certificate public key.
3. validate that the root certificate is in the OS's key chain and that is marked as trusted.

### Public Key Infrastructure
Public Key Infrastructure (PKI) supports issuance, maintenance, and revocation of digital certificates. PKI has many components, including people, processes, and technology.

Components of PKI include the following:

#### Certificate Authority (CA)
- Creates digital certifiactes
- Maintains database of issued certificates
- Maintains certificate status: Good or Revoked

#### Registration Authority (RA)
- Validates the identity of the certificate request
- Requests certificates from the CA and distributes them to the requester
- Process revocation requests
- Informs the CA of validated requests

A registrar is a public Registration Authority that also acts as a Certificate Authority. 
When organization operates its own internal PKI, the distinction between RA and CA is more obvious, than it is in the case of a public registrar.

### Certificate Revocation
Certificate revocation is the process of informing the world that certificate is no longer valid.
A certificate is revoked if
- it has expired
- it was issued to a fraudulent requester
- its private key has been compromised
The CA tracks the certificate's status. The RA determines whether to revoke a certificate, and asks CA to its status. 
There are two common methods for distributing a certificate's status:
- Certificate revocation list (CRL) - a downloadable list maintained by each registrar; no longer practical
- Online Certificate Status Protocol (OCSP) - current method for real-time status queries; 

OCSP recognizes 3 possible values: `Good`, `Revoked`, `Unknown`. Any certificate for which `Good` status cannot be obtained, considered bad and should not be accepted. OCSP has issies of latency, compromised privacy (registrar can track who visits which website). OCSP is the best available alternative and better that blindly accepting every non-expired certificate that has been validated by the chain of trust.

### PKI Security Flaws
- User failure, such as ignoring browser warning and accepting bad certificates
- Software and configuration bugs, such as failure of browsers to property check the chain of trust or the status of certificates
- Protocol atacks are common, such as man-in-the-middle atacks on TLS sessions.
- Compromise of root certificates. CA have been hacked to issues fraudulent certificates. 

Proposed solution is a Public Certificate Notary that allows browsers to query them with the certificate. However, PKI and cryptography must be threat-model and treated with skepticism.

## Cryptographic Services

### Protected Communications
Primary use of cryptography is to protect communcations. There are 3 types of protected channels:
- Authentic
- Confidential
- Secure

|  Protected channel   | Disclosure Resistance | Tamper Resistance | Example                       |
|----------------------|-----------------------|-------------------|-------------------------------|
| Authentic channel    |                       |        yes        | message signed, not encrypted |
| Confidential channel |        yes            |                   | message encrypted, not signed |
| Secure channel       |        yes            |        yes        | message encrypted and signed  |

NOTES: Tampering is an atack against integrity, authenticity, or availability.
- Signing a message does not make the message fully tamper-resistant.
- Signing helps ensure `integrity`.
- Signing cannot fully ensure `authenticity`. It cannot protect against a replay atacks.
- Signing cannot ensure `availability`. It cannot ensure delivery or protect against denial of service atacks.

#### Authentic channels
Authentic channels are tampering resistant and assure following:
- Integrity of the message. 
> Proof that message has not been modified. Digital signature or MAC provides this proof.
- Authenticity of the sender: anti-spoofing.
> Proof that the sender is legitimate, and non-repudiation of the sender's identity.
- Authenticity of the message: anti-forgery.
> Proof that message is legitimate, i.e., that it is not a forgery or a replay.
- Availability of the message: 
> Proof that message was delivered. Cryptography cannot ensure availability and cannot prove delivery or receipt of the message, or prevent denial of service. Protocol by which message is delivered must have mechanisms to ensure availability.

Examples of authentic channels:
- digitally signed email sent with a delivery receipt request.
- digitally signed PDF document with a visible version # and timestamp, written on CD and delivered by a service that requires a signature upon receipt.

#### Confidential channels
Confidential channels are disclosure resistant.
Example: HTTPS
- no availability assurance
- weak integrity assurance

#### Secure channels
Secure channels protect against both, disclosure and tampering.
Example: SSH, depending upon how properly they are configured
- authenticates both ends of the channel
- integrity depends on protocols provided on both ends, client and server, and actual protocol used on connection setup. 
- limited availability assurance
- confidentiality depends on the how channel was configured. Improper configuration may lead to un-encrypted and weak integrity assurance.


### Secure Tunnels
Secure tunnels provide a secured point-to-point connection between two systems or networks.
Example of secure tunnels include: 

#### Virtual Private Network (VPN) Tunnel
- a secured connection in which the remote client network appears to be part of the host local network
- Commonly deployed protocols:
  - IPSec
  - L2TP
  - PPTP - although deployed widely, should not be used, because it is flawed

#### Transport Layer Security (TLS) Tunnel
- secure replacement for Secure Sockets Layer (SSL)
- marketed as SSL VPN, but all versions of SSL are badly broken and SSL should not be used
- implemented with
  - hardware appliances
  - software:  OpenVPN, stunnel

#### Secure Shell (SSH) Tunnel
- secure tunnel usually between client and server, often used when a server does not support protocol-level security
- example: a secure IMAP connection for a mail server that does not support IMAPS

### Wireless Networks
Cryptographics services are key to securing wireless networks. They typically *authenticate users* attempting to access the network and *encrypt the traffic* on that network.

When using any public wireless network, you should immediately enable the VPN. Otherwise, everything you do on the public network can be viewed by everyone on network. There is no expectation of privacy on any public or unencrypted network.

Public places are common targets for rogue WiFi access points. Cryptography cannot prevent accidentally joining a rogue network, but VPN protects against accidental information disclosure. Cryptographic services provide no defenses against rogue WiFi networks.

### Secure Application Protocols
Many internet protocols were developed without considering security, and now communication over these protocols needs to be secure. TLS has been bolted onto original protocls to create secured communication, without having to develop new secure protocols. TLS provides simple, cost-effective  solution to secure an existing network protocols without the expense of developing new secure protocol from the ground up. Examples:
- For HTTP:  HTTPS
- For LDAP:  LDAPS
- For email related protocols: IMAPS, POPS, SMTPS
- For VoIP networking:  SIPS, SRTP, SRTCP
- For IRC, Telnet, FTP:  IRCS, TELNETS, FTPS

### Whole-Disk Encryption
Cryptography is increasingly used to encrypt storage media. Most whole-disk encryption schemes encrypt every disk sector using symmetric encryption. The key is usually protected by encrypting it with the user's credentials as a passphrase. User must enterstheir credentials to unlock the drive.

When laptop lost or stolen (if whole disk encryption applied properly) the contents are rendered unreadable. This is only effective if the laptop was powered off when not in use. However, if lost or stolen laptop was in sleep or hibernation mode, the disk drive can be unlocked, or the encryption key can be recovered from memory to unlock the disk. Similarly, if user stores password or two-factor authentication device (RSA SecureID token) in the same bag with their laptop, the disk can be unlocked using these credentials. 

Hardware-based disk encryption:
- the disk drive is encrypted by its hardware
- the entire drive, including all boot info, can be encrypted

Software-based disk encryption:
- does not encrypt the partition table, boot sectors
- some systems leave an entire boot partition unencrypted

### File Encryption
- is a feature of file editing applications
- protects individual files
- allows file signing
- allows encryption of encrypted disk partition
- supports virtual partitions

### Database Encryption
Common approaches to securing databases, and some their petential security issues include:
- **Hardware-level disk encryption**. For databases on raw partitions

- **Whole-disk or file-level encryption**. For databases on formatted file systems partitions
  - can leave backups and exported data unsecured
  - only the media is secured, not the data in the database

- **DBMS-based encryption**. For example, encryption of sensitive columns in the database.
  - often leaves data exposed to malicious database queries

- **Server-side application-based encryption**. Data is encrypted by the application querying the database. The database has no knowledge that data is encrypted.
  - may expose data in memory or over the networks
  - can limit the ability to perform ad-hoc queries on encrypted data

- **Client-side application-based encryption**. Data is encrypted by the client application. Neither server nor database knows that data is encrypted The database has no knowledge that data is encrypted.
  - may create key-management issues

### Backups
Backups can pose significant security risk and often contain unencrypted sensitive data, unless data is encrypted at the file level. One of the main security issues is key management, and the solution depends on the backup system or software.
- **Backups of encrypted disks:**
  - produce unencrypted archives
  - unencrypted files are backed up, not encrypted raw disk sectors
- **Backups of database transaction records and database archives** are unencrypted, unless the records in the database itself are encrypted/

- **Offsite backups:**
  - often out of owner's physical control; 
  - vulnerable to unauthorized access
  - theft of backups is a common risk


### Tamper Detection
Tamper detection applications detect changes to static information on a system, such as operating system files. 

These applications scan static information, and compute cryptographic hash for each file. Some applications provide directory-level checks as well. 

They help determine if static information has been modified on a system, which can provide an early alert to intrusions.