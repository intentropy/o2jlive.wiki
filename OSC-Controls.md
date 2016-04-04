# Controlling O2J Live via Open Sound Control
The primary means of controlling any program in the O2J suite is by use of Open Sound Control. 

## O2J Live OSC Reference 
#### System controls
* Exit O2J Live
  * /o2jlive/exit
      * 0 = Do not exit
      * 1 = exit

#### JACK Controls
* Start stop and reset JACK transport
  * /o2jlive/jack/transport 
    * 0 = Stop
    * 1 = Start 
    * 2 = Return to frame 0

* Override the next Loop Jump Event with a new Loop Start Marker ID
  * /o2jlive/looping/jump.override 
    * int = ID of Loop Start Marker when the next Loop Jump Event occurs

/o2jlive/looping/bypass.once 1 = continue on at end of current loop

/02jlive/looping/bypass 0 = Do not bypass all loops 1 = Bypass all loops