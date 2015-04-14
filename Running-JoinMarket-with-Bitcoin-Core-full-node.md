# Running JoinMarket with Bitcoin Core full node.

JoinMarket can use different methods to interface with the bitcoin network and the blockchain.

The default method is to use the blockr.io blockchain explorer web API. There are a few disadvantages to this:

+ Privacy is degraded because a single company knows which addresses are yours and which transactions you broadcast. Blockr.io is owned by [Coinbase.com](http://btc.blockr.io/img/blockr_coinbase.jpg) which is bound by law to collect information. They may also collect your information to sell it to advertisers.
+ Resources are wasted and speed reduced by constantly [polling](https://en.wikipedia.org/wiki/Polling_%28computer_science%29) the website.

If you use JoinMarket to improve privacy, blockr.io is clearly unacceptable.

If you run a yield generator for the purpose of profit, using blockr.io will reduce your response time which will lead to a worse rating by market takers who are your customers, takers will start to avoid you in favour of faster makers.

Read more about the internal reviewing of market makers here. https://github.com/chris-belcher/joinmarket/issues/57

**Long story short, if you want to earn the highest possible profit, you must run a yield generator with Bitcoin Core.**

Your bot will also be immediately notified of new confirmations with Bitcoin Core, allowing your bitcoins to work as hard as possible for you. It can also be made aware of alerts sent by the core developers.

## Requirements

+ Bitcoin Core version 0.10 or above. The import watch-only address feature is required.
+ Fully downloaded and verified blockchain
+ Transaction database indexed (with txindex=1)
+ json-rpc interface open (with server=1), with rpcuser/rpcpassword set in bitcoin.conf
+ [wget](https://www.gnu.org/software/wget/). Found on most unix platforms and available for windows.

The following notify options are needed, add them on the command line or bitcoin.conf

    -walletnotify="wget --spider -q http://localhost:62602/walletnotify?%s"
    -alertnotify="wget --spider -q http://localhost:62602/alertnotify?%s"

In joinmarket.cfg set the blockchain_source parameter. Also set bitcoin_cli_cmd as required. For example

    blockchain_source = json-rpc

## Running

With Bitcoin Core running, try using the wallet-tool.py from JoinMarket. First time using a new wallet requires several addresses to be imported. JoinMarket will then exit and Bitcoin Core must be restarted with -rescan.

    [2015/03/31 21:58:24] importing 80 addresses into account joinmarket-wallet-2734ec
    now restart bitcoind with -rescan

Run wallet-tool.py to check all is well. It may take two or three rescans if your wallet has many addresses.

Once the standard wallet-tool output is displayed the Bitcoin Core interface is correctly set up.