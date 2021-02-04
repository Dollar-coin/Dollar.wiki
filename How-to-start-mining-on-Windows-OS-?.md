Dear Miners,
I will guide you on how how to mine on a Windows OS Host.

Please unzip and install dollar-1.0.0.0-win64-setup.zip

Once done, browse to `C:\Program Files\Dollar\daemon`

Run "dollard.exe" wait for synchronization then close it once done.

Create a file "mine.bat"

Copy-paste the following script:

`@echo off`

`set SCRIPT_PATH=%cd%`

`cd %SCRIPT_PATH%`

`echo Press [CTRL+C] to stop mining.`

`:begin`

 `dollar-cli.exe generate 1`

`goto begin`

Browse to : C:\Users\\**Your-Username**\AppData\Roaming\Dollar

Then create "dollar.conf" file

Copy-paste the following configuration:

`rpcuser=rpc_dollar`

`rpcpassword=54740467e872c5e80df3c30d8`

`rpcallowip=127.0.0.1`

`listen=1`

`server=1`

`txindex=1`

`daemon=1`


Run your Gui "`dollar-qt.exe`"
Then run your `mine.bat` file to mine located in: `C:\Program Files\Dollar\daemon`