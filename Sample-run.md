This page describes an example run through of the IPHAS utility, highlighting some of the features that are currently available. This example will be updated as the feature list is extended.

1. Make sure you have the IPHAS utility in your $PATH. This means getting `processIPHAS.py` in your path. The way I do this is to make a symbolic link called `iphas`, located in a directory already in my path, the points to wherever the `processIPHAS.py` script is located. 

2. Change directory to somewhere where there are some IPHAS CCD images stored. You can download a quick sample at [http://deneb.astro.warwick.ac.uk/phrnaw/tmp/iphas_samples.tar](http://deneb.astro.warwick.ac.uk/phrnaw/tmp/iphas_samples.tar)

3. Load the IPHAS utility by running `processIPHAS.py` or if you have aliased it `iphas`.

    rashley$ iphas
    Initialising an empty IPHAS data class
    iphas> 

4. You can check the versions of Python and the various libraries you have installed locally by typing `versions`. Note: For all commands in this utility, you can type a shorter version of the command provided that it is non-ambiguous. So, in this case for example, typing `ver` will also work. 

5. You can see a list of currently available commands by typing `help`.  More detailed help can be found by typing `help [command]` 

