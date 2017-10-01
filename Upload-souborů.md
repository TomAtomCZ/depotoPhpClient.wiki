# Upload souborů

```
$client->mutation('createFile', [
            'text' => 'Testovací soubor',
            'product' => 18492,
            'originalFilename' => 'obrazek.jpg',
            'mimeType' => 'image/jpeg',
            'base64Data' => base64_encode(file_get_contents('cesta/k/obrazku.jpeg')),
        ], ['data' => ['id', 'url'], 'errors']
);
```