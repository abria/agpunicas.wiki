# CustomPlatformerSlopes

**CustomPlatformerSlopes** è il quarto prototipo di agpunicas: un platform ispirato a *Super Mario Bros 3*, con fisica personalizzata estesa alle pendenze. Condivide [core](Core) e `utils` con gli altri giochi, senza copiarli nella propria cartella, e usa [LevelData e il formato JSON comune](Core-Livelli-JSON).

![Schermata di CustomPlatformerSlopes](https://raw.githubusercontent.com/abria/agpunicas/main/demo_SuperMarioBros3.png)

Per scrivere interazioni di gioco nelle tre demo con collisioni personalizzate, parti dalla guida [Usare Contact: BEGIN, STAY ed END](Contatti-BEGIN-STAY-END).

## Cosa studiare

Il confronto con [CustomPlatformer](CustomPlatformer) mostra come estendere un platform basato su collider AABB con superfici inclinate. `Slope` descrive un segmento statico inclinato; `DynamicObject` gestisce il movimento sulla superficie per Mario, nemici e power-up. In salita il movimento rallenta e in discesa accelera, con moltiplicatori costanti che non dipendono dalla pendenza; a riposo l’entità scivola verso valle. Le `Platform` consentono a tutti i dinamici il passaggio dal basso e dai lati, ma sostengono chi atterra dall’alto.

Il livello iniziale `1-1` include sei rampe, definite da linee di categoria `Slope` e trasparenti nel gioco, fra tratti piani, tubi e una valle. La grafica proviene dallo sfondo; la vista dei collider mostra i segmenti. Sprite e audio provengono dal prototipo SMB3.

## Mappa del progetto

| Area | Classi e dati | Ruolo |
| --- | --- | --- |
| Avvio e scena | `PlatformerGame`, `PlatformerGameScene` | Stack delle scene, input e camera. |
| Livelli | `LevelLoader`, `LevelData`, `levels/1-1.json` | Geometrie e spawn dal JSON; scena e sfondo configurati nel loader C++. |
| Movimento | `MovableObject`, `CollidableObject`, `DynamicObject` | Velocità, collisioni, appoggio e risposta alle pendenze. |
| Superfici | `StaticObject`, `Slope`, `Platform`, `Lift` | Solidi, rampe, piattaforme attraversabili e ascensori. |
| Gameplay | `Mario`, `Goomba`, `Block`, `Coin`, `Mushroom` | Giocatore, nemici, blocchi e oggetti. |
| Presentazione | `SpriteFactory`, `HUD`, `Menu` | Sprite, animazioni, informazioni e pausa. |

Il [diagramma completo delle classi](CustomPlatformerSlopes-Diagramma-delle-classi) è disponibile anche dal menu laterale.

## Percorso consigliato

1. [Scena e risorse](CustomPlatformerSlopes-Scena-e-Risorse): librerie condivise, livello JSON, categorie, rampe ed editor.
2. [Movimento e collisioni](CustomPlatformerSlopes-Movimento-e-Collisioni): appoggio, salita, scivolamento, rilascio del comando e piattaforme attraversabili.
3. [Entità e gameplay](CustomPlatformerSlopes-Entita-e-Gameplay): Mario, animazioni, nemici, blocchi e controlli.

## Limiti del modello

Le rampe sono segmenti statici inclinati; gli oggetti mobili rimangono AABB. Non sono previste rampe mobili o ruotate. La dinamica delle pendenze è una risposta arcade regolabile, mentre [Box2DPlatformer](Box2DPlatformer) mostra una simulazione con un motore fisico esterno.

## Sorgenti iniziali

- [Cartella del prototipo](https://github.com/abria/agpunicas/tree/main/CustomPlatformerSlopes)
- [README del prototipo: compilazione e test](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/README.md)
- [LevelLoader.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/LevelLoader.cpp)
- [Slope.h](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Slope.h) e [Slope.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Slope.cpp)
- [DynamicObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/DynamicObject.cpp)
