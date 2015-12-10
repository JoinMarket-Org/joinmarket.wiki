# Testing the tumbler using the regtest feature of bitcoin

[This page](https://github.com/chris-belcher/joinmarket/wiki/Testing) describes how to run a simpler test script that tests yield-generator.py and sendpayment.py.

Here is described the steps to run the file `tumbler-test.py` instead, which is a bit more difficult. Also note that these tests may take 5-10 minutes or longer (so they are not included in the default build tests).

## Configuration before running
In this I am assuming that you already have a live instance of joinmarket (e.g. a yield generator) running against a Bitcoin Core instance on your machine; if you don't, then some of these steps may be skipped or simplified.

1. Create a new `bitcoin.conf` file in any arbitrary directory, e.g. `/home/joinmarketeer/bitcoin.conf`

 Add or modify this line for the wallet notification:

    ````
    rpcuser = bitcoinrpc
    rpcpassword = 123456abcdef
    walletnotify=/home/joinmarketeer/wnb.sh %s
    ````

 This refers to a new shell script wnb.sh (give it any name you like) which you will now create. Add these lines to it:

    ```
    #!/bin/bash
    for i in {62612..62619}
    do 
    curl -sI --max-time 0.6 http://localhost:$i/walletnotify?$1
    done
    ```
 Also, don't forget to make the script executable: `chmod 755 /home/joinmarketeer/wnb.sh`

2. Edit blockchaininterface.py:

(Dec 2015 note, this ought not to be necessary any more).

 At the end of do_HEAD() function in NotifyRequestHeader, comment out or remove these two lines:

    ```
os.system('curl -sI --connect-timeout 1 http://localhost:' +
			str(self.base_server.server_address[1] + 1) + self.path)
    ```

 The purpose of this and the previous change is to allow all of the bots that you'll be running to be correctly notified of updates to the Bitcoin Core utxo set.
    
3. Start a regtest instance of Bitcoin:

 If necessary, shut down any existing regtest instance with `bitcoin-cli -regtest -rpcpassword=123456abcdef stop` and (highly advised, but be careful!) remove the current regtest blockchain: `rm -rf ~/.bitcoin/regtest` (again, **be careful** !!)

 Then start the regtest chain afresh:

    ```
    /path/to/bitcoin/bitcoind -regtest -daemon -conf=/home/joinmarketeer/bitcoin.conf
    ```    
4. Generate enough blocks to start:

    ```
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abcdef generate 101
    ```
    
 This is explained in the Bitcoin Developer Guide.

 There should now be 50 coins in the wallet:

    ```
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abdcef getbalance
    ```
5. (Note that this step is exactly as for the `regtest.py` script. Edit `joinmarket.cfg`. There are several edits to make; here is a sample (I have stripped comments):

    ```
    [BLOCKCHAIN]
    blockchain_source = regtest 
    rpc_host = localhost
    rpc_port = 18332
    rpc_user = bitcoinrpc
    rpc_password = 123456abcdef
    network = testnet
    bitcoin_cli_cmd = bitcoin-cli
    #only required for regtest simultaneous operation; must not be in range 62602-62611
    notify_port = 62612

    [MESSAGING]
    host = chat.freenode.net 
    channel = joinmarket-myname
    port = 6697
    usessl = true
    socks5 = false
    socks5_host = localhost
    socks5_port = 9150
    ```

 Notes: first, the network is 'testnet', *not* 'regtest', because regtest uses testnet style bitcoin addresses. The blockchain interface *must* be 'regtest', else you might end up confusing your live joinmarket instance (if you have one).

 The 'notify_port' option is an extra one for regtest-ing. It must be set to **the same port that you specified in the walletnotify** in the bitcoin.conf above (see those notes about allowable values).

 Special note for the tumbler test: although you set port 62612 here, the bots will use ports from 62612 up to 62619 (for 7 bots) because they just increment the port number if they fail to bind.

 The IRC server, port and channel name are your choice; needless to say you must change it from the live joinmarket pit! I recommend freenode rather than cyberguerrilla as the latter is very strict about concurrent connections, but there is nothing to stop you using a different IRC server. For channel name, I recommend a convention like `#joinmarket-myname` to avoid conflicts between different testers, but **NOTE** that the *actual* channel name will be in that case `#joinmarket-myname-test` (joinmarket appends -test to a channel name for the test network).

## Running
Change directory into the joinmarket/test directory. Run the script:

    python tumbler-test.py

Monitor the IRC channel `#joinmarket-myname-test` or similar to see the bots running. There is also some feedback on the command line. A successful test run will output something like this at the end:

    ----------------------------------------------------------------------
    Ran 1 tests in 616.593s
    
    OK

In case of errors, the bot logs in `joinmarket/logs` may be very useful debugging information (as this is not seen on the terminal).

## Improving and adding tests

(Edit Dec 2015: the numbers here are slightly changed; the test is now a little richer, with more coins in the wallets and more random. You can change the settings in the flags to the call to tumbler.py).

The initial version only has a test run in a specific configuration: 6 yield generators and one tumbler. Average 4 maker bots per join transaction, mixes from depths 0 through 4, and some other basic settings. Read ``tumbler.py --h`` for details on all the options, and feel free to add extra tests of various configurations.
