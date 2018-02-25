Fuses are risky, so I would not touch them if not needed, but at some point one has to do it. Apparently, u-boot allows editing them in-place:
```
=> fuse read 0 0 8
Reading bank 0:

Word 0x00000000: 20230003e6b564850a1f69d4000000f6
Word 0x00000004: 00420302000000000000000000000000   <------ MAC here?
=> fuse read 1 0 8
Reading bank 1:

Word 0x00000000: 00000040000000400000002900000000
Word 0x00000004: 00000000000000006255a46900000000
```

I have hard times figuring out how to ma registers banks 0 and 1 to 'fuses map' from **Chapter 5: Fusemap** of IMX reference manual, but we'll have to do it at some point.

Right now I know that ``u-boot`` tries to read MAC from fuses, and is not able to do it. It shows this at startup:
```
Net:   using PHY at 3
FEC [PRIME]
Error: FEC address not set.
```