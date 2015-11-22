# Welcome to the node-elkether wiki!

I'm going to treat this as a project blog/log for the time being.

# To Do

## socat experiment

My first test is just to see if I can emulate the "insecure port" tcp/2101 using just socat and point my test client (Indigo) there... Here goes...

> $ sudo socat -v tcp-listen:2101,fork,reuseaddr FILE:/dev/ttyUSB1,b115200,raw

> < 2015/11/22 12:47:06.210148  length=26 from=0 to=25

> 16XK04471212211150100076\r

Hey, how about that! That was easy.

A note about the message above ([from the ELK ASCII Protocol RS-232 Interface Specification](http://www.getacoder.com/data/projects/118354/ELK-M1_RS232_PROTOCOL.pdf)) the data packets are pretty easy to decode. Each packet is on a single line (CR-LF) and contains the packet length (in hex), Message Type and Sub Message Type (ASCII a-z and A-Z, 1 each), the data which can vary and finally is terminated by "00" and a checksum. See the specification for more detail.

Let's break that first one apart

> 16XK04471212211150100076\r

* 16 is the size in bytes of the message in hex (22 decimal)

* XK is the Ethernet Module Test message

* 0447121221115010 is the data packet, which in our case is the date and time, broken out below
 * 04 seconds
 * 47 minutes
 * 12 hour
 * 1 day of week
 * 22 day of month
 * 11 month
 * 15 year
 * 0 daylight savings time (0 not active, 1 active0
 * 1 clock mode (0 24-hour, 1 12-hour)
 * 0 date display mode (0 mm/dd, 1 dd/mm
* 00 is the reserved byte
* 76 is the checksum (_something we may want compute at some point_)

Now, the Ethernet Module Test (XK) This is send by the alarm panel over serial every 30 seconds (regardless of there being an M1EXP attached). If the Ethernet module does not respond to the request in 4 tries or 120 seconds then the alarm panel will raise an event for this (System Trouble Status (SS) / Ethernet Trouble xxxxxxxxxxxxxxxxxxxxxx**1**xxxxxxxxxxx00CC) 

> < 2015/11/22 13:20:07.153712  length=26 from=3050 to=3075

> 16XK0520131221115010007D\r

> < 2015/11/22 13:20:37.166573  length=26 from=3076 to=3101

> 16XK3520131221115010007A\r

> < 2015/11/22 13:21:07.184155  length=26 from=3102 to=3127

> 16XK0521131221115010007C\r

> < 2015/11/22 13:21:37.199302  length=26 from=3128 to=3153

> 16XK35211312211150100079\r

> < 2015/11/22 13:21:42.200927  length=44 from=3154 to=3197

> 28SS0000000000000000000000100000000000002F\r

Okay, so that's a big code, how do we... Decode? Well it's a bit out of scope at the time but we may want to keep track of some of these. This being one of them. See the Protocol guide for more details but essentially the first 23 bits are the trouble (true/false) the 23rd one being Ethernet Trouble (0=fine, 1=oh noes!)


Responding to this event (06xk0057) and yes the xk must be lower case, clears the trouble 
> 06xk0057\r

> < 2015/11/22 12:55:49.453030  length=44 from=442 to=485

> 28SS00000000000000000000000000000000000030\r

You'll never be so happy to see 0's in your life...

This is something we'll need to take care of regularly to emulate a M1EXP. Something else is enrollment...

