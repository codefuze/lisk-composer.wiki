## Create Multi-signature Account
Create a multi-signature account.
#### createMultisignatures($secret, $lifetime, $min, $keysgroup, $secondSecret = null)
*Alias: create($secret, $lifetime, $min, $keysgroup, $secondSecret = null)*
- String | $secret - Secret passphrase of account (required)
- Integer | $lifetime - request lifetime in hours (1-72) (required)
- Integer | $min - minimum signatures needed to approve a tx or a change (1-16) (required)
- Array | $keysgroup - [array of public keys strings]. Add '+' before publicKey to add an account (required)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->multisignatures->createcreate($secret, $lifetime, $min, $keysgroup);
```
##### Response
```json
{
  "success": true,
  "transactionId": "transaction id"
}
```
---
## Get Multi-signature Accounts
Gets a list of accounts that belong to a multi-signature account.
#### getAccounts($publicKey)
*Alias: accounts($publicKey)*
- String | $publicKey - Public key of multi-signature account (required)
##### Example
```php
$lisk->multisignatures->accounts('12345');
```
##### Response
```json
{
  "success": true,
  "accounts": "array of accounts",
  "accounts": [
    {
      "address": "Multisig account. String",
      "balance": "Multisig account balance. String",
      "multisignatures": [
        "Multisig public key member. String"
      ],
      "multimin": "Min N of sign for a valid tx. Integer",
      "multilifetime": "Lifetime. Integer",
      "multisigaccounts": [
        {
          "address": "Multisig address member. String",
          "publicKey": "Multisig public key member. String",
          "balance": "Multisig balance member. String"
        }
      ]
    }
  ]
}
```
---
## Sign Multi-signature Transaction
Signs a transaction that is awaiting signature.
#### signTransaction($secret, $transactionId)
*Alias: sign($secret, $transactionId)*
- String | $secret - Secret passphrase of account (required)
- String | $transactionId - ID of transaction to sign (required)
##### Example
```php
$lisk->multisignatures->sign($secret, '12345');
```
##### Response
```json
{
  "success": true,
  "transactionId": "transaction id"
}
```
---
## Get Pending Multi-signature Transactions
Returns a list of multi-signature transactions that waiting for signature by publicKey.
#### getPending($publicKey)
*Alias: pending($publicKey)*
- String | $publicKey - Public key of account (required)
##### Example
```php
$lisk->multisignatures->pending($publicKey);
```
##### Response
```json
{
  "success": true,
  "transactions": [
    {
      "max": "Max. Integer",
      "min": "Min. Integer",
      "lifetime": "Lifetime. Integer",
      "signed": true,
      "transaction": {
        "type": "Type of transaction. Integer",
        "amount": "Amount. Integer",
        "senderPublicKey": "Sender public key of transaction. Hex",
        "requesterPublicKey": "Requester public key. String",
        "timestamp": "Timestamp. Integer",
        "asset": {
          "multisignature": {
            "min": "Min signatures needed for valid tx. Integer",
            "keysgroup": [
              "+Multisig public key member. String"
            ],
            "lifetime": "Lifetime. Integer",
          }
        },
        "recipientId": "Recipient address. String",
        "signature": "Signature. String",
        "signSignature": "Sign signature. String",
        "id": "Tx ID",
        "fee": "Fee. Integer",
        "senderId": "Sender address. String",
        "relays": "Propagation. Integer",
        "receivedAt": "Time. String",
        "signatures": [
          "array of signatures"
        ],
        "ready": false
      }
    }
  ]
}
```