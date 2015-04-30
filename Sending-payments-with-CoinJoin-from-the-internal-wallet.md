**sendpayment.py** and **patientsendpayment.py** are bots which do CoinJoins to send payments to other addresses from the [JoinMarket internal wallet](https://github.com/chris-belcher/joinmarket/wiki/Using-the-JoinMarket-internal-wallet)

The number of other parties in the CoinJoin can be configured with the -N command line flag. The mixing depth to spend from it controlled by -m.

## Send Payment

    python sendpayment.py wallet.json 50000000 mprGzBA9rQk82Ly41TsmpQGa8UPpZb2w8c

Sends 50000000 satoshi (0.5btc) to the address *mprGzBA9rQk82Ly41TsmpQGa8UPpZb2w8c* with the default two other bots from the default zeroth mixing depth from the wallet contained in the file *wallet.json*

    python sendpayment.py -N 5 -m 1 wallet.json 50000000 mprGzBA9rQk82Ly41TsmpQGa8UPpZb2w8c

Sends the same amount as before from the first mixing mixing with five other parties.

Setting the amount to zero will cause the bot to sweep. Meaning it will empty that mixing depth, calculating the coinjoin fee so that no coins are left.

    python sendpayment.py -N 1 wallet.json 0 mprGzBA9rQk82Ly41TsmpQGa8UPpZb2w8c

## Patient Send Payment

Very similar to **sendpayment.py** but will act as a market maker for a given amount of time. If another bot starts a coinjoin, **patientsendpayment.py** will put the desired address as the destination. After the time limit is up, the bot will cancel its order and start a coinjoin with other market makers.