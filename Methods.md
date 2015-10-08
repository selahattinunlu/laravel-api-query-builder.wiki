### ->build()

It builds query with uri parameters.

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->build();
```

### ->paginate()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->build()->paginate();
```

### ->get()

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->build()->get();

---

### ->lists(String $value, String $key)

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->build()->lists('name', 'id');
```

---

### To access the query results:

``` php
$queryBuilder = new QueryBuilder(new User, $request);

$queryBuilder->build()->paginate();
// or
$queryBuilder->build()->get();
// or
$queryBuilder->build()->lists('name', 'id');
```