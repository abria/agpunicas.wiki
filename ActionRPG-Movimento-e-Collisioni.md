# ActionRPG: movimento e collisioni

ActionRPG non usa Box2D. Il [core](Core-Scene-e-Oggetti) fornisce scene, oggetti e timestep; le classi di questo progetto definiscono movimento top-down, collider OBB, collision detection SAT e collision response. La gerarchia è simile a quella di CustomPlatformer, ma qui non ci sono gravità, salto o Swept AABB.

Se vuoi implementare un nemico, un trigger o un oggetto raccoglibile, leggi prima [Usare Contact: BEGIN, STAY ed END](Contatti-BEGIN-STAY-END): la callback è comune alle tre demo; qui approfondiamo la fisica che la alimenta.

## Responsabilità delle classi

```text
Object -> RenderableObject -> MovableObject -> CollidableObject
                                              |-> DynamicObject -> Link, Enemy, NPC, Sword
                                              |-> StaticObject
                                              `-> Trigger -> Portal
```

| Classe | Cosa aggiunge |
| --- | --- |
| `MovableObject` | `RotatedRectF` di riferimento, direzioni, velocità, forze di movimento e frenata. |
| `CollidableObject` | Collider OBB locale, query dei candidati, SAT, notifiche e interfaccia di collision response. |
| `DynamicObject` | Risposta ai contatti: separazione completa dagli statici e parziale dagli altri dinamici. |
| `StaticObject` | Ostacolo immobile; non esegue autonomamente detection e response nel proprio `update()`. |
| `Trigger` | Collider attraversabile che osserva un oggetto e attiva una callback. |

`Link`, `Soldier`, `NPC` e `Sword` aggiungono regole specifiche; la scena non contiene uno switch sul loro tipo a ogni frame.

## Movimento top-down

`MovableObject::update(dt)` salva la velocità precedente, applica forza lungo X e Y secondo le direzioni, frena gli assi senza input, limita la velocità per componente e chiama `setPos(pos() + vel * dt)`. Non applica gravità. Le frecce possono fornire contemporaneamente una direzione X e una Y; `DynamicObject::move()` aggiorna anche `_facingDir`, usata dagli sprite e dall'attacco.

`MovableObject` conserva un `RotatedRectF` (`_rrect`) e pubblica il suo bounding rectangle come `rect()` del `RenderableObject`. Il suo `setPos()` sposta `_rrect` e chiama `RenderableObject::setRect()`: quest'ultima notifica la scena, così il [quadtree](Core-Quadtree) può aggiornare la posizione dell'oggetto. Cambiare soltanto un campo locale senza passare da `setRect()` lascerebbe l'indice spaziale obsoleto.

## Collider, broad phase e narrow phase

`CollidableObject` crea per default un `_collider` rettangolare orientato nelle coordinate **locali** dell'oggetto. `sceneCollider()` lo sposta nel sistema della scena usando il centro di `_rrect`. Link e Soldier restringono il collider rispetto allo sprite; la spada cambia anche angolo e dimensioni durante l'animazione. `rect()` serve alle query spaziali e al culling, mentre `sceneCollider()` descrive la forma usata per il test preciso.

La **broad phase** chiede alla scena i candidati tramite il rettangolo di ingombro. Nel codice attuale `RPGGameScene` imposta `_useQuadtree = false`, quindi la query scandisce gli oggetti; la scena può comunque supportare l’indice spaziale. La **narrow phase** esclude sé stesso, oggetti rimossi o non collidibili e coppie rifiutate da `collidableWith()`, poi usa `checkCollisionSAT()` sui vertici degli OBB. SAT restituisce una normale e una profondità di compenetrazione. La detection rimane **discreta**, senza un tempo d’impatto continuo.

```text
setPos() -> notifica lo spostamento alla scena
resolveCollisions() -> candidati, SAT e correzione delle posizioni
detectContacts() -> SAT alla posizione risolta, con tolleranza di contatto
collision(with, contact, normal) -> regole di gameplay
```

## Notifiche e collision response

Prima che la scena distrugga un oggetto, `CollidableObject::forgetObject()` elimina i riferimenti a esso dai contatti memorizzati, anche se l'oggetto che li conserva è congelato: vedi il [ciclo di vita degli oggetti](Core-Scene-e-Oggetti#ciclo-di-vita-di-un-oggetto).

`collision(with, contact, normal)` riceve le stesse fasi BEGIN, STAY ed END dei platformer. Cambia soltanto il parametro geometrico: una normale vettoriale per i rettangoli ruotati, opposta sui due oggetti e nulla su END. Per trigger e colpi unici usa `contact == Contact::BEGIN`; per reagire a ingresso e permanenza usa `contact != Contact::END`. La [guida a Contact](Contatti-BEGIN-STAY-END) mostra come scrivere gli handler.

I contatti vengono notificati dopo la correzione fisica. Per mantenere STAY quando due oggetti si toccano senza compenetrarsi, `detectContacts()` usa una piccola tolleranza: amplia il collider nelle sue coordinate locali e applica ancora SAT ai vertici. Il bounding rectangle serve solo a selezionare i candidati.

`DynamicObject::resolveCollisions()` accumula le correzioni: l’intera profondità contro uno `StaticObject` non compenetrabile, un decimo contro un altro `DynamicObject`. La risposta morbida fra dinamici è mantenuta anche se sono compenetrabili; non applicare quindi ad ActionRPG automaticamente la regola fisica dei platformer. Statici e trigger non eseguono un proprio solver e ricevono gli eventi dagli oggetti attivi.

`CollidableObject::intersectsRect()` usa prima il bounding rectangle e poi SAT; `intersectsLine()` usa il collider orientato. Per questo anche query della scena e raycast di interazione possono tenere conto della geometria reale, oltre al `rect()` usato come prima selezione.

## Debug e confronto

La visualizzazione dei collider sovrappone l'OBB allo sprite. È particolarmente utile per distinguere Link, Soldier e Sword dalle loro immagini. Confronta questo percorso con la [CCD di CustomPlatformer](CustomPlatformer-Movimento-e-Collisioni): un eventuale quadtree accelererebbe la selezione dei candidati, ma non trasformerebbe SAT in detection continua.

## Sorgenti

- [`MovableObject.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/MovableObject.cpp)
- [`CollidableObject.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/CollidableObject.cpp)
- [`DynamicObject.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/DynamicObject.cpp), [`StaticObject.h`](https://github.com/abria/agpunicas/blob/main/ActionRPG/StaticObject.h) e [`Trigger.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/Trigger.cpp)
- [`RPGGameScene.cpp`](https://github.com/abria/agpunicas/blob/main/ActionRPG/RPGGameScene.cpp) e [`utils/collisionUtils.h`](https://github.com/abria/agpunicas/blob/main/utils/collisionUtils.h)

Prosegui con [Pathfinding e NPC](ActionRPG-Pathfinding-e-NPC).
