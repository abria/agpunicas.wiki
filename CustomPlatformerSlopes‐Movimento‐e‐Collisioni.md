# CustomPlatformerSlopes — Movimento e collisioni

[Torna alla panoramica](CustomPlatformerSlopes) · [Scena e risorse](CustomPlatformerSlopes-Scena-e-Risorse) · [Entità e gameplay](CustomPlatformerSlopes-Entita-e-Gameplay)

## Responsabilità delle classi

`MovableObject` integra il movimento; `CollidableObject` gestisce ricerca, risoluzione e notifiche dei contatti. `Slope` è un oggetto statico che definisce superficie inclinata, lati solidi e disegno triangolare. `DynamicObject` adatta il movimento alla pendenza e conserva le informazioni di appoggio.

Il comportamento delle rampe è comune a Mario, nemici e power-up.

## Seguire la superficie

Prima della risoluzione, `DynamicObject::prepareMovement()` adatta lo spostamento alla superficie di appoggio. Dopo il movimento, `finishMovement()` aggiorna il contatto. Questo percorso viene usato sia con la collision detection continua sia con quella discreta, impiegata anche sulle piattaforme cinematiche.

La quota di appoggio considera l’angolo del collider rivolto a monte. L’oggetto segue la rampa e i raccordi con tratti piani o altre pendenze. Il salto interrompe l’appoggio; pareti, soffitti e lati solidi continuano a partecipare alla risoluzione delle collisioni.

## Salita e discesa

La pendenza è `s = height / width`. Nel movimento comandato, lo spostamento orizzontale viene moltiplicato per:

| Situazione | Fattore |
| --- | --- |
| Salita | `1 / (1 + s)` |
| Discesa | `1 + s` |

Una rampa più ripida rallenta maggiormente la salita. L’adattamento vale per il passo corrente: al termine viene ripristinata la velocità memorizzata, evitando di accumulare il moltiplicatore a ogni aggiornamento.

## Scivolamento a riposo

Quando non c’è un comando orizzontale e la velocità orizzontale residua è nulla, l’entità scivola verso valle. La velocità lungo la superficie è `5 * min(s, 2)` unità di scena al secondo; il modulo della componente orizzontale è:

```cpp
const float speed = 5.0f * std::min(slope, 2.0f)
                  / std::sqrt(1.0f + slope * slope);
```

Il fattore `5.0f` regola l’intensità dello scivolamento; il limite su `s` contiene la velocità sulle rampe ripide. Il comando del giocatore ha precedenza: è possibile ripartire in salita anche da fermi. Nel fondo di una valle l’entità si arresta senza oscillare fra le due rampe.

Se il giocatore rilascia il comando mentre sale, una decelerazione aggiuntiva pari a `60 * (1 + s)` smorza rapidamente la velocità residua. Dopo il breve rallentamento inizia lo scivolamento verso valle.

Mario usa lo spostamento effettivo anche per scegliere l’animazione: durante lo scivolamento a riposo muove le gambe, pur senza un comando direzionale.

## Piattaforme attraversabili

`Platform` gestisce il passaggio dal basso e dai lati per **tutti gli oggetti dinamici**. La collisione avviene soltanto dall’alto, durante l’atterraggio. Il filtro considera il collider all’inizio del passo fisico: portare sopra la piattaforma soltanto la testa durante un salto non aggancia l’intero corpo.

Il controllo di `collidableWith` è bilaterale: viene consultato anche l’oggetto statico. I test geometrici della piattaforma restituiscono soltanto una risposta verso l’alto, comprese le estremità. La regola appartiene quindi a `Platform`.

## Limiti e verifiche

Le pendenze sono statiche e triangolari, mentre i corpi mobili usano collider AABB. Il modello non simula rotazioni o rampe mobili. I test opzionali coprono raccordi, valli, salti, scivolamento, ripartenza in salita e piattaforme attraversabili; la [guida di compilazione](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/README.md) indica come eseguirli.

## Sorgenti

- [DynamicObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/DynamicObject.cpp)
- [Slope.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Slope.cpp)
- [Platform.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Platform.cpp)
- [CollidableObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/CollidableObject.cpp)
- [Mario.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Mario.cpp)
