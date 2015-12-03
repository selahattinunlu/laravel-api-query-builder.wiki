İlk olarak composer.json dosyasına şu satırı ekleyin.

```
"require": {
  "unlu/laravel-api-query-builder": "~1.0"
}
```

Daha sonra terminalden şu komutu çalıştırın.

```
composer update
```

### Service Provider

config/app.php içerisinde yer alan providers dizisine şu satırı ekleyin

`'Unlu\Laravel\Api\ApiQueryBuilderServiceProvider',`

### Konfigürasyon Dosyası

Ön tanımlı limit, orderBy ve exludedParameters parametrelerini değiştirmek isterseniz komut satırında şu satırı çalıştırın:

`php artisan vendor:publish --provider="Unlu\Laravel\Api\ApiQueryBuilderServiceProvider"`