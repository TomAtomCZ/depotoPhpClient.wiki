# Získání čísla balíku

Potom co objednávka přejde do [procesního stavu](https://github.com/TomAtomCZ/depotoPhpClient/wiki/Procesn%C3%AD-stavy-objedn%C3%A1vky) "dispatched" (Předáno dopravci) můžete na balících objednávky získat trackovací kódy:
```
$client->query('order', [
            'id' => 132456, #Depoto ID objednávky
        ], ['data' => ['packages' => ['code']], 'errors']
);
```
_Objednávka může mít přiřazeno víc balíků (trackovacích kódů)._