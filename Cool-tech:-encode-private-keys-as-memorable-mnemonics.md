There are a few methods to making your private key into something a little easier to carry around. 

BIP39 - https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
There are a few implementations around, https://github.com/Bit-Wasp/bitcoin-lib-php has one which definitely works for secp256k1 :) 

This takes a private key and encodes each 32-bit chunk into a human readable word. They can optionally be passphrase protected, where each different password leads to a different derived seed, offering a degree of plausible deniability should you be forced to reveal your keys. 

Or even for example, while travelling, you might wish to carry a USB or laptop with cryptographic keys for access or decryption. One thing I've considered before is that should strong keys (SSH, or pw-protected keys for SSL) be left on a device, they are as strong as the password that protects them. 

Using mnemonics to encode a private key make them memorable! For secp256k1, while this would be 64 characters of [a-f0-9], this becomes 12/24 words (depending on initial entropy chosen). So these words can be memorized, decoded to produce the key, and re-encoded into whatever form is required (an SSH key, or phpecc decryption/signing key). 

I've mused over the idea that you can be challenged to decrypt devices at borders, and while that proves you own this device, it could mean yielding access to other devices and cryptographic keys at the same time. 