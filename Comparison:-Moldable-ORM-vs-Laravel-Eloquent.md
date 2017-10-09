### 1. No required service table
Laravel Eloquent use a table called 'migrations' to store the history of continuous integration DB evolution,
this table represents a part of the framework and not a part of the application.
Moldable ORM make a comparison between actual state and requested new schema like a DIFF tool,
then move the database to change itself.

### 2. More concise and simple
Laravel Eloquent for a correct usage needs to understand and apply Collections convention and factorizations to bulk for one record of a list o get one field of a record or use horrible 'pluck'. 
Moldable ORM uses an array as pseudo-query and extends it in an intuitive way.

```php
// Eloquent
$myField = Model::where('name', 'John Doe')->first()->my_field;

// Moldable
$myField = Model::first(['name' => 'John Doe'], 'my_field'); 
```