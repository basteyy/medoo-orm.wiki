## The relation between `ExampleTable` and `FoobarTable` is endless

This error will be thrown, when a relation between the two tables is defined. The following example shows the forbidden relation:

```php
class ExampleTable extends \basteyy\MedooOrm\Table implements \basteyy\MedooOrm\Interfaces\TableInterface
{
    public array $relations = [
        FoobarTable::class => [
            'id' => 'id'
        ]
    ];
}

class FoobarTable extends \basteyy\MedooOrm\Table implements \basteyy\MedooOrm\Interfaces\TableInterface
{
    public array $relations = [
        ExampleTable ::class => [
            'id' => 'id'
        ]
    ];
}
```