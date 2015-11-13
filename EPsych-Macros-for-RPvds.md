### EPsych Macros for RPvds

Useful macros for handling the timing and contingencies of basic behavioral paradigms, such as two-alternative forced choice and stimulus detection, are included in the '..\epsych\.circuit_macros' subdirectory on your hard drive.

The stimulus detection macro - ep_StimDetect.rcm - is designed for behavioral experiments in which a subject must respond to a stimulus.  The macro will begin an internal clock once the 'TTL' input goes from low to high.  A signal for the 'TTL' input can be any (for example, during a lever press which makes a digital input on a TDT hardware module change state from low to high).  This internal clock
![ep_StimDetect macro](https://github.com/dstolz/epsych/blob/master/.wiki_manual/RPvds/ep_StimDetect.png)