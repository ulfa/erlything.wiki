#Overview

Here is the overview of the system messages which are sendet when something happens on the system level. For instance, when the system starts then the following message is send:
"System is started!" 

The format a this kind of message is the same as any message. Only the sender (thing) is always system.

message           |comment                                 |
------------------|----------------------------------------|
System is started!| When the system is started successfully|
Thing is started  | When a thing is started successfully*  |
Thing is stopped  | When a thing is stopped successfully*  |


* This messages are only on remote nodes visible, because the message_counter is not available on startup localy