Eğer özel filtreniz içerisinde sadece "=" operatorunu kullanmayacaksanız ve url parametresinde hangi operatorun
kullandığına erişmek isterseniz methodunuza son parametre olarak  "$operator" parametresini dahil etmeniz yeterli.

Yani methodunuzu şu şekilde güncellemelisiniz:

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