# Galdralag: guida all'installazione

Modlist gratuita per **Skyrim Special Edition**, basata su **Requiem**. Testi in **italiano** o in **inglese**, voci originali inglesi.

[English version below](#english)

---

## 1. Prima di cominciare

### Che cosa ti serve

| Cosa | Dettaglio |
|---|---|
| Sistema | Windows a 64 bit |
| Gioco | **Skyrim Special Edition su Steam**, con i contenuti dell'**Anniversary Edition** |
| Versione del gioco | **1.7.104** su Steam. Il pack crea da sé la sua copia 1.6.1170 e **non tocca** il tuo gioco |
| Lingua su Steam | **English**, anche se giocherai in italiano |
| Programma | **Wabbajack**, ultima versione |
| Account | **Nexus Mods**. Con il Premium i download sono automatici; senza, vanno confermati uno per uno (sono migliaia) |
| Spazio | circa **310 GB** installati e **230 GB** di download: tieni liberi **almeno 560 GB** su un SSD |
| Tempo | molte ore, secondo la tua linea |

Il pack è pesante. **Consigliati:** scheda video con 16 GB di memoria video e 64 GB di RAM (è il PC su cui è stato provato). I requisiti minimi non sono stati misurati.

### Prepara Steam

1. Apri Steam e vai nella **Libreria**.
2. Clic destro su **Skyrim Special Edition** → **Proprietà**.
3. Scheda **Generali** (o **Lingua**) → scegli **English**.
4. Scheda **Aggiornamenti** → **Aggiorna solo quando avvio il gioco**.
5. Aspetta che Steam finisca di scaricare.
6. Avvia il gioco **una volta** fino al menu principale, lascia che scarichi i contenuti dell'Anniversary Edition. Se il pulsante di download non compare, scaricali dalla voce Creation Club del menu.
7. Controlla che nella cartella `Data` ci siano i file che iniziano per `cc`; poi chiudi il gioco. **Senza quei file non andare avanti.**

### Prepara il PC

1. Installa **Microsoft Visual C++ Redistributable x64** (la versione più recente, dal sito Microsoft).
2. **File di paging:** Windows + R → `sysdm.cpl` → Avanzate → Prestazioni: Impostazioni → Avanzate → Cambia. Togli la gestione automatica, sul disco del pack metti dimensioni personalizzate **40960 – 40960 MB**, premi Imposta e riavvia.
3. **NVIDIA:** Pannello di controllo → Gestisci le impostazioni 3D → Impostazioni programma → `skyrimse.exe` → alimentazione: **Preferisci prestazioni massime**.
4. Se l'antivirus blocca file durante l'installazione, aggiungi un'eccezione per la cartella di Galdralag.

---

## 2. Installazione

1. Scarica **Wabbajack** e mettilo in una cartella tutta sua, per esempio `D:\Wabbajack`.
2. Avvialo ed entra con il tuo account **Nexus Mods**.
3. Scegli **Galdralag** dalla galleria. Se hai ricevuto il file `.wabbajack`, usa l'installazione da file.
4. **Cartella di installazione:** una cartella **vuota**, per esempio `D:\Galdralag`.
   - Non usare `Programmi`, il Desktop, `Documenti`, cartelle di OneDrive o la cartella di Steam.
5. **Cartella dei download:** per esempio `D:\Galdralag\downloads`.
6. Premi **Install** e lascia il PC acceso.
7. Se l'installazione si ferma, **premi di nuovo Install** con le stesse cartelle: riparte da dove era arrivata.

---

### Hai già la 1.0?

In Wabbajack scegli di nuovo **Galdralag** e installa nella **stessa cartella** di prima, con la stessa cartella dei download. Poi **rifai i due passaggi a mano** qui sotto (ENB e PGPatcher).

### ENB: un passaggio a mano (obbligatorio, una volta sola)

La licenza di ENB non permette di scaricarlo in automatico.

1. Apri [la pagina di ENB](http://enbdev.com/download_mod_tesskyrimse.html) e scarica **v0.504**.
2. Nello zip apri la cartella `WrapperVersion`.
3. In Mod Organizer: tasto destro su **ENBSeries Binaries** > **Apri in Esplora file**.
4. Apri la cartella `Root` (c’è già) e copia dentro **solo** `d3d11.dll` e `d3dcompiler_46e.dll`.

### PGPatcher: un passaggio a mano (obbligatorio, una volta sola)

Crea sul tuo PC i file delle superfici in rilievo. Senza, il gioco non va avviato.

1. Apri `ModOrganizer.exe` e scegli il **profilo della lingua in cui giocherai** (**Default** = italiano, **English** = inglese).
2. In alto a destra scegli **PGPatcher** e premi **Esegui**.
3. Senza cambiare le impostazioni, premi **Start Patching** e aspetta la fine. Poi chiudi PGPatcher.
4. In Mod Organizer, nella lista di destra, metti la spunta a **PGPatcher.esp** e **PG_1.esp**.

---

## 3. Primo avvio

1. Tieni **Steam aperto**.
2. Apri `ModOrganizer.exe` nella cartella installata.
3. In alto a sinistra scegli il **profilo**:
   - **Default** = italiano
   - **English** = inglese
4. In alto a destra scegli **SKSE** e premi **Esegui**.
5. **Aspetta:** prima del menu principale passano diversi minuti (sul PC di prova circa quattro). Non chiudere la finestra.
6. Nel menu scegli **Nuova**.

Avvia sempre il gioco da Mod Organizer, **mai da Steam**.

---

## 4. La nuova partita, passo per passo

| Passo | Cosa fare |
|---|---|
| 1. Personaggio | Crea il tuo aspetto, premi **R** e conferma |
| 2. Introduzione | Premi **OK** |
| 3. Abilità | Scegli **3 maggiori** e poi **6 minori** (clic o tasto **E**), poi **R** per confermare |
| 4. Segno | Scegli il tuo segno zodiacale e premi **Conferma** |
| 5. Religione | Leggi il messaggio e scegli una divinità, oppure **Nessuno** |
| 6. Tratti | Scegli **2 tratti** e premi **Conferma** |
| 7. Modalità | **Flokkr** (più morbida, consigliata a chi non conosce Requiem) o **Drápa** (sfida piena) |

Poi aspetta qualche minuto: le voci di **Configurazione mod** si registrano da sole (sono più di cento).

Salva spesso: in questo pack si muore facilmente.

---

## 5. Comandi principali

Premi **F11** in gioco per vedere tutti i tasti.

| Azione | Tasto | Azione | Tasto |
|---|---|---|---|
| Usa | **E** | Inventario | **I** |
| Estrai / riponi l'arma | **R** | Magia | **P** |
| Salta | **Spazio** | Mappa | **M** |
| Scatto | **Shift** | Diario | **J** |
| Furtività | **Ctrl** | Personaggio | **Tab** |
| Schivata | **Alt** | Preferiti | **Q** |
| Potere / Urlo | **Z** | Attendi | **T** |
| Ruota rapida | **G** | Bestiario | **K** |
| Salva rapido | **F5** | Carica rapido | **F9** |

- **Configurazione mod:** **Esc** → **Sistema** → **Configurazione mod**.
- **Sostenitori:** **Esc** → **Sistema** → **Patreon**.

---

## 6. Se qualcosa non va

| Problema | Soluzione |
|---|---|
| Wabbajack segnala **file del gioco mancanti o diversi** | Controlla lingua **English**, versione **1.7.104**, contenuti Anniversary scaricati. In Steam usa **Verifica integrità**, poi riprova |
| Steam ha **aggiornato Skyrim** oltre la 1.7.104 | Il gioco già installato continua a funzionare. Per installare da capo aspetta una versione aggiornata del pack |
| Un **download** fallisce | Premi di nuovo **Install** |
| Il gioco **non parte** | Avvialo da Mod Organizer con **SKSE**, con Steam aperto |
| I testi sono nella **lingua sbagliata** | Controlla il profilo in Mod Organizer: **Default** italiano, **English** inglese |
| Il menu **non compare** subito | È normale: aspetta alcuni minuti |

Non aggiornare le singole mod e non cambiarne l'ordine: la compatibilità è garantita solo sulla lista così com'è. Per cambiare lingua è meglio iniziare una nuova partita.

---

## 7. Crediti

Galdralag è fatto di lavoro altrui: ogni mod appartiene al suo autore e viene scaricata dalla sua pagina.

- **biggieboss**: file di patch, impostazioni e piccole funzioni, inclusi con il suo permesso.
- **Seb263** (MCM Unlocked, licenza GPL): incluso con il suo permesso, con una frase adattata all'italiano.
- **aaa3561080** (Cabbage ENB, [pagina](https://www.nexusmods.com/skyrimspecialedition/mods/103042)): file ENB inclusi con il suo permesso; non vanno ridistribuiti da soli.
- **ItzIvy** ([Tears of Kyne](https://www.nexusmods.com/skyrimspecialedition/mods/181212)): menu delle impostazioni tradotto in italiano con il suo permesso.
- Gli autori di tutte le mod presenti nella lista.
- Gli autori delle traduzioni italiane pubblicate su Nexus e usate qui.

Il pack è **gratuito**. Chi vuole sostenere il lavoro di traduzione può farlo su `patreon.com/galdralag_traduzioni`: chi dona ha il nome nella sezione Patreon dentro il gioco, visibile a tutti; il pack resta uguale per tutti.

---

<a id="english"></a>

# Galdralag: installation guide (English)

A free **Skyrim Special Edition** modlist built on **Requiem**, playable in **English** or **Italian**, with the original English voices.

## 1. Requirements

| Item | Detail |
|---|---|
| System | 64-bit Windows |
| Game | **Skyrim Special Edition on Steam** with the **Anniversary Edition** content |
| Game version | Steam **1.7.104**. The list builds its own 1.6.1170 copy and **does not touch** your game |
| Steam language | **English** |
| Tool | Latest **Wabbajack** |
| Account | **Nexus Mods** (Premium downloads automatically; free accounts must confirm thousands of files) |
| Disk | about **310 GB** installed plus **230 GB** of downloads: keep **560 GB** free on an SSD |

Recommended: 16 GB VRAM and 64 GB RAM (the test PC). Minimum requirements have not been measured.

## 2. Prepare Steam

1. Library → right-click **Skyrim Special Edition** → **Properties**.
2. Set the language to **English**.
3. Updates → **Only update this game when I launch it**.
4. Start the game once, let it download the Anniversary content, then close it.
5. The `Data` folder must hold the `cc*` Creation Club files.
6. Page file on the pack drive: custom size **40960 MB** (initial and maximum), then restart.
7. NVIDIA Control Panel → Program Settings → `skyrimse.exe` → **Prefer maximum performance**.

## 3. Install

1. Put Wabbajack in its own folder and log in to Nexus Mods.
2. Choose **Galdralag** in the gallery, or install from the `.wabbajack` file.
3. Pick an **empty** folder outside Program Files, Desktop, Documents, OneDrive and Steam, for example `D:\Galdralag`.
4. Press **Install**. If it stops, press **Install** again with the same folders.

### Already on 1.0?

Pick **Galdralag** again in Wabbajack and install into the **same folder**, with the same downloads folder. Then **repeat the two manual steps** below (ENB and PGPatcher).

### ENB: one manual step (required, once)

The ENB licence does not allow automatic download.

1. Open [the ENB page](http://enbdev.com/download_mod_tesskyrimse.html) and download **v0.504**.
2. In the zip open the `WrapperVersion` folder.
3. In Mod Organizer: right click **ENBSeries Binaries** > **Open in Explorer**.
4. Copy **only** `d3d11.dll` and `d3dcompiler_46e.dll` into the `Root` folder (already there).

### PGPatcher: one manual step (required, once)

It builds the raised-surface files on your PC. Do not start the game without it.

1. Open `ModOrganizer.exe` and choose the **profile of the language you will play** (**English** or **Default** for Italian).
2. Top right, choose **PGPatcher** and press **Run**.
3. Keep the settings, press **Start Patching**, wait for it to finish and close PGPatcher.
4. In Mod Organizer, in the right pane, tick **PGPatcher.esp** and **PG_1.esp**.

## 4. First launch

1. Keep **Steam** running.
2. Open `ModOrganizer.exe`, choose the **English** profile, select **SKSE** and press **Run**.
3. Wait several minutes for the main menu, then choose **New**.
4. Create your character (**R** to finish), pick **3 major and 6 minor skills** (click or **E**, then **R**), your birthsign, a deity or **None**, **2 traits**, then **Flokkr** (gentler) or **Drápa** (full challenge).

## 5. Controls

**F11** shows every key. **Esc → System** holds **Mod Configuration** and **Patreon** (supporters).

## 6. Troubleshooting

- **Missing or mismatched game files:** language English, version 1.7.104, Anniversary content downloaded, then verify the game files in Steam and retry.
- **A download fails:** press **Install** again.
- **The game does not start:** run **SKSE** from Mod Organizer with Steam open.
- **Wrong language:** check the profile (`English` or `Default`).

Do not update individual mods or change the load order.

## 7. Credits

Every mod belongs to its author. **biggieboss** gave permission to include their patch files and settings. **Seb263** (MCM Unlocked, GPL) gave permission; one phrase was adapted for the Italian profile. **aaa3561080** ([Cabbage ENB](https://www.nexusmods.com/skyrimspecialedition/mods/103042)) gave permission to include the needed ENB files; they must not be redistributed on their own. **ItzIvy** ([Tears of Kyne](https://www.nexusmods.com/skyrimspecialedition/mods/181212)) gave permission to translate the settings menu into Italian. The pack is free; donors’ names appear in the in-game Patreon section; the list stays the same for everyone.
