> **Platform:** HackerDNA  
> **Challenge:** Daily Hack #14 — *Two-layer classic*  
> **Date:** June 30, 2026  

---

<img width="1024" height="702" alt="image" src="https://github.com/user-attachments/assets/9567100e-6678-413d-b10e-e108e2b1fe1c" />


# Walkthrough & Solution

This challenge combines two classic techniques: an encoding layer on the outside and a substitution cipher on the inside.

**Layer 1: Base32 Decoding**

Looking at the raw input string immediately gives away the first layer:

   -Character set: Only uppercase letters A–Z and digits 2–7

   -Padding: Ends with an = sign

These two traits are the exact signature of **Base32** encoding. Running the string through the Base32 decoder peels off the first layer and reveals a readable format with curly braces: SWMZ{...}.

**Layer 2: Atbash Cipher**

Comparing the output prefix SWMZ{ against the expected flag format HDNA{ reveals a mirror substitution pattern:

H ↔ S (8th letter from the start ↔ 8th letter from the end)

D ↔ W (4th letter from the start ↔ 4th letter from the end)

N ↔ M (14th letter from the start ↔ 14th letter from the end)

A ↔ Z (1st letter from the start ↔ 1st letter from the end)

This is the Atbash cipher, which reverses the alphabet (A–Z → Z–A). Applying Atbash to the Base32 output flips every letter back into plaintext and recovers the final flag.

**--> Flag**  HDNA{////////}

# Notes

*Encoding vs. Encryption*

Encoding (Base32, Base64, Hex) is designed for safe data transport and requires no secret key—anyone who recognizes the alphabet can reverse it.

Ciphers (Atbash or ROT13) transform characters to obscure meaning, though classical ciphers are trivial to break once you spot the pattern.


*How to Spot Base32 Quickly:*

Base32: A–Z, 2–7, optional = padding ( used in 2FA/TOTP secret keys and DNS-safe strings).

Base64: A–Z, a–z, 0–9, +, /, optional = or == padding.

# solving tips

Known-Plaintext Advantage: When you know a CTF flag starts with a fixed prefix (like HDNA{), comparing the encrypted prefix against the expected one makes identifying simple substitution ciphers almost instant.

Speed Tip: In a timed challenge, check the character set first to peel off encodings, then compare the output structure against the target flag format before guessing ciphers.
