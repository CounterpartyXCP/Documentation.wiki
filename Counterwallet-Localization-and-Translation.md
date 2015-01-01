Counterwallet has been translated into several languages, but new strings get added periodically so existing languages need to be kept up to date while new need translators and reviewers.

##How to enable language translations in Counterwallet

* Install Federated Node (or standalone Counterwallet, if you know how)
* Create (or edit, if it exists) `counterwallet.conf.json` (default location: `/home/xcp`) and enable desired languages. A translation-related sample configuration file can be found [here](https://github.com/CounterpartyXCP/counterwallet/blob/develop/counterwallet.conf.json.example).

##Q&A
###I want to translate Counterwallet to my language

Translation is hosted at [Transifex](https://www.transifex.com/projects/p/counterwallet/). Open an account (or login with Github) and contribute as a translator or reviewer.

###I spotted a mistake!

* You can join us at Transifex and submit a better translation
* You can submit a bug report ([Counterwallet issues](https://github.com/CounterpartyXCP/counterwallet/issues))

###Known Issues 

* Some parts of the GUI are available only in English. That sometimes comes from 3rd party software that only supports English and sometimes may be a consequence of a translation falling behind the English original. If you can confirm it's the latter, please help us out or submit a bug report.
* Numbering formats are not internationalized to lessen the confusion