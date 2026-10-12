# Dal game loop al singolo oggetto

[Architettura e game loop](Core-Architettura) · [Scene e oggetti](Core-Scene-e-Oggetti)

Questa pagina segue un frame di gioco dall'ingresso in `Game::run()` fino all'immagine sullo schermo. Il percorso per la lezione è **game loop → scena → oggetto → disegno**: prima il diagramma completo, poi due ingrandimenti sui passaggi meno immediati.

## Come leggere il diagramma

Il tempo scorre dall'alto verso il basso. Le frecce indicano chiamate; i riquadri `loop` ripetizioni e quelli `opt` operazioni condizionali. Tutto si svolge sullo stesso thread. Le colonne rappresentano i ruoli delle istanze: una scena `PlatformerGameScene` è anche una `GameScene` e una `Scene`, quindi occupa **una sola colonna**. La chiamata esplicita a un metodo della classe base non crea un altro oggetto.

Il diagramma mostra il percorso di `GameScene::updateWorld()` e del rendering SDL ordinario. La colonna «Oggetto» viene riutilizzata per gli oggetti della scena; solo quelli derivati da `RenderableObject` partecipano al disegno. `delta` è il tempo del frame moltiplicato per la scala temporale; `_dt` è il passo fisso della simulazione.

## Un frame completo

```mermaid
sequenceDiagram
    autonumber
    participant G as Game
    participant S as Scena<br/>GameScene
    participant O as Oggetto
    participant W as Window
    participant V as View
    participant P as Sprite
    participant D as SDL

    Note over G,D: Game::run() ripete questa sequenza finché il gioco è in esecuzione
    rect rgb(232, 241, 252)
        Note over G,D: 1. EVENTI — che cosa è successo dall'ultimo frame?
        G->>G: processEvents()
        loop Eventi in attesa
            G->>D: SDL_PollEvent()
            D-->>G: evento
            G->>G: dispatchEvent(evt)
            loop Scene dall'alto fino alla prima blocking
                G->>S: event(evt)
                Note over S: Metodo virtuale:<br/>risposta specifica del progetto
            end
        end
        G->>G: popScene() richiesti / eventuale reset
        Note over G,D: Se è stata richiesta l'uscita, il frame si interrompe qui
    end
    G->>G: frameTime = frameTimer.restart()<br/>delta = frameTime * scala temporale

    loop Scene dall'alto fino alla prima blocking
        G->>S: update(delta)
        activate S
        rect rgb(255, 245, 224)
            Note over S,O: 2. MANUTENZIONE — quali oggetti appartengono alla scena?
            S->>S: Scene::update(delta)
            S->>S: refreshObjects()<br/>incorpora _newObjects
            loop Per ogni oggetto in _killedObjects
                S->>O: forgetObject(objectToRemove)<br/>a ogni altro oggetto, anche congelato
                S->>S: erase dai contenitori<br/>delete objectToRemove
            end
            Note over S: Aggiorna gli Scheduler della scena<br/>ed esegue le azioni scadute
        end
        opt Scena active
            rect rgb(232, 247, 235)
                Note over S,P: 3. SIMULAZIONE — come cambia il mondo?
                S->>S: updateOverlayScenes(delta)<br/>sfondo, poi primo piano
                S->>S: updateControls(delta)<br/>implementazione del progetto
                S->>S: updateWorld(delta)<br/>accumulatore += delta
                loop Finché accumulatore >= _dt
                    loop Oggetti non freezed
                        S->>O: update(_dt)<br/>es. Mario::update()
                        activate O
                        Note over O,P: Timer, animazione, movimento, collisioni e logica:<br/>il dettaglio per Mario è nel diagramma successivo
                        O-->>S: aggiornamento completato
                        deactivate O
                    end
                    S->>S: accumulatore -= _dt
                end
                S->>S: updateCamera(delta)
                S->>V: modifica posizione / area della camera
            end
        end
        S-->>G: aggiornamento della scena completato
        deactivate S
    end

    rect rgb(243, 236, 252)
        Note over G,D: 4. DISEGNO — quale immagine mostriamo?
        G->>W: render(scenes)
        W->>D: SDL_RenderClear()
        loop Scene dal basso verso l'alto
            W->>S: render()
            opt GameScene active
                Note over S,V: Eventuali scene di sfondo prima,<br/>scene di primo piano dopo la View principale
                S->>V: render()
                V->>D: clipping e sfondo del viewport
                V->>S: objects(rect della camera)
                S-->>V: candidati nell'area<br/>quadtree se abilitato
                V->>V: ordina per layer
                loop Candidati RenderableObject
                    V->>O: draw(renderer, trasformazione)
                    opt Oggetto visibile e con sprite
                        O->>P: render(...)
                        P->>D: SDL_RenderTextureRotated(...)
                    end
                end
            end
        end
        W->>D: SDL_RenderPresent()
        W-->>G: frame presentato
    end
    G->>G: aggiorna la misura degli FPS
```

Il ciclo degli eventi raffigura quelli ordinari: gli eventi di finestra vengono invece inviati a tutte le scene; `Game` intercetta chiusura e comandi della scala temporale. I ritorni intermedi sono omessi per mantenere leggibile la sequenza.

### Quattro punti da fermare a lezione

1. **Un frame può contenere zero, uno o più passi di simulazione.** `updateControls()` e `updateCamera()` sono chiamati una volta per aggiornamento della scena; `update(_dt)` può ripetersi. Lo sprite viene disegnato soltanto dopo questi passi.
2. **`refreshObjects()` precede la simulazione.** Un `kill()` richiesto durante `update(_dt)` sarà gestito al successivo aggiornamento della scena, non automaticamente alla fine dello stesso frame. Una scena bloccata da un menu non riceve quell'aggiornamento.
3. **La scena chiama un metodo virtuale.** Per un `Object*` che punta a Mario, `obj->update(_dt)` entra in `Mario::update()`. La scena non deve conoscere il nome di ogni classe concreta.
4. **Aggiornare e disegnare sono due attraversamenti diversi.** L'aggiornamento delle scene procede dall'alto; il disegno dal basso. La `View` seleziona gli oggetti nell'area della camera e li ordina per `layer`.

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
        M->>M: annulla lo spostamento iniziale<br/>detectResolveCollisionsCCD(_dt)<br/>applica lo spostamento corretto
    else Collision detection discreta
        M->>M: detectCollisionsAABB()<br/>resolveCollisionsAABB()
    end
    Note over S,A: Durante la detection: query alla scena, test geometrici<br/>e collision(...) sui due oggetti<br/>Anche la risposta può cambiare la posizione
    Note over M: Ritorno a Mario::update():<br/>aggiorna stato, sceglie sprite e flip
    M-->>S: aggiornamento completato
    deactivate M
```

L'animazione dello sprite corrente avanza nella classe base; Mario sceglie poi quale sprite usare in base al nuovo stato. Le collisioni possono invocare `kill()` o creare oggetti, ma l'inserimento e la deallocazione restano affidati a `refreshObjects()`. Per la geometria dei contatti, vedi [Movimento e collisioni](CustomPlatformer-Movimento-e-Collisioni).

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
