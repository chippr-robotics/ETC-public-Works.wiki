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
 
  ### Encrypted message: {disabled}
   `!mail encrypt addr "your message"` 
       
## CHECKING MAIL: 
       !mail count addr : returns the number of the last message      
       !mail fetch number addr : returns the message for the number 
       !mail new addr : get latest message  
                                           