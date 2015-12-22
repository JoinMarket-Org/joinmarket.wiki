# Testing the tumbler using the regtest feature of bitcoin

[This page](https://github.com/joinmarket-org/joinmarket/wiki/Testing) describes how to run a simpler test script that tests `yield-generator-basic.py` and `sendpayment.py`.

Here is described the steps to run the file `tumbler-test.py` instead, which is a bit more difficult. Also note that these tests may take 5-10 minutes or longer (so they are not included in the default build tests).

## Configuration before running
This is basically the same as described in [Testing](https://github.com/joinmarket-org/wiki/Testing), so follow all those steps, but there is one complication: because we will be running 7 or 8 bots simultaneously off one local (regtest) blockchain, we have to make a modification for reliable communication of walletnotify events.

In the `bitcoin.conf` you create, change the walletnotify line to something like:

    ````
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

It is useful to go in the logs directory and `tail -f *` to see the progress.

## Running
Change directory into the `joinmarket/test` directory. Run the script:

    python tumbler-test.py

Monitor the IRC channel `#joinmarket-pit-test` on the local IRC server to see the bots running. There is also some feedback on the command line. A successful test run will output something like this at the end:

    ----------------------------------------------------------------------
    Ran 1 tests in 616.593s
    
    OK

In case of errors, the bot logs in `joinmarket/logs` may be very useful debugging information (as this is not seen on the terminal).

## Improving and adding tests

Read ``tumbler.py --h`` for details on all the tumbler options, and feel free to add extra tests of various configurations. The current settings are found [here](https://github.com/JoinMarket-Org/joinmarket/blob/develop/test/tumbler-test.py#L76-L79). The flag '-l' and setting 0.2 are particularly important, as they govern roughly how long the bot will wait between transactions; obviously the default settings are for real life, and take far too long for testing.
