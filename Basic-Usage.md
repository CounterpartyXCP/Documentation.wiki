The command‐line syntax of counterpartyd is generally that of
`./counterpartyd.py {OPTIONS} ACTION {ACTION-OPTIONS}`. There is a one action
per message type, which action produces and broadcasts such a message; the
message parameters are specified following the name of the message type. There
are also actions which do not correspond to message types, but rather exist to
provide information about the state of the Counterparty network, e.g. current
balances or open orders.

For the initial run, either download an existing database to work from:
* https://s3.amazonaws.com/counterparty-bootstrap/counterpartyd-db.latest.tar.gz **hash needed**
* or run `counterpartyd kickstart`