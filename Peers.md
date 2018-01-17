## Get Peers List
Gets list of peers from provided filter parameters.
#### getPeers($state = null, $os = null, $version = null, $limit = 100, $offset = null, $field = 'height:desc')
*Alias: peers($state = null, $os = null, $version = null, $limit = 100, $offset = null, $field = 'height:desc')*
- Integer | $state - State of peer. 1 - disconnected. 2 - connected. 0 - banned (optional)
- String | $os - OS of peer (optional)
- String | $version - Version of peer (optional)
- Integer | $limit - Limit to show. Max limit is 100 (optional)
- Integer | $offset - Offset to load (optional)
- String | $field - Name of column to order. After column name must go "desc" or "asc" to choose order type (optional)
##### Example
```php
$lisk->peers->peers(2);
$lisk->peers->peers(2, null, '0.9.11');
```
##### Response
```json
{
  "success": true,
  "peers": [
    "List of peers as objects (see below the peer object response)"
  ]
}
```
---
## Get Peer
Gets peer by IP address and port
#### getPeer($ip, $port)
*Alias: peer($ip, $port)*
- String | $ip - IP of peer (required)
- Integer | $port - Port of peer (required)
##### Example
```php
$lisk->peers->peer('1.1.1.1', 8000);
```
##### Response
```json
{
  "success": true,
  "peer": {
        "ip":"Requested ip. String",
        "port":"Requested port. Integer",
        "state":"1 - disconnected. 2 - connected. 0 - banned. Integer",
        "os":"Operating system. String",
        "version":"Lisk client version. String",
        "broadhash":"Peer block propagation efficiency and reliability. String",
        "height":"Blockchain height. Integer"
  }
}
```
---
## Get Peer Version/Build Time
Gets a list peer versions and build times
#### getVersion()
*Alias: version()*
##### Example
```php
$lisk->peers->version();
```
##### Response
```json
{
  "success": true,
  "version": "Version of Lisk. String",
  "build": "Time of build. String"
}
```