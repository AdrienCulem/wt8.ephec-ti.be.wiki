# Installation

To install Asterisk, you just need to pull the asterisk repository [here](https://github.com/asterisk/asterisk), and `make` the files.

Then modify the configuration files for your liking. Check the github for our configuration files.

# Dial Plan : 

    11 (Workers phone) - Can call everyone except the director and can be called by everyone
    22 (Secretary) - Can call and be called by everyone
    11 - Can call everyone except the director and can be called by everyone
    33xx (Accounting) - Can call everyone except the director and can be called by everyone
    33 - Call the first accountant available
    44xx (Commercials) - Can call everyone except the director and can be called by everyone
    55 (Director) - Can call anyone in the company but can only be called by the secretary
