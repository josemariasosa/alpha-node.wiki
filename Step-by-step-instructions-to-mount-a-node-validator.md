# Near Stake Wars

Welcome to the step-by-step instructions to mount a Near node validator for the [**Stake Wars event**](https://near.org/stakewars/).

## 1. Set up a Virtual Machine

From all the alternatives in the market to host a server, I decided to use [Contabo](https://contabo.com/en/), a German 🇩🇪 Cloud VPS and Bare Metal server provider.

These are the current (2022-Jul-15) options for VPS:

![image](https://user-images.githubusercontent.com/39598219/179272887-8b060f86-e610-4a1d-8fe7-889110e7d02c.png)

I selected the most popular, CLOUD VPS M, and I paid for 3 months in advance a total of approximately: $50 USD. I'll list the specifications of my VM:

```
6 vCPU Cores
16 GB RAM
600 GB SSD
Ubuntu 20
```

## 2. Setting up a User

In order to login to a remote server for the first time I used `ssh`:

```sh
ssh root@your_server_ip_address
```

It is a good practice not to use the `root` user for all of the tasks in the server, so I created the `alpha` user following these steps:

```sh
adduser alpha
usermod -aG sudo alpha
```

Then I logged out, and logged back in using the `alpha` user.

```sh
ssh alpha@your_server_ip_address
```

All looks great now! For a full tutorial check [this article](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-20-04-quickstart).

Before moving forward, I recommend to update the user's `~/.bashrc` file to personalize the terminal. I like to see whenever I'm in a git repository the branch I'm in, to avoid pushing any undesirable changes.

![image](https://user-images.githubusercontent.com/39598219/179275077-71162d00-3044-451a-bd71-9b97df894788.png)

If you want to see my configurations check my [**bash profile**](https://github.com/josemariasosa/jomtools/blob/master/bash/template/bash_profile_with_git.sh).

## 3. Installing dependencies

For based Debian OS like Ubuntu, update the machine using:

```sh
sudo apt update && sudo apt upgrade -y
```

Then, install **Node JS** and the **Near CLI**.

```sh
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -  
sudo apt install build-essential nodejs
PATH="$PATH"

sudo npm install -g near-cli
```

Check that everything was correctly installed checking the versions of the programs.

```sh
node -v

npm -v

near --version
```

Since the `alpha` user will always work with the **Shardnet** environment, it is a good idea to store the variable in the `~/.bashrc` file. To to that, run the following command:

```sh
echo 'export NEAR_ENV=shardnet' >> ~/.bashrc
```

Let's move on with the dependencies. We'll need to install some developer tools, and python3.

```sh
sudo apt install -y git binutils-dev libcurl4-openssl-dev zlib1g-dev libdw-dev libiberty-dev cmake gcc g++ python docker.io protobuf-compiler libssl-dev pkg-config clang llvm cargo

sudo apt install python3-pip

USER_BASE_BIN=$(python3 -m site --user-base)/bin
export PATH="$USER_BASE_BIN:$PATH"

sudo apt install clang build-essential make
```

Finally, we'll need **Rust** to compile the Near Node.

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## 4. Build and run the Near Node

Clone the [**neardcore** repository](https://github.com/near/nearcore).

```sh
git clone https://github.com/near/nearcore
cd nearcore
git fetch
```

Make sure you're in the `master` branch, and pull the latest changes.

```sh
git checkout master

git pull origin master
```

Compile the **neard** binary:

```sh
cargo build -p neard --release --features shardnet
```

The binary path is `target/release/neard`.

Download the genesis and update the config file:

```sh
./target/release/neard --home ~/.near init --chain-id shardnet --download-genesis

rm ~/.near/config.json
wget -O ~/.near/config.json https://s3-us-west-1.amazonaws.com/build.nearprotocol.com/nearcore-deploy/shardnet/config.json
```

To avoid syncing all the blockchain from the very beginning you could bootstrap your node from a snapshot.

```sh
sudo apt-get install awscli -y

cd ~/.near
aws s3 --no-sign-request cp s3://build.openshards.io/stakewars/shardnet/data.tar.gz .  
tar -xzvf data.tar.gz
```

Run the node:

```sh
cd nearcore
./target/release/neard --home ~/.near run
```

Even if you used the snapshot, the syncing process could take a while. This means you'll need to keep the ssh connection open. To allow you to close the connection, use the `screen` that allows us to resume the sessions. Check this [article](https://linuxize.com/post/how-to-use-linux-screen/) for more info.

## 5. Create a Wallet and the validators file

Follow the process to create a new wallet, and don't forget to securely store you mnemonic words.

Link to the **Shardnet** wallet: [https://wallet.shardnet.near.org/](https://wallet.shardnet.near.org/).

Check the `validator_key.json`. Run the following command:

```sh
cat ~/.near/validator_key.json
```

Note: If a validator_key.json is not present, follow these steps to create one

```sh
near generate-key <pool_id>
```

Copy the file generated to shardnet folder: Make sure to replace <pool_id> by your accountId

```sh
cp ~/.near-credentials/shardnet/YOUR_WALLET.json ~/.near/validator_key.json
```

Edit “account_id” => xx.factory.shardnet.near, where xx is your PoolName.

Change `private_key` to `secret_key`.

**Note**: The account_id must match the staking pool contract name or you will not be able to sign blocks.

File content must be in the following pattern:

```py
{
  "account_id": "xx.factory.shardnet.near",
  "public_key": "ed25519:HeaBJ3xLgvZacQWmEctTeUqyfSU4SDEnEwckWxd92W2G",
  "secret_key": "ed25519:****"
}
```

## 6. Keep the Node Running

### 6.1 Using the NEARd Daemon Service

First, make sure the process is not running in your server. Then, submit the new service creating a new file in `systemd`.

```sh
sudo vi /etc/systemd/system/neard.service
```

Paste the following text. Then, to save and exit of `vi` type `:wq`. **Don't forget to change `alpha` for your own user.**

```
[Unit]
Description=NEARd Daemon Service

[Service]
Type=simple
User=alpha
#Group=near
WorkingDirectory=/home/alpha/.near
ExecStart=/home/alpha/nearcore/target/release/neard run
Restart=on-failure
RestartSec=30
KillSignal=SIGINT
TimeoutStopSec=45
KillMode=mixed

[Install]
WantedBy=multi-user.target
```

Run the following commands to enable/disable and to start/stop the service. You could also view the status of the service:

```sh
sudo systemctl enable neard
sudo systemctl disable neard

sudo systemctl start neard
sudo systemctl stop neard
sudo systemctl reload neard

sudo systemctl status neard
```

### 6.2 Open the Service Logs

To watch the logs run the command:

```sh
sudo journalctl -n 100 -f -u neard
```

Make log output in pretty print using the `ccze` program:

```sh
sudo apt install ccze

sudo journalctl -n 100 -f -u neard | ccze -A
```

### 6.3 Confirm that your Node is Properly Running

First, request the `sync_info` of your service.

```sh
sudo apt install curl jq

curl -s http://127.0.0.1:3030/status | jq .sync_info
```

Then, make sure that your node is listening to other nodes using the correct ports: `3030` and `24567`.

```sh
sudo lsof -i -P -n | grep LISTEN

# neard     310414           alpha   61u  IPv4 2695352      0t0  TCP *:3030 (LISTEN)
# neard     310414           alpha   62u  IPv4 2694550      0t0  TCP *:24567 (LISTEN)
```

## 7. Deploying the Staking Pool Contract

A Staking Pool Contract is being created through a call to a factory contract. Visit the core-contracts if you want to check the [**staking pool factory contract**](https://github.com/near/core-contracts/tree/master/staking-pool-factory). To deploy your contract run:

```sh
near call factory.shardnet.near create_staking_pool '{"staking_pool_id": "alpha-centauri", "owner_id": "alpha-centauri.shardnet.near", "stake_public_key": "ed25519:CfTtsjwPpPnv6D25qFNfycXq1JmdQVnHqJDSUa9QmDkS", "reward_fee_fraction": {"numerator": 5, "denominator": 100}, "code_hash":"DD428g9eqLL8fWUxv8QSpVFzyHi1Qd16P8ephYCTmMSZ"}' --accountId=alpha-centauri.shardnet.near --amount=30 --gas=300000000000000
```

Once that command runs successfully, you'll have a contract deployed in the address: `alpha-centauri.factory.shardnet.near`. To deposit and stake funds run:

```sh
near call alpha-centauri.factory.shardnet.near deposit_and_stake --amount 1900 --accountId alpha-centauri.shardnet.near --gas=300000000000000
```

The amount is in NEAR. To get all the functions you can call on your staking pool contract, review the [**core-contract documentation**](https://github.com/near/core-contracts/tree/master/staking-pool).

## 8. Managing the PING Command

You need to run the following command, at least 1 time every epoch.

```sh
near call alpha-centauri.factory.shardnet.near ping '{}' --accountId alpha-centauri.shardnet.nea --gas=300000000000000
```






