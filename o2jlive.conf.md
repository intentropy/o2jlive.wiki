## o2jlive.conf
The following is advice on how to configure O2J Live by editing the o2jlive.conf file.

### Property Prefixes
A prefix attached to a property name dictates which program in the O2J suite the property pertains to.  All programs under O2J Live utilize the same configuration file.
<br>
A configuration property works as such:
>  prefix.property_name value

### Verbosity Settings 
Property names beginning with "verbose" pertain to verbosity settings. A value assigned to these properties can either be a 1 or a 0.  Assigning a 1 to any of these properties will turn on verbose output for that property.

###Jack Settings
These settings dictate how the program interfaces as a Client for the JACK Audio Connection Kit.  
<p>
Editing the values of midi_inport_total and midi_outport_total will set how many inputs and outputs are created for MIDI to OSC, and OSC to MIDI conversion (Not Yet Implemented)
<p>
Editing the values of "basic_mode_bpm" will set the beats per minute in basic mode.  Editing the values of "basic_mode_time_n" and "basic_mode_time_d" will set the numerator and denominator of the time signature in basic mode. These are used for verbosely outputting the current Bar and Beat in which the JACK transport is located.

###Open Sound Control Settings
These settings are used to configure how Open Sound Control Servers and Clients are setup by O2J Live.
<p>
The value assigned to "osc_listen_port" dictates which port O2J Live will listen for OSC messages from.
<p>
The property "osc_server" defines the IP and Port of a remote OSC Server that O2J Live can send messages to.  O2J Live can act as multiple OSC Clients and send OSC messages to multiple OSC Servers when a [[OSC Message Send Event|OSC Message Send Event]] occurs.  When each remote server is defined in the configuration file it is automatically issued a [[Server ID|Server IDs]], in the order that they are listed in the configuration file, beginning with 0.