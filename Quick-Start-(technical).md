1) Clone and compile the jmcorgan branch of Bitcoin Core from
   <https://github.com/jmcorgan/bitcoin/tree/addrindex>.

2) Set the necessary options for Bitcoin Core (and perform a reindex).

        rpcuser=bitcoinrpc
        rpcpassword=$PASSWORD
        txindex=1
        server=1
        addrindex=1

3) Clone counterpartyd with `$ git clone 'https://github.com/CounterpartyXCP/counterpartyd.git'`.

4) Install the Python 3 dependencies:
   `$ sudo pip install -r pip-requirements.txt`

5) Run `$ counterpartyd.py --rpc-password=$PASSWORD kickstart`, and then 
`$ counterpartyd.py --rpc-password=$PASSWORD server`.