# Installation
Run a simple ubuntu container with every VOIP port exposed : 0.0.0.0:2727->2727/udp, 0.0.0.0:2727->2727/tcp, 0.0.0.0:4569->4569/tcp, 0.0.0.0:4569->4569/udp, 0.0.0.0:4573->4573/tcp, 0.0.0.0:4573->4573/udp, 0.0.0.0:5036->5036/tcp, 0.0.0.0:5036->5036/udp, 0.0.0.0:5060->5060/tcp, 0.0.0.0:5060->5060/udp, 10000-20000/tcp, 10000-20000/udp

To install Asterisk, you just need to pull the asterisk repository [here](https://github.com/asterisk/asterisk), and `make` the files.

Then modify the configuration files for your liking. Check the github for our configuration files.

# Dial Plan

    11 (Workers phone) - Can call everyone except the director and can be called by everyone
    22 (Secretary) - Can call and be called by everyone
    11 - Can call everyone except the director and can be called by everyone
    33xx (Accounting) - Can call everyone except the director and can be called by everyone
    33 - Call the first accountant available
    44xx (Commercials) - Can call everyone except the director and can be called by everyone
    55 (Director) - Can call anyone in the company but can only be called by the secretary
