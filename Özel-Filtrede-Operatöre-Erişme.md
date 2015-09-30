Eğer özel filtreniz içerisinde sadece "=" operatorunu kullanmayacaksanız ve url parametresinde hangi operatorun
kullandığına erişmek isterseniz methodunuzu şu şekilde güncelleyin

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