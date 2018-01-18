## Get Signature Fees
Gets the second signature status of an account.
#### getFee()
*Alias: fee()*
##### Example
```php
$lisk->signatures->fee();
```
##### Response
```json
{
    "success" : true,
    "fee" : "Integer"
}
```
---
## Add Second Signature
Add a second signature to an account.
#### addSignature($secret, $secondSecret = null)
*Alias: addS($secret, $secondSecret = null)*
- String | $secret - Secret passphrase of account (required)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->signatures->add($secret);
```
##### Response
```json
{  
   "success": true,
   "transaction": {  
      "type": "Type of transaction. Integer",
      "amount": "Amount. Integer",
      "senderPublicKey": "Sender public key. String",
      "requesterPublicKey": "Requester public key. String",
      "timestamp": "Integer",
      "asset":{  
         "signature":{  
            "publicKey": "Public key. String"
         }
      },
      "recipientId": "Recipient address. String",
      "signature": "Signature. String",
      "id": "Tx ID. String",
      "fee": "Fee Integer",
      "senderId": "Sender address. String",
      "relays": "Propagation. Integer",
      "receivedAt": "Time. String"
   }
}
```