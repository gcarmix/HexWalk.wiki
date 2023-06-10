HexWalk is very fast in loading even huge files, no problems with that 32 GB memory dump that you have to analyse.
Even the advanced search is very fast.

Binwalk integration however is slower, because of the Python bottleneck. 
I suggest to don't use the binwalk analysis on very big files unless required.