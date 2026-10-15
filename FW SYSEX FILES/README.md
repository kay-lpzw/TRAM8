# TRAM8 Module Firmwares

These are different Firmware you can upload to TRAM8 to change its functionality 

1. Tram8_Stock this is the v1.3 of the firmware we are shipping with TRAM8. Meant for 8 Notes of one MIDI Ch + Velocity on the CV Out or CCs 69-76 (read manual)
2. Tram8_Random - sends different 7 pulses derived from MIDI Clock, a Start/Stop gate and different Random signals on the CV outs - CV out 8 is a 1 Bar ramp  
3. Tram8tester - simple FW that we use to quickly check the outputs after manufacturing


Experimental Firmwares

1. Tram8_16gates - outputs 16 instead of 8 notes. Utilizing the 8 CV outs. The gates on the CV outs are scaled by velocity! 
2. Tram8_MultiPitch - outputs 8 Gates + V/Oct Pitch CVs on Midi Channels 1-8
3. Tram8_Stock_WIP - this will become v1.4 of the stock fw once a method for configuring Trigger length is implemented right now fixed to 10ms