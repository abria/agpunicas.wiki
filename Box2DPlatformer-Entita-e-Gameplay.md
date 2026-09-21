# Box2DPlatformer: entità e gameplay

Questa pagina parte dal ponte tra [corpi Box2D e oggetti del core](Box2DPlatformer-Corpi-e-Contatti) per seguire le regole concrete del platform. Le classi del gioco scelgono forme, forze, filtri e reazioni: il solver rimane Box2D.

## Player: un corpo, più stati

`Player` deriva da `DynamicObject` e crea una forma a **capsula** all'interno del proprio rettangolo orientato. Imposta densità, attrito, restituzione, eventi di contatto e filtro `Player` contro `Enemy`, `Static` e `Kinematic`. Blocca la rotazione intorno a Z con i `motionLocks`, così i contatti non lo fanno ribaltare. La forma fisica e l'immagine non hanno necessariamente gli stessi margini.

Le frecce invocano `move()`, che applica una forza orizzontale. Il salto invoca `jump()`, che applica un impulso verso Y positivo soltanto quando `DynamicObject::onGround()` vede almeno un contatto valido. `D` avvia uno scatto di mezzo secondo: finché `_dashing` è vero, `Player::update()` applica una forza aggiuntiva nella direzione ricordata. `F` crea un proiettile `Fire` nella posizione del player, diretto verso l'ultima direzione orizzontale non nulla.

`Z` cambia `_running` e `_xVelMax` tra 5 e 10, oltre a influire sulla scelta dell'animazione. **Nel codice attuale il blocco di clipping della velocità in `DynamicObject::update()` è commentato**: il nuovo valore di `_xVelMax` non impone da solo un limite fisico alla corsa. È un esempio utile di differenza tra stato di gameplay e effetto realmente applicato al corpo.

Lo sprite passa tra idle, walk, jump e dash in base allo stato e ai contatti; durante la camminata il suo FPS segue la velocità orizzontale. Il flip orizzontale segue l'ultima direzione di movimento. Lo sprite non decide il movimento: lo rappresenta.

## Terreno e pendenze

`Terrain::TerrainSequence()` parte da un punto e da una lista di incrementi, costruendo un segmento `Terrain` per ogni coppia di punti successivi. Ogni `Terrain` è uno `StaticObject` rettangolare sottile, ruotato secondo la linea; il costruttore marca le pendenze quando l'angolo è diverso da zero. `normal()` restituisce una normale geometrica della superficie.

Quando `onGround()` è vero, `Player::update()` lancia un raggio verso il basso con `b2World_CastRayClosest()`. Se la forma colpita appartiene a un `Terrain` inclinato, calcola una forza tangenziale per compensare la componente della gravità lungo la pendenza. Questo trattamento serve alla sensazione del movimento sulle rampe; non sostituisce il contatto fisico Box2D. Il raycast aiuta inoltre a scegliere un terreno quando il player tocca segmenti adiacenti.

## Oggetti che puoi creare

| Entità | Corpo e forma | Comportamento nel livello |
| --- | --- | --- |
| `Gear` | Cinematico, un cerchio più dodici poligoni per i denti. | Due ingranaggi sono costruiti nel livello; ruotano con velocità angolare impostata. |
| `Box` | Dinamico, forma poligonale rettangolare. | Il clic sinistro ne crea una al puntatore; parte con un impulso verso l'alto e una componente X casuale. |
| `Slime` | `Enemy` dinamico con forma poligonale. | Il clic destro ne crea uno; usa animazione e categoria di collisione `Enemy`. |
| `Fire` | Dinamico con forma rettangolare arrotondata. | Nasce premendo `F`; non subisce gravità, ha velocità iniziale, colpisce la categoria `Enemy` e viene eliminato dopo tre secondi. |

I valori `-1` e `1` passati ai due `Gear` nel `LevelLoader` sono **layer di rendering**, non versi di rotazione: `Gear` imposta per entrambi la stessa velocità angolare `-0.5`. Gli sprite e i layer decidono cosa appare davanti o dietro, le forme decidono i contatti.

## Danno e durata degli oggetti

`Enemy::collision()` cerca un `Fire`: quando lo trova, chiama `hurt()` ed elimina il proiettile dalla scena. `hurt()` disabilita il corpo, riproduce un suono, attiva `_dying` e programma l'eliminazione del nemico dopo un secondo; durante l'attesa `Enemy::update()` ne riduce le dimensioni di riferimento. `Fire` programma comunque la propria eliminazione dopo tre secondi per evitare proiettili persistenti fuori scena. Sono regole del gioco, non funzionalità automatiche di Box2D.

Un dettaglio da leggere con attenzione: `Enemy::collision()` nel codice attuale non controlla `begin` prima di reagire e non richiama `DynamicObject::collision()`. Non va quindi assunto che un nemico mantenga l'insieme dei contatti col terreno come il player, né che la reazione al proiettile sia esplicitamente limitata al solo evento di ingresso. `Player` non implementa un proprio handler di danno: l'interazione nemico/giocatore non è completata in questo esempio.

`Trigger` è un'altra possibilità di gameplay: osserva un `RigidObject` e chiama una funzione all'ingresso nel proprio sensore. La classe è pronta, ma non fa parte del livello `level0` costruito dal loader.

## Percorso di prova

1. Salta su terreno piano e inclinato, poi osserva il raycast e i contatti di `onGround()`.
2. Crea una scatola con il clic sinistro e uno slime con il destro; mostra i collider per vedere differenze fra sprite e forme.
3. Spara con `F` verso uno slime e segui l'evento Box2D, `Enemy::collision()`, la disabilitazione del corpo e l'eliminazione programmata.
4. Confronta `Gear` con `Terrain`: entrambi possono entrare nei contatti del player, ma il primo è cinematico e composto da più forme.

## Sorgenti

- [`Player.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Player.cpp) e [`DynamicObject.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/DynamicObject.cpp)
- [`Terrain.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Terrain.cpp) e [`Gear.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Gear.cpp)
- [`Box.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Box.cpp), [`Slime.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Slime.cpp), [`Fire.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Fire.cpp) e [`Enemy.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Enemy.cpp)
- [`Trigger.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Trigger.cpp)

Torna alla [panoramica di Box2DPlatformer](Box2DPlatformer) o confronta queste entità con quelle di [CustomPlatformer](CustomPlatformer-Entita-e-Gameplay).
