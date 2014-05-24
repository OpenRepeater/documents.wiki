Install SVX Link

* sudo apt-get update
* sudo apt-get install g++ make libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl8.5-dev libgcrypt11-dev libspeex-dev libasound2-dev alsa-utils vorbis-tools

* mkdir ~/downloads/
* cd downloads
* wget http://sourceforge.net/projects/svxlink/files/svxlink/13.12/svxlink-13.12.tar.gz
* tar xvzf svxlink-13.12.tar.gz
* cd svxlink-13.12

* sudo make
* sudo make install
* (Delete svxlink-13.12.tar.gz for Downloads?)

* cd ~/downloads/
* wget http://sourceforge.net/projects/svxlink/files/sounds/13.12/svxlink-sounds-en_US-heather-16k-13.12.tar.bz2
* cd /usr/share/svxlink/sounds
* sudo tar -xvjpf ~/downloads/svxlink-sounds-en_US-heather-16k-13.12.tar.bz2
* sudo ln -s en_US-heather-16k en_US
* rm ~/downloads/svxlink-sounds-en_US-heather-16k-13.12.tar.bz2

