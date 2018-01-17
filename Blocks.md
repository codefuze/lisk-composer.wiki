## Get Blocks
Gets all blocks by provided filter(s).
#### getBlocks($generatorPublicKey = null, $height = null, $previousBlock = null, $totalAmount = null, $totalFee = null, $limit = 20, $offset = null, $field = 'height:desc')
*Alias: blocks($generatorPublicKey = null, $height = null, $previousBlock = null, $totalAmount = null, $totalFee = null, $limit = 20, $offset = null, $field = 'height:desc')*
- String | $generatorPublicKey - Generator id of block in hex (optional)
- Integer | $height - Height of block (optional)
- Integer | $previousBlock - Previous block (optional)
- Integer | $totalAmount -  Total amount of block (optional)
- Integer | $totalFee -  Total fee of block (optional)
- Integer | $limit -  Limit of blocks to add to response. Default to 20 (optional)
- Integer | $offset -  Offset to load blocks (optional)
- String | $field -  Field name to order by. Format: fieldname:orderType (optional)
##### Example
```php
$lisk->blocks->blocks();
```
##### Response
```json
{
  "success": true,
  "blocks": [
    "array of blocks (see below block object response)"
  ]
}
```
---
## Get Block
Gets block by provided id.
#### getBlock($id)
*Alias: block($id)*
- String | $id - ID of block (required)
##### Example
```php
$lisk->blocks->block('12345');
```
##### Response
```json
{
    "success": true,
    "block": {
        "id": "Id of block. String",
        "version": "Version of block. Integer",
        "timestamp": "Timestamp of block. Integer",
        "height": "Height of block. Integer",
        "previousBlock": "Previous block id. String",
        "numberOfTransactions": "Number of transactions. Integer",
        "totalAmount": "Total amount of block. Integer",
        "totalFee": "Total fee of block. Integer",
        "reward": "Reward block. Integer",
        "payloadLength": "Payload length of block. Integer",
        "payloadHash": "Payload hash of block. Integer",
        "generatorPublicKey": "Generator public key. Hex",
        "generatorId": "Generator id. String.",
        "blockSignature": "Block signature. Hex",
        "confirmations": "Block confirmations. Integer",
        "totalForged": "Total block forged. Integer"
    }
}
```
---
## Get Blockchain Fee
Get transaction fee for sending "normal" transactions.
#### getFee()
*Alias: fee()*
##### Example
```php
$lisk->blocks->fee();
```
##### Response
```json
{
  "success": true,
  "fee": "Integer"
}
```
---
## Get Blockchain Fees Schedule
Get transaction fee for all types of transactions.
#### getFees()
*Alias: fees()*
##### Example
```php
$lisk->blocks->fees();
```
##### Response
```json
{
  "success": true,
  "fees":{
    "send": "Integer",
    "vote": "Integer",
    "secondsignature": "Integer",
    "delegate": "Integer",
    "multisignature": "Integer",
    "dapp": "Integer"
  }
}
```
---
## Get Blockchain Reward Schedule
Gets the forging reward for blocks.
#### getReward()
*Alias: reward()*
##### Example
```php
$lisk->blocks->reward();
```
##### Response
```json
{
  "success": true,
  "reward": "Integer"
}
```
---
## Get Total Supply of Lisk Tokens
Gets the total amount of Lisk in circulation
#### getSupply()
*Alias: supply()*
##### Example
```php
$lisk->blocks->supply();
```
##### Response
```json
{
  "success": true,
  "supply": "Integer"
}
```
---
## Get Blockchain Height
Gets the blockchain height of the client.
#### getHeight()
*Alias: height()*
##### Example
```php
$lisk->blocks->height();
```
##### Response
```json
{
  "success": true,
  "height": "Height of blockchain. Integer"
}
```
---
## Get Status of Height, Fee, Milestone, Blockreward and Supply
Gets status of height, fee, milestone, blockreward and supply
#### getStatus()
*Alias: status()*
##### Example
```php
$lisk->blocks->status();
```
##### Response
```json
{
  "success": true,
  "height": "Integer",
  "fee": "Integer",
  "milestone": "Integer",
  "reward": "Integer",
  "supply": "Integer"
}
```
---
## Get Blockchain Nethash
Gets the nethash of the blockchain on a client.
#### getNethash()
*Alias: nethash()*
##### Example
```php
$lisk->blocks->nethash();
```
##### Response
```json
{
  "success": true,
  "nethash": "Nethash of the Blockchain. String"
}
```
---
## Get Blockchain Milestone
Gets the milestone of the blockchain on a client.
#### getMilestone()
*Alias: milestone()*
##### Example
```php
$lisk->blocks->milestone();
```
##### Response
```json
{
  "success": true,
  "milestone": "Integer"
}
```