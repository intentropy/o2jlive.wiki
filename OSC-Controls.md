# Controlling O2J Live via Open Sound Control
The primary means of controlling any program in the O2J suite is by use of Open Sound Control. 

## O2J Live OSC Reference 
#### System controls
* Exiting O2J Live program
  * /o2jlive/exit
      * 1 = Exit O2J Live

#### JACK Controls
* Start stop and reset JACK transport
  * /o2jlive/jack/transport 
    * 0 = Stop
    * 1 = Start 
    * 2 = Return to frame 0

* Override the next [[Loop Jump Event|O2J Song Files]] with a new [[Loop Start Marker ID|O2J Song Files]]
  * /o2jlive/looping/jump.override 
    * int = ID of [[Loop Start Marker|O2J Song Files]] when the next [[Loop Jump Event|O2J Song Files]] occurs

* Bypass the next [[Loop Jump Event|O2J Song Files]]
  * /o2jlive/looping/bypass.once 
    * 1 = Do not loop at next [[Loop Jump Event|O2J Song Files]]

* Bypass all [[Loop Jump Events|O2J Song Files]]
  * /02jlive/looping/bypass 
    * 0 = Do not bypass [[Loops Jump Events|O2J Song Files]]
    * 1 = Bypass all [[Loop Jump Events|O2J Song Files]]