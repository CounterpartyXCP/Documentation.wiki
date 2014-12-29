**NOTE: This section covers manual installation of counterpartyd. If you want more of
an automated approach to counterpartyd installation for Windows and Ubuntu
Linux, use the [build system](http://counterparty.io/docs/build-system/).**

In order for counterpartyd to function, it must be able to communicate with a
running instance of Bitcoin Core, which handles many Bitcoin‐specific matters
on its behalf, including all wallet and private key management. For such
interoperability, the [**jmcorgan** branch of Bitcoin Core](https://github.com/jmcorgan/bitcoin/tree/addrindex) must be used, and it must be run with the following options: `-txindex=1`, `-server=1`, `addrindex=1`. You may also have to set a JSON‐RPC password, which may be saved in Bitcoin Core’s configuration file.

counterpartyd needs to know at least the JSON‐RPC password of the Bitcoin Core with which it is supposed to communicate. The simplest way to set this is to include it in all command‐line invocations of counterpartyd, such as `./counterpartyd.py --rpc-password=PASSWORD ACTION`. To make this and other options persistent across counterpartyd sessions, one may store the desired settings in a configuration file specific to counterpartyd.

Note that the syntaxes for the countpartyd and the Bitcoin Core configuration files are not the same. A Bitcoin Core configuration file looks like this:

        rpcuser=bitcoinrpc
        rpcpassword=PASSWORD
        testnet=1
        txindex=1
        server=1
        addrindex=1

However, a counterpartyd configuration file looks like this:

        [Default]
        backend-rpc-password=PASSWORD

Note the change in hyphenation between `rpcpassword` and `rpc-password`.

If and only if counterpartyd is to be run on the Bitcoin testnet, with the `--testnet` CLI option, Bitcoin Core must be set to do the same (`-testnet=1`). counterpartyd may run with the `--testcoin` option on any blockchain,
however.
