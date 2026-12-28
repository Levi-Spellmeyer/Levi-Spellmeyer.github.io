---
title: "Cryptography assignment on breaking classical ciphers"
date: 2025-02-11
category: academic
tags: [python, cryptography, coursework]
summary: "Caesar and Vigenère cipher cracking programs that recover keys analytically rather than by brute force, written for undergraduate cryptography coursework when learning about frequency analysis."
---

Coursework for my undergraduate cryptography course as part of my BS in Computer Science. The two included programs recover plaintext from classical ciphers without being given the key. The motivation and goal of the assignment was to get a better understanding of how to break the ciphers analytically rather than by trying every possibility and eyeballing the output.

## Caesar cipher

A shift cipher moves every letter by the same amount, which means it shifts the whole English letter-frequency distribution by that same amount. The shape of the distribution survives encryption as only its position changes. The program exploits that, scoring all 26 candidate shifts against known English letter frequencies and ranking them by how well they line up.

Because the top-scoring shift isn't always correct, short ciphertexts don't give the frequencies enough data to settle, the program doesn't just commit to its best guess. It decrypts with the most likely key, shows the result, and asks whether it's right. If not, it discards that candidate and moves to the next most likely, walking the user down a ranked list instead of deterministically making them scan 26 possible decryptions.

It also strips spaces before analysis so they don't skew the letter counts, then restores them in the output so the recovered plaintext stays readable.

## Vigenère cipher

Vigenère resists plain frequency analysis because it cycles through several different shifts, flattening the distribution that the Caesar attack depends on. Breaking it requires first working out how long the key is.

The program calculates the index of coincidence for the ciphertext or a measure of how likely two randomly chosen letters are to match, which stays high for text enciphered with a single shift and drops toward random as the key lengthens. It reports that value and the user uses it to estimate the key period.

Given a period, the program splits the ciphertext into that many interleaved groups, taking every Nth letter. Each group was enciphered with one consistent shift, which means each one is a Caesar cipher — so the solver from the first program is reused on each group in turn to recover that position's key. The result is the full Vigenère key and each decrypted segment.

---

[Source code and development notes on GitHub](https://github.com/Levi-Spellmeyer/Cryptography-Decryption-Project)