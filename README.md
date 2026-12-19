# Falcon Quantum Security Research

Research notes on whether a quantum computer can break Falcon signatures, what evidence supports the estimate, and which skills are needed to audit Falcon based systems.

This repository contains public research only. It contains no private keys, wallet data, account data, or personal information.

## Short answer

Falcon is not a blockchain and it has no mining. Falcon is a post quantum digital signature algorithm. NIST selected Falcon for standardization as FN DSA in FIPS 206, which was still in development when this note was written.

A correctly implemented Falcon 512 key is not expected to be recoverable by a known quantum algorithm with feasible resources. The realistic attack surface is implementation error, weak randomness, side channels, verifier bugs, and protocol binding mistakes.

## Probability estimate

There is no measured frequency from which a scientific percentage can be calculated. Nobody has a sample of future quantum computers or future cryptanalysis results. Any percentage is therefore a subjective planning forecast, not a NIST claim and not a mathematical proof.

For planning only, this repository uses the following estimate for a correct Falcon 512 implementation, attacked remotely from the public key and ordinary signatures, with no physical access to the signer:

| Horizon | Estimated chance of a practical quantum break | Meaning |
| --- | ---: | --- |
| Today | Effectively 0 percent | No known quantum algorithm and no feasible quantum machine can recover the key. |
| Next 10 years | Below 1 percent | A break would require a major new cryptanalysis result, not only larger quantum hardware. |
| Next 25 years | About 1 to 5 percent | Long horizon uncertainty is dominated by unknown mathematics and implementation discoveries. |

These ranges are intentionally conservative. They should not be quoted as measured probabilities. The evidence based statement is narrower: Falcon 512 targets NIST security category 1, comparable to the AES 128 key search reference, and published core SVP models estimate roughly 100 to 108 bits of quantum attack cost depending on the model and attack target. A cost near 2^108 simplified operations is not a probability, but it explains why merely building a larger quantum computer does not automatically break Falcon.

Implementation risk is different. Published laboratory side channel attacks have recovered Falcon keys from vulnerable embedded implementations when the attacker could collect power or electromagnetic traces. Under those lab conditions, success can approach 100 percent for the tested implementation. That does not mean a remote attacker with only a public key has a similar chance.

## Why quantum computers do not simply break Falcon

RSA and elliptic curve signatures rely on factoring or discrete logarithms. Shor algorithm solves those problems efficiently on a sufficiently large fault tolerant quantum computer.

Falcon relies on hard lattice problems over NTRU lattices. No known quantum algorithm solves the relevant shortest vector or short integer solution instances efficiently. Grover style search can give at most a quadratic speedup for unstructured search, and lattice reduction models already account for quantum speedups in their estimates.

Falcon 512 uses dimension 512 and modulus 12289. Falcon 1024 targets NIST security category 5 and has a larger margin, at the cost of larger keys and signatures.

## What can actually break a Falcon system

1. A verifier accepts malformed encodings, noncanonical coefficients, wrong lengths, or signatures outside the norm bound.
2. The signed digest does not bind chain, contract, action, sender, recipient, token, amount, fee, deadline, and nonce.
3. Replay protection is missing or the nonce is not consumed atomically.
4. Key anchoring or key rotation lets an attacker replace the stored public key.
5. The signer uses weak randomness, repeated randomness, or a biased Gaussian sampler.
6. Floating point behavior differs between signer variants and leaks structured differences.
7. Power, electromagnetic, timing, cache, or fault leakage exposes secret coefficients.
8. An alternate withdrawal, upgrade, initializer, owner, or setter path bypasses signature verification.
9. Token accounting, fee handling, allowance, or reentrancy moves assets without a valid signature.
10. The audit report, signer source, key generation process, or randomness source is not public, so those parts cannot be independently checked.

## Lessons from a public Falcon vault challenge

A public challenge locked tokens behind a Falcon public key while publishing the ordinary elliptic curve private key for the challenge wallet. The elliptic curve key alone did not authorize withdrawal because the vault had already anchored the account to a Falcon key.

The useful audit method was:

1. Read live contract state and verified source.
2. Recompute the signed digest from the one public signature.
3. Run differential tests against the live verifier with valid signatures and mutations.
4. Fuzz malformed lengths, coefficient aliases, norm boundaries, salt changes, wrong digests, and mutated public keys.
5. Fork the chain locally and test replay, rotation, anchoring, cancellation, and alternate paths.
6. Search public chain history for other signatures from the same Falcon key.
7. Check whether signer source and full audit reports are public.
8. Record limits honestly when signer code or audit evidence is unavailable.

In that review, thousands of verifier cases matched the reference model and replay paths reverted on a local fork. Only one public Falcon signature was found. The signer implementation and full Falcon audit report were not public. The lesson is that skill does not replace missing data, and hardware does not replace a cryptanalysis breakthrough.

## Skills needed

### Cryptography and mathematics

- Lattice cryptography, NTRU lattices, SIS, SVP, BKZ, and core SVP cost models.
- Falcon and FN DSA specification reading.
- Gaussian sampling, fast Fourier sampling, NTT, FFT, and floating point error analysis.
- Random oracle proofs, EUF CMA security, and domain separation.
- Quantum algorithms, especially Shor, Grover, quantum lattice sieving, and depth limits.

### Implementation security

- Constant time programming and secret dependent branch analysis.
- Side channel analysis for power, electromagnetic, timing, and cache leakage.
- Fault injection and malformed input testing.
- Random number generation, entropy failure, and repeated randomness analysis.
- Differential testing and property based fuzzing.

### Smart contract and protocol security

- EVM verifier auditing, calldata and memory decoding, canonical encoding checks, and norm bound checks.
- Digest binding, replay protection, nonce design, key anchoring, and key rotation.
- Fork testing with live state.
- Token accounting, reentrancy, upgrade paths, initializer paths, and privileged setters.
- Duplicate and sibling finding checks against audits and prior disclosures.

### Research discipline

- Separate algorithm security from implementation security.
- Separate measured attack cost from subjective probability.
- State the attacker model before giving a percentage.
- Record untested surfaces and unavailable source code as limits.
- Never claim a break from a label, screenshot, or display value without payload or state proof.

## Sources

- NIST Post Quantum Cryptography standardization project: https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization
- NIST announcement of the first finalized post quantum standards and Falcon selection: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
- Falcon specification: https://falcon-sign.info/falcon.pdf
- IACR ePrint 2024/1709, floating point error sensitivity of the Falcon sampler: http://eprint.iacr.asia/2024/1709.pdf
- IACR ePrint 2025/146, single trace side channel analysis of Falcon: http://eprint.iacr.asia/2025/146.pdf
- IACR news item on single trace Falcon signing attacks: https://iacr.org/news/item/27186

## Disclaimer

This repository is educational research. It is not financial advice, not a security audit of any deployed product, and not a claim that Falcon can never be broken. New cryptanalysis or implementation evidence can change the estimate.
