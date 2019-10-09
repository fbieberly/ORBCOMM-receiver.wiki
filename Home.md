# Welcome to the ORBCOMM receiver wiki!

## What is ORBCOMM
The ORBCOMM constellation is a collection of 50 low earth orbit (LEO) satellites that provide machine to machine (M2M) communications. An example would be a GPS tracker on a shipping container (anywhere in the world) that every couple hours transmits GPS coordinates to a monitoring service.  

The wikipedia article covers a lot of information: https://en.wikipedia.org/wiki/Orbcomm_(satellite)

## ORBCOMM transmissions
The ORBCOMM satellites have several nice characteristics that make receiving them with a software defined radio easy. They transmit constantly. They transmit with a lot of power. They transmit at 137 MHz which is an easy frequency to receive (there are some really cheap dipoles that work well). 

## What you need
This code was written specifically to work with an RTLSDR. If you don't have one already, I recommend the RTLSDR V3 dongle that you can get from the rtl-sdr.com store (https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/). I've purchased several and they've always worked well. Also, the dipole antenna that comes with that kit (or is sold separately) is cheap and handy.  
Additionally, I found it extremely useful (almost required) to have the Broadcast FM Band-Stop Filter.  
I only support linux at this time. If anyone wants to explore the Windows compatibility, I'll gladly test and accept a pull request.  

## Other software
I used GQRX and gPredict a lot while I was writing this code.  
GQRX is really helpful to visualize the spectrum in your area, to notice interference, and to observe the signal strength of the ORBCOMM satellites while they are overhead.  
gPredict is pretty useful to understand where the satellites are around the globe and also how they pass overhead.  

