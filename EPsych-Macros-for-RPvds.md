### EPsych Macros for RPvds

Useful macros for handling the timing and contingencies of basic behavioral paradigms, such as two-alternative forced choice and stimulus detection, are included in the '..\epsych\.circuit_macros' subdirectory on your hard drive.

The stimulus detection macro - ep_StimDetect.rcm - is designed for behavioral experiments in which a subject must respond to a stimulus.  The macro will begin an internal clock once the **TTL** input goes from low to high.  A signal for the **TTL** input can be any (for example, during a lever press which makes a digital input on a TDT hardware module change state from low to high).  The basic stimulus detection paradigm typically has three sequential phases:

1. Initiate trial by setting **TTL** input (ex, lever is pressed) and wait some delay period during which **TTL** remains high (ex, lever remains depressed).
2. A response window occurs following some event (ex, presentation of a tone burst from a speaker).  During the response window, the subject is expected to respond if the stimulus is detected (ex, lever is released) and a hit is coded.
3. If the subject does not detect a stimulus, indicated by no response, (ex, lever remains depressed), then a miss is coded.

![ep_StimDetect macro](https://github.com/dstolz/epsych/blob/master/.wiki_manual/RPvds/ep_StimDetect.png)