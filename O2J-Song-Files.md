## O2J Song Files

Passing a file name as an argument into o2jlive will load loop start markers, loop jump events, time changes, and OSC message send events, into the program. Files are ASCII text files. The first line of the file indicates the sample rate of the file. time changes: Lines beginning with '*', *frame_number tempo time_signature_numerator time_signature_denominator One time change must be declared at frame 0 to set initial time signature and tempo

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