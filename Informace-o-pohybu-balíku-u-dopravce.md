>Jednou denně (aktuálně v 22:30) stahujeme informace o pohybu balíků od dopravců. Vždy stahujeme informace o všech balících odeslaných maximálně 31 dní zpět.

```php
// Získání stavů balíků podle ID objednávky:
$client->query('order', [
            'id' => 132456, // Depoto ID objednávky
        ], ['data' => ['packages' => ['code', 'statuses' => ['code', 'text', 'created']]], 'errors']
);
```

#### Balíky u Zásilkovny:
nabývají stavů popsaných v zde: http://www.zasilkovna.cz/popis-api#StatusCodes

#### Balíky u PPL:
>V případě PPL zásilky nabývají i jiné (nezdokumentované) stavy:/

![Stavy balíků PPL](https://www.depoto.cz/doc/ppl-package-statuses.gif)



