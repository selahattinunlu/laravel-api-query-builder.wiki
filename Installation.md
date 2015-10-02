Firstly, edit your composer.json file:

```
"require": {
  "unlu/laravel-api-query-builder": "1.0-beta"
}
```

Then, run this command on the terminal

```
composer update
```

### Service Provider

config/app.php içerisinde yer alan providers dizisine şu satırı ekleyin

`'Unlu\Laravel\Api\ApiQueryBuilderServiceProvider',`

### Konfigürasyon Dosyası

Ön tanımlı limit ve orderBy parametrelerini değiştirmek isterseniz komut satırında şu satırı çalıştırın:

`php artisan vendor:publish --provider="Unlu\Laravel\Api\ApiQueryBuilderServiceProvider"`