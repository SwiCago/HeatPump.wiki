# Structure

BYTE NUMBER | BYTE TYPE | EXAMPLE
--- | --- | ---
00 | Always 0xFC | 0xFC
01 | Get (0x42) or Set (0x62) | 0x42
02 | Always 0x01 | 0x01
03 | Always 0x03  | 0x03
04 | Always 0x10 | 0x10
05 | COMMAND SET | 0x01
06 | CONTROL BYTE 1 | 0x01
07 | CONTROL BYTE 2 | 0x00
08 | DATA | 
09 | DATA | 
10 | DATA | 
11 | DATA | 
12 | DATA | 
13 | DATA | 
14 | DATA | 
15 | DATA | 
16 | DATA | 
17 | DATA | 
18 | DATA | 
19 | DATA | 
20 | DATA | 
21 | DATA | 

#Example packets

0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
FC | GET/SET | 01 | 03 | 10 | COMMAND SET | CONTROL BYTE 1 | CONTROL BYTE 1 | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | CHECKSUM
0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00