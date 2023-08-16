Programming the ATTiny85



Write Fuses:

avrdude -c usbtiny -p t85 -U lfuse:w:0xc1:m -U hfuse:w:0xdf:m -U efuse:w:0xff:m