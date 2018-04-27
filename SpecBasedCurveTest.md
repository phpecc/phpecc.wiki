This test covers most of the supported operations on elliptic curves. A spec file is included for each curve, which aims provides test fixtures for a the following:
 - Key generation
 - Public key verification
 - ECDH
 - ECDSA signing
 - ECDSA verification
 - Derandomized signatures

As some curves are unusual in their form (eg, nistp521) it's important that we have a complete set of fixtures for each curve. 