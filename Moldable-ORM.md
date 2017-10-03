## Store object {#store-object}
```php
use Javanile\Moldable\Storable;
class People extends Storable 
{
  public $id = self::PRIMARY_KEY;
  public $name = ''; 
}
```

### Store object as is
```php
$primaryKey = 1;
$people = People::load($primaryKey)
```




## Load object
```php
use Javanile\Moldable\Readable;
class People extends Readable 
{
  public $id = self::PRIMARY_KEY;
  public $name = ''; 
}
```

### Load object by primary key {#load-object-by-primary-key}
```php
$primaryKey = 1;
$people = People::load($primaryKey)
```

