---
title: "Intuitive TLS (II): The 2-RTT dance: TLS 1.2"
description: A brief introduction of TLS to the ones without crypto or security knowledge.
publishDate: 2026-01-19T00:00:00Z
tags: 
- Crypto
- Network
- Cybersecurity
---

## TLS 1.2 in chronological perspective

TLS 1.2 needs 2 RTT (Round Trip Time) to conduct handshaking. From the chronological perspective, I will tell you what happens during the two RTTs.

### First RTT, client -> server

This stage is usually known as **Client Hello**, the client transmits the **highest supported TLS version** (in this part, it is TLS 1.2), **a 32-bit random number** ($R_c$) and all supported **cipher suites**. Crucially, this exchange occurs in unencrypted plaintext.

So what is a cipher suite? Put simply, cipher suite is a group of cryptographic algorithms, governing **key exchange, authentication, bulk encryption, and message digesting** (usually using hash or MAC). For example, `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` refers to:

- ECDHE: key exchange
- RSA: authentication
- AES 256 GCM: 
- SHA384: Hashing (Message Digest)

### First RTT, server -> client

In this part, the server responds to the client with some messages, and exactly in a single flight:

1. **Server Hello**: A confirmation for the finally selected TLS version and cipher suite which was provided by the client, besides, the server will also transmit the server random ($R_s).

2. **Certificate**: The server provides the digital certificate to the client, containing the server's public key. But note that at this stage, the client is **unable** to verify whether the server possesses the corresponding private key.

3. **Server Key Exchange**: Contains the selected elliptic curve parameters and the ephemeral server public key ($bG$, $b$ is a generated integer, and also the server private key, and $G$ is a basepoint on the elliptic curve). And finally, the server signs $\text{Hash}(R_c, R_s, bG)$ with its certificate private key to authenticate the server identity.

4. **Server Hello Done**: Signals the end of the server's transmission for this RTT.

### Second RTT, client -> server

Before the second RTT, the client will first verify the server's certificate, and if the verification is successful, the client will proceed to generate the master key and send some messages to the server. Like the server in first RTT, this part, the client will also send some messages in a single flight:

1. **Client Key Exchange**: The client transmits its client public key ($aG$, $a$ is also a generated integer, and the client private key). Until now, both the server and the client now derive the **pre-master key**: the server has its private key $b$, and the client provided $aG$, and for the client, it has $a$ and $bG$, so they can generate the master key: $abG$ or $baG$ ($abG = baG$, this relies on the commutative property, like what in real number multiplication). 
2. **Change Cipher Spec**: A notification that all subsequent messages from the client will be encrypted.
3. **Finished**: An encrypted hash of all previous handshake messages. This ensures the earlier plaintext exchange has not been **tampered with**.

### Second RTT, server -> client

1. **Change Cipher Spec**: The server similarily signals that all subsequent messages from the server will be encrypted.
2. **Finished**: The server sends its own encrypted hash. Upon successful decryption, the client confirms that both parties share an **identical master key**.

## Summary

As mentioned in the previous article, TLS 1.2 uses ECDHE (Elliptic Curve Diffie-Hellman Ephemeral) for key exchange, which keeps the **confidenciality** of the session. With the two **Finished** segments, both the client and the server can verify that the previous plaintext messages have not been tampered with, and also confirm that they share the same master key, which is crucial for **integrity**. And the certificate and the signature in the first RTT ensure the **authenticity** of the server.
