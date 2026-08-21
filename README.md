# Dieta & Allenamento — Android

Questo progetto trasforma il file HTML originale `Dieta-Allenamento-App.html` in un'app Android tramite Expo + React Native WebView.

## 1. Installazione locale

Richiede Node.js e un account Expo/EAS per la build cloud.

```bash
npm install
npm install --global eas-cli
```

## 2. Avvio di prova

```bash
npm start
```

## 3. APK installabile

Accedi a EAS:

```bash
eas login
```

Poi configura il progetto EAS alla prima build:

```bash
eas build:configure
```

Mantieni il profilo `preview` di `eas.json`, che produce un APK.

```bash
eas build -p android --profile preview
```

Al termine EAS fornisce il link all'APK da scaricare e installare sul telefono.

## 4. GitHub

```bash
git init
git add .
git commit -m "Prima versione app Android"
git branch -M main
git remote add origin https://github.com/TUO-ACCOUNT/dieta-allenamento.git
git push -u origin main
```

Dopo aver caricato il progetto su GitHub puoi continuare a modificarlo e generare nuovi APK con EAS.

## Nota tecnica

L'app usa il file HTML originale come contenuto della WebView. Questo permette di preservare l'interfaccia e la logica già presenti nel file, invece di ricostruirle da zero. Il file originale è conservato in `assets/app.html`; per il runtime viene incorporato anche in `src/appHtml.js`.
