MindTouch\ApiClient\ApiResult
===============

Class ApiResult - wraps MindTouch API results with accessors

* Class name: ApiResult
* Namespace: MindTouch\ApiClient
* Parent class: MindTouch\ApiClient\XArray

Methods
-------
### __construct()
```php
ApiResult ApiResult::__construct(array $result)
```
* $result **array** - HttpPlug response

### getSetCookieHeader()
```php
string|null ApiResult::getSetCookieHeader(string $name)
```
Return the value of a Set-Cookie header by the cookie's name
* $name **string**

### getHeader()
```php
string|null ApiResult::getHeader(string $name, string|null $default)
```
* $name **string**
* $default **string|null** - fallback value if header name does not exist

### getStatus()
```php
int ApiResult::getStatus(int $return)
```
* $return **int** - fallback status code if status code does not exist

### getUri()
```php
string ApiResult::getUri(string $return)
```
Get request URI
* $return **string**

### isCurlError()
```php
bool ApiResult::isCurlError()
```
If there was a connection problem or internal curl error this will be true

### is()
```php
bool ApiResult::is(int $status)
```
Does status code match?
* $status **int**

### isSuccess()
```php
bool ApiResult::isSuccess()
```
Status code is within the HTTP 200-300 range

### getXml()
```php
string ApiResult::getXml(string $key)
```
Get result XML node
* $key **string** - xml node

### getVal()
```php
mixed ApiResult::getVal($key, $default)
```
Get a single value from the result
* $key **string** 
* $default **mixed** - fallback value if key does not exist in result

### getAll()

```php
array|null ApiResult::getAll($key, $default)
```
Get a collection from the result
* $key **string**
* $default **mixed** - fallback value if key does not exist in result

### toXml()
```php
string ApiResult::toXml(string $outer)
```
Output entire result array as XML
* $outer **string** - optional output tag, used for recursion

### toArray()
```php
array ApiResult::toArray()
```
Accessor for the array

### getError()
```php
array|string|null ApiResult::getError()
```

### handleResponse()
```php
bool ApiResult::handleResponse()
```