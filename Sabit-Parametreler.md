### order

Sıralama için kullanılır, iki parametre alır. 

**Parametreler** (String column, String direction)

**Default** id,desc

**Örnek** ?order=id,desc

### limit

Kaç adet satır döndürüleceğini tanımlar

**Parametreler** (Integer limit)

**Default** 15

**Örnek** ?limit=5

### Page

Sayfalandırma parametresi

**Parametreler** (Integer page)

**Default** 1

**Örnek** ?page=3

### Columns

Sorguda getirilmesini istenen tablo sütunları

**Parametreler** (String columns)

**Default** *

**Örnek** ?columns=name,age,city_id,town_id,email

### Includes

Eager Loading. 

**Parametreler** (String includes)

**Default** []

**Örnek** ?includes=city,country,town