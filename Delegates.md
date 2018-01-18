## Enable Delegate on Account
Puts request to create a delegate.
#### enableDelegate($secret, $secondSecret = null)
*Alias: enable($secret, $secondSecret = null, $username = null)*
- String | $secret - Secret passphrase of account (required)
- String | $username - Username of delegate. String from 1 to 20 characters (required)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->delegates->enable($secret, $username);
```
##### Response
```json
{  
   "success":true,
   "transaction":{  
      "type": "Type of transaction. Integer",
      "amount": "Amount. Integer",
      "senderPublicKey": "Sender public key. String",
      "requesterPublicKey": "RequesterString",
      "timestamp": "Time. Integer",
      "asset":{  
         "delegate":{"username": "username"}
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
---
## Get Delegates List
Gets list of delegates by provided filter.
#### getDelegates($limit = 100, $offset = null, $field = 'rate:desc')
*Alias: delegates($limit = 100, $offset = null, $field = 'rate:desc')*
- Integer | $limit - Limit to show. Integer. Maximum is 100 (optional)
- Integer | $offset - Offset (optional)
- String | $field - Order by field (optional)
##### Example
```php
$lisk->delegates->delegates();
```
##### Response
```json
{
  "success": true,
  "delegates": "delegates objects array"
}
```
---
## Get Delegate
Gets delegate by public key or username.
#### getDelegate($publicKey = null, $username = null)
*Alias: delegate($publicKey = null, $username = null)*
- String | $publicKey - Public key of delegate account (optional)
- String | $username - Username of delegate account (optional)
##### Example
```php
$lisk->delegates->delegate($publicKey);
$lisk->delegates->delegate(null, $username);
```
##### Response
```json
{
    "success": true,
    "delegate": {
        "username": "Username. String",
        "address": "Address. String",
        "publicKey": "Public key. String",
        "vote": "Total votes. Integer",
        "producedblocks": "Produced blocks. Integer",
        "missedblocks": "Missed blocks. Integer",
        "rate": "Ranking. Integer",
        "approval": "Approval percentage. Float",
        "productivity": "Productivity percentage. Float"
    }
}
```
---
## Search for Delegates
Search for Delegates by "fuzzy" username.
#### searchDelegate($username, $field = 'username:desc')
*Alias: search($username, $field = 'username:desc')*
- String | $username - Search criteria (required)
- String | $field - Order results by ascending or descending property (optional)
##### Example
```php
$lisk->delegates->search('test');
```
##### Response
```json
{
  "success": true,
  "delegates": [
    "array of delegates"
  ]
}
```
---
## Get Delegates Count
Get total count of registered delegates.
#### getCount()
*Alias: count()*
##### Example
```php
$lisk->delegates->count();
```
##### Response
```json
{
  "success": true,
  "count": 101
}
```
---
## Get Votes of Account
Get votes by account wallet address.
#### getVotes($address)
*Alias: votes($address)*
- String | $address - Address of account (required)
##### Example
```php
$lisk->delegates->votes('12345L');
```
##### Response
```json
{
  "success": true,
  "delegates": [
      "array of of delegates object (see above delegate object response)"
    ]
}
```
---
## Get Voters
Get voters of delegate.
#### getVoters($publicKey)
*Alias: voters($publicKey)*
- String | $publicKey - Public key of registered delegate account (required)
##### Example
```php
$lisk->delegates->voters($publicKey);
```
##### Response
```json
{
  "success": true,
  "accounts": [
    {
      username: "Voter username. String",
      address: "Voter address. String",
      publicKey: "Voter public key. String",
      balance: "Voter balance. String"
    }
  ]
}
```
---
## Enable Forging on Delegate
Enables forging for a delegate on the client node.
#### enableForging($secret)
- String | $secret - Secret key of delegate account (required)
##### Example
```php
$lisk->delegates->enableForging($secret);
```
##### Response
```json
{
  "success": true,
  "address": "address"
}
```
---
## Disable Forging on Delegate
Disables forging for a delegate on the client node.
#### disableForging($secret)
- String | $secret - Secret key of delegate account (required)
##### Example
```php
$lisk->delegates->disableForging($secret);
```
##### Response
```json
{
  "success": true,
  "address": "address"
}
```
---
## Get Forged by Account
Get amount of Lisk forged by an account.
#### getForged($generatorPublicKey, $start = null, $end = null)
*Alias: forged($generatorPublicKey = null, $start = null, $end = null)*
- String | $generatorPublicKey - Generator id of block in hex (required)
- String | $start - Sets the start time of the search, timestamp UNIX time (optional)
- String | $end - Sets the endtime of the search, timestamp UNIX time (optional)
##### Example
```php
$lisk->delegates->forged($generatorPublicKey);
```
##### Response
```json
{
  "success": true,
  "fees": "Forged amount. Integer",
  "rewards":"Forged amount. Integer",
  "forged":"Forged amount. Integer"
}
```
---
## Get Next Forgers
Get next delegate lining up to forge.
#### nextForgers($limit = 10)
*Alias: next($limit = 10)*
- Integer | $limit - limits the amount of delegates returned, default 10, max 101 (optional)
##### Example
```php
$lisk->delegates->next(10);
```
##### Response
```json
{
  "success": true,
  "currentBlock": "Current block based on height. Integer",
  "currentSlot": "Current slot based on time. Integer",
  "delegates": [
          "array of publicKeys. Strings"
        ]
}
```