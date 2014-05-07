MindTouch\ApiClient\ApiPlug
===========================

Class ApiPlug - builder for MindTouch API requests

* Class name: ApiPlug
* Namespace: MindTouch\ApiClient
* Parent class: MindTouch\ApiClient\HttpPlug

Static Functions
----------------

### newPlug()
```php
ApiPlug ApiPlug::newPlug(string $uri, string $format)
```
Create an ApiPlug
* $uri **string**
* $format **string** - response format: php, json, xml

### urlEncode()
```php
string ApiPlug::urlEncode(string $string, bool $doubleEncode)
```
MindTouch DReAM specific urlencode method
* $string **string** - string to urlencode
* $doubleEncode **bool** - if true, the string will be urlencoded twice

Methods
-------

### at()
```php
ApiPlug ApiPlug::at(string... $path)
```
Append path segments
* $string **string...** - path segments to append

### atRaw()
```php
ApiPlug ApiPlug::atRaw(string $path)
```
Appends a path to the plug, unencoded.
* $path **string** - path (ex: a/b/c)

### with()
```php
ApiPlug ApiPlug::with(string $name, string $value)
```
Appends a parameter to the query string
* $name **string** 
* $value **string** 

### withApiKey()
```php
ApiPlug ApiPlug::withApiKey(string $apikey)
```
Add an apikey to the request
* $apikey **string** - MindTouch instance apikey

### withAuthtoken()
```php
ApiPlug ApiPlug::withAuthtoken(string $authtoken)
```
Add an authtoken to the request
* $authtoken **string** - MindTouch user authtoken

### withHeader()
```php
ApiPlug ApiPlug::withHeader(string $name, string $value, bool $append)
```
Sets a header value to pass with the request
* $name **string**
* $value **string**
* $append **bool** - if true, then the headers are appended

### withCredentials()
```php
ApiPlug ApiPlug::withCredentials(string $user, string $password)
```
Adds standard HTTP auth credentials for the request
* $user **string** - user name to use for authorization
* $password **string**

### getHeaders()
```php
array ApiPlug::getHeaders()
```
Returns a list of the headers that have been set

### getUri()
```php
string ApiPlug::getUri(bool $includeCredentials)
```
Retrieves the fully generated URI
* $includeCredentials **bool** - if true, any set username and password will be included

### get()
```php
ApiResult ApiPlug::get()
```
Performs a GET request

### head()
```php
ApiResult ApiPlug::head();
```
Performs a HEAD request

### post()
```php
ApiResult ApiPlug::post(mixed $input)
```
Performs a POST request
* $input **mixed** - if array, gets encoded as xml. otherwise treated at post fields

### postFile()
```php
ApiResult ApiPlug::postFile(string $path, string|null $mimeType)
```
Performs a POST request with a file payload
* $path **string**
* $mimeType **string|null**

### postFields()
```php
ApiResult ApiPlug::postFields(array $formFields)
```
Performs a POST request with a form payload
* $formFields **array**

### put()
```php
ApiResult ApiPlug::put(array $input)
```
Performs a PUT request
* $input **array** - if array, gets encoded as xml

### putFields()
```php
ApiResult ApiPlug::putFields(array $formFields)
```
Performs a PUT request with a form payload
* $formFields **array**

### putFile()
```php
ApiResult ApiPlug::putFile(string $path, string|null $mimeType)
```
Performs a PUT request with a file payload
* $path **string**
* $mimeType **string|null**

### delete()
```php
ApiResult ApiPlug::delete()
```
Performs a DELETE request