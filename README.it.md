# Supporto girevole da mensola per IC-705 – by IU1OLR

Supporto girevole e inclinabile, stampabile in 3D, per appendere un ricetrasmettitore **Icom IC-705** (IC705) sotto una mensola di legno.

Ispirato all'[IC-705 Swivel Mount di Ramus Labs](https://shop.ramuslabs.com/radio-mounts/ic705-swivel-mount/).

🇬🇧 [English version](README.md)

![Supporto per IC-705 sotto una mensola](images/hero.png)

> [!WARNING]
> **Progetto in lavorazione – non ancora provato con la radio.**
> La culla attuale non è ancora stata stampata e verificata su un IC-705 reale. Profondità, bordino e asola del treppiede si basano su stime. Stampa prima la dima e misura la tua radio. La resistenza è stata solo stimata con simulazioni al computer.

## Caratteristiche

- Rotazione di 360°, inclinazione prevista di 45° in su e in giù
- Radio trattenuta da un bordino frontale e dal filetto treppiede da 1/4"-20
- Aperture di ventilazione dietro la radio
- Sei pezzi stampati, senza supporti, adatti alla Bambu Lab A1 mini (piatto 180 × 180 mm)
- Ferramenta comune, senza inserti filettati

| Vista posteriore | Senza radio | Vista esplosa |
|---|---|---|
| ![Vista posteriore](images/back.png) | ![Supporto senza radio](images/mount.png) | ![Vista esplosa](images/exploded.png) |

## File

| Cartella | Contenuto |
|---|---|
| [`3mf/`](3mf) | File di stampa, con pareti e riempimento già impostati per ogni pezzo |
| [`stl/`](stl) | Mesh per qualsiasi slicer, senza impostazioni |
| [`step/`](step) | File CAD, per le modifiche |

[`3mf/ic705-mount-all-parts.3mf`](3mf/ic705-mount-all-parts.3mf) contiene tutti e sei i pezzi, disposti su tre piatti da A1 mini. Se lo slicer li posiziona diversamente, disponili di nuovo senza rotazione automatica. [`3mf/cradle-fit-gauge.3mf`](3mf/cradle-fit-gauge.3mf) è una fetta sottile della culla (circa 26 g) per controllare le misure. Non deve reggere la radio.

## Impostazioni di stampa

![Pezzi stampati](images/parts.png)

| Pezzo | Quantità | Pareti | Riempimento | Lato sul piatto |
|---|---|---|---|---|
| Base (`base`) | 1 | 6 | 100% | Lato mensola (sede esagonale) in basso |
| Forcella (`yoke`) | 1 | 6 | 80% | Capovolta, bracci verso l'alto |
| Culla (`cradle`) | 1 | 6 | 70% | Su un fianco |
| Manopola (`knob`) | 3 | 6 | 100% | Faccia piana in basso, sede esagonale in alto |

- **Materiale:** PETG, circa 860 g in totale, di cui circa 520 g per la culla
- **Altezza strato:** 0,2 mm
- **Supporti:** disattivati. Bambu Studio può segnalare uno sbalzo flottante sulla culla: dipende da brevi ponti nell'asola e nella sede del dado
- Scegli tu il profilo della stampante e del filamento. I file 3MF impostano solo pareti, riempimento, trama del riempimento e altezza dello strato
- Gli STL non contengono impostazioni: inserisci a mano i valori della tabella

## Ferramenta

| Pezzo | Quantità |
|---|---|
| Bullone esagonale M8 × 40, tutto filetto (DIN 933) | 3 |
| Dado autobloccante M8 (DIN 985) | 3 |
| Rondella larga M8, diametro esterno 24 mm (DIN 9021) | 3 |
| Vite da legno 4 × 20 mm a testa svasata | 4 |
| Vite 1/4"-20 UNC × 3/4" da stringere a mano | 1 |
| Rondella per la vite da 1/4", diametro esterno 18 mm, spessore circa 1,6 mm | 1 |

Servono anche colla istantanea, una punta da legno da 2,5 mm e un cacciavite. La mensola deve essere di legno sano, spessa almeno 16 mm.

## Prima di stampare la culla

1. Stampa la dima e spingi la radio tutta indietro. Il bordino deve stare **davanti** al frontale senza coprire i tasti.
2. Misura dallo schienale al centro del foro treppiede: l'asola accetta da 27 a 47 mm.
3. La culla è disegnata per una profondità di 92 mm, frontale compreso e manopole escluse.

## Montaggio

1. Incolla due bulloni in due manopole, sul bordo della testa, e un dado autobloccante nella terza. Non mettere colla sui filetti.
2. Inserisci gli altri due dadi nella culla, con l'anello di nylon verso il centro, e incollane il bordo.
3. Metti il terzo bullone nella base. La testa non deve sporgere dal lato della mensola.
4. Segna i quattro fori, fora a 2,5 mm per 12 mm di profondità e avvita la base sotto la mensola. Usa gli occhiali protettivi.
5. Monta la forcella, una rondella e la manopola con il dado. **Deve sporgere almeno un filetto intero oltre l'anello di nylon.**
6. Monta la culla con una rondella e una manopola per lato. Stringi tutte le manopole solo a mano.
7. Prima di mettere la radio, appendi circa 5 kg alla culla per 10 minuti, senza stare sotto. Fermati se qualcosa si crepa, si apre o si allenta.
8. Alza la radio oltre il bordino, spingila indietro e abbassala. Stringi la vite da 1/4" solo con le dita. Se tocca il fondo prima di stringere, aggiungi una rondella.

## Sicurezza

- Tieni la radio ogni volta che allenti una manopola e ricontrolla spesso le manopole.
- Lascia gioco ai cavi e non girare sempre nello stesso verso: non c'è un fermo alla rotazione.
- Tieni libere le aperture posteriori e smetti di trasmettere se la radio scalda molto.
- È un progetto amatoriale, fornito così com'è. Fallo controllare da una persona competente prima di appenderci una radio. Lo usi a tuo rischio.

## Licenza

© 2026 IU1OLR. Distribuito con licenza [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it): puoi condividere e modificare questi file per usi non commerciali, citando IU1OLR e mantenendo la stessa licenza. Vedi [LICENSE](LICENSE).

## Crediti

Progettato per IU1OLR con l'aiuto di Claude (Anthropic). L'idea è ispirata all'[IC-705 Swivel Mount di Ramus Labs](https://shop.ramuslabs.com/radio-mounts/ic705-swivel-mount/). Questo modello è stato disegnato da zero e non usa i loro file.

Progetto indipendente, non affiliato né approvato da Icom o Ramus Labs. Icom e IC-705 sono nomi del rispettivo proprietario, usati solo per indicare la compatibilità.
