# Laravel
Interface admin sur port 8000 (+api)
```
php artisan serve --host=192........ --port=8000
```

# React
Appli (full dev) sur port 3000: 
```
npm start
```
Appli (build) sur port 5000: 
```
npm run build
serve -s build
```

# Setup pour test en ligne
```
php artisan serve --host=192........ --port=8000
./ngrok http 192...:8000 // dans le répertoire de ngrok
```
Modifier l'url du fetch par l'url ngrok donnée dans le terminal

```
npm run deploy // dans le répertoire de l'appli react
```

