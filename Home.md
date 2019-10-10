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
    + DPSK but with +/- 90 degree phase shifts instead of 0/180 phase shifts
+ Frequency: There are multiple channels between 137 - 138 MHz
    + Each satellite transmits on two channels. I have identified these channels and hard coded their values into the sat_db.py file. The channels are configurable, so in the future they may change.

Each of the second generation satellites will transmit two channels of data. In the receiver that I've written, only one (the lower frequency) channel is decoded.  

## What you need
This code was written specifically to work with an RTLSDR. If you don't have one already, I recommend the RTLSDR V3 dongle that you can get from the rtl-sdr.com store (https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/). I've purchased several and they've always worked well. Also, the dipole antenna that comes with that kit (or is sold separately) is cheap and handy.  

Additionally, I found it extremely useful (almost required) to have the Broadcast FM Band-Stop Filter.  

Here is a photo of my setup.
![receiver.jpg](images/receiver.jpg?raw=true "receiver.jpg")

The laptop that I use to run the software has an Intel i7 CPU from 2012. The code is multithreaded and for the most part it seems to run fine for me. I don't think it would run on a Raspberry Pi without some changes to the code (but I haven't tried it either).  

I only support linux at this time. I have only tested on Ubuntu 18.04. If anyone wants to explore Windows compatibility, I'll gladly test and accept a pull request.  

## Realtime results
You can use the code to record signals offline and decode later. Alternatively, you can run the realtime receiver.

Here is a screenshot from the realtime decoder.
![plot.jpg](images/plot.jpg?raw=true "plot.jpg")

Everything is plotted with Matplotlib which comes with some limitations. Interacting with the plotting window blocks the main thread and will eventually cause the program to crash when some internal buffers overflow. My main purpose for this software was to learn the signal processing and to extract the decoded data from the signal. This GUI was definitely a last priority.  

I know my phase recovery loop needs work.  

I've noticed that the realtime code seems to lose track of the phase or timing of the signal pretty often. I'm unsure why. It is much more robust when using recorded data. It makes me wonder if there could be a problem with dropping samples from the RTLSDR. To fix it, the realtime receiver will reset all of its internal data when too many packets fail to pass checksum. Becuase of this, you shouldn't expect to get every packet that is transmitted.  

## Other software
I used [GQRX] and [gPredict] a lot while I was writing this code.  

[GQRX] is really helpful to visualize the spectrum in your area, to notice interference, and to observe the signal strength of the ORBCOMM satellites while they are overhead.  

[gPredict] is pretty useful to understand where the satellites are around the globe and also how they pass overhead.  

[GQRX]: http://gqrx.dk/
[gPredict]: http://gpredict.oz9aec.net/