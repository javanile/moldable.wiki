## SchemaDB\Database::apply()

### Description

```php
$db->apply(array(
  'Table_1' => array(
     'Filed_1' => 'notation',
     'Filed_2' => 'notation',
     .
     .
     'Filed_N' => 'notation',
  ),
  'Table_2' => array(
     'Filed_1' => 'notation',
     'Filed_2' => 'notation',
     .
     .
     'Filed_N' => 'notation',
  ),
  .
  .
  'Table_N' => array(
     'Filed_1' => 'notation',
     'Filed_2' => 'notation',
     .
     .
     'Filed_N' => 'notation',
  ),
));
```
### Parameters
Table_1 . . . Table_N: Tables name 
Field_1 . . . Field_N: Fields name
notation: a constat value like 0, 1, '', or extended notation 
 
### Return value
an array with sql queries sended to database
or
false if no database tables are updated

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
