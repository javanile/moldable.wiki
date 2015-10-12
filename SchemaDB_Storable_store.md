## Method: SchemaDB\Store::store()

### Description

```php
## simple usage:   
$record->store();

## updater usage: 
$record->store(array(

));

## updater with mapper usage: 
$record->store(array(

),array(

)); 
```
### Parameters

### Return value

### See also
 - [[SchemaDB\Database](SchemaDB_Database)]
 - [[SchemaDB\Database::update()](SchemaDB_Database_update)]

### Example 1 - Create database from JSON file
```php
$db->apply(array(

));
```
 
### Example 2 - Create database from INI file
```php
$db->apply(array(

));
```
 
### Example 3 - Create database from XML file
```php
$db->apply(array(

));
```
