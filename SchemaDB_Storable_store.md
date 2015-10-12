## Method: SchemaDB\Storable::store()

### Description

```php
## simple usage:   
$record->store();

## updater usage: 
$record->store(array(
  'Field_1' => 'value',
  'Field_2' => 'value',
  .
  .
  'Field_N' => 'value',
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
