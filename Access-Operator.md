If you want to access operator you must edit your method:

``` php
<?php 
	use Unlu\Laravel\Api\QueryBuilder;

	class UserQueryBuilder extends QueryBuilder
	{
		public function filterByCityId($query, $id, $operator)
		{
	           return $query->whereHas('city', function($q) use ($id, $operator) {
	              return $q->where('id', $operator, $id);
	           });
		}
	}
?>
```