## Sabit Parametreler

- `/api/users?columns=name,age,city_id`
- **Oluşacak sorgu =** `Users::select(['name', 'age', 'city_id'])`

---

- `/api/users?includes=city,country,town`
- **Oluşacak sorgu =** `Users::with(['city', 'country', 'town'])`

---

- `/api/users?limit=3`
- **Oluşacak sorgu =** `Users::take(3)`

---

- `/api/users?order=name,asc`
- **Oluşacak sorgu =** `Users::orderBy('name', 'asc')`

---

- `/api/users?page=2`
- **Oluşacak sorgu =** `Users::skip(2 - 1 * {limit})`

---

## Tablo Sütunları (Where Sorguları)

- `/api/users?name=Selahattin`
- **Oluşacak sorgu =** `Users::where('name', '=', 'Selahattin')`

---

- `/api/users?name!=Selahattin`
- **Oluşacak sorgu =** `Users::where('name', '!=', 'Selahattin')`

---

- `/api/users?name=*se`
- **Oluşacak sorgu =** `Users::where('name', 'like', '%se')`

---

- `/api/users?name=se*`
- **Oluşacak sorgu =** `Users::where('name', 'like', 'se%')`

---

- `/api/users?name=\*se\*`
- **Oluşacak sorgu =** `Users::where('name', 'like', '%se%')`

---

- `/api/users?age<18`
- **Oluşacak sorgu =** `Users::where('age', '<', 18)`

---

- `/api/users?age>18`
- **Oluşacak sorgu =** `Users::where('age', '>', 18)`

---


- `/api/users?age<=18`
- **Oluşacak sorgu =** `Users::where('age', '<=', 18)`

---

- `/api/users?age>=18`
- **Oluşacak sorgu =** `Users::where('age', '>=', 18)`

---

**whereBetween tipinde sorgular için** bir parametreyi birden fazla filtreleyebilirsiniz

- `/api/users?age>10&age<20`
- **Oluşacak sorgu** `Users::where('age', '>', 10)->where('age', '<', 20)`