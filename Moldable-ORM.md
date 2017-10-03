## Store object
To save an object in the database, you must use a model class that extends `Storable`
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
$frank = new People();
$frank->name = 'Frank';
$frank->store();
```


## Load object
To load objects from database, you must use a model class that extends `Readable` or `Storable`
```php
use Javanile\Moldable\Readable;
class People extends Readable 
{
  public $id = self::PRIMARY_KEY;
  public $name = ''; 
}
```


### Load object by primary key
```php
$primaryKey = 1;
$frank = People::load($primaryKey)
```

