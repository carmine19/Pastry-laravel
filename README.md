# Pastry

Gestionale per una pasticceria in Laravel (marzo 2021). Il pasticcere entra nell'area riservata e gestisce i prodotti; la vetrina pubblica li mostra in automatico.

## Cosa fa

- Vetrina pubblica con la pagina di ogni prodotto.
- Area riservata con login per creare, modificare ed eliminare dolci e ingredienti.
- Relazioni molti a molti tra utenti, prodotti e ingredienti.

## Stack

Laravel 7, PHP, MySQL, Blade, Sass, JavaScript.

## Avvio in locale

```bash
composer install
npm install && npm run dev
cp .env.example .env   # poi imposta i dati del database
php artisan key:generate
php artisan migrate
php artisan serve
```

Poi registra un utente, entra e crea i primi prodotti.

## Schermate

<img width="1431" alt="Schermata 2021-03-30 alle 23 46 03" src="https://user-images.githubusercontent.com/45883138/113062470-18bb4900-91b4-11eb-9cd9-3b18103f46df.png">
<img width="1440" alt="Schermata 2021-03-30 alle 23 46 22" src="https://user-images.githubusercontent.com/45883138/113062482-1d7ffd00-91b4-11eb-8918-c60d88805179.png">
<img width="1430" alt="Schermata 2021-03-30 alle 23 46 32" src="https://user-images.githubusercontent.com/45883138/113062489-207aed80-91b4-11eb-8343-639f7aafa56a.png">
<img width="1440" alt="Schermata 2021-03-30 alle 23 46 53" src="https://user-images.githubusercontent.com/45883138/113062498-2375de00-91b4-11eb-903d-8f3849dca150.png">
<img width="1440" alt="Schermata 2021-03-30 alle 23 47 02" src="https://user-images.githubusercontent.com/45883138/113062534-2ffa3680-91b4-11eb-9457-95721a0ce1e8.png">
<img width="1440" alt="Schermata 2021-03-30 alle 23 47 17" src="https://user-images.githubusercontent.com/45883138/113062578-40121600-91b4-11eb-8025-654bf75159e6.png">
