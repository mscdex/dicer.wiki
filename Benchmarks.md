9/7/2013
--------

Setup:

  * node v0.10.16 64-bit
  * Windows 7 x64
  * Core i7-3770k @ 3.5GHz / 32GB DDR3 1600 RAM

Using 'bench-multipart-parser.js' from node-formidable:

| Module        | Version       | Speed (MB/sec) | Notes |
| ------------- | ------------- | --------------:|-|
| dicer         | 0.1.3         | 2702.70        | ([busboy uses dicer](https://github.com/mscdex/busboy/issues/82#issuecomment-114019002)) |
| formidable    | 1.0.14        | 1265.05        | |
| multiparty    | 2.1.8         | 1219.51        | |
| parted        | 0.1.1         | 970.87         | |
| multipartser  | 1.0.1         | 595.24         | |

--------------------------------------------------------------------------

4/7/2013
--------

Setup:

  * node v0.10.3 64-bit
  * Windows 7 x64
  * Core i7-3770k @ 3.5GHz / 32GB DDR3 1600 RAM

Using 'bench-multipart-parser.js' from node-formidable:

| Module        | Version       | Speed (MB/sec) |
| ------------- | ------------- | --------------:|
| dicer         | 0.0.3         | 2857.14        |
| formidable    | 1.0.13        | 1282.05        |
| parted        | 0.1.1         | 980.39         |
| multipartser  | 1.0.1         | 598.80         |