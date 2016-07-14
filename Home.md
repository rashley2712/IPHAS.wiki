#Welcome to the IPHAS wiki!

Here you will find instructions on how to install and use the IPHAS image processing utility that was designed to find Ha nebulosities for use in determining pointing for the WEAVE camera. 

You can find the most recent presentation discussing the aims and the status of the project by visiting [WEAVE-IPHAS project status](http://tinyurl.com/weaveiphas). 

#About the utility

The utility package on this GitHub page is a small command-line utility that allows you to load individual CCD images from the IPHAS catalogue, perform some processing on them and then dump the results to disk. It is written in Python 2.7 (it does *not* work in Python 3 yet).  

#Installation

In order to install the utility, just clone the GitHub repository locally. 

    git clone https://github.com/rashley2712/IPHAS

You will also need to ensure that the executable Python script `processIPHAS.py` is in the $PATH somewhere. What I usually do is create a symbolic link to this file from a directory that is already in the $PATH, for example `ln -s /home/[username]/code/IPHAS/processIPHAS.py /home/[username]/bin/iphas`. This means I can start the utility by typing `iphas` from the shell.

When you run the IPHAS utility you should get a prompt ready to take the first command: 

    $ iphas
    Initialising an empty IPHAS data class
    iphas> 
 

## Dependencies

The IPHAS utility uses several 

