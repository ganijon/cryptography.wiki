- [Encoding & Decoding](#Encoding--Decoding)
- [Encryption & Decryption](#Encryption--Decryption)
- [Hashing](#Hashing)
- [Message integrity functions](#Message-integrity-functions)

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
- using the same cipher algorithm and the same plain-text, but 2 different keys, even single bit variation, generate 2 different cipher-texts with big changes
- without having both of those keys and running the same algorithm twice, it would be impossible to predict those changes

    ```
                Key1                 -----> CipherText1
    PlainText  ------->  [Encrypt] <
                Key2                 -----> CipherText2
    ```

#### Decryption
-  decrypting the cipher-text with proper key and appropriate cipher results in original plain-text

    ```
                  Key1                  
    CipherText1  ------>  [Decrypt] -----> PlainText

    ```                            
- decrypting the cipher-text with wrong key, results in cipher failure or an garbage text
    
    ```
                 Key2                  
    CipherText1 ------>  [Decrypt] -----> Error/Garbage

    ```
#### Randomness
- encrypting the same plain-text using the same cipher and the same key results in the same cipher-text. 
- this is the problem that makes it easier for an atacker to compromise communications

    ```
                 Key1                  
    PlainText1  ------>  [Encrypt] -----> CipherText1
                 Key1                                   > not unique | insecure
    PlainText1  ------>  [Encrypt] -----> CipherText1

    ```
- to make every cipher-text to be unique, we add some randomness to the text before encryption
- one of the approaches is prepending unencrypted <i>initialization vector</i> to the plain-text

    ```
                        Key1                  
    IV1 + PlainText1  ------->  [Encrypt] -----> CipherText1
                        Key1                                   > unique | secure
    IV2 + PlainText1  ------->  [Encrypt] -----> CipherText2

    ```
- unencypted initialization vector can be used to decrypt the message to get the original plain-text

    ```
                   Key1                  
    CipherText1  ------->  [Decrypt] -----> IV1 + PlainText
                   Key1                                     
    CipherText2  ------->  [Decrypt] -----> IV2 + PlainText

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
| Digital Singature           | Asymmetric |     Yes      |    Yes    |       Yes       |


### Message Authentication Code (MAC)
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

2.  [hash key 1] + [message] --------> [result 2]

3.  [result 2] ---------hash---------> [result 3]

4.  [hash key 2] + [result 3] -------> [result 4]

5.  [result 4] ---------hash----------> [ HMAC ]

```
### Creating Digital Signature
Alice signs the message and sends to Bob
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
Alice encrypts & signs the message for sending to Bob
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


5.  [message hash] <---------compare equality--------->  [decrypted hash]

```
