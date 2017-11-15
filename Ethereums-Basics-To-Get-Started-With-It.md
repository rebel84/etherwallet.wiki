

Live Chain

In this assignment you will download MIST and Go-Ethereum. To access the full blockchain MIST must first download it. This is a taunting and time consuming task. It also needs extensive disk space - currently around 20 GiB of data.

Download the wallet here:

https://github.com/ethereum/mist/releases

Make sure you have enough free disk space and enough bandwidth available. Try to download the blockchain during the night.

Private Chain

If you only want to develop DApps and you are going to deploy the DApps later on - eventually with Jaxx (another wallet), you can also make use of a private network.

To run a private network download the go-ethereum client:

https://github.com/ethereum/go-ethereum/releases

Also download the json-file for the genesis block here:

https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options

Make sure MIST is not running in the background.

Create a new directory and start geth with the parameters:

geth --datadir <some/location/where/to/create/chain> init genesis.json

At this point you are finished with the Assignment. In the next section you will learn more about Solidity and which tools are available