Potom co objednávka přejde do [procesního stavu](https://github.com/TomAtomCZ/depotoPhpClient/wiki/Objedn%C3%A1vky#procesn%C3%AD-stavy-objedn%C3%A1vek) "dispatched" (předáno dopravci) můžete na balících objednávky získat trackovací kódy:
```php
$client->query('order', [
            'id' => 132456, #Depoto ID objednávky
        ], ['data' => ['packages' => ['code']], 'errors']
);
```
>Objednávka může mít přiřazeno víc balíků (trackovacích kódů).