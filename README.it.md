<p align="center"><img src="docs/logo.png" width="128" alt="Logo ZTLive"></p>

# ZTLive

[English](README.md) · **Italiano**

App iOS che avvisa quando ti avvicini a una ZTL di Milano (Area C, Area B, ZTL locali) o di Roma (Centro Storico, Tridente, Trastevere, San Lorenzo, Testaccio, Monti) mentre navighi con Google Maps, in auto o in moto.

Gli avvisi arrivano come **Live Activity**, visibile su CarPlay, schermata di blocco e Dynamic Island, e opzionalmente a voce.

<p align="center"><img src="docs/demo.gif" width="640" alt="Demo di ZTLive"></p>
<p align="center"><sub>Animazione dimostrativa: avvicinandosi a un varco di Area C l'avviso diventa arancione e poi rosso; svoltando prima del varco torna via libera.</sub></p>

## Funzioni

- **Varchi di Area C e Area B** dagli open data del Comune di Milano: avviso circa 400 m prima del varco nella direzione di marcia, livello "imminente" sotto i 120 m.
- **ZTL locali e aree pedonali** (Brera, Sarpi, Navigli, Ticinese…): avviso quando la direzione di marcia porta dentro la zona, fino a 300 m prima.
- **ZTL di Roma**: Centro Storico diurna e notturna, Monti, Tridente (A1), Trastevere diurna e notturna, San Lorenzo e Testaccio, dai confini pubblicati da Roma Servizi per la Mobilità. Gli orari sono quelli ufficiali, con festivi, notturne sospese ad agosto e giorni in più da maggio a ottobre; in moto si entra ovunque tranne nel Tridente. La Fascia Verde non è inclusa: riguarda solo i veicoli più inquinanti.
- **Orari**: Area B e C nei feriali 7:30–19:30, festivi esclusi (nazionali e Sant'Ambrogio). Per ZTL e aree pedonali valgono gli orari riportati nelle note del dataset; dove mancano la zona è considerata sempre attiva.
- **Auto o moto**: in moto si ignorano l'Area C e le zone in cui le deroghe ammettono le moto. Il veicolo viene riconosciuto dal dispositivo collegato (CarPlay, interfono) dopo averlo scelto una volta.
- **Live Activity** colorata (arancione in avvicinamento, rosso se imminente), visibile su CarPlay anche sopra Google Maps; a strada libera si riduce a un piccolo scudo verde.
- **Avvisi vocali** opzionali, che abbassano per un attimo la navigazione o la musica.
- **Controllo del percorso prima di partire**: condividi un percorso da Google Maps a ZTLive (Condividi → ZTLive) o incollane il link nella scheda *Percorso*. ZTLive lo ricalcola con Apple Maps, elenca le zone attraversate con l'orario stimato di passaggio e, se un'alternativa di Apple Maps le evita, riapre Google Maps con tappe che la seguono.
- **Cambio di mezzo prima della zona**: se il percorso entra in una ZTL, ZTLive propone due link per Google Maps: lo stesso percorso in auto fino a circa 50 m prima dell'ingresso, poi a piedi, in bici o con i mezzi fino alla destinazione.
- **Destinazione in area pedonale**: se il luogo cercato è dentro una zona in cui il percorso in auto non entra (per esempio Piazza del Duomo), lo segnala con i metri da fare senza auto e lo stesso doppio link.
- **Area C spenta**: fuori orario il controllo lo dice, con il momento in cui riapre (per esempio "riapre lunedì alle 7:30").
- **Dati sempre aggiornati**: varchi e zone si aggiornano da soli, senza reinstallare l'app (vedi [Dati](#dati)).
- **Simulazione** per provare Live Activity e CarPlay da fermi.

**[Scarica ZTLive sull'App Store](https://apps.apple.com/it/app/ztlive/id6835826176)**: gratis per iPhone, disponibile in Italia.

Sito con la mappa interattiva delle ZTL: [ztlive.it](https://ztlive.it).

Verificato su iPhone 15 Pro Max con iOS 27.0.1: aggiornamento in background con Google Maps aperto, CarPlay in auto e sul TFT di una Honda Africa Twin (audio nel casco con interfono collegato).

## Struttura

| Percorso | Contenuto |
|---|---|
| `Packages/ZTLCore` | Logica pura (geometria, varchi, orari), testata anche su Linux |
| `App` | App SwiftUI: GPS in background, Live Activity, voce |
| `Widget` | Estensione con la grafica della Live Activity |
| `RouteCheck` | Controllo percorso (link di Google Maps → percorsi Apple Maps → zone attraversate), condiviso da app ed estensione di condivisione |
| `ShareExtension` | Estensione "Condividi → ZTLive" che riceve i percorsi da Google Maps |
| `Shared` | Modello dati condiviso tra app ed estensione |
| `Resources` | Varchi (GeoJSON del Comune) e zone locali (`zone_locali.json`) |
| `site/` | Sito [ztlive.it](https://ztlive.it): mappa interattiva delle ZTL (`tools/build_site_map.py`, da OpenStreetMap e dati del Comune) e pagine su Cleitext (`site/build_site.py`) |
| `tools/make_artwork.py` | Rigenera icona, logo e GIF dimostrativa |
| `tools/build_zone_data.py` | Scarica i varchi e rigenera `zone_locali.json` dal dataset ds51, con orari ed esclusioni |
| `project.yml` | Definizione del progetto per XcodeGen |

## Build

Non serve un Mac: ogni push su `main` compila l'app su GitHub Actions. L'IPA non firmata viene pubblicata nella release [`prototype`](../../releases/tag/prototype); quando cambia la versione, la build firmata va su TestFlight e da lì all'App Store (`testflight.yml`).

I test della logica si possono eseguire ovunque ci sia Swift:

```sh
swift test --package-path Packages/ZTLCore
```

## Installazione

Il modo più semplice è l'[App Store](https://apps.apple.com/it/app/ztlive/id6835826176). Per provare una build compilata da te puoi usare SideStore:

1. Installa [SideStore](https://sidestore.io) sull'iPhone seguendo la guida ufficiale. La configurazione iniziale richiede un computer, anche Linux.
2. Dall'iPhone scarica `ZTLive.ipa` dalla release `prototype`.
3. In SideStore: **My Apps → +** e scegli il file scaricato.
4. SideStore rinnova la firma ogni 7 giorni in automatico.
5. Al primo avvio concedi la posizione. Controlla anche che le Live Activity siano attive in Impostazioni → ZTLive.

## Dati

Milano: [Portale Open Data del Comune di Milano](https://dati.comune.milano.it), licenza CC BY 4.0.

- [Varchi Area C](https://dati.comune.milano.it/dataset/ds82_infogeo_varchi_elettronici_localizzazione_) (ds82)
- [Varchi Area B](https://dati.comune.milano.it/dataset/ds959-varchi-areab) (ds959)
- [Aree pedonali e ZTL](https://dati.comune.milano.it/dataset/ds51_trafficotrasporti_aree_pedonali_ztl) (ds51)

Roma: [Open data di Roma Servizi per la Mobilità](https://data-rsm.opendata.arcgis.com), licenza CC BY 4.0: confini delle ZTL Centro Storico (diurna e notturna, con Monti), Tridente, Trastevere, San Lorenzo e Testaccio, convertiti in `zone_roma.json`. Gli orari, che il dataset non contiene, sono trascritti da [romamobilita.it](https://romamobilita.it/muoversi-a-roma/ztl-in-centro/).

Per aggiornare i dati a mano: `python3 tools/build_zone_data.py`. GitHub Actions lo esegue ogni lunedì (`update-data.yml`) e salva i file se sono cambiati; l'app li scarica all'avvio (al massimo ogni 6 ore, o trascinando in basso la schermata Avvisi) e senza connessione usa quelli inclusi.

Le informazioni hanno valore indicativo: fanno fede la segnaletica e gli atti ufficiali del Comune. Varchi, orari e percorsi possono cambiare o contenere errori, e l'autore non risponde di multe, percorsi sbagliati o modifiche non ancora recepite.

## Licenza

ZTLive è software libero: lo puoi usare, studiare, modificare e ridistribuire secondo la [GNU General Public License versione 3](LICENSE) o, a tua scelta, una versione successiva (GPL-3.0-or-later).

Con un [permesso aggiuntivo](APP-STORE-EXCEPTION.md) (sezione 7 della GPLv3) l'app, anche modificata, si può distribuire tramite App Store e TestFlight, purché il codice sorgente resti disponibile con la stessa licenza.

Copyright (C) 2026 Serafino Christian. I dati hanno licenze proprie: CC BY 4.0 per gli open data del Comune di Milano e di Roma Servizi per la Mobilità, ODbL per i dati di © OpenStreetMap usati nella mappa del sito.
