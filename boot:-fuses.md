Fuses are risky, so I would not touch them if not needed, but at some point one has to do it.

I had hard times figuring out how to ma registers banks 0 and 1 to 'fuses map' from **Chapter 5: Fusemap** of IMX reference manual, but I thing I eventually got it. 

Right now I know that ``u-boot`` tries to read MAC from fuses, and is not able to do it. It shows this at startup:
```
Net:   using PHY at 3
FEC [PRIME]
Error: FEC address not set.
```
According to Reference Manual, 48.5, MacAddress has a designated are in fuses:
- Value of OTP **Bank4** **Word2** (MAC Address)(OCOTP_MAC0) @ 0x620
- Value of OTP **Bank4** **Word3** (MAC Address)(OCOTP_MAC1) @ 0x630

The bank/word calculation (if you wan to do it manually, based on address):
- (0x620 - 0x400)/0x10 = 34; bank = 34/8 = **4**; word = 34%8 = **2**
- (0x630 - 0x400)/0x10 = 35; bank = 35/8 = **4**; word = 35%8 = **3**

It's possible to read words from a bank, e.g. this is how you read your current MAC:
```
=> fuse read 4 2
Reading bank 4:
Word 0x00000002: 00000000
=> fuse read 4 3
Reading bank 4:
Word 0x00000003: 00000000
```

And it's possible to burn them:
**note: this is irreversible!**

Example: burning MAC 00:0d:15:00:bc:4a
```
fuse prog 4 3 0x000d
fuse prog 4 2 0x1500bc4a
```

After burning fuses and resetting the board, you can get this:
```
Warning: FEC MAC addresses don't match:
Address in SROM is         00:0d:15:00:bc:4a
Address in environment is  00:19:b8:00:00:03
```
Which is why I will remove MAC from uboot env, and rely on fusebits only.

