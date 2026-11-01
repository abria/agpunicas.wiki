# Dal game loop al singolo oggetto

[Architettura e game loop](Core-Architettura) · [Scene e oggetti](Core-Scene-e-Oggetti)

Questa pagina segue un frame di gioco dall'ingresso in `Game::run()` fino all'immagine sullo schermo. Il percorso per la lezione è **game loop → scena → oggetto → disegno**: prima una vista d’insieme, poi due ingrandimenti sui passaggi meno immediati.

## Come leggere il diagramma

Il tempo scorre dall'alto verso il basso e le frecce indicano le chiamate principali. Le colonne rappresentano i ruoli delle istanze: una `PlatformerGameScene` è anche una `GameScene` e una `Scene`, quindi occupa **una sola colonna**.

La colonna «Oggetto» rappresenta le entità del gioco: `Object` fornisce posizione e comportamento; `RenderableObject` aggiunge il disegno. Il diagramma segue una scena di gioco e un oggetto rappresentativi, senza ripetere tutte le iterazioni.

## Un frame completo

```mermaid
sequenceDiagram
    participant G as Game<br/>coordinamento
    participant W as Window<br/>frame
    participant S as GameScene<br/>mondo di gioco
    participant V as View<br/>inquadratura
    participant O as Oggetto<br/>comportamento e disegno
    participant P as Sprite<br/>immagine

    rect rgb(232, 241, 252)
        Note over G,P: 1. EVENTI — reagire all'input
        G->>S: event(evt)
    end

    rect rgb(232, 247, 235)
        Note over G,P: 2. AGGIORNAMENTO — far evolvere il mondo
        G->>S: update(delta)
        S->>O: update(dt)
    end

    rect rgb(243, 236, 252)
        Note over G,P: 3. DISEGNO — produrre l'immagine del mondo aggiornato
        G->>W: render(scenes)
        W->>S: render()
        S->>V: render()
        V->>O: draw(...) — se RenderableObject
        O->>P: render(...) — se ha uno sprite
        W->>W: presenta il frame
    end
```

**Chi decide che cosa?** `Game` scandisce le fasi. `GameScene` organizza il mondo e ne aggiorna gli oggetti; ciascun oggetto realizza il proprio comportamento. `Window` prepara e presenta il frame. La scena affida il disegno alla `View`, che seleziona gli oggetti nell'inquadratura, li ordina e fornisce la trasformazione verso lo schermo. Il `RenderableObject` decide come disegnarsi e usa lo `Sprite` per la propria immagine.

> **Nel codice c'è di più.** `Game` raccoglie gli eventi da SDL e misura il tempo. La scena gestisce anche inserimenti e rimozioni, scheduler, controlli, camera e passi di simulazione: un frame può contenere più chiamate a `update(dt)`, oppure nessuna. Sono omessi i cicli sulle scene e sugli oggetti, i controlli di stato e le chiamate SDL di disegno. Gli approfondimenti sotto mostrano l'interno dell'aggiornamento e della rimozione; [Architettura e game loop](Core-Architettura) spiega stack e timestep.

Nei diagrammi successivi, `loop` indica una ripetizione e `opt` un'operazione condizionale. `delta` è il tempo del frame scalato; `_dt` è il passo fisso della simulazione. Le chiamate alle classi base operano sulla stessa istanza, sullo stesso thread.

## Dentro update: l'esempio di Mario

Qui seguiamo **CustomPlatformer**. I metodi di `Mario`, `CollidableObject`, `MovableObject`, `RenderableObject` e `Object` operano tutti sulla stessa istanza; le chiamate alle basi sono rappresentate come chiamate a sé stessa. `DynamicObject::update()` risolve all'implementazione ereditata da `CollidableObject`.

```mermaid
sequenceDiagram
    autonumber
    participant S as GameScene
    participant M as Mario<br/>stessa istanza
    participant T as Scheduler<br/>dell'oggetto
    participant P as Sprite<br/>corrente
    participant A as Altro oggetto

    S->>M: update(_dt) → Mario::update()
    activate M
    M->>M: DynamicObject::update(_dt)<br/>→ CollidableObject::update(_dt)
    M->>M: MovableObject::update(_dt)
    M->>M: RenderableObject::update(_dt)
    M->>M: Object::update(_dt)<br/>tempo trascorso += _dt
    loop Scheduler attivi dell'oggetto
        M->>T: update(_dt)
        Note over T: Esegue la callback se il timer scade
    end
    Note over M: Ritorno a RenderableObject::update():<br/>aggiorna la rotazione
    opt Sprite presente
        M->>P: update(_dt)<br/>avanza l'animazione, senza disegnare
    end
    Note over M: Ritorno a MovableObject::update():<br/>forze → velocità → posizione
    M->>M: setPos(pos() + vel * _dt)
    M->>S: objectMoved(this)
    Note over M: Ritorno a CollidableObject::update()
    alt CCD attiva
        M->>M: annulla lo spostamento iniziale<br/>resolveCollisionsCCD(_dt)<br/>applica lo spostamento corretto
    else Collision detection discreta
        M->>M: resolveCollisionsAABB()
    end
    M->>M: detectContacts()<br/>collision(with, BEGIN / STAY / END, fromDir)
    Note over S,A: Dopo la risoluzione fisica arrivano le notifiche di gioco.<br/>BEGIN/END raggiungono entrambi; STAY segue gli update<br/>ed è inoltrato agli oggetti passivi.
    Note over M: Ritorno a Mario::update():<br/>aggiorna stato, sceglie sprite e flip
    M-->>S: aggiornamento completato
    deactivate M
```

L'animazione dello sprite corrente avanza nella classe base; Mario sceglie poi quale sprite usare in base al nuovo stato. Le collisioni possono invocare `kill()` o creare oggetti, ma l'inserimento e la deallocazione restano affidati a `refreshObjects()`. Per scrivere una reazione di gioco, vedi [Usare Contact](Contatti-BEGIN-STAY-END). Per la geometria dei contatti, vedi [Movimento e collisioni](CustomPlatformer-Movimento-e-Collisioni).

## Dentro refreshObjects: prima dimenticare, poi distruggere

Esempio: una piattaforma richiede la propria rimozione. Mario può conservarne il puntatore fra i contatti, anche mentre è congelato.

```mermaid
sequenceDiagram
    participant P as Piattaforma<br/>da rimuovere
    participant S as Scene
    participant M as Mario<br/>che conserva il riferimento
    P->>P: kill()
    P->>S: killObject(this)
    S->>S: marca killed e inserisce in _killedObjects
    Note over P,M: L'oggetto è ancora allocato e il codice corrente prosegue
    Note over P,M: Al successivo Scene::update(), prima degli update degli oggetti
    S->>S: refreshObjects()<br/>incorpora _newObjects
    S->>M: forgetObject(piattaforma)
    M->>M: elimina i riferimenti alla piattaforma<br/>anche se Mario è congelato
    M-->>S: pulizia completata
    Note over S,M: Lo stesso avviso raggiunge ogni altro oggetto della scena
    S->>S: erase del puntatore dai contenitori
    S->>P: delete objectToRemove
    Note over P,M: Da questo punto il vecchio puntatore non è più utilizzabile
```

`erase` rimuove il puntatore dal contenitore; `delete` distrugge l'oggetto. La notifica arriva **prima** di entrambi e il suo argomento identifica l'oggetto da dimenticare, non il destinatario della chiamata. La sicurezza richiede che ogni classe ripulisca i riferimenti che conserva: vedi [come estendere il core](Core-Estendere-il-Core#3-aggiungi-un-oggetto).

## Dove il percorso cambia

| Caso | Differenza rispetto al diagramma principale |
| --- | --- |
| `UIScene` | Esegue prima `Scene::update()` e poi, se attiva, aggiorna ogni oggetto una volta con `delta`; non usa l'accumulatore né filtra `freezed`. |
| Box2DPlatformer | Sostituisce `updateWorld()`: a ogni passo esegue controlli fisici, `b2World_Step()`, notifiche di contatto e aggiornamento degli oggetti. Vedi [World, body e contatti](Box2DPlatformer-Corpi-e-Contatti). |
| Rendering con shader | `CPUShaderWindow` e `GPUShaderWindow` aggiungono il post-processing. Vedi [Shader](Core-Shader). |
| Scene e oggetti non disegnati | Il diagramma espande `GameScene::render()`; la versione base `Scene::render()` controlla `visible` e la presenza della `View`. Un `RenderableObject` senza sprite può disegnare un rettangolo; `Object` da solo non disegna. |

## Dal diagramma al codice

- [Game.cpp](https://github.com/abria/agpunicas/blob/main/core/Game.cpp): `run()`, `processEvents()`, `dispatchEvent()`.
- [Scene.cpp](https://github.com/abria/agpunicas/blob/main/core/Scene.cpp) e [GameScene.cpp](https://github.com/abria/agpunicas/blob/main/core/GameScene.cpp): manutenzione, simulazione e camera.
- [Mario.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/Mario.cpp), [CollidableObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/CollidableObject.cpp), [MovableObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformer/MovableObject.cpp): la catena dell'esempio.
- [Object.cpp](https://github.com/abria/agpunicas/blob/main/core/Object.cpp) e [RenderableObject.cpp](https://github.com/abria/agpunicas/blob/main/core/RenderableObject.cpp): timer, animazione e disegno.
- [Window.cpp](https://github.com/abria/agpunicas/blob/main/core/Window.cpp), [View.cpp](https://github.com/abria/agpunicas/blob/main/core/View.cpp) e [Sprite.cpp](https://github.com/abria/agpunicas/blob/main/core/Sprite.cpp): dal mondo al frame presentato.
