# Loader
---
## Get Loading Status
Returns the sync status of the blockchain.
#### status()
##### Example
```php
$lisk->loader->status();
```
##### Response
```json
{
   "success": true,
   "loaded": "Is blockchain loaded? Boolean: true or false",
   "now": "Last block loaded during loading time. Integer",
   "blocksCount": "Total blocks count in blockchain at loading time. Integer"
}
```
---
## Get Synchronization Status
Get the synchronization status of the client.
#### sync()
##### Example
```php
$lisk->loader->sync();
```
##### Response
```json
{
   "success": true,
   "syncing": "Is wallet is syncing with another peers? Boolean: true or false",
   "blocks": "Number of blocks remaining to sync. Integer",
   "height": "Total blocks in blockchain. Integer",
   "broadhash": "Block propagation efficiency and reliability. String",
   "consensus": "Efficiency (%). Integer"
}
```
---
## Get Block Receipt Status
Get the status of last received block. Returns true if block was received in the past 120 seconds.
#### ping()
##### Example
```php
$lisk->loader->ping();
```
##### Response
```json
{
   "success": true
}
```