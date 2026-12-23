<p align="center"><img src="assets/logo-512.png" alt="Logo di Vintory" width="110"></p>

<h1 align="center">Vintory</h1>

<p align="center"><b>L'annuncio sparisce da Vinted, la tua copia no.</b><br>
Testi, prezzo, taglia, condizioni e tutte le foto dei tuoi annunci, archiviati dentro il browser.</p>

<p align="center">
  <a href="https://github.com/MashaUP/Vintory/actions/workflows/ci.yml"><img src="https://github.com/MashaUP/Vintory/actions/workflows/ci.yml/badge.svg" alt="Controlli"></a>
  <img src="https://img.shields.io/badge/verso_Vinted-solo_lettura-6b46f2" alt="Solo lettura verso Vinted">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licenza-MIT-lightgrey" alt="Licenza MIT"></a>
</p>

![L'archivio degli annunci](docs/screenshots/archivio.png)

<p align="center"><sub>Schermate con annunci inventati: le foto sono disegni.</sub></p>

**Versione 1.2.2** · Chrome, Edge e Brave · nessun account, nessun server. Vintory non pubblica, non modifica e non elimina niente su Vinted: nel codice c'è un controllo che lo verifica a ogni versione.

## Cosa ci fai

- **Salvi un annuncio** dalla sua pagina o dall'icona. Il badge dice se è da salvare (`+`), già salvato (`✓`) o cambiato su Vinted dopo il salvataggio (`!`).
- **Salvi tutto l'armadio** con «Importa il mio armadio»: vedi l'anteprima, scegli, parte. Se chiudi il browser a metà, riprende.
- **Tieni il conto** con «Controlla il mio armadio»: annunci nuovi, venduti, eliminati e modificati rispetto alla tua copia.
- **Ritrovi** per testo, marca, taglia, colore, prezzo; con preferiti, collezioni e filtri salvati.
- **Riusi**: «Prepara» apre una copia modificabile con i tuoi modelli di descrizione e lo ZIP delle foto. Con «Per Vinted_Relist» passi annunci e foto a [Vinted_Relist](https://github.com/MashaUP/Vinted_Relist).

<img src="docs/screenshots/scheda.png" width="70%" alt="La scheda di un annuncio con foto, dati e azioni"> <img src="docs/screenshots/popup.png" width="26%" alt="Il popup con gli ultimi annunci salvati">

<details>
<summary><b>Tutte le funzioni</b></summary>

| Area | Cosa c'è |
|---|---|
| Salvataggio | pulsante nella pagina e nel popup, badge, nessun doppione, avviso e sezione a parte per gli annunci non tuoi |
| Importazione | anteprima, «solo i nuovi», «solo attivi», ripresa dopo un'interruzione, cronologia con l'esito di ogni annuncio |
| Scheda | tutti i dati, foto alla massima risoluzione con zoom, dati tecnici originali, note private, campi personalizzati |
| Modifiche | cambi solo la copia; restano le ultime 30 versioni e si torna sempre ai dati originali |
| Confronto | «Aggiorna da Vinted» mostra le differenze campo per campo e applica solo ciò che spunti |
| Controlli | «il link funziona ancora?», integrità delle foto con riscaricamento, annunci simili |
| Organizzazione | griglia e lista, selezione multipla, preferiti, collezioni, cestino con ripristino per 30 giorni |
| Backup | ZIP completo, ripristino, unione senza doppioni, promemoria, copia automatica, Google Drive cifrato, CSV ed Excel |
| Altro | statistiche, tema chiaro e scuro, «Cerca aggiornamento» |

</details>

## Installazione

1. Scarica **`Vintory-1.2.2.zip`** da questa pagina ed estrailo: ottieni la cartella `Vintory`.
2. Apri `chrome://extensions` (oppure `brave://extensions` o `edge://extensions`) e attiva la **Modalità sviluppatore**.
3. **Carica estensione non pacchettizzata** e scegli la cartella `Vintory`.

Per aggiornare: **Cerca aggiornamento** scarica il nuovo zip; estrailo sopra la stessa cartella e premi **Installa l'aggiornamento**. L'archivio non viene toccato.

> [!CAUTION]
> **Fai un backup.** L'archivio vive dentro il browser: se rimuovi l'estensione, sparisce. Usa **Backup › Crea backup (ZIP)** e tieni il file altrove. Vintory te lo ricorda.

## Prima di usarla

> [!NOTE]
> Le [condizioni di Vinted](https://legal-assets.vinted.com/legal/terms/it/it-IT/terms-and-conditions-v14.pdf) (sezione 6, in vigore dal 5 ottobre 2026) vietano gli strumenti esterni non autorizzati, anche quelli che leggono soltanto. Vintory è pensato per i **tuoi** annunci, con ritmi lenti e senza pubblicare nulla, ma la scelta di usarlo resta tua.

- **Provata poco su Vinted vero.** Le prove automatiche usano un Vinted simulato, aggiornato con quanto visto sul sito nella 1.0.0. Vintory usa le richieste interne del sito, non un'API ufficiale: se il formato cambia lo dice, invece di salvare dati incompleti.
- **Si ferma, non aggira.** Davanti a CAPTCHA, errori 403 o 429 lascia il campo a te.
- **Categorie.** Vinted fornisce solo un numero: Vintory legge il nome dalla pagina di un annuncio e lo applica agli altri.
- **Limiti dei backup.** Uno ZIP arriva a 4 GB e 65 535 file: oltre, esporta per collezioni. Il backup su Google Drive è cifrato con una tua password; **senza password non si apre**, nemmeno per Vintory. Su Brave, per salvare in una cartella a scelta va attivata «File System Access API» in `brave://flags`.

Tutto resta sul tuo computer. Le uniche richieste vanno a Vinted, in lettura, al suo archivio di foto e a GitHub per gli aggiornamenti: [SECURITY.md](SECURITY.md).

## Sviluppo

JavaScript puro a moduli ES, nessuna dipendenza a runtime, nessuna build.

```bash
npm ci
npm test               # controlli, ESLint e 52 test di unità
npm run test:e2e       # 27 scenari in Chrome contro il Vinted simulato (Python e Playwright)
npm run package        # crea gli zip in dist/
```

[Architettura](docs/ARCHITECTURE.md) · [Ponte con Vinted_Relist](docs/RELIST_BRIDGE.md) · [Piano di prova](docs/TEST_PLAN.md) · [Rilascio](docs/RELEASE.md) · [Novità](CHANGELOG.md)

---

[Segnala un problema o un'idea](https://github.com/MashaUP/Vintory/issues/new/choose) · [Discord](https://discord.gg/EPsbQCuAkx) · [Ko-fi](https://ko-fi.com/mashaup) · [Licenza MIT](LICENSE). Vintory non è affiliato a Vinted.
