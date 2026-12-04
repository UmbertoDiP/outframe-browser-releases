# Outframe Browser — artefatti di anteprima

Questo repository contiene **solo gli artefatti** (installer e checksum) delle versioni di anteprima
di Outframe Browser. Il codice non e' qui.

- Sito: https://outframe-browser.pages.dev
- Requisiti: Windows 10/11 a 64 bit
- Ogni release pubblica il file `OutframeBrowserSetup.exe` con il suo **SHA-256** nelle note.

## Installazione

1. Scarica `OutframeBrowserSetup.exe` dalla release piu' recente.
2. Verifica l'hash indicato nelle note della release:
   `Get-FileHash .\OutframeBrowserSetup.exe -Algorithm SHA256`
3. Esegui l'installer. L'app si installa nella cartella utente, senza permessi di amministratore.

L'installer non e' firmato digitalmente: Windows puo' mostrare l'avviso SmartScreen
("Windows ha protetto il PC"). Confronta l'hash prima di procedere.

## Disinstallazione

Impostazioni di Windows > App > App e funzionalita' > Outframe Browser > Disinstalla. I dati locali
restano nella cartella dati dell'app finche' non la cancelli a mano.
