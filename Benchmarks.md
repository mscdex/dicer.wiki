4/7/2013
--------

Setup:

  * node v0.10.3 64-bit
  * Windows 7 x64
  * Core i7-3770k @ 3.5GHz / 32GB DDR3 1600 RAM

Using 'bench-multipart-parser.js' from node-formidable:
```
dicer@v0.0.3 (streaming): 2857.14 mb/sec
formdiable@v1.0.13 (streaming): 1282.05 mb/sec
parted@v0.1.1 (streaming): 980.39 mb/sec
multipartser@v1.0.1 (streaming): 598.80 mb/sec
qap@v2.3.9 (non-streaming, used in formaline and poor-form): 3125.00 mb/sec
bop@v1.1.9 (non-streaming): 3125.00 mb/sec
```