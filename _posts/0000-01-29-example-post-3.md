---
title: Next-Generation Cryptosystems
image: images/research/icon_crypto.png
keywords:
  - Post-Quantum Crypto
  - Crypto Agility
  - FHE
  - ZKP
  - Cryptanalysis
---

[![Traffic recorded today may be decrypted by a future quantum computer. A running service adopts ML-KEM for new connections. Below, a TEE isolates a running workload, FHE lets a server add encrypted values, and a zero-knowledge proof lets a verifier check a claim while the input stays private.][research-figure]][research-figure]

[research-figure]: {{ '/images/research/cryptosystems.png' | relative_url }}?v=48ab9f352dbc

An encrypted email may need to stay private for decades, even as the algorithms and systems that carried it are replaced. We study how to evaluate cryptographic assumptions, migrate deployed services to new algorithms, and make computation on encrypted data practical in software and hardware.

## Cryptanalysis, HNDL & Crypto Agility

Cryptanalysis tests the assumptions a cryptosystem relies on. In 2022, researchers broke SIKE, then a candidate for post-quantum key establishment, using a classical computer. The result took a promising design out of consideration for standardization. [NIST’s fourth-round report](https://csrc.nist.gov/pubs/ir/8545/final)

In a **harvest now, decrypt later (HNDL)** scenario, an observer records traffic protected by a quantum-vulnerable key exchange and keeps it in the hope that a future quantum computer can recover the keys. A later upgrade protects new connections. The archived traffic still depends on the key exchange used when it was sent. [NIST on HNDL](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)

**Crypto agility** is the ability to replace cryptographic algorithms while keeping deployed services secure and operational. The figure shows a transition to **post-quantum cryptography (PQC)** using ML-KEM, a NIST standard for establishing a shared secret. During migration, teams need to test which clients can still connect and verify which key exchange each connection actually negotiates. [NIST guidance on crypto agility](https://doi.org/10.6028/NIST.CSWP.39-upd1) · [ML-KEM standard](https://doi.org/10.6028/NIST.FIPS.203)

AI-assisted analysis also changes how teams assess deployed cryptography. In December 2026, NIST called for reassessing how long quantum-vulnerable algorithms can protect sensitive data and for accelerating PQC migration in high-risk systems. At the implementation level, Google used AI-assisted testing to find a flaw in OpenSSL. Microsoft used AI to help write proofs that an independent checker verified against a specification of ML-KEM. [NIST statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) · [Google’s OpenSSL testing](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html) · [Microsoft’s ML-KEM verification](https://www.microsoft.com/en-us/research/blog/verifying-rust-cryptography-in-symcrypt-from-standards-to-code/)

## PQC in Deployed Systems

We work closely with researchers abroad on how PQC is deployed in practice. In a joint study with the University of Tennessee, Knoxville, we followed email across submission, relay, and access. Each connection negotiates its own protection. Among eight providers we tested, five accepted a post-quantum connection for incoming mail, but only two negotiated one when sending to our test receiver. [*They Will See Johnny’s Message*, 2026 preprint](https://arxiv.org/abs/2610.36145)

Deployment also depends on the cryptographic modules that applications call. We worked on an AWS-LC-based module targeting KCMVP, Korea’s cryptographic module validation program. [KPQC-KCMVP Project]({{ '/projects/' | relative_url }}?search=KPQC-KCMVP)

## Privacy-Enhancing Technologies for Computation & Verification

A **trusted execution environment (TEE)** uses hardware to isolate a workload while it processes private data. **Fully homomorphic encryption (FHE)** lets a server compute on ciphertext while the data owner keeps the decryption key. In our LOHEN work, we studied how choosing an encryption configuration for each neural-network layer affects inference time and accuracy. We also compare software optimizations with hardware acceleration. [LOHEN, USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/nam-lohen)

A **zero-knowledge proof (ZKP)** lets a verifier check a claim about private data while its holder keeps the underlying secret. Our applied cryptography work includes collaborations with ETRI and Datarmor.

These problems lead to work in cryptographic engineering, module evaluation, and accelerator design. Apple’s iMessage rollout shows what a post-quantum migration looks like in a widely used product. FHE developer Zama announced a $57 million Series B in 2025. [Apple’s PQ3 design](https://security.apple.com/blog/imessage-pq3/) · [Zama’s funding announcement](https://www.zama.org/post/announcing-the-zama-confidential-blockchain-protocol)
