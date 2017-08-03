> Method: Javanile\Moldable\Database::apply( array $schema ) : array

### Description

```php
$db->apply([
  'table1' => [ 'field1' => 'notation', 'field2' => 'notation', ...],
  'table2' => [ 'field1' => 'notation', 'field2' => 'notation', ...],
  ...
]);
```

### Parameters
 - **Table_1 . . . Table_N**: Tables name 
 - **Field_1 . . . Field_N**: Fields name
 - **Notation**: a constat value like 0, 1, '', or extended notation 
 
### Return value
- **array** with sql queries sended to database or
- **false** if no database tables are updated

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
