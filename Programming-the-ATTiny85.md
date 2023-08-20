Programming the ATTiny85

Install Arduino IDE:

(todo)

Write script to ATTiny85:

(todo)

Write Fuses:

The fuses can also be set after the program has been written. The backups are rewritable. 

![](https://github.com/clatoverada/wvc700r3-life-better-mppt/blob/main/wiki/wvc700-fuses.png)

avrdude -c usbtiny -p t85 -U lfuse:w:0xc1:m -U hfuse:w:0xdf:m -U efuse:w:0xff:m

Caution: Do not deactivate the reset pin. The ISP interface will no longer work.