The names of classes may change, their intended use probably wont.

* AddressToKeyMapping. Contains function which takes an address as input and returns privkey.


* MessagingChannel. Abstract class for communication between bots.
    * IRCChannel. Implemented in IRC.
    * P2PChannel. Implemented with a p2p network.
    * BitmessageChannel. Implemented in Bitmessage.

* CoinJoiner. Abstract class for maker and taker
    * OrderbookWatcher.
        * Taker
            * SendPayment
            * GUITaker
    * Maker. Stuff
            * YieldGenerator