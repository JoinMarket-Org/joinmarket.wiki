The joinmarket.cfg file looks like this. Lines starting with # are comments

	[BLOCKCHAIN]
	blockchain_source = blockr 
	#options: blockr, bitcoin-rpc, json-rpc, regtest
	#for instructions on bitcoin-rpc read https://github.com/chris-belcher/joinmarket/wiki/Running-JoinMarket-with-Bitcoin-Core-full-node 
	network = mainnet
	rpc_host = localhost
	rpc_port = 8332
	rpc_user = bitcoin
	rpc_password = password
	#notify_port = 62602
	#notify_host = localhost

	[MESSAGING]
	host = irc.cyberguerrilla.org
	channel = joinmarket-pit
	port = 6697
	usessl = true
	socks5 = false
	socks5_host = localhost
	socks5_port = 9050
	#socks5_port = 9150 # for Tor Browser Bundle 
	#for tor
	#host = 6dvj6v5imhny3anf.onion
	#if 6dvj6v5imhny3anf.onion is down, try:
	#host = a2jutl5hpza43yog.onion
	#port = 6697
	#usessl = true
	#socks5 = true

	[POLICY]
	#for dust sweeping, try merge_algorithm = gradual
	merge_algorithm = default


It has simple options for changing the bitcoin network, blockchain source and irc options.

*Network* can be _mainnet_ or _testnet_

When setting blockchain_source to `bitcoin-rpc` and using the rpc options, read this:
See also: https://github.com/chris-belcher/joinmarket/wiki/Running-JoinMarket-with-Bitcoin-Core-full-node

### Connecting with Tor

You need Tor running locally. Change the host field to the cyberguerrilla onion, enable socks5 and ssl.

### Input Merging Policy

By default JoinMarket bots will choose transaction inputs that maximize your privacy. It will usually will avoid combining many inputs together which provides evidence of common ownership. The downside is that this will produce lots of small-value UTXOs. They will not be dust because they are larger than `DUST_THRESHOLD` but some people find them annoying. If this bothers you, the following values are available for the `merge_algorithm` parameter:
- `default`: This algorithm (enabled by default) will spend from a single input whenever possible. The only situation that causes it to merge inputs is when there are no inputs larger than the coinjoin size.
- `gradual`: This algorithm will merge the shortest run of consecutive outputs smaller than, but summing to more than, the coinjoin size. If all the outputs less than the coinjoin size summed together are still insufficient, then a single larger output will be used.
- `greedy`: This algorithm is similar to `gradual`, but prefers to take larger numbers of smaller inputs, and is able to use a non-consecutive set. It will never include an input which could be removed without remaining above the coinjoin size, but could still select a larger number of inputs than `gradual`.
- `greediest`: This algorithm will take the shortest run of consecutive inputs, starting from the smallest, which sum to more than the coinjoin size. This will often result in extraneous inputs, but can clean the dustiest of wallets within a couple of transactions. Extraneous inputs means larger transactions, which could take longer to confirm. This algorithm is not recommended for continuous use, but rather for one-shot use; an alternative approach is to use the "sweep" mode of `sendpayment.py`.

For privacy concerns, none of these options will ever combine coins belonging to separate mixdepths. In other words, JoinMarket will first select a mixdepth for the transaction, and only then run the configured selection algorithm on the unspent coins within that mixdepth alone.