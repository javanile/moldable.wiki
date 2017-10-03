


## Load object
```php
class People extends Storable 
{
  public $id = self::PRIMARY_KEY;
  public $name = ''; 
}
```

### Load object by primary key
```php
$primaryKey = 1;
$people = People::load($primaryKey)
```

