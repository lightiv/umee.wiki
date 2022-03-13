![SkyNet | Validators](http://skynet.paullovette.com/wp-content/uploads/2021/03/SkyNet-Full-Logo-1500x500-Twitter-Cover.png)
[We have harden our Linux installation and now we can begin with our installation](https://github.com/lightiv/umee/wiki/Ubuntu-Linux-Install-Guide,-A-Sound-Foundation)  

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

Note that ```.profile/.bash_profile``` should be called when you logon to a Linux session.  ```.bashrc``` will be called from ```.profile/.bash_profile```  This include when your start Akash as a service.

Insert the following lines at the bottom of your ```.bashrc``` file:

To open/create the file:  

```nano ~/.bashrc```

```
ulimit -n 65530

# The following ```go``` statements are option for the optional ```golang``` install below
export GOPATH=/usr/local/go
export GOROOT=$GOPATH
export GOBIN=$GOPATH/bin

export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:~/bin:/home/<LOGON_USER_NAME>/.local/bin:/usr/local/go/:$GOROOT/bin:$GOPATH/bin:$GOBIN:$PATH"
```

To save the file:
```
CTRL+o and ENTER
CTRL+x
```