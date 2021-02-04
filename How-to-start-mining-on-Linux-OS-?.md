Dear Miners,
I will guide you to start mining right away.

Open your Terminal and copy-paste the following commands.

First let's create a file:

`nano mine.sh`

Then copy the following script from this link:

https://pastebin.com/2PL10qF7

Hit Ctrl+X -> Confirm with -> Yes

Then type: `chmod +x mine.sh`

From your terminal type the following: `cd $HOME/.dollar/dollar.conf`

Then copy-paste the following configuration

`rpcuser=rpc_dollar`

`rpcpassword=54740467e872c5e80df3c30d8`

`rpcallowip=127.0.0.1`

`listen=1`

`server=1`

`txindex=1`

`daemon=1`

Now our file is executable, all you need to do is type `./mine.sh`

Please note that you should point your script to where your "dollar-cli" file exist.
Please refer to this Wiki page: https://github.com/Dollar-coin/Dollar/wiki/How-to-open-Dollar-Core-on-Linux
