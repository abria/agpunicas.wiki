# CustomPlatformerSlopes — Scena e risorse

[Torna alla panoramica](CustomPlatformerSlopes) · [Movimento e collisioni](CustomPlatformerSlopes-Movimento-e-Collisioni)

## Librerie condivise e caricamento

Il progetto collega `../core` e usa `../utils`. Game loop, scene, rendering, audio, editor e `LevelData` provengono dalle stesse librerie degli altri prototipi. Le classi di fisica e gameplay rimangono nella cartella del gioco.

`LevelLoader::load("1-1")` legge `levels/1-1.json` accanto all’eseguibile tramite `LevelData`, costruisce `PlatformerGameScene` e passa il documento a `loadJson()`. Quest’ultimo configura la scena e converte categorie e proprietà nelle classi concrete. Il documento contiene `scene`, `categories`, `objects` e `backgroundImages`, secondo il [formato condiviso](Core-Livelli-JSON).

La scena usa `yUp: false`: Y cresce verso il basso. I rettangoli devono essere allineati agli assi. Spawn di Mario, quattro Goomba, oggetti, sfondo e impostazioni sono nel JSON; la linea di morte a `y = 4` resta un trigger creato dal loader.

## Categorie del livello

| Categoria | Interpretazione |
| --- | --- |
| `Static`, `Pipe` | Rettangoli solidi; sprite e colore opzionali. |
| `Slope` | Rampa triangolare costruita da un rettangolo e dal verso della salita. |
| `Platform` | Polilinea con segmenti orizzontali attraversabili dal basso e dai lati. |
| `Block`, `Brick`, `Wood` | Blocchi dei diversi tipi; `content` specifica il contenuto. |
| `Coin`, `Goomba`, `Mario` | Oggetti e personaggi; il rettangolo definisce la posizione di spawn. |
| `Lift` | Piattaforma mobile, con `vertical` e `range` positivo. |

`category` è un indice nell’array `categories`. `name` è un’etichetta opzionale: il contenuto dei blocchi usa il campo separato `content`.

## Aggiungere una rampa

Nel livello distribuito `Slope` ha indice 9. Un esempio completo di regione è:

```json
{
  "category": 9,
  "rect": {"x": 5, "y": -1, "width": 3, "height": 2, "yUp": false},
  "risesRight": true,
  "color": [190, 120, 65, 255],
  "layer": 1
}
```

`risesRight: true` indica una salita verso destra; `false` verso sinistra. Larghezza e altezza devono essere positive. `color` è un colore RGBA, con componenti intere fra 0 e 255. Le rampe sono disegnate direttamente come triangoli, senza sprite.

Le sei rampe del livello permettono di provare tre situazioni:

- fra `x = 5` e `x = 12`: salita, raccordo piano e discesa;
- fra `x = 20` e `x = 27`: rampe raccordate al primo tubo;
- fra `x = 45` e `x = 53`: due pendenze che formano una valle.

## Sfondo, sprite e audio

Lo sfondo di `1-1` è descritto in `backgroundImages` e registrato nella scena per essere visibile anche nell’editor. Non genera una regione modificabile sovrapposta ai collider. `SpriteFactory` gestisce gli sprite SMB3; il servizio `Audio` condiviso carica suoni e musiche, incluse le musiche MP3 del prototipo.

## Editor e salvataggio

`E` apre l’editor sul livello caricato. Le rampe si modificano tramite il rettangolo che le delimita; `risesRight`, `color`, `content` e le altre proprietà specifiche si impostano nel JSON e vengono conservate dal salvataggio dell’editor.

L’editor salva la copia del livello accanto all’eseguibile. Prima della build successiva occorre riportare le modifiche nel JSON sorgente: CMake ricopia i livelli a ogni compilazione. Per applicare le modifiche bisogna ricaricare il livello o riavviare il gioco. Vedi anche [Editor dei livelli](Core-Editor).

## Sorgenti

- [levels/1-1.json](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/levels/1-1.json)
- [LevelLoader.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/LevelLoader.cpp)
- [SpriteFactory.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/SpriteFactory.cpp)
- [CMakeLists.txt](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/CMakeLists.txt)
