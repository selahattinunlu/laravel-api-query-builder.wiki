Bu paket, uri parametrelerinden Eloquent sorgusu oluşturur.

## Örnek

/api/users?age!=18&order=age,asc&limit=2&columns=name,age,city_id&includes=city

adresine yapılan sorguyu

Users::with(['city'])->select(['name', 'age', 'city_id'])->where('age', '!=', 18)->orderBy('age', 'asc')->take(2) olacak şekilde yorumlar.