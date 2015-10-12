These are quite old notes, much has changed since they were written.

#COINJOIN PROTOCOL
    when a maker joins the channel it says out all its orders
     an order contains an order id, max size, min size, fee, whether the fee is absolute or
     as a proportion of the coinjoin amount
    when a taker joins the channel, it asks for orders to be pmed to him
    taker initiates coinjoin
    tells maker(s) by pm which order it wants to fill, sends the order id and the coinjoin amount
    maker(s) pm back the utxos they will input, and exactly two addresses, the coinjoin output and the change address
    taker collects all the utxos and outputs and makes a transaction
     pms them to the maker(s) who check everything is ok
      that the miner fee is right, that the cj fee is right
     and pm back signatures
     iv checked, it easily possible to put the signatures back into a tx
    taker then signs his own and pushtx()

    IRC commands used when starting a coinjoin, everything in pm
    <taker> !fill [order id] [coinjoin amount] [input_pubkey]
    <maker> !io [comma seperated list of utxos] [coinjoin address] [change address] [coinjoin pubkey] [bitcoin signature] [encryption pubkey]

    <taker> !auth [encryption pubkey] [btc_sig]
    After this, messages sent between taker and maker will be encrypted.

    when taker collects inputs and outputs of all the makers it's contacted, it creates a tx out of them
    <taker> !txpart [base64 encoded tx part]
    ...
    <taker> !tx [base64 encoded tx part]
    maker concatenates all the !txpart and !tx commands and obtains unsigned tx
    it signs its own utxos and extracts just the script from it which contains signature and pubkey
    <maker> !sig [base64 encoded script]
    taker collects all scripts and places them into the tx
    taker pushes tx when all the scripts have arrived
