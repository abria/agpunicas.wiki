# Box2DPlatformer: scena e risorse

Questa pagina segue il percorso dall'avvio alla prima immagine sullo schermo. Le classi `Game`, `GameScene`, `View` e `UIScene` provengono dal [core](Core); il progetto le specializza e compone un livello con body Box2D. Per la simulazione vera e propria passa a [World, body e contatti](Box2DPlatformer-Corpi-e-Contatti).

## Avvio e stack delle scene

`main()` crea `ComplexPlatformerGame`, registra i singleton per sprite, livelli e audio, poi chiama `init()` e `run()`. `ComplexPlatformerGame::init()` inserisce nello stack, nell'ordine:

```text
ComplexPlatformerGameScene("level0") -> HUD -> Menu iniziale
```

Il menu è una `UIScene` bloccante: intercetta input e aggiornamenti finché `New Game` ne richiede la rimozione con `popSceneLater()`. L'HUD resta separato dalla scena di gioco e usa una sua vista a rapporto d'aspetto fissato. Mostra punteggio, FPS e tempo; il tempo cala in `HUD::update()` quando l'HUD è attivo. Il menu di pausa viene aggiunto sopra le altre scene con Invio o Esc e chiuso da `Resume`.

## Come nasce `level0`

`LevelLoader::load("level0")` crea una `ComplexPlatformerGameScene` di `96 x 13` unità, con `32 x 32` pixel per unità e timestep `_dt = 1/100 s`. Non legge una mappa da disco: tutte le entità del livello sono istanziate qui. L'ordine di costruzione è utile per orientarsi:

1. Un'immagine del terreno come `RenderableObject` decorativo.
2. Una sequenza di segmenti `Terrain` che costituisce il suolo fisico, comprese le pendenze.
3. Due `Gear` cinematici con forma composta.
4. Il `Player`, registrato con `setPlayer()`.
5. Overlay di sfondo e primo piano: cielo, case, erba, pioggia e nebbia.

Le righe che creano una `Box` e uno `Slime` iniziali sono commentate. In gioco puoi aggiungerli con il mouse. `Trigger` esiste come classe, ma `level0` non ne istanzia uno. La distinzione tra **immagine del terreno** e **segmenti di collisione** è importante: vedere una superficie non implica che la sua texture sia un collider.

## Coordinate, vista e camera

La scena costruisce un Box2D world con gravità `{0, -24}` e configura la `View` iniziale come rettangolo di `24 x 13` unità con `yUp = true`. Qui il verso positivo di Y va verso l'alto, diversamente dai pixel della finestra: salto e gravità seguono questa convenzione. `View::mapToScene()` converte le coordinate del mouse in quelle della scena prima di creare oggetti.

`updateCamera()` porta la camera verso destra quando il giocatore supera la zona intorno a X = 11 rispetto alla vista, ma non la riporta automaticamente a sinistra. Se è attiva la modalità camera manuale, la scena delega al comportamento della classe base. Gli `OverlayScene` sono layer visivi separati: alcuni usano fattori di parallax e ripetizione dell'immagine; non sono body Box2D.

## Input e interfaccia

`updateControls()` legge continuamente la tastiera: frecce sinistra/destra impostano la direzione, `Z` lo stato di corsa. `event()` gestisce pressioni singole: Spazio per saltare, `D` per il dash, `F` per sparare, Invio/Esc per il menu di pausa. Clic sinistro crea una `Box`, clic destro uno `Slime`, nel punto convertito dalla vista. I controlli generici della `GameScene`, come la visualizzazione dei collider, restano nel core.

La voce `Options` del menu comprende un interruttore VSYNC che legge e cambia l'impostazione del renderer SDL. Le altre voci dimostrative (`Load`, `Select`, alcune opzioni) stampano soltanto un messaggio: non caricano un salvataggio.

## Da dove arrivano gli asset

`SpriteFactory` carica immagini da `SDL_GetBasePath() + "sprites/..."`: il percorso è relativo alla cartella dell'eseguibile, **non** alla directory da cui avvii il programma. Costruisce sprite statici, sequenze animate e testo a tasselli dalla texture `hud.png`. Le animazioni di giocatore, nemici, pioggia e fuoco sono quindi presentazione, non geometria di collisione.

Il `CMakeLists.txt` collega SDL3, SDL3_image, SDL3_mixer, core e Box2D 3; dopo la build copia `sprites/` accanto all'eseguibile e suoni/font in `assets/`. Se il programma parte senza immagini, controlla innanzitutto quella copia e il valore effettivo di `SDL_GetBasePath()`.

Il progetto copia anche gli shader condivisi in `assets/shaders/`: i tasti `1`-`9` e `0` attivano o disattivano i dieci effetti GPU. La pioggia dell'effetto `1`, con lampi pseudo-casuali, è distinta dall'overlay di pioggia della scena. Vedi [Shader e post-processing](Core-Shader).

## Sorgenti

- [`main.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/main.cpp) e [`ComplexPlatformerGame.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/ComplexPlatformerGame.cpp)
- [`LevelLoader.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/LevelLoader.cpp) e [`ComplexPlatformerGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/ComplexPlatformerGameScene.cpp)
- [`SpriteFactory.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/SpriteFactory.cpp), [`HUD.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/HUD.cpp) e [`Menu.cpp`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/Menu.cpp)
- [`CMakeLists.txt`](https://github.com/abria/agpunicas/blob/main/Box2DPlatformer/CMakeLists.txt)

Prosegui con [World, body e contatti](Box2DPlatformer-Corpi-e-Contatti).
