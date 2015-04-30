The names of classes may change, their intended use probably wont.

* Wallet. Handles the internal HD wallet. Contains methods for generating new addresses and querying data from the blockchain.

* MessagingChannel. Abstract class for communication between bots.
    * IRCChannel. Implemented in IRC.
    * P2PChannel. Implemented with a p2p network.
    * BitmessageChannel. Implemented in Bitmessage.

* CoinJoinerPeer. Abstract class for maker and taker
    * OrderbookWatcher. Observes the orderbook and stores it in a database.
        * Taker. Initiates coinjoin transactions by taking liquidity from the market.
            * SendPayment
            * GUITaker
    * Maker. Waits for Taker to create coinjoin transactions. Announces orders.
            * YieldGenerator