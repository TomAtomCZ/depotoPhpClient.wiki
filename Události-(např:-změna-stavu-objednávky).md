## Seznam událostí:
| Identifikace / typ            | Popis                                           |
|-------------------------|-------------------------------------------------|
| product.availability    | Změna dostupnosti (počtu kusů skladem) produktu |
| product.sellPrice       | Změna prodejní ceny produktu                    |
| order.status            | Změna stavu objednávky (reservation > bill)     |
| order.delete            | Storno/smazání objednávky                       |
| order.processStatus     | Změna procesního stavu objednávky               |

_Pokud máte zájem o zachytávání nějaké jiné události, v zásadě není problém, dejte vědět._

## Registrace URL pro odběr událostí:
Každé prodejní místo (checkout) může mít zaregistrovanou vlastní url. Můžeme vám ji nastavit ručně, nebo si ji nastavíte samy přes API:
```php
$client->mutation('updateCheckout', [
            'id' => 132456, #Depoto ID vašeho prodejního místa
            'event_url' => 'https://moje.url/event_subscriber.php'
        ], ['data' => ['id', 'event_url'], 'errors']
);
```

Informace se na URL odesílají metodou POST a tělo requestu obsahuje JSON se typem, daty (payload) a časem vytvoření události (created). Například:

```js
{
  type: "order.processStatus",
  payload: {
    id: 11111, #Depoto ID objednávky
    processStatus: "packed"
  },
  created: "2017-01-01T12:00:00Z"
}
```

Na základě události a ID entity (objednávky, produktu, ...), si přes API stáhnete informace, které vás zajímají. Například [čísla balíků přiřazené k objednávce po předání dopravci](https://github.com/TomAtomCZ/depotoPhpClient/wiki/Z%C3%ADsk%C3%A1n%C3%AD-%C4%8D%C3%ADsla-bal%C3%ADku).
