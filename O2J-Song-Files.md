<h1> O2J Song Files </h1>

O2J song files are ASCII text files containing information how O2J Live will act as the JACK transport moves across a songs timeline.  
<p>
This page is dedicated to the finer details on how the syntax of the O2J song file works.  For easier creation/editing of O2J song files see [[O2J Writer|O2J Writer]]
<p>
Passing an O2J song file into O2J Live as an argument will load Loop Start Markers, Loop -Jump Events, Time Changes, and OSC Message Send Events into O2J Live. 
<p>

<h2> File Structure and Syntax </h2>
The first line of the file indicates the sample rate of the O2J file.  It is always one integer, and must be the same value as the sample rate for JACK.
<p>

<h3> Indication Symbols </h3>
An indication symbol is an ASCII symbol that occurs at the beginning of a line in an O2J file.  This symbol dictates how the rest of the line is interpreted by O2J Live.  The first piece of information after an indication symbol is always the frame number on the JACK timeline in which the information pertains.   
<p>

<h3> Time Changes </h3>
Any line starting with the indication symbol (asterisk *) is a Time Change.  A Time Change indicates a change in tempo and time signature at any given frame.  The information passed after the indication symbol for a Time Change is frame number, tempo, time signature numerator, and time signature denominator.
<p>
The syntax for a Time Change is as follows:
<p>

<code>*frame_number bpm time_signature_numerator time_signature_denominator</code>

<p>
With the current release, the Time Change feature is only being used to track the current Bar and Beat number in which the JACK transport is located, and as such only affects the verbose output of Bars and Beats.  It is possible that the Time Change element of the O2J file will be depreciated in future releases.
<p>

<h3> Loop Start Marker </h3>
Any line starting with the indication symbol (dolar sign $) is a Loop Start Marker.  A Loop Start Marker indicates the frame number that a loop will begin.  Loop Start Makers are automatically assigned a Loop Start Marker ID, as an unsigned integer, in the order they are listed in the O2J file, beginning with 0.
<p>
The syntax for a Loop Start Marker is as follows:
<p>

<code>$frame_number</code>
<p> 

<h3> Loop Jump Events </h3>
Any line starting with the indication symbol (exclamation point !) is a Loop Jump Event.  A Loop Jump Event indicates the frame number in which the JACK transport will be sent to a specified Loop Start Marker, when the JACK transport reaches said frame number on a songs timeline.
<p>
The syntax for a Loop Jump Event is as follows:
<p>

<code>!frame_number loop_start_marker_id</code>
<p>

<h3> OSC Message Send Events </h3>
Any line starting with the indication symbol (at symbol @) is an OSC Message Send Event.  An OSC Message Send Event indicates the frame number in which any number of OSC messages can be sent to any remote OSC Server as defined in the [[configuration file|o2jlive.conf]].  
<p>
Each subsequent line after an OSC Message Event is detected in the O2J file is loaded as an OSC message associated with said OSC Message Send Event.  O2J Live will continue loading OSC message lines until another indication symbol is detected (not including comments and white space).  Each OSC message can send up to eight values.
<p>
The syntax for an OSC Message Send Event is as follows:
<p>

```
@frame_number osc_server_id 
/osc/path value00 value01 value03
/foo/bar value04
```

<p>

<h3> Indicating the end of file </h3>
One final indication symbol is currently necessary to indicate the end of the O2J file.  It is the ~ symbol.  This was implemented as a bug fix with file loading, and may be removed in future releases.  Currently, programs such as [[O2J Writer|O2J Writer]] place a line at the end of the file that reads.
<p>

```
~END OF FILE~
```