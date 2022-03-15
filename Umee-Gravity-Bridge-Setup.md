![SkyNet | Validators](https://github.com/umee-network/umee/blob/main/assets/umee-logo.png)

Umee Validators are required to run a critical component of the Gravity Bridge known as an Orchestrator/Peggo.

The orchestrator requires the following components in order to run successfully:

* Umee gRPC instance
* Ethereum RPC instance
* Signing key on the Umee chain with funds to relay transactions to Umee
* Signing key on the Ethereum chain with funds to relay transactions to Ethereum

### Download and Install Orchestrator/PEGGO

Execute each of the following lines one at a time

```
PEGGO_VERSION=v0.2.6
wget https://github.com/umee-network/peggo/releases/download/$PEGGO_VERSION/peggo-$PEGGO_VERSION-linux-amd64.tar.gz
tar xvf peggo-$PEGGO_VERSION-linux-amd64.tar.gz && cd peggo-$PEGGO_VERSION-linux-amd64 && rm LICENSE README.md
chmod +x ./peggo
mv ./peggo /usr/local/bin
```
#### verify installation
```
peggo version
```
#### It should return something like the following:
```
version: 0.2.6
commit: $(COMMIT)=6076581be0a873a080723f93657fe245b9a94884
sdk: ""
go: go1.17.7 linux/amd64
```
#### Create Needed Keys

#### Create a new Umee to use as you Orchestrator Key
```
umeed keys add <ORCHESTRATOR-KEY>
```
Remember to save the mnemonic for this key.  Also, you need to send uumee to it to pay for any tx fees for relaying

#### Create a new Ethereum key:

Use any wallet, such as Metamask Brave/Chrome Extension, to create an ETH address.  Then send ETH to the address to pay for any tx fees

#### Now we send the following command to register our PEGGO and ETH address

To send the following transaction, your node must be synced with the umee-1 network

```
# umeed tx gravity set-orchestrator-address [validator-address] [orchestrator-address] [ethereum-address] [flags]

umeed tx gravity set-orchestrator-address VALIDATOR_OPERATOR_ADDRESS ORCHESTRATOR_ADDRESS ETHEREUM_ADDRESS --chain-id="umee-1" --from=<key-name>
```

### Install Geth Lite Client
```
Steps Here!
```
Allow Geth to sync

### Create A Free Alchemy.com Account

Go to www.alchemy.com and create a free account.  It will give you WebSocket URL (Endpoint) that you will use next (ALCHEMY_ENDPOINT).

### Set Variables so we can create our PEGGO/Orchestrator Service
```
PEGGO_ETH_PK="<ETHEREUM_ADDRESS_PRIVATE_KEY>"
ETH_RPC="<YOUR_ETH_NODE_ADDRESS>"
BRIDGE_ADDR="0xb564ac229e9d6040a9f1298b7211b9e79ee05a2c"
START_HEIGHT="14211966"
ORCHESTRATOR_WALLET_NAME="<ORCHESTRATOR_ADDRESS_WALLET_NAME>"
ORCHESTRATOR_WALLET_PASSWORD="<ORCHESTRATOR_ADDRESS_WALLET_PASSWORD>"
ALCHEMY_ENDPOINT="<YOUR_WSS_ALCHEMY_ENDPOINT>"
```

### Create the PEGGOD service
This will automatically start your PEGGO/ORCHESTRATOR service.

```
$ echo "[Unit]
Description=Peggo Service
After=network.target

[Service]
User=$USER
Type=simple
ExecStart=/usr/local/bin/peggo orchestrator $BRIDGE_ADDR \
  --bridge-start-height=\"$START_HEIGHT\" \
  --eth-rpc=\"$ETH_RPC\" \
  --relay-batches=true \
  --relay-valsets=false \
  --cosmos-chain-id=umee-1 \
  --cosmos-keyring-dir=\"$HOME/.umee\" \
  --cosmos-from=\"$ORCHESTRATOR_WALLET_NAME\" \
  --cosmos-from-passphrase=\"$ORCHESTRATOR_WALLET_PASSWORD\" \
  --eth-alchemy-ws=\"$ALCHEMY_ENDPOINT\" \
  --cosmos-keyring=\"os\" \
  --log-level debug \
  --log-format text
Environment=\"PEGGO_ETH_PK=$PEGGO_ETH_PK\"
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target" > $HOME/peggod.service
$ sudo mv $HOME/peggod.service /etc/systemd/system
```

Now enable the PEGGOD service to start no Linux startup

```
sudo systemctl daemon-reload
sudo systemctl enable peggod
sudo systemctl restart peggod
```

You can check the status by running:
```
sudo jounalctl -fu peggod
```


