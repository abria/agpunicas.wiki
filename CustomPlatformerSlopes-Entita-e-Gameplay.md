# CustomPlatformerSlopes — Entità e gameplay

[Torna alla panoramica](CustomPlatformerSlopes) · [Movimento e collisioni](CustomPlatformerSlopes-Movimento-e-Collisioni)

Le interazioni usano `collision(with, contact, fromDir)`. La guida [Usare Contact](Contatti-BEGIN-STAY-END) spiega come scegliere fra ingresso, permanenza e uscita senza modificare la fisica.

## Mario e le animazioni

`Mario` traduce i comandi in movimento, salto, corsa e accovacciamento e gestisce le interazioni specifiche del personaggio. Il supporto alle rampe è pianificato da `Slope` e applicato da `DynamicObject`: Mario eredita rallentamento in salita, accelerazione in discesa, scivolamento a riposo e raccordi fra superfici.

L’animazione di camminata considera anche lo spostamento effettivo dovuto allo scivolamento. Quando il giocatore rilascia il comando in salita, l’inerzia residua viene smorzata rapidamente e Mario inizia a scendere muovendo le gambe. Quando sale una rampa con un comando attivo, Mario usa l’animazione di corsa anche senza il tasto di corsa.

## Nemici, blocchi e oggetti

Il livello contiene i quattro `Goomba` descritti nel JSON. Nemici e power-up condividono con Mario il comportamento dei dinamici sulle rampe e sulle piattaforme attraversabili.

`Block` rappresenta i blocchi delle categorie `Block`, `Brick` e `Wood`. Il campo JSON `content`, separato dall’etichetta `name`, può essere vuoto oppure contenere `coin`, `powerup`, `life` o `starman`. `Coin`, `CoinSpawnable`, `Spawnable`, `Mushroom` e `Points` completano le interazioni con oggetti, ricompense e punteggi.

`Lift` rappresenta una piattaforma cinematica mobile. `Platform` descrive superfici orizzontali attraversabili dal basso e dai lati; `Slope` descrive le rampe statiche. I rispettivi ruoli sono visibili nel [diagramma delle classi](CustomPlatformerSlopes-Diagramma-delle-classi).

La linea di morte è un `Trigger` creato dal loader a `y = 4`. `HUD` e `Menu` usano le scene di interfaccia del core per informazioni e pausa.

## Scegliere la fase nelle entità

| Meccanica | Evento da gestire |
| --- | --- |
| Raccogliere una moneta o un fungo | BEGIN: assegna la ricompensa e chiama `kill()`. END non assegna altre ricompense. |
| Colpire un blocco dal basso | BEGIN di Mario con `fromDir == Direction::DOWN` per il blocco. |
| Contatto fra nemico e Mario | BEGIN e STAY, con i controlli su invincibilità, protezione e lato del contatto. |
| Nemico o fungo contro una parete | Reagisci mentre il contatto esiste se il lato urtato coincide con la direzione di marcia; così non inverti il verso a ogni STAY. |
| Trasporto su un Lift | BEGIN/STAY aggiornano il passeggero; END lo rimuove e riabilita il CCD. |
| Linea di morte | Il task del Trigger parte su BEGIN dell’oggetto osservato. |

Sulle rampe gli eventi arrivano dopo la conferma dell’appoggio. Un handler può quindi richiedere un rimbalzo senza che il successivo allineamento del corpo lo annulli.

## Comandi

| Tasto | Azione |
| --- | --- |
| Frecce sinistra/destra | Movimento |
| Spazio | Salto |
| Z | Corsa |
| Freccia giù | Accovacciamento |
| Invio / Esc | Pausa durante il gioco |
| T / H | Power-up / power-down di prova |
| C | Mostra i collider |
| R | Mostra i rettangoli degli oggetti |
| M | Camera manuale |
| V | Attiva/disattiva musica ed effetti, anche nei menu e in pausa |
| E | Editor del livello |

Nell’editor i comandi seguono la [guida comune](Core-Editor): `Ctrl+S` salva, `Q` in modalità normale salva ed esce, `Esc` annulla lo strumento o l’operazione corrente.

## Sorgenti

- [Mario.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Mario.cpp)
- [Goomba.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Goomba.cpp)
- [Block.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Block.cpp)
- [PlatformerGameScene.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/PlatformerGameScene.cpp)
- [LevelLoader.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/LevelLoader.cpp)
