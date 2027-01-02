# Out Run per MSX2, versione migliorata

*(English below)*

L'Out Run per MSX2 del 1988, con la sua grafica, ma più fluido. Progetto amatoriale e gratuito.

![Out Run per MSX2](schermata.png)

> **Qui trovi solo la patch.** La ROM del gioco e i BIOS non li posso includere, quindi serve la tua copia. Grazie per la comprensione!

**Novità della v1.3:** Magical Sound Shower è nella tonalità e alla velocità della sala giochi.

**Novità della v1.2:** senza FM né SCC, le tre canzoni della corsa hanno un nuovo arrangiamento per il **PSG**: accordi ad arpeggio, basso più presente, batteria più viva. La ROM ora è da 1 MB.

**Novità della v1.1:** ora con le tre canzoni classiche, Magical Sound Shower, Passing Breeze e Splash Wave.

## Cosa cambia

- Velocità costante, circa 20 fotogrammi al secondo. Prima rallentava fino a circa 12 quando c'erano molti oggetti
- La Ferrari non sfarfalla quasi più
- Nuova schermata **SELECT TIME** dopo il titolo: EASY (4 secondi in più a tappa), NORMAL (tempi originali), HARD (10 secondi in meno a tappa)
- Strada grigia nelle due tappe in cui si confondeva col resto
- Tolto un lampo arancione fra una tappa e l'altra
- Musica anche senza chip FM: il gioco cerca da solo l'FM, poi l'SCC, poi usa il PSG
- Parte anche con le cartucce che espandono lo slot, dove l'originale finiva nel BASIC

## Cosa serve

- un MSX2, MSX2+ o turbo R con 128 KB di memoria video
- una cartuccia flash con mapper ASCII8 o Konami SCC, oppure un emulatore
- la musica migliore è quella FM (MSX-MUSIC interno o FM-PAC), poi quella SCC

Provato su un Panasonic FS-A1GT e un Sony HB-F700P veri. In emulazione anche su FS-A1ST e FS-A1WSX.

## Come si avvia

> **La ROM di partenza è cambiata.** Ora serve quella con le tre canzoni classiche: la versione MSX2 del 1988 con la patch *Enhanced SMS BGM* di ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, usata prima, ha altre canzoni e non va bene.

1. Scarica [OutRun_MSX2_v1.3_patch.zip](https://github.com/Z80Nomad/outrun-msx2-1988/raw/main/OutRun_MSX2_v1.3_patch.zip)
2. Con [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) applica uno dei due file `.bps` alla tua copia di `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 byte, CRC32 `DE4514C0`)
3. Salva il risultato:

| Patch | Per chi | Mapper | File | CRC32 |
|---|---|---|---|---|
| normale | quasi tutti | ASCII8 | `OUTR88.ROM` | `D101E3AA` |
| SCC cartridge | chi non ha l'FM e carica da una cartuccia con l'SCC dentro, come la MegaFlashROM SCC+ SD | Konami SCC | `OUTR88K.ROM` | `EFA5D7A1` |

Il gioco è identico. Con la musica SCC il tasto **P** passa al PSG e viceversa.

Se lo provi su un altro MSX vero, scrivi in [Issues](../../issues) com'è andata.

## Riuso

Se vuoi partire da qui per migliorarlo o farne qualcosa di simile, sei il benvenuto: basta citare il progetto e, se ti va, farcelo sapere in [Issues](../../issues). Il codice delle modifiche è [qui](https://github.com/Z80Nomad/outrun-msx/tree/main/sorgenti/outrun_1988). Questo vale solo per le nostre modifiche: il gioco originale resta di Sega e la musica FM è di ToughkidCST.

---

## English

The 1988 Out Run for MSX2, with its own graphics, but smoother. A free, non-commercial fan project.

> **This page contains the patch only.** I can't include the game ROM or the BIOS files, so you will need your own copy. Thanks for understanding!

**New in v1.3:** Magical Sound Shower is now in the arcade key and at arcade speed.

**New in v1.2:** without FM or SCC, the three songs of the race have a new **PSG** arrangement: arpeggiated chords, a stronger bass, livelier drums. The ROM is now 1 MB.

**New in v1.1:** now with the three classic songs, Magical Sound Shower, Passing Breeze and Splash Wave.

**What changes**

- Steady speed, about 20 frames per second. It used to slow down to about 12 when there were many objects
- The Ferrari hardly flickers any more
- New **SELECT TIME** screen after the title: EASY (4 more seconds per stage), NORMAL (original time limits), HARD (10 fewer seconds per stage)
- Grey road in the two stages where it blended in
- An orange flash between stages is gone
- Music even without an FM chip: the game looks for FM, then for an SCC, then uses the PSG
- It also starts with cartridges that expand the slot, where the original dropped to BASIC

**You need**

- an MSX2, MSX2+ or turbo R with 128 KB of video memory
- a flash cartridge with ASCII8 or Konami SCC mapper, or an emulator
- the best music is FM (internal MSX-MUSIC or an FM-PAC), then SCC

Tested on a real Panasonic FS-A1GT and a real Sony HB-F700P. On emulator also on the FS-A1ST and FS-A1WSX.

**How to start**

> **The base ROM has changed.** You now need the one with the three classic songs: the 1988 MSX2 version with the *Enhanced SMS BGM* patch by ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, used before, has other songs and will not work.

1. Download [OutRun_MSX2_v1.3_patch.zip](https://github.com/Z80Nomad/outrun-msx2-1988/raw/main/OutRun_MSX2_v1.3_patch.zip)
2. Use [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) to apply one of the two `.bps` files to your own copy of `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 bytes, CRC32 `DE4514C0`)
3. Save the result:

| Patch | For | Mapper | File | CRC32 |
|---|---|---|---|---|
| standard | almost everyone | ASCII8 | `OUTR88.ROM` | `D101E3AA` |
| SCC cartridge | no FM, and loading from a cartridge with its own SCC, such as the MegaFlashROM SCC+ SD | Konami SCC | `OUTR88K.ROM` | `EFA5D7A1` |

The game is the same. With SCC music, the **P** key switches to PSG and back.

If you try it on another real MSX, tell me how it went in [Issues](../../issues).

## Reuse

If you want to build on this, improve it or make something similar, you're welcome to: just credit the project and, if you like, let us know in [Issues](../../issues). The code of the changes is [here](https://github.com/Z80Nomad/outrun-msx/tree/main/sorgenti/outrun_1988). This covers our changes only: the original game belongs to Sega and the FM music is by ToughkidCST.

---

## Crediti / Credits

- Gioco originale / original game: Out Run, Sega / Pony Canyon (1988)
- Versione migliorata / improved version: Livio, con l'aiuto di Claude (AI) / with the help of Claude (AI)
- Musica FM / FM music: "Enhanced SMS BGM", ToughkidCST (2024)

### Grazie a / Thanks to

Marcel Delorme, Gianluca Lazzari, Cristiano Almeida Gonçalves, Rodolphe Carrion e Gius, per le prove, le idee e le segnalazioni.

Marcel Delorme, Gianluca Lazzari, Cristiano Almeida Gonçalves, Rodolphe Carrion and Gius, for their tests, ideas and reports.

Out Run è un marchio di Sega. Progetto amatoriale, non affiliato a Sega.
Out Run is a trademark of Sega. Fan project, not affiliated with Sega.
