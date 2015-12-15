# Testing using the Regtest feature of bitcoin

The script `regtest.py` in the `joinmarket/test` directory is designed to run automated tests on a simulation of a joinmarket pit. The idea is to use the -regtest flag to bitcoind/bitcoin-cli to set up a local Bitcoin blockchain, populate it with some coins, then create yield generator, sendpayment and other bots which connect to a testing IRC channel and carry out trades with these test coins.

## Configuration before running
In this I am assuming that you already have a live instance of joinmarket (e.g. a yield generator) running against a Bitcoin Core instance on your machine; if you don't, then some of these steps may be skipped or simplified.

1. Create a new `bitcoin.conf` file in any arbitrary directory, e.g. `/home/joinmarketeer/bitcoin.conf`

 Then add or modify these lines for the wallet notification and for rpc access:
    ````
    rpcuser=bitcoinrpc
    rpcpassword=123456abcdef
    walletnotify=curl -sI --connect-timeout 1 http://localhost:62612/walletnotify?%s
    alertnotify=curl -sI --connect-timeout 1 http://localhost:62612/alertnotify?%s
    ````
 No other modifications should be needed. This probably means changing **only** the port number from 62602 to 62612. You can choose any (unused) port not in the range 62602-62611 as this is the range reserved for use by the live joinmarket system.
    
2. Start a regtest instance of Bitcoin:

    ```
    /path/to/bitcoin/bitcoind -regtest -daemon -conf=/home/joinmarketeer/bitcoin.conf
    ```    
3. Generate enough blocks to start:

    ```
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abcdef generate 101
    ```    
 This is explained in the Bitcoin Developer Guide.
 
 There should now be 50 coins in the wallet:
    ```
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abcdef getbalance
    ```
4. Change (or create) your joinmarket.cfg file to the one in the test folder (carry this out in the root joinmarket/ folder):

    ```
    mv test/regtest_joinmarket.cfg joinmarket.cfg
    ```  
Some notes on this config file: first, the network is 'testnet', *not* 'regtest', because regtest uses testnet style bitcoin addresses. The blockchain interface *must* be 'regtest', else you might end up confusing your live joinmarket instance (if you have one). The 'notify_port' option is an extra one for regtest-ing. It must be set to **the same port that you specified in the walletnotify** in the bitcoin.conf above (see those notes about allowable values).

## Setting up local IRC
For tests, we use a locally hosted IRC server (it's ultra lightweight) running on port 6667/6697, a fork of [miniircd](https://github.com/jrosdahl/miniircd.git). Clone the fork, and start the IRC server:

    ```
    git clone https://github.com/Joinmarket-org/miniircd.git
    cd miniircd
    ./miniircd --daemon --motd=/full/path/to/miniircd/testmotd
    ```

If you have an IRC client like Xchat you can sanity check that the server is up by connecting there. There are no services running, but you can create channels and try typing messages. Also useful to go to #joinmarket-pit-test so you can watch the tests running.

## Running regtest
This is very simple; simply run the script, from within the `test/` directory:
    ```
    python regtest.py
    ```

As mentioned, you can monitor the IRC channel `#joinmarket-pit-test` on IRC host localhost:6667 to see the bots running. There is also some feedback on the command line. A successful test run will output something like this at the end:

    ----------------------------------------------------------------------
    Ran 2 tests in 216.593s
    
    OK

In case of errors, the bot logs in `joinmarket/logs` may be very useful debugging information (as this is not seen on the terminal).

##Cleaning up for restart
If you want to run `regtest.py` again, there isn't anything that needs to be cleaned up before doing so. However, for tidiness' sake, you may want to `cd ../logs;rm *.log` to remove old unwanted log files.

If you are doing a lot of tests, your regtest blockchain might get a bit crowded; generally this needn't be a problem, although I have occasionally seen delays. At least periodically, you'll want to restart your regtest blockchain:

    ```
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abcdef stop
    rm -rf /home/joinmarketeer/.bitcoin/regtest #Be EXTREMELY careful!!
    /path/to/bitcoin/bitcoind -regtest -daemon -conf=/home/joinmarketeer/bitcoin.conf
    #best to wait a bit
    /path/to/bitcoin/bitcoin-cli -regtest -rpcpassword=123456abcdef generate 101
    ```

, with the details varying a bit according to your circumstances.

If you need to restart miniircd, just kill the process and restart the server with the same command as above.

## Wallet tests
There is currently a `wallet-test.py` script under `joinmarket/test`. It is currently very primitive, only testing password creation/acceptance and seed creation/acceptance. We need a lot more meaningful test functions here. It can be run without any of the above preparations, as it does not use (currently) a blockchain or IRC. Just do `python wallet-test.py`. 

Note that this makes use of the `pexpect` Python module to simulate interactive input on the command line.

## Improving and adding tests
The current `regtest.py` only has a couple of 2 party and 3 party joins. It will be fairly easy to create different scenarios and add new test classes that inherit from python's `unittest.TestCase` class. Notice that `jm_single().bc_interface` is now an instance of `RegtestBitcoinCoreInterface`, which has two special methods `tick_forward_chain`, which instantly creates a new block (and assigns 50 coins to the main wallet), and `grab_coins` which allows you to send coins to any address.
