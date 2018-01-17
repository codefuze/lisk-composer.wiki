# Transactions
---
## Get List of Transactions
List of transactions matched by provided parameters.
#### getTransactions($blockId = null, $senderId = null, $recipientId = null, $limit = 100, $offset = null, $field = 'timestamp:desc')
*Alias: transactions($blockId = null, $senderId = null, $recipientId = null, $limit = 100, $offset = null, $field = 'timestamp:desc')*
- String | $blockId - Block id of transaction (optional)
- String | $senderId - Sender address of transaction (optional)
- String | $recipientId - Recipient of transaction (optional)
- Integer | $limit - Limit of transaction to send in response (optional)
- Integer | $offset - Offset to load (optional)
- String | $field - Name of column to order. After column name must go "desc" or "asc" to choose order type (optional)
##### Example
```php
$lisk->transactions->transactions('12345');
$lisk->transactions->transactions(null, '54321L', '98765L');
```
##### Response
```json
{
  "success": true,
  "transactions": [
    "list of transactions objects"
  ]
}
```
---
## Send Transaction
Send transaction to broadcast network.
#### sendTransaction($amount, $recipientId, $secret, $secondSecret = null)
*Alias: send($amount, $recipientId, $secret, $secondSecret = null)*
- Float, Integer | $amount - Amount of transaction, either a float, integer, or integer * 10^8 (required)
- String | $recipientId - Recipient of transaction (required)
- String | $secret - Secret passphrase of account (required)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->transactions->send(1.5, '12345L', $secret);
```
##### Response
```json
{
  "success": true,
  "transactionId": "id of added transaction"
}
```
---
## Get Transaction
Get transaction that matches the provided id.
#### getTransaction($id)
*Alias: transaction($id)*
- String | $id - String of transaction (required)
##### Example
```php
$lisk->transactions->transaction('12345');
```
##### Response
```json
{
  "success": true,
  "transaction": {
    "id": "Id of transaction. String",
    "height": "Tx blockchain height. Integer",
    "blockId": "Tx blockId. String",
    "type": "Type of transaction. Integer",
    "timestamp": "Timestamp of transaction. Integer",
    "senderPublicKey": "Sender public key of transaction. Hex",
    "senderId": "Address of transaction sender. String",
    "recipientId": "Recipient id of transaction. String",
    "amount": "Amount. Integer",
    "fee": "Fee. Integer",
    "signature": "Signature. Hex",
    "signatures": "Signatures. Array",
    "confirmations": "Number of confirmations. Integer",
    "asset": "Resources. Object"
  }
}
```
---
## Get Unconfirmed Transaction
Get unconfirmed transaction that matches the provided id.
#### getUnconfirmed($id)
- String | $id - String of transaction (required)
##### Example
```php
$lisk->transactions->getUnconfirmed($id);
```
##### Response
```json
{
  "success": true,
  "transaction": {
    "type": "Type of transaction. Integer",
    "amount": "Amount. Integer",
    "senderPublicKey": "Sender public key of transaction. Hex",
    "timestamp": "Timestamp of transaction. Integer",
    "asset": "Resources. Object",
    "recipientId": "Recipient id of transaction. String",
    "signature": "Signature. Hex",
    "id": "Id of transaction. String",
    "fee": "Fee. Integer",
    "senderId": "Address of transaction sender. String",
    "relays": "Propagation. Integer",
    "receivedAt": "Timestamp. String"
  }
}
```
---
## Get List of Unconfirmed Transactions
Gets a list of unconfirmed transactions.
#### unconfirmed()
##### Example
```php
$lisk->transactions->unconfirmed();
```
##### Response
```json
{
    "success" : true,
    "transactions" : ["array of transaction objects"]
}
```
---
## Get List of Queued Transactions
Gets a list of queued transactions.
#### queued()
##### Example
```php
$lisk->transactions->queued();
```
##### Response
```json
{
    "success" : true,
    "transactions" : ["array of transaction objects"]
}
```
---
## Get Specific Queued Transaction
Get queued transaction that matches the provided id.
#### getQueued($id)
##### Example
```php
$lisk->transactions->getQueued($id);
```
##### Response
```json
{
  "success": true,
  "transaction": {
    "id": "Id of transaction. String",
    "type": "Type of transaction. Integer",
    "subtype": "Subtype of transaction. Integer",
    "timestamp": "Timestamp of transaction. Integer",
    "senderPublicKey": "Sender public key of transaction. Hex",
    "senderId": "Address of transaction sender. String",
    "recipientId": "Recipient id of transaction. String",
    "amount": "Amount. Integer",
    "fee": "Fee. Integer",
    "signature": "Signature. Hex",
    "signSignature": "Second signature. Hex",
    "confirmations": "Number of confirmations. Integer"
  }
}
```