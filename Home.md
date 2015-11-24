# Welcome to the node-elkether wiki!

I'm going to treat this as a project blog/log for the time being.

# To Do

* Enrollment Procedure (does this matter?)

* Identify messages the M1EXP should pay attention to and alert on

* create a node.js script to bridge serial to tcp/2101 (harder?)

 * Need to identify what TLS ciphers the M1EXP supports (openssl s_client or (nmap w/ ssl-enum-ciphers.nse)

 * user authentication (need database /storage for username and password in a secure manner)

* binary mode? what happens when ElkRP2 phones in, anything we're missing?

* email notifications

 * need database / storage for e-mail addresses

* Support the "FIND" command on udp/2362

* audio system support

 * stretch goal, I don't have anything that supports this

* central station

 * stretch goal, I utilize a different monitoring service

 * this may never be supported

# Done
* socat experiment

* Document Ports and uses

* Architecture Diagram

* prototype webSocket server/sample client

* prototype tcp/2101 socket server and webSocket client

* create a node.js script to bridge serial to tcp/2101 (simple) (handled by above)

* work out checksums and padding, sending valid messages and validating received messages 

# Log
## socat experiment 20151122

My first test is just to see if I can emulate the "insecure port" tcp/2101 using just socat and point my test client (Indigo) there... Here goes...

> $ sudo socat -v tcp-listen:2101,fork,reuseaddr FILE:/dev/ttyUSB1,b115200,raw

> < 2015/11/22 12:47:06.210148  length=26 from=0 to=25

> 16XK04471212211150100076\r

Hey, how about that! That was easy.

A note about the message above ([from the ELK ASCII Protocol RS-232 Interface Specification](http://www.elkproducts.com/_literature_63632/M1_RS232_ASCII_Protocol)) the data packets are pretty easy to decode. Each packet is on a single line (CR-LF) and contains the packet length (in hex), Message Type and Sub Message Type (ASCII a-z and A-Z, 1 each), the data which can vary and finally is terminated by "00" and a checksum. See the specification for more detail.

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

![Ethernet Trouble](http://billchurch.github.io/images/ethertrouble.jpg)

Responding to this event (06xk0057) and yes the xk must be lower case, clears the trouble 
> 06xk0057\r

> < 2015/11/22 12:55:49.453030  length=44 from=442 to=485

> 28SS00000000000000000000000000000000000030\r

You'll never be so happy to see 0's in your life...

This is something we'll need to take care of regularly to emulate a M1EXP.

## But wait, you didn't do anything with Indigo to prove it's working.
Oh, you're right... My bad... Here's arming the alarm:

> \> 2015/11/22 13:42:01.833672  length=17 from=34 to=50

> 0Da1100????0037
 
> < 2015/11/22 13:42:01.846614  length=27 from=314 to=340

> 17IC00000000000000101007A\r

> < 2015/11/22 13:42:01.861336  length=64 from=341 to=404

> 1EAS000000001111111100000000000E\r

> 1EAS10000000411111110000000000< 2015/11/22 13:42:01.863328  length=4 from=405 to=4080A\r

> < 2015/11/22 13:42:02.046635  length=19 from=409 to=427

> 0FEE10060060100E2\r

> < 2015/11/22 13:42:02.779781  length=34 from=428 to=461

> 1EAS1000000031111111000000003BF6\r

And it totally works...

## Document ports and protocols

Port scan of the M1EXP responds with
tcp/21, tcp/26, tcp/80, tcp/2101, tcp/2601, udp/2362

* tcp/21 - FTP for file update

* tcp/26 - Presumably also for file updates but who knows

* tcp/80 - http no big deal

* tcp/2101 - unsecure serial bridge

* tcp/2601 - secure serial bridge, also supports user authentication

* udp/2362 - device discovery

 * M1EXP Diag utility sends out a udp broadcast to udp/2362 with the content of "EXPID"

 * M1EXP responds with a broadcast response of something like:

`M1EXP.@C5......)elk-m1gold......`

 * Diag then will list the responding units and once you select one it will then query the unit (udp/12345) with hex/aa:00:00:00:00

 * M1EXP responds back with... Everthing, it's kind of gross... Network config (not that scary), user names (really?), SMTP information (yeah, really), central station information, (8 packets with, 1 with each configuration), dynamic DNS, ntp configuration, audio configuration, and finally boot loader and application versions

 * [Packet capture of the above process](https://github.com/billchurch/node-elkether/blob/master/samples/m1exp-utility-scan.pcapng?raw=true)

* udp/12345 (apparently, see above)

## Architecture Diagram
![Architecture Diagram](https://raw.githubusercontent.com/billchurch/node-elkether/master/images/node-elkether-architecture.png)

## Websocket Gateway and Client

I've just prototyped a dirty web socket server that acts as a gateway between the serial port and the different clients that will connect. I also worked up (borrowed mostly) a webSocket HTML client that will aid in troubleshooting.

Check it out under [samples](https://github.com/billchurch/node-elkether/tree/master/samples).

![webSocket client](https://raw.githubusercontent.com/billchurch/node-elkether/master/images/websocket-client.png)

## tcp/2101 listener
I just uploaded some changes in [samples](https://github.com/billchurch/node-elkether/tree/master/samples). Most notably I now have a working tcp/2101 (unsecure port) implementation working. It requires and must be pointed to the webSocket2serial.js to operate. I also updated webSocket2serial.js to handle the XK heartbeat request. After every tick a response from this script will tell the Elk M1 that the Ethernet module is running fine. This will clear the "Ethernet Trouble" message that the wife (and I) find displeasing. 

So, from this point I feel like we have a pretty good structure and bite out of the problem. My code could probably use some more cleanup but for now it works. I'm going to start working on the Secure tcp/2601 and get ElkRP2 connecting and see what's up with that guy.

## Checksums

[@kevinohara80](https://github.com/kevinohara80/) has a pretty good module for talking to the Elk over the Ethernet Expander. I found he already worked out the checksum and message padding and saved me a few cycles. Created a test script with a sample message from my panel to make sure it computed properly [calc-checksum-test.js](https://github.com/billchurch/node-elkether/blob/master/samples/webSocket2serial.js).

I'll start working on a library for these functions and use those. I may pull more from [@kevinohara80](https://github.com/kevinohara80/), he has some good stuff.