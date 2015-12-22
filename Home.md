Welcome to the MidiAttiny85 wiki!


tanpa attiny flash:

/Applications/Development/Arduino1.0.5_trinket.app/Contents/Resources/Java/hardware/tools/avr/bin/avrdude -C/Applications/Development/Arduino1.0.5_trinket.app/Contents/Resources/Java/hardware/tools/avr/etc/avrdude.conf -v -v -v -v -pattiny85 -cusbasp -Pusb -e -Uefuse:w:0xFF:m -Uhfuse:w:0xDD:m -Ulfuse:w:0xC1:m 