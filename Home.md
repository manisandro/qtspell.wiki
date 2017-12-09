Welcome to the qtspell wiki!

How to build
1. Download the source code
1. `$ mkdir build`
1. `$ cd build`
1. On Debian run:
`$ cmake ISO_CODES_PREFIX=/usr/share/xml/iso-codes/ ..`
Else:
`$ cmake`
1. `sudo make install`