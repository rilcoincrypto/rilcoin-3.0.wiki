# How do I mine Rilcoin on Linux? 


Use the following instructions to mine a block on Ubuntu Server 18.04.

### 1) Update your Ubuntu machine.

sudo apt-get update 

sudo apt-get upgrade

### 2) Install the required dependencies.

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev libboost-all-dev libboost-program-options-dev
sudo apt-get install libminiupnpc-dev libzmq3-dev libprotobuf-dev protobuf-compiler unzip software-properties-common

### 3) For Ubuntu 12.04 and later or Debian 7 and later libboost-all-dev has to be installed:

sudo apt-get install libboost-all-dev

### 4) Install Berkeley DB.

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev

### 5) Download the daemon and tools from Github

wget "https://github.com/rilcoincrypto/rilcoin-3.0/releases/download/v3.0.0.0/rilcoin-daemon-linux.tar.gz" -O rilcoin-daemon-linux.tar.gz

wget "https://github.com/rilcoincrypto/rilcoin-3.0/releases/download/v3.0.0.0/rilcoin-qt-linux.tar.gz" -O rilcoin-qt-linux.tar.gz

### 6) Extract the tar files.

tar -xzvf rilcoin-daemon-linux.tar.gz

tar -xzvf rilcoin-qt-linux.tar.gz

### 7) Install the daemon and tools.

sudo mv rilcoind rilcoin-cli rilcoin-tx /usr/bin/

### 8) Create the config file.

mkdir $HOME/.rilcoin

nano $HOME/.rilcoin/rilcoin.conf

### 9) Paste the following lines in rilcoin.conf.

rpcuser=rpc_rilcoin

rpcpassword=69c863e3356d3dae95df454a1  (you can change this password)

rpcallowip=127.0.0.1

listen=1

server=1

txindex=1

daemon=1

### 10) Start the daemon.

rilcoind

### 11) Create a .sh file named mine.sh in the same folder where you extracted example-cli with the following content.

#!/bin/bash

SCRIPT_PATH=`pwd`;

cd $SCRIPT_PATH

echo Press [CTRL+C] to stop mining.

while :

do

./rilcoin-cli generate 1

done

### 12) Save the file mine.sh.

### 13) Make the file executable.

chmod +x mine.sh

### 14) Execute mine.sh to start mining your first block.

./mine.sh

It will take about +/- 30 minutes to mine your first block, depending on your computer hardware.

## Enjoy!!!!!!

### Thank you for supporting Rilcoin

![](https://rilcoin.org/images/svg/tur.svg)