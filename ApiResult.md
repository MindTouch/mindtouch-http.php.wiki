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
```
string ApiResult::getUri(string $return)
```
Get request URI
* $return **string**

### isCurlError()
```
bool ApiResult::isCurlError()
```
If there was a connection problem or internal curl error this will be true

### is()
```
bool ApiResult::is(int $status)
```
Does status code match?
* $status **int**

### isSuccess()
```
bool ApiResult::isSuccess()
```
Status code is within the HTTP 200-300 range

### getXml()
```
string ApiResult::getXml(string $key)
```
* $key **string** - root node to get xml document

### getError()
```
array|string|null ApiResult::getError()
```

### handleResponse()
```
bool ApiResult::handleResponse()
```