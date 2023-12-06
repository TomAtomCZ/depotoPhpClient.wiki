## Seznam událostí:
| Identifikace / typ            | Popis                                           |
|-------------------------|-------------------------------------------------|
| product.availability    | Změna dostupnosti (počtu kusů skladem) produktu |
| product.sellPrice       | Změna prodejní ceny produktu                    |
| order.status            | Změna stavu objednávky (reservation > bill)     |
| order.delete            | Storno/smazání objednávky                       |
| order.processStatus     | Změna procesního stavu objednávky               |
| productMovePack.create  | Vytvoření příjemky/výdejky/rezervace            |
| productMovePack.update  | Změna příjemky/výdejky/rezervace                |
| productMovePack.delete  | Smazání příjemky/výdejky/rezervace              |

> Pokud máte zájem o zachytávání nějaké jiné události, v zásadě není problém, dejte vědět.

## Registrace URL pro odběr událostí:
Každé prodejní místo (checkout) může mít zaregistrovanou vlastní url. Můžeme vám ji nastavit ručně, nebo si ji nastavíte samy přes API:
```php
$client->mutation('updateCheckout', [
            'id' => 132456, #Depoto ID vašeho prodejního místa
            'eventUrl' => 'https://moje.url/event_subscriber.php'
        ], ['data' => ['id', 'event_url'], 'errors']
);
```

Informace se na URL odesílají metodou POST a tělo requestu obsahuje JSON s typem, daty (payload) a časem vytvoření události (created). Například:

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

## Nakládání s událostmi:
**S událostmi z Depota nikdy nenakládejte v reálném čase tak, jak přijdou.** Události si ukládejte do vlastní fronty (typ události + ID objektu + doplňková data - např. čísla balíků v případě změny stavu objednávky) a zpracovávejte např. cronem či jiným typem workera.
Depoto očekává, že doba spojení bude v řádu milisekund. Dlouhá spojení po několika sekundách automaticky ukončí. Stejně tak serveru, který bude vracet velmi často chyby typu 5XX, bude odejmut webhook.