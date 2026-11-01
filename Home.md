# Wiki di agpunicas

Questa wiki accompagna lo studio di **agpunicas**, un framework didattico per videogiochi 2D scritto in C++ e basato su SDL3.

L'obiettivo non è sostituire la lettura del codice, ma offrire una mappa: quali responsabilità ha ogni modulo, come collaborano le classi e dove inserire il codice specifico di un gioco. Ogni pagina collega le spiegazioni alle classi da leggere: usa la wiki per orientarti e il sorgente per verificare i dettagli.

Per scrivere interazioni di gioco nelle tre demo con collisioni personalizzate, parti dalla guida [Usare Contact: BEGIN, STAY ed END](Contatti-BEGIN-STAY-END).

## utils: le convenzioni da conoscere

Due guide pratiche alle utilità condivise:

- [Geometria e collisioni](Utils-Geometria): scelta dei tipi, coordinate, angoli e uso corretto dei test geometrici.
- [Autotiling e spritesheet](Utils-Autotiling): preparazione delle immagini, colori delle maschere e verifica dei fotogrammi estratti.

## Percorso consigliato

1. [Panoramica del core](Core)
2. [Architettura e game loop](Core-Architettura)
3. [Input ed eventi](Core-Input-e-Eventi)
4. [Scene, oggetti e scheduling](Core-Scene-e-Oggetti)
5. [Rendering, coordinate e camera](Core-Rendering)
6. [Sprite, animazioni e testo](Core-Sprite-e-Testo)
7. [UI, overlay e clipping](Core-UI-e-Overlay)
8. [Quadtree e query spaziali](Core-Quadtree)
9. [Servizi e asset](Core-Servizi)
10. [Come estendere il core](Core-Estendere-il-Core)
11. [Editor dei livelli](Core-Editor)
12. [LevelData e livelli JSON](Core-Livelli-JSON)
13. [Post-processing e shader](Core-Shader)

## Esempi di gioco

I quattro esempi condividono il core, ma implementano regole differenti. Ognuno ha un percorso di lettura dettagliato:

1. [CustomPlatformer](CustomPlatformer): fisica e collisioni personalizzate. Prosegui con [scena e risorse](CustomPlatformer-Scena-e-Risorse), [movimento e collisioni](CustomPlatformer-Movimento-e-Collisioni) ed [entità e gameplay](CustomPlatformer-Entita-e-Gameplay).
2. [CustomPlatformerSlopes](CustomPlatformerSlopes): platform ispirato a Super Mario Bros 3, con rampe, scivolamento e piattaforme attraversabili. Prosegui con [scena e risorse](CustomPlatformerSlopes-Scena-e-Risorse), [movimento e collisioni](CustomPlatformerSlopes-Movimento-e-Collisioni) ed [entità e gameplay](CustomPlatformerSlopes-Entita-e-Gameplay).
3. [Box2DPlatformer](Box2DPlatformer): platform con simulazione Box2D 3.x. Prosegui con [scena e risorse](Box2DPlatformer-Scena-e-Risorse), [world, body e contatti](Box2DPlatformer-Corpi-e-Contatti) ed [entità e gameplay](Box2DPlatformer-Entita-e-Gameplay).
4. [ActionRPG](ActionRPG): gioco con vista dall'alto, collisioni personalizzate, AI e interfaccia. Prosegui con [scena e risorse](ActionRPG-Scena-e-Risorse), [movimento e collisioni](ActionRPG-Movimento-e-Collisioni), [pathfinding e NPC](ActionRPG-Pathfinding-e-NPC), [Link e gameplay](ActionRPG-Link-e-Gameplay) e [UI e portali](ActionRPG-UI-e-Portali).

## Come leggere il progetto

Il repository è diviso in tre livelli:

| Livello | Responsabilità |
| --- | --- |
| `utils/` | Tipi geometrici, collisioni, tempo, file, funzioni SDL e altre utilità riusabili. |
| `core/` | Ciclo principale, scene, oggetti, rendering, audio, font, editor, `LevelData` e servizi comuni. |
| Progetti di esempio | Regole di gioco, fisica, personaggi, livelli e contenuti specifici. |

Il **core non è un motore fisico**: fornisce l'infrastruttura comune sulla quale i progetti costruiscono sistemi di collisione e dinamica differenti.

## Una mappa mentale

Durante un frame, `Game` raccoglie gli eventi e aggiorna le scene; la `Window` chiede poi a ciascuna scena di disegnarsi. Una `GameScene` aggiorna i propri `Object`, mentre la sua `View` seleziona quelli nella camera. Soltanto gli oggetti renderizzabili arrivano allo `Sprite`, che legge una regione di texture. In breve:

```text
Game -> Scene/GameScene -> Object
     -> Window -> Scene -> View -> RenderableObject -> Sprite
```

Le due catene condividono la scena ma rispondono a domande diverse: **cosa succede?** e **cosa viene mostrato?**. Le pagine seguenti le seguono nell'ordine in cui è utile studiarle.

## Diagrammi delle classi

Ogni modulo ha una pagina dedicata, raggiungibile anche dal menu laterale:

- [Core](Core-Diagramma-delle-classi)
- [CustomPlatformer](CustomPlatformer-Diagramma-delle-classi)
- [CustomPlatformerSlopes](CustomPlatformerSlopes-Diagramma-delle-classi)
- [Box2DPlatformer](Box2DPlatformer-Diagramma-delle-classi)
- [ActionRPG](ActionRPG-Diagramma-delle-classi)

## Collegamenti

- [Repository agpunicas](https://github.com/abria/agpunicas)
- [Cartella `core`](https://github.com/abria/agpunicas/tree/main/core)
- [Cartella `utils`](https://github.com/abria/agpunicas/tree/main/utils)
- [Licenza BSD-2-Clause](https://github.com/abria/agpunicas/blob/main/LICENSE)
