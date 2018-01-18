## Register App
Registers a Blockchain Application.
#### registerApp($secret, $category, $name, $link, $description = null, $tags = null, $type = 0, $icon = null, $secondSecret = null)
*Alias: register($secret, $category, $name, $link, $description = null, $tags = null, $type = 0, $icon = null, $secondSecret = null)*
- String | $secret - Secret passphrase of account (required)
- Integer | $category - DApp category (required)
- String | $name - DApp name (required)
- String | $link - Link to DApp file. ZIP supported (required)
- String | $description - DApp description (optional)
- String | $tags - DApp tags (optional)
- String | $type - DApp type. Integer. Only type 0 is currently supported (optional)
- String | $icon - Link to icon file. PNG and JPG/JPEG supported (optional)
- String | $secondSecret - Second secret passphrase of account (optional)
##### Example
```php
$lisk->apps->register($secret, $category, $name, $link);
```
##### Response
```json
{
  "success": true,
  "transactionId": "transaction id"
}
```
---
## Get Apps
Gets a list of Blockchain Applications registered on the network.
#### getApps($category = null, $name = null, $type = null, $link = null, $limit = 100, $offset = null, $field = 'name:desc')
*Alias: apps($category = null, $name = null, $type = null, $link = null, $limit = 100, $offset = null, $field = 'name:desc')*
- Integer | $category - DApp category (optional)
- String | $name - DApp name (optional)
- Integer | $type - DApp type (optional)
- String | $link - DApp link (optional)
- Integer | $limit - Query limit. Maximum is 100 (optional)
- Integer | $offset - Query offset (optional)
- String | $field - Order by field (optional)
##### Example
```php
$lisk->apps->apps(1);
```
##### Response
```json
{
  "success": true,
  "dapps": "array of dapps"
}
```
---
## Get App
Gets a specific Blockchain Application by registered id.
#### getApp($id)
*Alias: app($id)*
- String | $id - Id of app (required)
##### Example
```php
$lisk->apps->app('12345');
```
##### Response
```json
{
  "success": true,
  "dapp": "dapp object"
}
```
---
## Search for Apps
Searches for Blockchain Applications by filter(s) on a node.
#### searchApps($query, $category = null, $installed = 0)
*Alias: search($query, $category = null, $installed = 0)*
- String | $query - Search criteria (required)
- Integer | $category - Category to search within (optional)
- Integer | $installed - Search installed apps only. 1 or 0 (optional)
##### Example
```php
$lisk->apps->search('bestapp');
```
##### Response
```json
{
  "success": true,
  "dapps": [
    "array of dapps"
  ]
}
```
---
## Install App
Installs an app by id on the node.
#### installApp($id)
*Alias: install($id)*
- String | $id - Blockchain Application id to install (required)
##### Example
```php
$lisk->apps->install('12345');
```
##### Response
```json
{
  "success": true,
  "path": "dapp install path"
}
```
---
## Installed Apps
Returns a list of installed apps on the requested node.
#### installedApps()
*Alias: installed()*
##### Example
```php
$lisk->apps->installed();
```
##### Response
```json
{
  "success": "true",
  "dapps": [
    "array of dapps"
  ]
}
```
---
## Installed Apps Ids
Returns a list of installed app ids on the requested node.
#### installedIDs()
*Alias: ids()*
##### Example
```php
$lisk->apps->ids();
```
##### Response
```json
{
  "success": true,
  "ids": [
    "array of dapp ids"
  ]
}
```
---
## Uninstall App
Uninstalls an app by id from the requested node.
#### uninstallApp($id)
*Alias: uninstall($id)*
- String | $id - Blockchain Application id to uninstall (required)
##### Example
```php
$lisk->apps->uninstall('12345');
```
##### Response
```json
{
  "success": true
}
```
---
## Launch App
Launches a app by id on the requested node.
#### launchApp($id, $params = null)
*Alias: launch($id, $params = null)*
- String | $id - Blockchain Application id to launch (required)
- Array | $params - Dapp launch params (optional)
##### Example
```php
$lisk->apps->launch('12345');
```
##### Response
```json
{
  "success": true
}
```
---
## Uninstalling
Returns a list of app ids currently being uninstalled on the client node.
#### installingApps()
*Alias: installing()*
##### Example
```php
$lisk->apps->installing();
```
##### Response
```json
{
  "success": true,
  "uninstalling": [
    "array of dapp ids"
  ]
}
```
---
## Launched
Returns a list of app ids which are currently launched on the client node.
#### launchedApps()
*Alias: launched()*
##### Example
```php
$lisk->apps->launched();
```
##### Response
```json
{
  "success": true,
  "launched": [
    "array of dapp ids"
  ]
}
```
---
## Categories
Returns a full list of app categories.
#### getCategories()
*Alias: categories()*
##### Example
```php
$lisk->apps->categories();
```
##### Response
```json
{
  "success": true,
  "category": "object containing category names and ids"
}
```
---
## Stop App
Stops a app by id on the requested node.
#### stopApp($id)
*Alias: stop($id)*
- String | $id - Blockchain Application id to stop (required)
##### Example
```php
$lisk->apps->stop('12345');
```
##### Response
```json
{
  "success": true
}
```