# lab9
Summary of the Practical In this lab I checked OpenSSL with openssl version and created solution.py in ~/blockchain-labs/lab09 on Kali Linux. The program uses OpenSSL through subprocess to generate a temporary 2048-bit RSA private key, extract the public key, sign the message 'University issued certificate C-777' with SHA-256, and verify it. Verification printed 'Verified OK'. The program then appended '(MODIFIED)' to the message and verification printed 'Verification failure'. As the extension I ran it again with --message "College-A issued MOCK-2026-005" and got the same result: the new signature verified its own message and failed after the change. The temporary keys were deleted automatically and the program printed PASS.

Viva Questions and Answers

Q1. What is a digital signature? Answer: A digital signature is a value created from a message with the signer's private key. Anyone with the matching public key can verify that the message was signed by that key and was not changed.

Q2. How is a signature different from a hash? Answer: A hash only shows whether data changed; anyone can compute it. A signature also proves who approved the data, because only the private-key holder can create it.

Q3. Which OpenSSL commands does the program use? Answer: openssl genpkey to create the RSA private key, openssl pkey -pubout to extract the public key, openssl dgst -sha256 -sign to sign, and openssl dgst -sha256 -verify to verify.

Q4. Why did verification fail after the message was modified? Answer: The signature is tied to the SHA-256 digest of the exact original bytes. Adding '(MODIFIED)' changes the digest, so the old signature no longer matches and OpenSSL reports Verification failure.

Q5. What was the required extension? Answer: A --message option was added so any fictitious text can be signed. I signed 'College-A issued MOCK-2026-005' and it verified, then failed after modification.

Q6. Why use temporary keys? Answer: The keys are created in a temporary directory that is deleted when the program ends, so no private key is left on disk. Real private keys need careful key management and must never be shared.

Q7. What is the role of the public key? Answer: The public key is shared openly and is used only to verify signatures. It cannot create signatures, so sharing it is safe.

Q8. What happens if a private key is stolen? Answer: The attacker can sign anything as the owner, for example spend funds or issue fake certificates. That is why wallets protect private keys and why key revocation exists.

Q9. Why was SHA-256 used with RSA? Answer: RSA signs a fixed-size digest rather than the whole message. SHA-256 compresses the message into a 256-bit digest, which is then signed. This is faster and secure.

Q10. Do real blockchains use RSA? Answer: Most use elliptic-curve signatures such as ECDSA (secp256k1) in Bitcoin and Ethereum, or EdDSA in others, because keys and signatures are smaller. RSA is used here because OpenSSL makes it easy to demonstrate.

Q11. How do signatures help a blockchain? Answer: Every transaction is signed by the sender's private key. Nodes verify the signature before accepting it, so nobody can spend another person's funds or forge transactions.

Q12. Does a valid signature prove the message is true? Answer: No. It proves who signed it and that it was not changed. A signer can still sign false information, so trust in the signer is still needed.

Conclusion The practical used real OpenSSL commands to create keys, sign a message and verify it. Any change to the message broke the signature. This showed that digital signatures provide both integrity and proof of origin, which hashes alone cannot, as long as private keys are kept secret.

