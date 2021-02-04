Welcome to the Dollar wiki!

This version is compatible with Linux ubuntu server 18.04.

Use the following instructions to start a daemon and GUI wallet for Ubuntu Server 18.04.

Update your Ubuntu machine.

`sudo apt-get update`

`sudo apt-get upgrade`

Install the required dependencies.

`sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 curl libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev libboost-all-dev libboost-program-options-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev unzip doxygen cmake libgmp3-dev`

Install Berkeley DB.

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

Install BLS signatures.

`cd ~/`

`wget https://github.com/codablock/bls-signatures/archive/v20181101.zip`

`unzip v20181101.zip`

`cd bls-signatures-20181101`

`cmake .`

`sudo make install`

Unzip the file "dollar-1.0.0-linux64-setup.zip"

In your terminal please issue the following commands:

`mv dollar-cli dollar-tx dollard /usr/bin/`

To start the daemon, copy/paste this command in your terminal:

`/usr/bin/dollard`

To start your Gui-Wallet, from your terminal copy/paste:

`./dollar-qt`

Please allow some time to synchronize.