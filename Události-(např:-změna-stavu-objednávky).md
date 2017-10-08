## Seznam událostí:
_Pokud máte zájem o zachytávání nějaké jiné události, v zásadě není problém, dejte vědět._

| Identifikace            | Popis                                           |
|-------------------------|-------------------------------------------------|
| product.availability    | Změna dostupnosti (počtu kusů skladem) produktu |
| product.sellPrice       | Změna prodejní ceny produktu                    |
| order.status            | Změna stavu objednávky (reservation >> bill)    |
| order.delete            | Storno/smazání objednávky                       |
| order.processStatus     | Změna procesního stavu objednávky               |

## Registrace URL pro odběr událostí:
Každé prodejní místo (checkout) může mít zaregistrovanou vlastní url. Můžeme vám ji nastavit ručně, nebo si ji nastavíte samy přes API:
```
$client->mutation('updateCheckout', [
            'id' => 132456, #Depoto ID vašeho prodejního místa
            'event_url' => 'https://moje.url/event_subscriber.php'
        ], ['data' => ['id', 'event_url'], 'errors']
);
```