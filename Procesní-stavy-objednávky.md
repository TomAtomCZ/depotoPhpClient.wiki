| ID            | Název                |
|---------------|----------------------|
| recieved      | Přijatá              |
| picking       | Vyskladnění          |
| packing       | Balení               |
| packed        | Zabaleno             |
| dispatched    | Předáno dopravci     |
| delivered     | Doručeno             |
| returned      | Nedoručeno (Vráceno) |
| picking_error | Chyba vyskladnění    |
| cancel        | Zrušeno              |

Změna procesního stavu objednávky vyvolá událost, k jejímuž odběru se můžete [zaregistrovat](https://github.com/TomAtomCZ/depotoPhpClient/wiki/Ud%C3%A1losti-(nap%C5%99:-zm%C4%9Bna-stavu-objedn%C3%A1vky)):