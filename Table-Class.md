The Table Class represents a database table as an object. 

## Table Class Methods

A table class contains a few methods to work with entities or the abstracted table itself.


## Table Class Properties

In the following, you will find a list of all properties, which you can find inside a table class. 

### (array) `$join`

With the array `$join` you can make the table join other tables. For that, you need the joinable class name and the identifier. Instead of the joinable class name (Table Class) you can use the name of the table in your database. Dont forget to add a property for the joined data into the entity. 

Be aware, that a join via `$join` is limited to your query. In case you request only one row, you will receive only one joined dataset as well. For a more featuring join method, see [relations](#array-relations).

Example:

```php
<?php declare(strict_types=1);

namespace App;

use basteyy\MedooOrm\Interfaces\TableInterface;
use basteyy\MedooOrm\Table;
use basteyy\MedooOrm\Entity;

class BooksTable extends Table implements TableInterface
{
    public string $id_column = 'id';
    protected array $join= [
        BooksAuthorTable::class => ["id" => "book_id" ]
    ];
}


class BookEntity extends Entity implements TableInterface
{
    public array $BooksAuthorTable;
}

class BooksAuthorTable extends Table implements TableInterface
{
    public string $table_name = 'authors';
    public string $id_column = 'author_id';
}


```

### (string) `$entity_class_name`

The `$entity_class_name` will be used to hold the detected entity classname, in case it's not the default `Entity Class`. You can use `$entity_class_name` to force the table class to take use of a specific entity class name, by setting it up in the table class file.

Example:

```php
<?php declare(strict_types=1);
/**
 * TableClass created on 04.12.22 21:05:17 for table admin_action_logs on database db.
 * TableClass was created by the ORM-Script. Make sure the output fit your needs.
 *
 * @see https://github.com/basteyy/medoo-orm/wiki/ORM-(Console)#created-files
 */

namespace App;

use basteyy\MedooOrm\Interfaces\TableInterface;
use basteyy\MedooOrm\Table;
use App\Models\Entities\AdminActionLogEntity;

class AdminActionsLogTable extends Table implements TableInterface
{
    /** Force the entity class to a specific name, which will not be found by computing **/
    protected string $entity_class_name = AdminActionLogEntity::class;
}
```

### (array) `$relations`

With the relation array, you set up relations between table classes. This allows you to use inside the entity models multiple forms of joining. 

#### Pseudocode

```
User joins many pets
Pet joins one user
```

#### Example

Database structure
```
UsersTable
UID | UserName 
--
1 | sebastian
2 | peter

PetsTable
PID | OwnerID | PetName
1 | 2 | Meow
2 | 2 | foobar
3 | 1 | Elephant
```

```php

namespace App;

use basteyy\MedooOrm\Interfaces\TableInterface;
use basteyy\MedooOrm\Table;

UsersTable extends Table implements TableInterface {
    public array $relations = [
        PetsTable::class => ['UID' => 'OwnerID']
    ];
}

PetsTable extends Table implements TableInterface {
    public array $relations = [
        UsersTable::class => ['OwnerID' => 'UID']
    ];
}

class UserEntity extends \basteyy\MedooOrm\Entity
{
    public array $PetsEntity; 
}


class PetEntity extends \basteyy\MedooOrm\Entity
{
    public UserEntity $owner; 
}

```

`$PetsEntity` will hold an array of all entities, where the `UID` and `OwnerID` are the same. In the example, for peter: 
```
1 | 2 | Meow
2 | 2 | foobar
`` 

`$owner` will hold only one entity, where the `UID` and `OwnerID` are the same. In the example, for Elephant:
```
1 | sebastian
```