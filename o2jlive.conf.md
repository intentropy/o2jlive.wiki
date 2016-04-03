## o2jlive.conf

### Property Prefixes

### Verbosity Settings 
are set to 0 or 1 in order to deactivate or activate described verbosity

###Jack Settings
Jack Client settings set the tempo and time signature for basic mode. It also sets the amount of midi inputs and outputs for OSC to MIDI conversion; although, this feature is not yet implemented.

###Open Sound Control Settings
OSC Client/Server settings are used to set up the listen port for o2jlive's OSC server. osc_server is used to define the addresses of 1 or more remote servers that o2jlive will create a client for. These clients are automatically given a server_id_number, starting from zero, based on the order that they are listed in the configuration file. These server_id_numbers are used to identify what remote server the o2jlive client uses to send OSC message send events.