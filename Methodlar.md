### ->paginate()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->paginate()
```

Eğer url parametresinde "?limit" yoksa ön tanımlı olan 15'i limit değeri kabul eder ve 15'erli sayfalandırma yapar.
"?limit=2" şeklinde bir parametre varsa 2'şerli sayfalandırma yapar.

### ->get()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->get()
```

paginate() methodunda olduğu gibi "limit" parametresi yoksa ön tanımlı olarak 15'i limit kabul ederek 15 sonuç döndürür.
"?limit=2" şeklinde bir parametre varsa 2 adet sonuç döner.

### ->result()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->paginate()->result();
// or
$queryBuilder->get()->result();
```

`paginate()` ve `get()` methodlarından sonra oluşturulan sorgunun sonucuna ulaşmak için kullanır.