# Welcome to the ORBCOMM receiver wiki!

## What is ORBCOMM
The ORBCOMM constellation is comprised of 50 low earth orbit (LEO) satellites that provide machine to machine (M2M) communications. An example would be a GPS tracker on a shipping container (anywhere in the world) that transmits its GPS coordinates to a monitoring service every couple hours.  

The wikipedia article covers a lot of information:  
https://en.wikipedia.org/wiki/Orbcomm  
https://en.wikipedia.org/wiki/Orbcomm_(satellite)  

In some (not extensive) tests that I've run, I have received signals from 11 of the 50 satellites still in orbit. They are mostly the second generation (OG-2) satellites. It seems that generation had a problem with the power bus and several of the satellites have been lost. The wikipedia article says that there should be 12 operational OG-2 satellites, but I can't seem to receive the last one.  

## ORBCOMM transmissions
The ORBCOMM satellites have several nice characteristics that make receiving them with a software defined radio easy. They transmit constantly. They transmit with a lot of power. They transmit at 137 MHz which is an easy frequency to receive (there are some really cheap dipole antennas that work well).  

I got almost all of my information about the ORBCOMM waveform from this great document: https://github.com/fbieberly/ORBCOMM-receiver/blob/master/literature/Orbcomm.pdf  

Here are some specifics:
+ Transmit power: +12 dBW EIRP
+ Baud: 4800 bps
+ Modulation: Symmetrical Differential Phase Shift Keying (SDPSK)
+ Frequency: There are multiple channels between 137 - 138 MHz
    + Each satellite transmits on two channels. I have identified these channels and hard coded their values into the sat_db.py file. The channels are configurable, so in the future they may change.

Each of the second generation satellites will transmit two channels of data. In the receiver that I've written, only one (the lower frequency) channel is decoded.  

## What you need
This code was written specifically to work with an RTLSDR. If you don't have one already, I recommend the RTLSDR V3 dongle that you can get from the rtl-sdr.com store (https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/). I've purchased several and they've always worked well. Also, the dipole antenna that comes with that kit (or is sold separately) is cheap and handy.  

Here is a photo of my setup.
![receiver.jpg](images/receiver.jpg?raw=true "Title")

Additionally, I found it extremely useful (almost required) to have the Broadcast FM Band-Stop Filter.  

I only support linux at this time. I have only tested on Ubuntu 18.04. If anyone wants to explore Windows compatibility, I'll gladly test and accept a pull request.  

## Other software
I used [GQRX] and [gPredict] a lot while I was writing this code.  

[GQRX] is really helpful to visualize the spectrum in your area, to notice interference, and to observe the signal strength of the ORBCOMM satellites while they are overhead.  

[gPredict] is pretty useful to understand where the satellites are around the globe and also how they pass overhead.  

[GQRX]: http://gqrx.dk/
[gPredict]: http://gpredict.oz9aec.net/