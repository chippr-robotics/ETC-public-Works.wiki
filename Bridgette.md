# Basic functions


# Command set: 
 - query
 - getBlockNumber
 - getBalance 
 - getTransaction 
 - sendSignedTransaction
 - gasPrice
 - getBlock
 - web3
 - events 

## Command structure 

`!cmd sub-cmd addr payload`

! : activator

cmd : feature to use

sub-cmd : field for feature

addr : The address being sent to or read from

payload: the message to send 

# Commands

!query: use <addr> or <blkNumber> or <txHash> to get info

!getBlockNumber : returns the current block number

!getBalance <account>: returns an account's balance

!getTransaction <txId>: get info on a transaction

!sendSignedTransaction <txHash>: send a signed transaction

!gasPrice: gets the median gas price

!getBlock <number> returns a block with info