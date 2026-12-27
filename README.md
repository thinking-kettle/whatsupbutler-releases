<h1 align="center">What'sUp Butler · Release Windows</h1>

<p align="center">
  <b>Installer ufficiali per Windows</b> · <b>Versione 1.4.0</b>
</p>

---

Questo repository raccoglie gli **installer ufficiali Windows** di **What'sUp Butler**, il task manager di [Thinking Kettle](https://thinkingkettle.it). Per ogni versione trovi l'installer `.msi` e il relativo file di checksum `.sha256`, con cui verificare che il download sia integro.

Il pacchetto MSIX per il Microsoft Store non viene pubblicato qui.

## 🪟 Ultima release: What'sUp Butler 1.4.0

- **Release:** [desktop-v1.4.0](https://github.com/thinking-kettle/whatsupbutler-releases/releases/tag/desktop-v1.4.0)
- **Download diretto:** [What.sUp.Butler-1.4.0.msi](https://github.com/thinking-kettle/whatsupbutler-releases/releases/download/desktop-v1.4.0/What.sUp.Butler-1.4.0.msi) (107,8 MB) per Windows 10 o 11 (x64)
- **Checksum:** [What.sUp.Butler-1.4.0.msi.sha256](https://github.com/thinking-kettle/whatsupbutler-releases/releases/download/desktop-v1.4.0/What.sUp.Butler-1.4.0.msi.sha256)
- **Microsoft Store:** [What'sUp Butler su Microsoft Store](https://apps.microsoft.com/detail/9P69RWRBSLLQ)

L'installer MSI è per l'utente corrente: non servono diritti di amministratore e il runtime Java è già incluso. Usa lo stesso UpgradeCode della 1.0.0 e sostituisce le installazioni 1.0.x, 1.1.0, 1.1.1, 1.2.0 e 1.3.0; i dati in `%APPDATA%\WhatsUpButler` restano.

### ✅ Verifica del checksum

Dopo aver scaricato l'MSI e il file `.sha256` nella stessa cartella, apri PowerShell in quella cartella e confronta i due valori:

```powershell
(Get-FileHash .\What.sUp.Butler-1.4.0.msi -Algorithm SHA256).Hash
Get-Content .\What.sUp.Butler-1.4.0.msi.sha256
```

Il valore atteso per `What.sUp.Butler-1.4.0.msi` è:

```
2b1213b4aa1fb70d7e1659a22f1dcee0c4f705a192f65d08c23b9ec71c39bd0d
```

Se i due valori coincidono (maiuscole e minuscole non contano), il file scaricato è integro. Il file `.sha256` riporta il nome originale `What'sUp Butler-1.4.0.msi`: conta solo l'hash.

### ⚠️ Nota su SmartScreen

L'installer MSI scaricato da GitHub non è firmato: al primo avvio Windows può mostrare SmartScreen. Fai clic su **«Ulteriori informazioni»** e poi su **«Esegui comunque»**. L'avvertenza riguarda solo l'installer MSI, non la versione del Microsoft Store.

## 🆕 Novità della versione 1.4.0

- 🔎 **Ricerca testuale globale** su Lista e Timeline: trova subito i task attivi, rimandati, completati e archiviati, cercando nel titolo, nelle note, nei tag e nelle sotto-attività.
- 🔁 **Task ricorrenti flessibili:** cadenze fisse (ogni giorno, settimana, mese, anno o ogni N giorni) oppure «N giorni dopo il completamento». Al completamento l'occorrenza chiusa va nello storico Completati e nasce subito la successiva.
- 🔔 **Avvisi multimediali alla scadenza:** un suono personalizzato (su Windows anche `.mp3` e `.m4a`) e un'immagine o GIF animata nel popup alla scadenza, con **promemoria persistente**.
- 📞 **Azioni salvate:** scorciatoie `tel:` e `mailto:` sul task.
- 📤 **Export CSV e condivisione:** esporta i task in un file CSV locale e condividi un singolo task come testo o come file `.ics`.
- ⭐ **Schermata dedicata «Piano Pro».**
- 🔄 **Sincronizzazione più affidabile:** se cambi cartella o account di sincronizzazione, o scolleghi la cartella, lo stato locale della sincronizzazione viene azzerato automaticamente.

Le note di rilascio complete, in italiano e in inglese, sono nella [pagina della release](https://github.com/thinking-kettle/whatsupbutler-releases/releases/tag/desktop-v1.4.0).

## 🤖 Android 1.4.0

La versione Android 1.4.0 è in **test chiuso (Alpha)** su Google Play. Per installarla segui i due passaggi in quest'ordine:

1. **Aderisci al test chiuso.** Apri [la pagina di adesione al test](https://play.google.com/apps/testing/com.whatsupbutler.app) con lo **stesso account Google** usato sul telefono Android e comunicato per il test, poi conferma con **«Diventa un tester»**.
2. **Installa dal Play Store.** Solo dopo l'adesione, apri [What'sUp Butler su Google Play](https://play.google.com/store/apps/details?id=com.whatsupbutler.app) e installa l'app.

> Se apri la scheda del Play Store prima di aver aderito, o con un account Google diverso, lo store mostra «Elemento non trovato». Una volta installata, gli aggiornamenti arrivano automaticamente dal Play Store.

Non sei ancora beta tester? [Iscriviti al beta test](https://thinkingkettle.it/progetti/whatsup-butler/guida/#beta).

## 🔗 Link utili

- 🌐 [Pagina del progetto](https://thinkingkettle.it/progetti/whatsup-butler/)
- 📖 [Guida e iscrizione al beta test](https://thinkingkettle.it/progetti/whatsup-butler/guida/#beta)
- 🎩 [Vetrina pubblica su GitHub](https://github.com/ebravi/whatsup-butler)
- 🔒 [Informativa privacy](https://thinkingkettle.it/privacy/) · [Privacy policy (EN)](https://thinkingkettle.it/privacy/en/)
- 🗂️ [Tutte le release](https://github.com/thinking-kettle/whatsupbutler-releases/releases)

---

<p align="center">
  Fatto con ☕ da <a href="https://thinkingkettle.it"><b>Thinking Kettle</b></a> · <i>Where ideas come to a boil.</i>
</p>
