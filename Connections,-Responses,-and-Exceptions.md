## Connections
You can set the node to connect to when creating an instance of Lisk. If you do not include a connection then a random mainnet node will be used for each instance. If using Laravel you can publish the config file and change the default values so they will be used on any instance without providing the connection.
#### Examples
```php
use Codefuze\Lisk\Lisk;
.....
$lisk = new Lisk('node01.lisk.io', 443, true);
$response = $lisk->accounts->get('11689559667869482649L');
var_dump($response);
```
```php
use Codefuze\Lisk\Lisk;
.....
$lisk = new Lisk();
$response = $lisk->accounts->get('11689559667869482649L');
var_dump($response);
```
```php
use Codefuze\Lisk\Lisk;
.....
$lisk = new Lisk('testnet.lisk.io', 443, true);
$response = $lisk->accounts->get('11689559667869482649L');
var_dump($response);
```

## Responses
All responses return objects that are ready to use, or exceptions. **No need to *json_decode*!** The objects come untouched from the Lisk API. If a valid response cannot be made then an exception will be throw.
#### Example
```php
$lisk = new Lisk();
$account = $lisk->accounts->account($address);
echo $account->balance;
```
## Exceptions and Error Handling
If a valid request or response cannot be made it will **always** throw the proper exception. An exception will be throw on invalid requests(missing required parameters), API errors(cannot be found), network errors, or any others. You should **always** use try-catch blocks to detect exceptions.
#### Example
```php
try {
    $lisk = new Lisk();
    $account = $lisk->accounts->account($address);
    echo "Account received:";
    var_dump($account);
} catch (\Exception $e) {
    echo "Could not get account";
    var_dump($e);
}
```