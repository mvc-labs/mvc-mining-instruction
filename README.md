# MVC MINING INSTRUCTION

 * Token Symbol : SPACE
 * Smallest Unit : SAT
 * Total Supply : 21,000,000 SPACEs
 * POW Proportion : 35% (aka 7,350,000 SPACEs)
 * Initial Reward : 25 SPACEs per block
 * Block Interval Time : 10 minites
 * Halving Period : 147,000 blocks(about 1000 days)
 * Mining Algorithm : SHA-256
 * Decimals : 8

# Mandatory upgrade: MVC node v0.3.0 before block 203,000

A new transaction version rule activates on mainnet at block **203,000**. Every
mining node must run **v0.3.0** before that block; older nodes cannot be used for
mining after it. Upgrade steps are in [2.1 Node upgrade](#21-node-upgrade) below,
and the full release notes are on the
[v0.3.0 release page](https://github.com/mvc-labs/microvisionchain/releases/tag/v0.3.0).

# 1. Mining without running a node

You can use mvcpool.com to mine mvc directly without running a node.

Before you use mvcpool.com, make sure you have read how mvcpool works, the following link explain how mvcpool calculate rewards and distribution methods.

https://github.com/mvc-labs/mvcpool-manual



## Steps
Register pool account

Mainnet: https://mvcpool.com/

Mainnet: https://console.mvcpool.com/

Testnet: https://console-testnet.mvcpool.com/

Register and login your account first, keep your password safe.

Go to this page , you can see your stratum url and username. 

https://console.mvcpool.com/#/connect

Run asicminer(SHA256d)

replace the following stratum url and userName, password is same as userName.

Configure your stratum url and userName, then start mining

password is the same as userName

## NiceHash Example

![WX20230416-003036@2x](https://user-images.githubusercontent.com/41569443/232234599-56bddd7c-56c6-4e76-b826-1d83de5351d7.png)


In the nicehash marketplace, make sure you are selecting SHA256AsicBoost algorithm. Click add new pool if you haven't added your pool before. add following configs to your new pool(Replace USERNAME and PASSWORD by your own from https://console.mvcpool.com/#/connect):

![WX20230416-003327@2x](https://user-images.githubusercontent.com/41569443/232234653-92bbf2e9-00e4-4273-a532-1fb0016d52ba.png)

<img width="616" alt="image" src="https://user-images.githubusercontent.com/41569443/232234690-60421041-8f04-4995-9176-408599e9d0a9.png">

After the configuration, you can TEST Pool to make sure your config is correct.

then you can mine mvc from nicehash.

![image](https://user-images.githubusercontent.com/41569443/232234758-2b9251db-ee7e-4b52-ad83-3d0a41cfb620.png)

In the marketplace, select the mvcpool.com you just created, and config your order price, limit, amount then start mining.

![image](https://user-images.githubusercontent.com/41569443/232234789-241e70c1-dcc7-4691-9b83-da948b966834.png)

If nicehash is connected with correct credentials, you can see your hashrate in both nicehash and mvcpool.com.

<img width="528" alt="image" src="https://user-images.githubusercontent.com/41569443/232234819-0083bc55-166c-44d8-855a-0f74509a9a36.png">

Some times when your order price is lower than market price, your order will be paused due to lack of priority, you can rise your price or just wait for the price to go down.

The pool is using pplns, which means you only get rewarded when the pool actually found a block, this could take hours to days depending on the pool's total hash, but don't worry, the reward of your every share will always be calculated and sent, this can take some time.

If the block is found, you can see your reward in the payout page: https://mvcpool.com/#/payout, just wait it to be mature(takes 100 confirmation), and then you can withdraw your asset out of wallet. https://mvcpool.com/#/wallet

<img width="1266" alt="image" src="https://user-images.githubusercontent.com/41569443/232235029-8a06fc41-396d-41f6-9085-2d1d2ab12acb.png">



# 2. Mining on your own node
## Operating System Environment
    Ubuntu 20.04, 22.04 or 24.04 LTS (x86-64)
    Default ports: 9882  9883
It is highly recommended that you use the default ports and make sure that the ports is accessible!

## 2.1 Node upgrade
If you run an earlier version of the node, upgrade it to v0.3.0 as follows. The
existing data directory is used as is: no reindex and no resync.

* Download and verify v0.3.0:
```
wget https://github.com/mvc-labs/microvisionchain/releases/download/v0.3.0/microvisionchain-0.3.0-x86_64-linux.tar.gz
wget https://github.com/mvc-labs/microvisionchain/releases/download/v0.3.0/microvisionchain-0.3.0-x86_64-linux.tar.gz.sha256
sha256sum -c microvisionchain-0.3.0-x86_64-linux.tar.gz.sha256
```

* Stop the node and wait until the `mvcd` process has exited (`mvcd.log` ends with `Shutdown: done`). Never stop it with `kill -9`.
```
mvc-cli stop
```

* Back up the old binaries
```
cd /home/$USER/mvc
mv bin bin-backup
```

* Unpack v0.3.0 into the same directory
```
tar zxvf microvisionchain-0.3.0-x86_64-linux.tar.gz -C /home/$USER/mvc
```

* Check `mvc.conf` before starting:
  * remove `reindex=1` and `reindex-chainstate=1` if present (older install scripts added them; they make the node rebuild its index on every start);
  * the chain parameters are built in, so remove `chaininitparam`, `firstBlockReward`, `initialReward`, `subsidyHalvingInterval`, `firstBlockGenesisLockScript` and `genesisLockHeight`. If you keep them they must match the network exactly (`subsidyHalvingInterval=147000`), otherwise the node does not start;
  * do not set `stricttxversionheight`;
  * keep your current `txindex` setting: changing it requires a full reindex;
  * keep RPC on localhost (`rpcbind=127.0.0.1`, `rpcallowip=127.0.0.1`).

* Start the node with exactly the same command line you used before, so that it opens the same data directory. Earlier versions of this guide used `-data_dir=`, which the node ignores; such nodes keep their data in the default directory `~/.mvc`. If that is your case, keep the old command unchanged and do not add a new `-datadir`, otherwise the node starts syncing from scratch.
```
/home/$USER/mvc/bin/mvcd -conf=/home/$USER/mvc/mvc.conf <your previous options>
```

* Check the upgrade
```
mvc-cli getnetworkinfo | grep subversion
mvc-cli getblockchaininfo | grep -E '"(blocks|headers|stricttxversionheight)"'
```
You should see `/MicroVisionChain:0.3.0/` and `"stricttxversionheight": 203000`. Start mining once `blocks` equals `headers`; until then the node does not hand out mining work.

Until block 203,000 you can go back to the backed-up binaries in `bin-backup` with the same data directory.


## 2.2 Automatic deployment

This will automatically deploy the node and the mining program to your current path.

Run the following commands in your work path:

```
curl -fsSL https://github.com/mvc-labs/mvc-mining-instruction/raw/main/install.sh -o install.sh
```
```
sudo bash install.sh
```
if success， you will find 'cli' in your work path, in which you can run your node and start mining by run the corresponding script.
if it doesn't work, please try manual deployment.

## 2.3 Manual deployment
### STEP 1：Install dependencies 
Only needed for v0.2.0.0 and earlier. The v0.3.0 binaries are self-contained; skip this step for v0.3.0.

```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
```
```
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
```
```
sudo apt-get install libdb-dev
```
```
sudo apt-get install libdb++-dev
```
```
sudo apt-get install libczmq-dev
```


### STEP 2: Download the node binary, mining program, and node configuration file

---
### node

`latest version`:    

[v0.3.0](https://github.com/mvc-labs/microvisionchain/releases/download/v0.3.0/microvisionchain-0.3.0-x86_64-linux.tar.gz) ([sha256](https://github.com/mvc-labs/microvisionchain/releases/download/v0.3.0/microvisionchain-0.3.0-x86_64-linux.tar.gz.sha256))


`earlier version` (cannot be used for mining after block 203,000):   

[v0.2.0.0](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.2.0.0/mvc.tar.gz)

[v0.1.4.0](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.4.0/mvc.tar.gz)

[v0.1.3.1](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.3.1/mvc.tar.gz)

[v0.1.3.0](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.3.0/mvc.tar.gz)


[v0.1.2.0](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.2.0/mvc.tar.gz)


---
### mining program

[cpuminer](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.2.0.0/cpuminer.tar.gz)

---

### configuration file

[mvc.conf](https://github.com/mvc-labs/mvc-mining-instruction/raw/main/mvc.conf)(for v0.3.0)

[mvc.conf](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.2.0.0/mvc.conf)(for v0.2.0.0; its `subsidyHalvingInterval=131250` is wrong, the network value is 147000)

[mvc.conf](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.4.0/mvc.conf)(for v0.1.4.0)

[mvc.conf](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.3.0/mvc.conf)(for v0.1.3.0)

[mvc.conf](https://github.com/mvc-labs/mvc-mining-instruction/releases/download/v0.1.2.0/mvc.conf)(for v0.1.2.0)

### STEP3: Deploy the node and mining program
3.1 Unzip the node binary to user's directory
```
mkdir -p /home/$USER/mvc
tar zxvf microvisionchain-0.3.0-x86_64-linux.tar.gz -C /home/$USER/mvc
```
3.2 Unzip the mining program to user's directory
```
tar zxvf cpuminer.tar.gz -C /home/$USER/mine
```
3.3 Copy the configuration file to user's directory
```
cp mvc.conf /home/$USER/mvc
```
3.4 create the node data directory
```
mkdir -p  /home/$USER/node_data_dir
```
3.5 Modify the configuration file

find the following configuration items in mvc.conf and change them.
```
rpcuser=     (user name for the RPC accessing)
rpcpassword= (password for the RPC accessing)
```


### STEP 4: Start the node
```
/home/$USER/mvc/bin/mvcd -conf=/home/$USER/mvc/mvc.conf -datadir=/home/$USER/node_data_dir
```
You shall see  "MVC SERVER STARTING".


![Banner](https://github.com/mvc-labs/mvc-mining-instruction/blob/main/start-image.jpeg)

### STEP 5: Start mining

5.1  alias cli command
```
alias mvc-cli="/home/$USER/mvc/bin/mvc-cli -conf=/home/$USER/mvc/mvc.conf"
```
5.2  Create a new address for mining
```
mvc-cli getnewaddress "mine"
```
5.3  Start mining
```
/home/$USER/mine/minerd -a sha256d -o 127.0.0.1:9882 -O user:password --coinbase-addr=addr
```

user:password is same as the configuration in mvc.conf

coinbase-addr:the new address in step5.2 or your own address
