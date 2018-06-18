In order to reduce latency between the front end UI and the database, the front end caches responses from the back end API.

The cached responses are handled with [WordPress Transient API](https://codex.wordpress.org/Transients_API) as a plain JSON string without [Autoload](https://developer.wordpress.org/reference/functions/update_option/).

Cached calls resides in two places on WordPress:
1. Main API calls class
2. Graph structure creation

# Main API Calls Class

## Cache Key
The main structure for transient key is the following:
```php
"case_api-" + CACHE_VERSION + "-" + UNIQUE_CALL_HASH
```
### CACHE_VERSION
This value relates to the API version that resides on NetworkMapApi class as a public attribute.

### UNIQUE_CALL_HASH
This value is an SHA1 hash that is created based on the following parameters in one string:
```php
CALL_METHOD + CALL_SUB_METHODS + URL_QUERY_STRING + POST_PARAMS_STRING
```
### CALL_METHOD
This is the main call method to the API.
e.g.: **companies/**

### CALL_SUB_METHODS
This is the sub method compound called to the API for specific results.
e.g.: companies/**legal_structures**

### URL_QUERY_STRING
This is the URL query to get parameters serialized as a string.
e.g.: companies/**?page=1&show_path=1&show_path=6000**

### POST_PARAMS_STRING
This is the URL query for post parameters serialized as a string.
e.g.: companies/?page=1&**show_path=1&show_path=6000**

## Cache expiration time
The expiration time is handled with the global constant `CASE_NETWORK_MAP_API_CACHE_EXPIRATION` that must be declared on `wp-config.php` for the WordPress instance, otherwise the default time is **86400** seconds or **24hrs**

# Graph structure creation
Cache is used on graph structure due to the computing expense required to build the [node-edges](https://en.wikipedia.org/wiki/Vertex_(graph_theory)) structure.

## Cache key
The main structure for transient key is the following:
```php
"case_api-" + CACHE_VERSION + "-graph-" + UNIQUE_FILTERS_CALL
```

### UNIQUE_FILTERS_CALL
This value is an SHA1 hash that is created based on the filters sent to built the nodes map, and it is a string with a serialized pair of a key and value joined with pipe char `|`.
e.g.: **limit|10|**

## Cache expiration time
This cached call has a default time of 12hrs, but the call could receive the parameter `cache_revalidate` to avoid using the cached value.
