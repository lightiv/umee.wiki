![SkyNet | Validators](https://github.com/umee-network/umee/blob/main/assets/umee-logo.png)

[We have harden our Linux installation and now we can begin with our installation](https://github.com/lightiv/umee/wiki/Ubuntu-Linux-Install-Guide,-A-Sound-Foundation)  

### NOTE: While this guide may be long, it allows the beginner to run their first Full/Sentry/Validator node.  The information contained is for all levels.

### CAUTION:

Not ensuring the following caused my validator and sentry to fail during mainnet 1.  This was generally an unknown issue at the time but I was the unlucky one to run into it.  Thanks to "Simo | AC" the issue was correctly identified.  I recommend Intel Cascade Lake (2019) generation of processor or newer.  

I am using Google Cloud N2 Compute Instance.

### First lets see that we have the needed instruction set:

Check Instruction Set:

```cat /proc/cpuinfo | grep flags```

Should have ```rdseed``` cpu instruction set listed

***

### Firewall Ports:

Outbound:

     Any  

Inbound (Sentry):  

     SSH (22 or custom port) from your personal IP only  
     P2P (26656) from Anywhere  
     RPC (26657) from Anywhere  

Inbound (Validator):  

     SSH (22 or custom port) from your personal IP only  
     P2P (26656) from Sentry01
     P2P (26656) from Sentry02
     P2P (26656) from Sentry03
     RPC (26657) from <MONITORING_NODE_IP>
***

### Next we are going to configure our ```.profile``` or ```~/.bash_profile``` and ```~/.bashrc``` files.

Note that ```.profile/.bash_profile``` should be called when you logon to a Linux session.  ```.bashrc``` will be called from ```.profile/.bash_profile```  This include when your start Umee as a service.

Insert the following lines at the bottom of your ```.bashrc``` file:

To open/create the file:  

```nano ~/.bashrc```

```
ulimit -n 65535

# GoLang
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export GO111MODULE=on
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin

# export PATH="$PATH:/usr/local/go/bin:$HOME/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:~/bin:/home/lightiv/.local/bin:/home/lightiv/.hermes/bin:$GOROOT:$GOPATH:$GOBIN:$PATH"

source ~/.profile
```

To save the file:
```
CTRL+o and ENTER
CTRL+x
```

***
#### We are going to use the binaries and as such, we do not need ‘go’ for the godownloader method of downloading and installing them.  Nor do we need to build from source.

#### Note that `go` may be needed for future upgrades so I am providing it here as an **optional** step:

Install Go

Download the latest version of go for you installation.

https://golang.org/dl/  
```
sudo rm -rf /usr/local/go && cd ~/ && sudo wget https://golang.org/dl/go1.17.8.linux-amd64.tar.gz && sudo tar -C /usr/local -xvf go1.17.8.linux-amd64.tar.gz && sudo chown -R $USER:$USER /usr/local/go && rm -f go1.17.8.linux-amd64.tar.gz  
```
***
### Now for what we came here for!

##### Install the Umee Binaries 

INSTALL TO. ‘/usr/bin’ WITH:  

Download the binaries  

```wget https://github.com/umee-network/umee/releases/download/v0.8.5/umeed-v0.8.5-linux-amd64.tar.gz```  

Install:  

```
cd ~/  
sudo tar -C /usr/bin -xvf umeed-v0.8.5-linux-amd64.tar.gz  
rm ~/umeed-v0.8.5-linux-amd64.tar.gz  
```

Configure some extra client settings:

***

#### Now you have the option to install a Sentry or Validator node.  Review the following important note regarding the ```config.toml``` configuration and edit it appropriately based on which you are installing.  You will apply these setting after to initialize your node later:

### Note: 

Install your Sentry/Validator on an enterprise class server.  I am using Google Cloud for my Validator and one of my 3 Sentries.

### Config.toml notes:

This tells the node whether to gossip via "peer-exchange reactor" your validator's node address:

For a Validator:  

        pex = false                   # This will keep your validator private  
        max_open_connections = 3      # These are for you Sentries only  

For a Sentry:     

        pex = true                     # We want to share these to make the network resilient and connections available  
        max_open_connections = 20      # These connections are for other nodes and 3rd parties such as Exchanges and Wallet providers
        private_peer_ids = <TENDERMINT_NODE_ID_OF_YOUR_VALIDATOR>  # Prevents your Validator node address from being gossiped by the Sentry
        laddr = "tcp://0.0.0.0:26667"  #Note we have to change the default 26657 to 26667 for NGINX rate control (DDoS protection) config coming later. 
        persistent_peers = <PEERS_PROVIDED_BY_UMEE_AND_YOUR_VALIDATORS_AND_SENTRIES> # You will open connections to the servers in this list

For Both:  

        unconditional_peer_ids = "<YOUR_VALIDATORS_AND_SENTRIES>"  # NOTE: These are the **Tendermint Node IDs and not IP address** - Always accept connections  
        prometheus = true                  # Allow monitoring metrics via Prometheus
        prometheus_listen_addr = ":26660"  # Uncomment this to set the listening port for prometheus
        max_open_connections = 20          # These are for public connections


### app.toml notes:

For a Sentry:     

        snapshot-interval = 1500           # Must be a multiple of pruning-keep-every. 
        snapshot-keep-recent = 2           # number of recent snapshots to keep and serve

For a Both:     

To prevent spam transactions edit the following entry:

```minimum-gas-prices = "0.0001uumee"```

***
### SENTRY NODE INSTALL - VALIDATOR INSTALLATION IF AFTER THIS SECTION

#### Initialize the blockchain:

```
cd ~/
umeed init <GIVE_YOUR_SENTRY_A_NAME> --chain-id umee-1
```

The above command will create the necessary configurations under ~/.umee with the below structure:  

├── config  
│ ├── app.toml  
│ ├── config.toml  
│ ├── genesis.json  
│ ├── node_key.json  
│ └── priv_validator_key.json  
└── data  
└── priv_validator_state.json  

### Configues NGINX Rate Control for DDoS protection only on our Sentries and not the Validator because the Validator only talks to our Sentries  

### THIS IS OPTIONAL!

Install nginx web server:

```sudo apt-get install nginx```

Backup the original nginx.conf:

```sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_original```

Open the nginx configuration file:  

```sudo nano /etc/nginx/nginx.conf```

Replace the contents of /etc/nginx/nginx.conf with the following:  

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 768;
        # multi_accept on;
}

http {

        # Rate Limiting - Protection from DDoS

        limit_req_zone $binary_remote_addr zone=req_zone:10m rate=5r/s;

        upstream rpc_nodes {
          least_conn;
          server 127.0.0.1:26667;
        }

        map $http_upgrade $connection_upgrade {
          default upgrade;
          '' close;
        }

        server {
          listen 26657;
          location / {

            limit_req zone=req_zone burst=20 nodelay;

            proxy_pass http://rpc_nodes;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host:26657;
          }
        }


        ##
        # Basic Settings
        ##

        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 65;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # SSL Settings
        ##

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;

        ##
        # Logging Settings
        ##

        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        ##
        # Gzip Settings
        ##

        gzip on;

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}

#mail {
#       # See sample authentication script at:
#       # http://wiki.nginx.org/ImapAuthenticateWithApachePhpScript
#
#       # auth_http localhost/auth.php;
#       # pop3_capabilities "TOP" "USER";
#       # imap_capabilities "IMAP4rev1" "UIDPLUS";
#
#       server {
#               listen     localhost:110;
#               protocol   pop3;
#               proxy      on;
#       }
#
#       server {
#               listen     localhost:143;
#               protocol   imap;
#               proxy      on;
#       }
#}
```
Save the ngnix.conf file:  
```
CTRL+o and ENTER
CTRL+x
```  

Confirm there are no errors in the file  

```sudo nginx -t```  

Restart nginx:  

```sudo systemctl restart ngnix```

This concludes the Sentry configuration. 

## We will start our node later!

***

### VALIDATOR NODE INSTALL - SENTRY INSTALLATION IS ABOVE THIS SECTION  

#### Create a key for validating

We are going for most secure so we are using a **Ledger Nano S or X** is fine.

**Note:** When using the Ledger to create your keys and validator, you will run all the commands from your personal PC.  Once created you will copy you priv_validator_key.json to your validator server in the cloud.  **YOU NEVER START THE VALIDATOR ON YOUR PERSONAL PC!!!!** This will keep you from double signing!!!!

Install your Ledger as instructed by the Ledger team to your PC.  Install the Cosmos app to your Ledger device using Ledger Live.  If you are Linux, just install the Ledger there.  I use Oracle VirtualBox on my Windows PC to mange this.

**Important:** For the Ledger key there will be no mnemonic or keyring passphrase.  This is all handled on the Ledger. You will need to have the Ledger connected and opened to the Cosmos App to execute transactions from your personal PC.  

Lets create our first key.  Note that I had already created and Umee address with my Ledger and running the following command grabbed it.  

```uumee keys add <GIVE_YOUR_KEY_A_NAME> --ledger```

### Create our Validator 

#### Your RPC node should be fully synced before proceeding with this command!

The command should look like this but I kept getting an error so I just ran ```ummed tendermint show-validator``` and replaced the ```$(umeed tendermint show-validator)``` with the actual key.  See the 'or' below:

```
umeed tx staking create-validator --amount=1000000uakt --pubkey=$(akash tendermint show-validator) --moniker="<GIVE_YOUR_VALIDATOR_A_NAME>" --chain-id=akashnet-1 --commission-rate="0.10" --commission-max-rate="0.20" --commission-max-change-rate="0.01" --min-self-delegation="1" --fees 5000uakt --ledger --from=<KEY_NAME_YOU_GAVE_ABOVE> --node <THIS_URL_NEEDS_POINT_TO_AN_ACCESSIBLE_RPC_NODE>
```  
or  
```
umeed tx staking create-validator --amount=1000000uakt --pubkey=akashvalconspub1<ADDRESS> --moniker="<GIVE_YOUR_VALIDATOR_A_NAME>" --chain-id=akashnet-1 --commission-rate="0.10" --commission-max-rate="0.20" --commission-max-change-rate="0.01" --min-self-delegation="1" --fees 5000uakt --ledger --from=<KEY_NAME_YOU_GAVE_ABOVE> --node http://umee-rpc-addr:26657/
```

The above should have been successful.  If not, reach out to me on Telegram, [@SkyNet_Validators](https://t.me/SkyNet_Validators) and or on our Umee Discord channel, ```#validators-mainnet```  

### Edit our Validator to personalized it

```
umeed tx staking edit-validator --identity=<KEYBASE_ID> --details "<YOUR_PERSONALIZED_MESSAGE>" --security-contact "<EMAIL_ADDRESS" --website "<WEBSITE>" --fees 5000uakt --ledger --indent --moniker <GIVE_YOUR_VALIDATOR_A_NAME> --from <KEY_NAME_YOU_GAVE_ABOVE> --chain-id akashnet-2 --node http://umee-rpc-addr:26657/
```

If you want an image for your validator, create an account at https://keybase.io and add a profile picture.  Then add it to the above command ```'--identity='```.  It might take a little bit of time to show in the explorer.

***

### Start Your Node

Our preferred method is to use a service to start the node

Fetch akash location path and use it for 'WorkingDirectory' & 'ExecStart' in the next step

```which akash```

The above command will output the following:

```/usr/bin/akash```

Make akash a system service

```sudo nano /lib/systemd/system/akash.service```

Paste the following into the above akash.service files:  

```
[Unit]
Description=Umee Daemon
After=network-online.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
User=<LOGON_USER_NAME>
TimeoutStopSec=90s
LimitNOFILE= 65530
WorkingDirectory=/usr/bin
ExecStart=/usr/bin/umee start

[Install]
WantedBy=multi-user.target  
```

Enable and start the system service using:  
```
sudo systemctl enable umee.service
sudo systemctl start umee.service
```

***

With the above configuration you now have a first class validator setup that adheres to Cosmos/Tendermint validator best practices, Ledger Nano secured keys, and NGINIX Rate Control DDoS protection.  Here is SkyNet | Validators network diagram here:

<a href="http://skynet.paullovette.com/wp-content/uploads/2021/03/SkyNet-Asgard-Network-Diagram-Redacted-02-26-21.pdf" target="_blank"> SkyNet | Validators Network Diagram</a>

### Setup Umee Gravity Bridge:

[GO -> Umee Gravity Bridge Installation Guide.](https://github.com/lightiv/umee/wiki/Umee-Gravity-Bridge-Setup)