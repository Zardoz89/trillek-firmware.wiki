# Machine Code Monitor

The machine code monitor is a small and pretty primitive tool to programming and debuging. It allows to examine RAM addresses, write values to it, and do a CALL to an particular address. Not does anything more. Really is a clone of [Wozniak's machine code monitor](http://www.sbprojects.com/projects/apple1/wozmon.php) for Apple I and Apple ][. When you enter to it, it shows a crude asterisk as prompt with a flashing cursor that allows to type. You can type alphanumerical, plus '.' and ':' symbols. Also, you can delete using the delete key, and issue your typed command with Enter/Return key.

## Examine memory

To examine an memory address, simply type the address on hexadecimal (without appending a 0x). For example, typing ```1400```, it would show on hexadecimal the value of the byte at address 0x1400. The machine code monitor remember the last address that you type, so if you press Enter without typing a new address, you would see the value of these address again.

Ok, seeing only a byte isn't very useful, but we could see multiple addresses at same time. Simply, type different addresses on the same line, for example type ```1400 1401 1402```. It would return the values at 0x1400, 0x1401 and 0x1402 . But we could do more. We can ask for a complete range of address. For this, we would use the command ".". If we type ```1400.140F```, we would see the values from address 0x1400 to 0x140F . If we try to show bigger ranges, you would notice that the monitor, shows the address at the begin of each line, so isn't hard to keep track of the address of each value on screen. As we said before, the monitor remember the last address typed, so when type ```1400.140F```, this remember address is the begin address of the range (0x1400). So we could avoid extra typing and simply do ´´´.140F´´´ to get the same result.

## Write data to memory

To write data, we use the command ":". Simply type ```1400: 01```. You would see an empty line. If you press Enter (ie, last used address), you would see that at address 1400, now there is the value 01. Also, you can type a list of value, for example ```1400: 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0F```, would write values 01 to 0F on addresses 1400, 1401, etc. Check it! An remember, that the monitor remember the last address used, so if you type ```:FF```, you would write value 0xFF at 0x1400.

## Call code

TODO ...