## o2jlive.conf
The following is advice on how to configure O2J Live by editing the o2jlive.conf file.

### Property Prefixes
A prefix attached to a property name dictates which program in the O2J suite the property pertains to.  All programs under O2J Live utilize the same configuration file.
A configuration property works as such:
>  prefix.property_name value

### Verbosity Settings 
Property names beginning with "verbose" pertain to verbosity settings. A value assigned to these properties can either be a 1 or a 0.  Assigning a 1 to any of these properties will turn on verbose output for that property.

###Jack Settings
Jack Client settings set the tempo and time signature for basic mode. It also sets the amount of midi inputs and outputs for OSC to MIDI conversion; although, this feature is not yet implemented.

###Open Sound Control Settings
OSC Client/Server settings are used to set up the listen port for o2jlive's OSC server. osc_server is used to define the addresses of 1 or more remote servers that o2jlive will create a client for. These clients are automatically given a server_id_number, starting from zero, based on the order that they are listed in the configuration file. These server_id_numbers are used to identify what remote server the o2jlive client uses to send OSC message send events.