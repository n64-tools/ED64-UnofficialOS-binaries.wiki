#Internal Save Database

The Current ROM ID's that are automatically handled are:
```
        "X7", "AD", "AL", "B7", "BC", "BD", "BH", "BK", "BM", "BV", "CC", "CH", "CK", "CR", "CT", "CU",
        "CW", "DL", "DO", "DP", "DQ", "DU", "DY", "EA", "EP", "ER", "FH", "FU", "FW", "FX", "FZ", "GC",
        "GE", "GV", "HA", "IC", "IJ", "JD", "JF", "JM", "K2", "K4", "KA", "KG", "KI", "KJ", "KT", "LB",
        "LR", "M6", "M8", "MF", "MI", "ML", "MO", "MQ", "MR", "MU", "MV", "MW", "MX", "N6", "NA", "NB",
        "NX", "OB", "P2", "P3", "PD", "PF", "PG", "PH", "PN", "PO", "PS", "PW", "RC", "RE", "RI", "RS",
        "RZ", "S6", "SA", "SC", "SM", "SQ", "SU", "SV", "SW", "T9", "TE", "TJ", "TM", "TN", "TP", "VL",
        "VY", "W2", "W4", "WL", "WR", "WU", "WX", "XO", "YS", "YW", "ZL", "ZS", "AB", "BN", "CG", "CX",
        "CZ", "D6", "DR", "DZ", "OH", "TB", "TC", "VB", "WI", "4W", "AG", "AY", "DA", "D2", "3D", "F2",
        "SI", "HP", "EV", "MG", "GU", "SA", "VP", "A2", "WC", "T6", "HF", "PY", "FG", "FY", "D4", "D3",
        "B6", "MS", "IR", "UB", "GP", "G6", "IM", "RH", "AF", "TR", "GF", "TX", "WQ", "WZ"
```
~~The ID: `"DD"` is also handled (recognised as a 64DD disk conversion ROM).~~

The following CRC's are also handled automatically:
```
0xbcb1f89f // kirby v1.3
0x46039FB4 // kirby U
0x0D93BA11 // kirby U
0xce84793d // donkey kong f2
0x4cbc3b56 // DMTJ 64DD game
0x0dd4abab // DK Retail kiosk demo (shares ID with Dinosaur planet, but hacks are unlikely)!
0xeb85ebc9 // DOUBUTSU BANCHOU (ANIMAL LEADER, Cubivore) - Contains no game ID
```

If you beleive that any of these are working incorrectly, or any retail/demo/beta ROM's are missing, please raise an issue and it will be looked into.

Note, hacks are unlikely to be added.
