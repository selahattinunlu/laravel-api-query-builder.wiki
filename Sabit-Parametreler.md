### order_by

Sıralama için kullanılır, iki parametre alır. 

**Parametreler** (String column, String direction) ya da (String "random")

**Default** id,desc

**Örnek** `?order_by=id,desc`, `?order_by=random`

---

### group_by

Gruplama için kullanılır.

**Parametreler** (String groups)

**Default** -

**Örnek** `?group_by=id,name,....`

---

### limit

Kaç adet satır döndürüleceğini tanımlar

**Parametreler** (Integer limit ya da String 'unlimited')

**Default** 15

**Örnek** ?limit=5, ?limit=unlimited

---

### page

Sayfalandırma parametresi

**Parametreler** (Integer page)

**Default** 1

**Örnek** ?page=3

---

### columns

Sorguda getirilmesini istenen tablo sütunları

**Parametreler** (String columns)

**Default** *

**Örnek** ?columns=name,age,city_id,town_id,email

---

### includes

Eager Loading. 

**Parametreler** (String includes)

**Default** []

**Örnek** ?includes=city,country,town

---

### appends

Verilen değerleri Model'in "appends" propertysine dinamik olarak ekler
https://laravel.com/docs/5.3/eloquent-serialization#appending-values-to-json

**Parameters** (String appends)

**Default** []

**Examples** 
- ?appends=is_admin,balance