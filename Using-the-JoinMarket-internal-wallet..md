# Using the JoinMarket wallet

For many JoinMarket applications, like the tumbler, yield generator and patient send payments, an internal wallet is required. The wallet is hierarchical and deterministic, it can be entirely recovered from a single seed. The internal wallet is not required for the Electrum plugin.

## Contents
- 1. [Creating a Wallet](#generate)
- 2. [Funding Wallet and Displaying Balance](#funding)
- 3. [Recovering a Wallet from mnemonic](#recover)  
- 4. [BIP32 wallet structure](#structure)

<a name="generate" />
## Creating a Wallet

blah blah blah

<a name="funding" />
## Funding Wallet and Displaying Balance

run python walletfile

<a name="recover" />
## Recovering a Wallet from mnemonic

blah blah blah

<a name="structure" />
## BIP32 wallet structure
### The Mixing Depth Concept

The point of JoinMarket is to improve privacy. Merged transaction inputs are damaging to privacy because they provide evidence of common ownership. Each mixing depth is a different identity,  coins are never merged in the same transaction across mixing depths, but may be merged within mixing depths. Coins move between mixing depths through coinjoins. A change output stays in the same mixing depth. This prevents the situation where a change output is merged with a coinjoin output in a later transaction.

### Structure
    m - generated from seed
    m/0 - joinmarket root
    m/0/n - nth mixing depth
    m/0/n/0/k - kth receive address, for mixing depth n
    m/0/n/1/k - kth change address, for mixing depth n

## Recovering Private Keys