# O2J Song Files

O2J song files are ASCII text files containing information how O2J Live will act as the JACK transport moves across a songs timeline.
<p>
Passing an O2J song file into O2J Live as an argument will load [[Loop Start Markers|Loop Start Markers]], [[Loop Jump Events|Loop Jump Events]], [[Time Changes|Time Changes]], and [[OSC Message Send Events|OSC Message Send Events]] into O2J Live. 

## File Structure and Syntax
The first line of the file indicates the sample rate of the file.  It is always one integer, and must be the same value as the sample rate for JACK.
<p>
time changes: Lines beginning with '*', *frame_number tempo time_signature_numerator time_signature_denominator One time change must be declared at frame 0 to set initial time signature and tempo

loop start markers:  Lines beginning with '$', $frame_number
  these markers define the starting points for loops

loop jump events:  Lines beginning with '!', !frame_number loop_start_point
  these events force the jack transport back to a loop start point

OSC message send events:  Lines beginning with '@', @frame_number server_id_number
  these events will send a list of OSC messages to a server
  the servers are defined i the config file
  all following lines until next event are loaded as OSC messages to be sent at this event
    /osc/path value00 value01 value03 etc...

~END OF FILE~:  Currently there must be a line at the end of the file beginning with '~'