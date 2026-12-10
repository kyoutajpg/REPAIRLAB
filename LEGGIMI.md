# Banco Ottico – APK per Android

Questa cartella contiene l'app dentro un guscio Android. L'APK lo compila GitHub al posto tuo: non devi installare nulla sul computer.

## Passi (una volta sola)
1. Su github.com crea un repository nuovo (anche privato): **New**.
2. Carica tutti i file di questa cartella: **uploading an existing file**, poi trascina dentro tutto il contenuto e premi **Commit**.
   - Se la cartella nascosta `.github` non viene caricata (succede su Mac), vai su **Add file → Create new file**, scrivi come nome `.github/workflows/android.yml` e incolla il contenuto di `COPIA-android.yml`.
3. Apri il tab **Actions** → **Crea l'APK** → **Run workflow**. Dopo 5–8 minuti compare un file da scaricare in fondo alla pagina del lavoro: `banco-ottico-apk`.
4. Decomprimi: dentro c'è `app-debug.apk`. Mandalo al telefono, consenti "Installa app sconosciute" quando Android lo chiede, e aprilo.

## Aggiornare l'app
Sostituisci `www/index.html` con la versione nuova (su GitHub: apri il file → matita → carica), poi rilancia "Crea l'APK".

## Cose da sapere
- Funziona anche senza internet: il 3D, i modelli, le guide e il manuale sono dentro il file.
- È un APK di prova (firma di debug): va bene per installarlo sul tuo telefono. Per Google Play servono una firma vera e un account sviluppatore.
- iPhone: non si può fare da qui (serve un Mac e un account Apple).
- Non ho potuto compilarlo in questo ambiente, quindi la prima esecuzione può dare un errore: copia il testo dell'errore da Actions e mandamelo.
