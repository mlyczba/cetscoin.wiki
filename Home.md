# Welcome to the CETScoin wiki!

This is an experimental coin, created as a branch from [Cryptonote project](https://github.com/cryptonotefoundation/cryptonote). Use it to play around with cryptocurrencies and blockchains. It uses the same technology as Monero and Bytecoin.

Check the [Readme file](https://github.com/mlyczba/cetscoin/blob/master/README.md) on the project page for how to compile CETScoin.

[Download precompiled wallets](https://drive.google.com/drive/folders/1f71zMN2v6Wzp4oIGrXR7S4tZDQ9I2y_0)

The downloads link include:

Windows (64-bit)

OSX El Capitan (10.11.x) - Needs Boost library 1.66

OSX Yosemite (10.10.x) - Needs Boost library 1.66

Ubuntu 16.04 (32-bit) - You need Boost library 1.58

Ubuntu 16.04 (64-bit) - You need Boost library 1.58

Ubuntu 14.04 (64-bit) - You need Boost library 1.55


### On Ubuntu and OSX you will need to preinstall Boost library.

**Ubuntu**:
Install Boost version 1.55 (on Ubuntu 14.04)
```
apt-get install libboost1.55-all-dev 
```

Install Boost version 1.58 (on Ubuntu 16.04)
```
apt-get install libboost1.58-all-dev 
```

**OSX**

Install Boost (at the time of writing) version 1.66
```
brew install brew
```
If version 1.66 is not your default, then find the 1.66 version by typing `brew search boost` and then locating the correct version. eg. `brew install boost@1.66`

## Staring the wallet

To start the wallet you will first need to run CETScoin Daemon inside a terminal window. This will start to sync the blockchain.
On OSX and Ubuntu start with `./cetscoind`. On Windows just execute the `cetscoind.exe`

After you can start `simplewallet`. This will let you create a new wallet (G) or open an existing one (O).

When you choose to (G)enerate a new wallet type the filename. E.g. `mywallet.bin` 
You can protect it with password. If you don't want that just press [enter]. 2 files will be created inside the same folder. `mywallet.bin.wallet` and `mywallet.bin.address`. Backup both files! 

Show your wallet address with this command: `address`.

In you want to transfer 8.32 CETS to another wallet just type:
```
transfer 1 cxpFHFRE7wbibRbPtWng4jQVZ6APgNLkdGHjQ6yefBiePRVMKGxC8yKZfQfVDNp4JEhSQdkyeDr8H2shoJZ9Wnv92KwpW9e3x 8.32
```

Check your balance with: `balance` command.

You can also mine your own CETS inside the wallet just by typing this command:
```
start_mining
```

Staring daemon on Linux within a bash terminal session:
```
nohup ./cetscoind &
```