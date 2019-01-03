- [Encoding & Decoding](#Encoding--Decoding)
- [Encryption & Decryption](#Encryption--Decryption)
- [Hashing](#Hashing)
- [Correct usage](#Correct-usage)

## Encoding & Decoding
- makes it easier to store, transmit, read binary data
- textual representation of binary information
- provides no protection of information
- easily reversible process
- Examples: ASCII->Binary, Binary->Hex, Binary->Base64

## Encryption & Decryption
- protects confidentiality of information

### Symmetric cipher (Secret Key Cryptography)
  - advantages:
    - substantially faster than asymmetric cipher
    - hardware acceleration support
    - substantially shorter key length
  - drawbacks
    -  key destributions problem
    
  - there are 2 groups:
    - Stream cipher: processes input 1 byte at a time
    - Block cipher:  processes input in fixed-length blocks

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
------------------------------------------------------
```
             Key1                  ---> CipherText1
PlainText  ------->  CipherEncrypt 
             Key2                  ---> CipherText2
```
------------------------------------------------------
```
             Key1                  
CipherText1 ------>  CipherDecrypt ---> PlainText
                            
```
------------------------------------------------------
```
             Key2                  
CipherText1 ------>  CipherDecrypt ---> Garbage/Error

```
------------------------------------------------------
```
             Key1                  
PlainText1  ------>  CipherEncrypt ---> CipherText1
             Key1                                     > same (insecure)
PlainText1  ------>  CipherEncrypt ---> CipherText1

```
------------------------------------------------------


## Hashing
- verifies integrity of information

## Correct usage