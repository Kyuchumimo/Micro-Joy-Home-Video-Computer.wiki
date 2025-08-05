```
0x00002 : Control Mode
            0x02: One-Wire Serial Port
            0x03: Three-Wire Serial Port
            0x05: Key
            0x08: 3X8 matrix key
            0x0B: Parallel
0x00004 : Sound Output
            If Bit 0 is 0, it's DAC.
            If Bit 0 is 1, it's PWM.
0x00006 : BUSY Mode
            If Bit 0 is 0, it's LOW.
            If Bit 0 is 1, it's HIGH.
0x00007 : Pull High Resistor
            If Bit 0 is 0, it's NO Pull High Resistor.
            If Bit 0 is 1, it's Pull High Resistor.
0x00008 : One-Wire / Key / Parallel control mode Key1 function
            0x00: No Function
            0x01: Edge retrigger
            0x02: Edge no retrigger
            0x03: level hold loop
            0x04: level loop
            0x05: on/off
            0x06: next unloop
            0x07: prev unloop
            0x08: next loop
            0x09: prev loop
            0x0A: level unloop
            0x0B: Pause
            0x0C: VOL +
            0x0D: Vol -
            0x0E: Stop
0x00009 : One-Wire / Three-Wire / Key / Parallel control mode Key1 voice address
            0x00~0xDB
0x0000A : One-Wire / Key control mode Key2 function
0x0000B : One-Wire / Key control mode Key2 voice address
0x0000C : One-Wire / Key control mode Key3 function
0x0000D : One-Wire / Key control mode Key3 voice address
0x0000E : Key control mode Key4 function
0x0000F : Key control mode Key4 voice address
0x00010 : One-Wire / Key control mode Key5 function
0x00011 : One-Wire / Three-Wire / Key control mode Key5 voice address
0x00012 : One-Wire / Key control mode Key6 function
0x00013 : One-Wire / Three-Wire / Key control mode Key6 voice address
0x00014 : One-Wire / Key control mode Key7 function
0x00015 : One-Wire / Three-Wire / Key control mode Key7 voice address
0x00016 : One-Wire / Key control mode Key8 function
0x00017 : One-Wire / Three-Wire / Key control mode Key8 voice address
0x00018 : One-Wire / Key control mode Key9 function
0x00019 : One-Wire / Three-Wire / Key control mode Key9 voice address
0x0001A : One-Wire / Key control mode Key10 function
0x0001B : One-Wire / Three-Wire / Key control mode Key10 voice address
0x0001C : Last voice address occupied
0x0001E : FLASH memory density
            0x02: 2 Mbit
            0x03: 4 Mbit
            0x04: 8 Mbit
            0x05: 16 Mbit
            0x06: 32 Mbit
0x0010A : 3X8 matrix key control mode Key1 voice address
            0x00~0xDB
0x0010B : 3X8 matrix key control mode Key2 voice address
0x0010C : 3X8 matrix key control mode Key3 voice address
0x0010D : 3X8 matrix key control mode Key4 voice address
0x0010E : 3X8 matrix key control mode Key5 voice address
0x0010F : 3X8 matrix key control mode Key6 voice address
0x00110 : 3X8 matrix key control mode Key7 voice address
0x00111 : 3X8 matrix key control mode Key8 voice address
0x00112 : 3X8 matrix key control mode Key9 voice address
0x00113 : 3X8 matrix key control mode Key10 voice address
0x00114 : 3X8 matrix key control mode Key11 voice address
0x00115 : 3X8 matrix key control mode Key12 voice address
0x00116 : 3X8 matrix key control mode Key13 voice address
0x00117 : 3X8 matrix key control mode Key14 voice address
0x00118 : 3X8 matrix key control mode Key15 voice address
0x00119 : 3X8 matrix key control mode Key16 voice address
0x0011A : 3X8 matrix key control mode Key17 voice address
0x0011B : 3X8 matrix key control mode Key18 voice address
0x0011C : 3X8 matrix key control mode Key19 voice address
0x0011D : 3X8 matrix key control mode Key20 voice address
0x0011E : 3X8 matrix key control mode Key21 voice address
0x0011F : 3X8 matrix key control mode Key22 voice address
0x00120 : 3X8 matrix key control mode Key23 voice address
0x00121 : 3X8 matrix key control mode Key24 voice address
0x00130~0x0022F : Voice group 0
                    Each voice in the group will occupy 3 bytes here, so technically you can assign up to 85 voices per group.
0x00230~0x0032F : Voice group 1
0x00330~0x0042F : Voice group 2
0x00430~0x0052F : Voice group 3
0x00530~0x0062F : Voice group 4
0x00630~0x0072F : Voice group 5
0x00730~0x0082F : Voice group 6
0x00830~0x0092F : Voice group 7
0x00930~0x00A2F : Voice group 8
0x00A30~0x00B2F : Voice group 9
0x00B30~0x00C2F : Voice group 10
0x00C30~0x00D2F : Voice group 11
0x00D30~0x00E2F : Voice group 12
0x00E30~0x00F2F : Voice group 13
0x00F30~0x0102F : Voice group 14
0x01030~0x0112F : Voice group 15
0x01130~0x0122F : Voice group 16
0x01230~0x0132F : Voice group 17
0x01330~0x0142F : Voice group 18
0x01430~0x0152F : Voice group 19
0x01530~0x0162F : Voice group 20
0x01630~0x0172F : Voice group 21
0x01730~0x0182F : Voice group 22
0x01830~0x0192F : Voice group 23
0x01930~0x01A2F : Voice group 24
0x01A30~0x01B2F : Voice group 25
0x01B30~0x01C2F : Voice group 26
0x01C30~0x01D2F : Voice group 27
0x01D30~0x01E2F : Voice group 28
0x01E30~0x01F2F : Voice group 29
0x01F30~0x0202F : Voice group 30
0x02030~0x0212F : Voice group 31
0x02130~0x0222F : Voice group 32
0x02230~0x0232F : Voice group 33
0x02330~0x0242F : Voice group 34
0x02430~0x0252F : Voice group 35
0x02530~0x0262F : Voice group 36
0x02630~0x0272F : Voice group 37
0x02730~0x0282F : Voice group 38
0x02830~0x0292F : Voice group 39
0x02930~0x02A2F : Voice group 40
0x02A30~0x02B2F : Voice group 41
0x02B30~0x02C2F : Voice group 42
0x02C30~0x02D2F : Voice group 43
0x02D30~0x02E2F : Voice group 44
0x02E30~0x02F2F : Voice group 45
0x02F30~0x0302F : Voice group 46
0x03030~0x0312F : Voice group 47
0x03130~0x0322F : Voice group 48
0x03230~0x0332F : Voice group 49
0x03330~0x0342F : Voice group 50
0x03430~0x0352F : Voice group 51
0x03530~0x0362F : Voice group 52
0x03630~0x0372F : Voice group 53
0x03730~0x0382F : Voice group 54
0x03830~0x0392F : Voice group 55
0x03930~0x03A2F : Voice group 56
0x03A30~0x03B2F : Voice group 57
0x03B30~0x03C2F : Voice group 58
0x03C30~0x03D2F : Voice group 59
0x03D30~0x03E2F : Voice group 60
0x03E30~0x03F2F : Voice group 61
0x03F30~0x0402F : Voice group 62
0x04030~0x0412F : Voice group 63
0x04130~0x0422F : Voice group 64
0x04230~0x0432F : Voice group 65
0x04330~0x0442F : Voice group 66
0x04430~0x0452F : Voice group 67
0x04530~0x0462F : Voice group 68
0x04630~0x0472F : Voice group 69
0x04730~0x0482F : Voice group 70
0x04830~0x0492F : Voice group 71
0x04930~0x04A2F : Voice group 72
0x04A30~0x04B2F : Voice group 73
0x04B30~0x04C2F : Voice group 74
0x04C30~0x04D2F : Voice group 75
0x04D30~0x04E2F : Voice group 76
0x04E30~0x04F2F : Voice group 77
0x04F30~0x0502F : Voice group 78
0x05030~0x0512F : Voice group 79
0x05130~0x0522F : Voice group 80
0x05230~0x0532F : Voice group 81
0x05330~0x0542F : Voice group 82
0x05430~0x0552F : Voice group 83
0x05530~0x0562F : Voice group 84
0x05630~0x0572F : Voice group 85
0x05730~0x0582F : Voice group 86
0x05830~0x0592F : Voice group 87
0x05930~0x05A2F : Voice group 88
0x05A30~0x05B2F : Voice group 89
0x05B30~0x05C2F : Voice group 90
0x05C30~0x05D2F : Voice group 91
0x05D30~0x05E2F : Voice group 92
0x05E30~0x05F2F : Voice group 93
0x05F30~0x0602F : Voice group 94
0x06030~0x0612F : Voice group 95
0x06130~0x0622F : Voice group 96
0x06230~0x0632F : Voice group 97
0x06330~0x0642F : Voice group 98
0x06430~0x0652F : Voice group 99
0x06530~0x0662F : Voice group 100
0x06630~0x0672F : Voice group 101
0x06730~0x0682F : Voice group 102
0x06830~0x0692F : Voice group 103
0x06930~0x06A2F : Voice group 104
0x06A30~0x06B2F : Voice group 105
0x06B30~0x06C2F : Voice group 106
0x06C30~0x06D2F : Voice group 107
0x06D30~0x06E2F : Voice group 108
0x06E30~0x06F2F : Voice group 109
0x06F30~0x0702F : Voice group 110
0x07030~0x0712F : Voice group 111
0x07130~0x0722F : Voice group 112
0x07230~0x0732F : Voice group 113
0x07330~0x0742F : Voice group 114
0x07430~0x0752F : Voice group 115
0x07530~0x0762F : Voice group 116
0x07630~0x0772F : Voice group 117
0x07730~0x0782F : Voice group 118
0x07830~0x0792F : Voice group 119
0x07930~0x07A2F : Voice group 120
0x07A30~0x07B2F : Voice group 121
0x07B30~0x07C2F : Voice group 122
0x07C30~0x07D2F : Voice group 123
0x07D30~0x07E2F : Voice group 124
0x07E30~0x07F2F : Voice group 125
0x10010~0x1010F : Voice group 126
0x10110~0x1020F : Voice group 127
0x10210~0x1030F : Voice group 128
0x10310~0x1040F : Voice group 129
0x10410~0x1050F : Voice group 130
0x10510~0x1060F : Voice group 131
0x10610~0x1070F : Voice group 132
0x10710~0x1080F : Voice group 133
0x10810~0x1090F : Voice group 134
0x10910~0x10A0F : Voice group 135
0x10A10~0x10B0F : Voice group 136
0x10B10~0x10C0F : Voice group 137
0x10C10~0x10D0F : Voice group 138
0x10D10~0x10E0F : Voice group 139
0x10E10~0x10F0F : Voice group 140
0x10F10~0x1100F : Voice group 141
0x11010~0x1110F : Voice group 142
0x11110~0x1120F : Voice group 143
0x11210~0x1130F : Voice group 144
0x11310~0x1140F : Voice group 145
0x11410~0x1150F : Voice group 146
0x11510~0x1160F : Voice group 147
0x11610~0x1170F : Voice group 148
0x11710~0x1180F : Voice group 149
0x11810~0x1190F : Voice group 150
0x11910~0x11A0F : Voice group 151
0x11A10~0x11B0F : Voice group 152
0x11B10~0x11C0F : Voice group 153
0x11C10~0x11D0F : Voice group 154
0x11D10~0x11E0F : Voice group 155
0x11E10~0x11F0F : Voice group 156
0x11F10~0x1200F : Voice group 157
0x12010~0x1210F : Voice group 158
0x12110~0x1220F : Voice group 159
0x12210~0x1230F : Voice group 160
0x12310~0x1240F : Voice group 161
0x12410~0x1250F : Voice group 162
0x12510~0x1260F : Voice group 163
0x12610~0x1270F : Voice group 164
0x12710~0x1280F : Voice group 165
0x12810~0x1290F : Voice group 166
0x12910~0x12A0F : Voice group 167
0x12A10~0x12B0F : Voice group 168
0x12B10~0x12C0F : Voice group 169
0x12C10~0x12D0F : Voice group 170
0x12D10~0x12E0F : Voice group 171
0x12E10~0x12F0F : Voice group 172
0x12F10~0x1300F : Voice group 173
0x13010~0x1310F : Voice group 174
0x13110~0x1320F : Voice group 175
0x13210~0x1330F : Voice group 176
0x13310~0x1340F : Voice group 177
0x13410~0x1350F : Voice group 178
0x13510~0x1360F : Voice group 179
0x13610~0x1370F : Voice group 180
0x13710~0x1380F : Voice group 181
0x13810~0x1390F : Voice group 182
0x13910~0x13A0F : Voice group 183
0x13A10~0x13B0F : Voice group 184
0x13B10~0x13C0F : Voice group 185
0x13C10~0x13D0F : Voice group 186
0x13D10~0x13E0F : Voice group 187
0x13E10~0x13F0F : Voice group 188
0x13F10~0x1400F : Voice group 189
0x14010~0x1410F : Voice group 190
0x14110~0x1420F : Voice group 191
0x14210~0x1430F : Voice group 192
0x14310~0x1440F : Voice group 193
0x14410~0x1450F : Voice group 194
0x14510~0x1460F : Voice group 195
0x14610~0x1470F : Voice group 196
0x14710~0x1480F : Voice group 197
0x14810~0x1490F : Voice group 198
0x14910~0x14A0F : Voice group 199
0x14A10~0x14B0F : Voice group 200
0x14B10~0x14C0F : Voice group 201
0x14C10~0x14D0F : Voice group 202
0x14D10~0x14E0F : Voice group 203
0x14E10~0x14F0F : Voice group 204
0x14F10~0x1500F : Voice group 205
0x15010~0x1510F : Voice group 206
0x15110~0x1520F : Voice group 207
0x15210~0x1530F : Voice group 208
0x15310~0x1540F : Voice group 209
0x15410~0x1550F : Voice group 210
0x15510~0x1560F : Voice group 211
0x15610~0x1570F : Voice group 212
0x15710~0x1580F : Voice group 213
0x15810~0x1590F : Voice group 214
0x15910~0x15A0F : Voice group 215
0x15A10~0x15B0F : Voice group 216
0x15B10~0x15C0F : Voice group 217
0x15C10~0x15D0F : Voice group 218
0x15D10~0x15E0A : Voice group 219
```