# CustomPlatformer: scena e risorse

Questa pagina segue il percorso dall'avvio alla prima immagine sullo schermo. Le classi `Game`, `GameScene`, `UIScene`, `View` e `Sprite` vengono dal [core](Core); le loro sottoclassi e le factory qui descritte appartengono a `CustomPlatformer`.

## Costruzione dello stack

`main()` crea e registra `PlatformerGame`, poi chiama `init()` e `run()`. Il costruttore di `PlatformerGame` inizializza `SpriteFactory`, `Audio` e, se abilitato, `Fonts`; il distruttore elimina prima le scene e poi i servizi. `LevelLoader` è una classe di utilità con metodi statici, non un singleton. `PlatformerGame::init()` inserisce in ordine:

```text
LevelLoader::load("overworld") -> PlatformerGameScene
HUD                            -> UIScene
Menu::mainMenu()               -> UIScene bloccante
```

`Game` aggiorna le scene dall'alto verso il basso fino alla prima bloccante e le disegna dal basso verso l'alto. Il menu iniziale ferma la scena di gioco e l'HUD, ma li lascia visibili sotto di sé; dopo `New Game`, la rimozione differita del menu permette al gioco di procedere. Il menu di pausa viene aggiunto con `Return` o `Esc` da `PlatformerGameScene::event()` e offre ripresa, reset e uscita.

## Scena e camera

`LevelLoader::load("overworld")` legge `levels/overworld.json` con `LevelData`. Il loader C++ costruisce `PlatformerGameScene` passando `RectF(0, -20, 224, 50)`, `pixelUnitSize = {16, 16}`, timestep `0,01 s` e colore di sfondo. Registra poi il percorso con `setJsonPath(path)` e chiama `loadJson()`. Il costruttore della scena imposta la vista iniziale `RectF(0, -12, 16, 15)`. **Mappa e camera non hanno la stessa dimensione**; nessuno di questi parametri proviene dal JSON.

Il ciclo su `level.objects()` associa le categorie `Static`, `HammerBrother`, `Lift` e `Mario` ai costruttori, registrando Mario con `setPlayer()`. Le regioni usano rettangoli allineati agli assi; la classe del personaggio conserva dimensioni e collider, mentre il loader adatta la posizione ai suoi offset di spawn. Per gli ascensori legge anche `vertical` e `range`. Dopo gli oggetti crea il trigger di esempio in C++: geometria e lambda restano nel loader. Il [formato condiviso](Core-Livelli-JSON) descrive proprietà e controlli sugli errori.

I controlli continui vengono letti in `updateControls()`: frecce per la direzione orizzontale, spazio per il salto, `Z` per correre. La scena traduce questi input in chiamate a `Mario::move()`, `jump()` e `run()`; l'attacco con `A` è gestito invece come evento. La camera automatica segue Mario soltanto verso destra tramite un valore X non decrescente; in modalità manuale passa al comportamento della `GameScene` di base. La gestione dei tasti e del viewport è spiegata anche in [Input ed eventi](Core-Input-e-Eventi).

## HUD e menu

`HUD` deriva da `UIScene` e usa una propria `View` con coordinate `16 x 15`. Crea oggetti grafici per punteggio, monete, world, livello, tempo e FPS. Il tempo scala nel suo `update()`; quando cambia il numero visualizzato, sostituisce lo sprite relativo. Non è il timer della simulazione: il suo update dipende dalla propagazione delle scene nello stack.

`Menu` è un'altra `UIScene`, con `blocking = true`. Ogni `MenuItem` è un `RenderableObject` con un'azione; le frecce cambiano la selezione e `Return` esegue l'azione. Le schermate sono scene, non un sistema UI separato dal core. `PlatformerGame::gameover()` aggiunge una nuova `UIScene` con l'immagine di game over e avvia la musica corrispondente.

## Texture e sprite

`SpriteFactory::init(renderer)` carica le spritesheet una volta, usando il renderer passato dal costruttore di `PlatformerGame` e le funzioni grafiche di `utils`. Mantiene le texture per nome e associa ID come `"mario_walk"`, `"terrain"` o `"hud_coin"` a nuovi `Sprite`, `AnimatedSprite`, `FilledSprite` e `TiledSprite`. Alcuni rettangoli delle immagini vengono rilevati automaticamente dalle spritesheet; il testo dell'HUD è composto con tile grafici da `getText()`, non con `TextSprite`.

Un oggetto conserva un puntatore allo sprite restituito dalla factory; la texture sottostante è condivisa. Quando `HUD` o `MenuItem` rigenerano una scritta, usano `setSprite(..., true)` per eliminare lo sprite precedente. La gestione della durata delle texture resta una responsabilità distinta dalla vita degli oggetti della scena.

Le entità specifiche scelgono gli sprite nei propri costruttori: `Lift`, per esempio, richiede `platform`. Gli `StaticObject` generici sono collider trasparenti senza sprite. Terreno, blocchi decorativi e tubi sono `RenderableObject` creati esplicitamente nel loader C++, con le immagini della factory e i layer necessari. Il JSON contiene le geometrie dei collider, non la loro grafica.

## Dove sono gli asset?

Il CMake del progetto copia gli asset grafici e audio accanto all'eseguibile, con suoni e font sotto `assets/`. Il target `copy_levels` aggiorna `levels/` a ogni build, anche senza ricompilare il C++. `SpriteFactory`, servizi e loader costruiscono i percorsi a partire da `SDL_GetBasePath()`: l'avvio da un'altra directory non cambia la ricerca.

`load(name)` cerca `levels/<name>.json`, quindi un altro livello può essere scelto passando il suo nome. Il tasto `E` apre il file effettivamente caricato. L'editor salva la copia di esecuzione: riportala nel progetto prima della build successiva e ricarica il livello per applicare le modifiche.

Il progetto copia inoltre gli shader condivisi in `assets/shaders/`: i tasti `1`-`9` e `0` attivano o disattivano i dieci effetti GPU descritti in [Shader e post-processing](Core-Shader).

`V` attiva/disattiva musica ed effetti anche nei menu e in pausa; `M` resta il comando per la camera manuale. Vedi [Input ed eventi](Core-Input-e-Eventi).

## Sorgenti

- [`CustomPlatformer/levels/overworld.json`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/levels/overworld.json)
- [`PlatformerGame.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/PlatformerGame.cpp)
- [`PlatformerGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/PlatformerGameScene.cpp)
- [`LevelLoader.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/LevelLoader.cpp)
- [`HUD.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/HUD.cpp) e [`Menu.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/Menu.cpp)
- [`SpriteFactory.cpp`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/SpriteFactory.cpp)
- [`CMakeLists.txt`](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/CMakeLists.txt)

Prosegui con [Movimento e collisioni](CustomPlatformer-Movimento-e-Collisioni).
