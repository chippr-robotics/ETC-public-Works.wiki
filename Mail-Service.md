# Bridgette Mail Service

Bridgette uses the ETC commonwealth address to address messaging service to read and send messages. Find out more about the service @ https://github.com/EthereumCommonwealth/Address-to-Address-messaging

Command set: `!mail`

command format:

`!mail sub-cmd address payload`

Subcommand:
   - send
   - encrypt
   - count
   - fetch
   - new
 
address: The address being sent to or read from

payload: the message to send 


## SENDING MAIL
  ### Simple plaintext message:
`!mail send addr "your message"` 
     
returns: `username`, your message has been sent!
  
  ### Encrypted message: {disabled}
   `!mail encrypt addr "your message"` 
       
## CHECKING MAIL: 

`!mail count addr` 

returns: "Account `addr` has `n` messages"
       
`!mail fetch number addr` 

returns: message `n` || newest message if `n` is omited
 
`!mail new addr` 

returns: newest message    
                                           