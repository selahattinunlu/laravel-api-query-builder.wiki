### ->paginate()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->paginate()
```

### ->get()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->get()
```

### ->result()

To access the query results:

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->paginate()->result();
// or
$queryBuilder->get()->result();
```