# What happens when you type `google.com`

A walkthrough of the request lifecycle: DNS resolution → TCP handshake →
TLS handshake → encrypted HTTP request/response.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser / Client
    participant D as DNS Resolver
    participant S as Google Server / Load Balancer

    Note over B,S: Phase 1 — DNS resolution (find the IP)
    B->>B: Check local OS / browser cache
    B->>D: Query for google.com
    D->>D: Resolve via Root → TLD → Authoritative
    D-->>B: Public IP (e.g. 142.250.190.46)

    Note over B,S: Phase 2 — TCP 3-way handshake (open the pipe)
    B->>S: SYN
    S-->>B: SYN-ACK
    B->>S: ACK
    Note over B,S: TCP connection established here

    Note over B,S: Phase 3 — TLS handshake (identity + shared key)
    B->>S: Client Hello (TLS versions, cipher suites)
    S-->>B: Server Hello + certificate
    B->>B: Validate cert against trusted CA, check domain + expiry
    B->>S: Key exchange — both sides derive the same symmetric key
    S-->>B: Finished (encrypted)
    Note over B,S: Secure TLS session established

    Note over B,S: Phase 4 — HTTP request / response (the real data)
    B->>S: GET / HTTP/2 (encrypted with symmetric key)
    S-->>B: 200 OK + HTML (encrypted with symmetric key)
    B->>B: Decrypt and render the page
```

## Key points

- The **TCP 3-way handshake** is what establishes the connection. No
  certificates are exchanged here — that happens in the TLS phase.
- The **certificate's public key is not used to encrypt your data.** It is
  used to (1) prove the server's identity and (2) safely agree on a shared
  **symmetric key**. All actual traffic is then encrypted with that
  symmetric key, because symmetric encryption is far faster.
- The **browser** validates the certificate (CA signature, expiry, domain
  match) — the server never declares its own cert valid.
- When a **load balancer** holds the certificate and does the decryption,
  that is called **TLS termination**.

## A note on the key exchange

Modern TLS (1.3, and 1.2 with ECDHE) uses a **Diffie-Hellman** exchange:
both sides contribute values in the open that let them compute the same
secret, while an eavesdropper cannot. The certificate's key is used to
*sign* the exchange (proving identity), not to encrypt the secret.

Older TLS (1.2 with RSA key exchange) worked differently: the client
generated the secret, encrypted it with the server's public key, and the
server decrypted it with its private key. This still exists but is being
phased out. If you want this diagram to depict the legacy RSA flow, change
the "Key exchange" line accordingly and label the diagram as TLS 1.2 (RSA).