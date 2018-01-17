# Accounts
---
## Get Account Information
Request information about an account.
##### openAccount($secret)
*Alias: open($secret)*
- String | $secret - Secret passphrase of account (required)
##### Example
```php
$lisk->accounts->open($secret);
```
##### Response
```json
{
  "success": true,
  "account": {
    "address": "Address of account. String",
    "unconfirmedBalance": "Unconfirmed balance of account. String",
    "balance": "Balance of account. String",
    "publicKey": "Public key of account. Hex",
    "unconfirmedSignature": "If account enabled second signature, but it's still not confirmed. Integer",
    "secondSignature": "If account enabled second signature. Integer",
    "secondPublicKey": "Second public key of account. Hex",
    "multisignatures": "Multisignatures. Array",
    "u_multisignatures": "uMultisignatures. Array"
  }
}
```
---
## Get Account Balance
Request the balance of an account.
##### getBalance($address)
*Alias: balance($address)*
- String | $address - Address of account (required)
##### Example
```php
$lisk->accounts->balance($address);
```
##### Response
```json
{
  "success": true,
  "balance": "Balance of account",
  "unconfirmedBalance": "Unconfirmed balance of account"
}
```
---
## Get Account Public Key
Get the public key of an account. If the account does not exist the API call will return an error.
##### getPublicKey($address)
*Alias: key($address)*
- String | $address - Address of account (required)
##### Example
```php
$lisk->accounts->key($address);
```
##### Response
```json
{
  "success": true,
  "publicKey": "Public key of account. Hex"
}
```
---
## Generate Public Key
Returns the public key of the provided secret key.
##### generatePublicKey($secret)
*Alias: generate($secret)*
- String | $secret - Secret passphrase of account (required)
##### Example
```php
$lisk->accounts->generate($secret);
```
##### Response
```json
{
  "success": true,
  "publicKey": "Public key of account. Hex"
}
```
---
## Get Account Information from Address
Returns account information of an address.
##### getAccount($address)
*Alias: get($address)*
- String | $address - Address of account (required)
##### Example
```php
$lisk->accounts->get($address);
```
##### Response
```json
{
  "success": true,
  "account": {
    "address": "Address of account. String",
    "unconfirmedBalance": "Unconfirmed balance of account. Integer",
    "balance": "Balance of account. Integer",
    "publicKey": "Public key of account. Hex",
    "unconfirmedSignature": "If account enabled second signature, but it's still not confirmed. Boolean: true or false",
    "secondSignature": "If account enabled second signature. Boolean: true or false",
    "multisignatures": "Array",
    "u_multisignatures": "Array"
  }
}
```
---
## Get Delegates
Returns delegate accounts by address.
##### getDelegates($address)
*Alias: delegates($address)*
- String | $address - Address of account (required)
##### Example
```php
$lisk->accounts->delegates($address);
```
##### Response
```json
{
    "success": true,
    "delegates": [
      "array of delegates object. (see below the delegate object response)"
    ]
}
```
---
## Vote Delegates
Vote for the selected delegates. Maximum of 33 delegates at once.
##### voteDelegates($delegates, $secret, $secondSecret = null)
*Alias: vote($delegates, $secret, $secondSecret = null)*
- Array | $delegates - Array of delegates. Use + or - prefixing delegate string (required)
- String | $secret - Secret passphrase of account (required)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->accounts->vote($delegates, $secret);
$lisk->accounts->vote(["+12345", "-54321"], $secret, $secondSecret);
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
      "timestamp": "Time. Integer",
      "asset":{  
         "votes":[  
            "+VotedPublickKey",
            "-RemovedVotePublicKey"
         ]
      },
      "recipientId": "Recipient address. String",
      "signature": "Signature. String",
      "signSignature": "Sign signature. String",
      "id": "Tx ID. String",
      "fee": "Fee. Integer",
      "senderId": "Sender address. String",
      "relays": "Propagation. Integer",
      "receivedAt": "Time. String"
   }
}
```