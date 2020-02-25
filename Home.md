My goals for this project was to make a C# router for I2P that was:  
* Small
* Simple to understand
* Standalone to be simple to integrate and use
* Fast avoiding memory copies

Some of the results:  
* As I started with .NET 3.5, I used BouncyCastle to get a BigInteger.
* It also uses Chaos.NaCl to get EdDSA-SHA512-Ed25519 that is frequently used in I2P
* NTCP was made single threaded to be simple to follow, but it needs attention, and should probably use "async"
* The code is bigger than I wanted it to be
* The serialization to List<byte> using ToByteArray() isn't elegant, but it works.

I really wanted the code to have some real use application before uploading it,
but I currently have no time to work on it due to other commitments.

In its current state, it can route I2P traffic, discover routers and endpoints and receive and transmit Garlic.
Every time I started over working on this project, I spent way too much time on trying to make
it keep at least one tunnel up at all time. No router really manage to do that as far as I have seen.
It's a pity as it makes the use for interactive services limited.
The router has no Flood Fill functionality, but it should be pretty easy to add.
I was working on I2CP and a streaming library at the time of the last commit.
The project files is for Visual Studio 2008.

To seed the router database, you can copy the files from another I2P router to the
directory printed at startup by the example program as "NetDb: Path: ...".

I hope this can be used for something. Perhaps to understand some part of the I2P protocol.
Making this, I looked a lot at the Purple I2P and Java implementations.
If you find it useful for something or just want to donate, you can do that to BTC: 1CBfaj7mmzNPm2W9PKDGjtrwco7Y34dqFe

References:  
PurpleI2P (C++) : <https://github.com/PurpleI2P/i2pd>  
Reference (Java): <https://github.com/i2p/i2p.i2p>

Status update 2020-02-25:
Sending and receiving datagrams work now, and ElGamal/AES+SessionTags is implemented.
