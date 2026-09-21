# Servizi e risorse

Alcune funzionalita devono essere condivise da tutto il programma. Il core le raccoglie in servizi accessibili tramite il template `Singleton`.

## Singleton

`Singleton<T>` conserva una sola istanza di un tipo e la espone con `instance()`.

```cpp
Audio::instance()->playSound("jump");
auto font = Fonts::instance()->font("Lucida");
```

`setInstance()` permette anche un uso polimorfico. `Game`, per esempio, puo registrare come istanza globale un oggetto di una classe derivata definita dal progetto.

Le istanze vengono create al primo accesso e devono essere distrutte con `uninstance()` durante la chiusura. Il pattern e comodo per servizi realmente globali, ma non va usato come sostituto automatico del passaggio esplicito delle dipendenze.

## Audio

`Audio` inizializza SDL_mixer e carica una sola volta le risorse presenti in:

```text
assets/sounds/*.wav
assets/musics/*.wav
```

L'identificatore usato dal codice deriva dal nome del file. I suoni dispongono di piu tracce, cosi lo stesso effetto puo sovrapporsi a se stesso; la musica usa invece una traccia dedicata.

Il servizio espone operazioni per riprodurre, fermare, mettere in pausa e riprendere suoni e musica. La riproduzione in loop e controllata dal parametro `loops`.

## Font

`Fonts` e disponibile quando il core viene compilato con `WITH_TTF`. Carica i file trovati in:

```text
assets/fonts/
```

I font vengono aperti a una risoluzione di rasterizzazione comune e sono poi usati da `TextSprite` per generare le texture del testo. Anche qui l'accesso avviene per nome, senza riaprire il file a ogni scritta.

## Scheduler

Lo `Scheduler` appartiene a ogni `Scene` e consente di eseguire una funzione dopo un intervallo, una sola volta o periodicamente. Anche `Object` espone metodi di scheduling, collegando le attivita alla scena che lo contiene.

E adatto a eventi di gioco come cooldown, animazioni ritardate e transizioni. Non crea thread: le funzioni vengono eseguite durante l'aggiornamento della scena.

## Percorso degli asset

I servizi costruiscono i percorsi a partire da `SDL_GetBasePath()`, cioe dalla cartella dell'eseguibile, e poi cercano la sottocartella `assets`.

```text
cartella-eseguibile/
|-- gioco
`-- assets/
    |-- fonts/
    |-- musics/
    `-- sounds/
```

Per rispettare questo contratto, i progetti copiano gli asset accanto all'eseguibile con un comando post-build di CMake. Il programma non dipende quindi dalla cartella dalla quale viene avviato.

## Dipendenze opzionali

Il file CMake del core collega SDL3 e SDL3_image. Le altre capacita sono abilitate in base alle opzioni del progetto:

| Opzione | Funzionalita |
| --- | --- |
| `WITH_TTF` | `Fonts` e `TextSprite` con SDL3_ttf |
| `WITH_SHADERS` | post-processing GPU con OpenGL e GLEW |

SDL3_mixer e attualmente una dipendenza del core ed e collegato sempre, perche il servizio `Audio` fa parte della libreria.

## Sorgenti

- [`Singleton.h`](https://github.com/abria/agpunicas/blob/main/core/Singleton.h)
- [`Audio.h`](https://github.com/abria/agpunicas/blob/main/core/Audio.h)
- [`Audio.cpp`](https://github.com/abria/agpunicas/blob/main/core/Audio.cpp)
- [`Fonts.h`](https://github.com/abria/agpunicas/blob/main/core/Fonts.h)
- [`Fonts.cpp`](https://github.com/abria/agpunicas/blob/main/core/Fonts.cpp)
- [`Scheduler.h`](https://github.com/abria/agpunicas/blob/main/core/Scheduler.h)
- [`CMakeLists.txt`](https://github.com/abria/agpunicas/blob/main/core/CMakeLists.txt)

Prosegui con [Editor dei livelli](Core-Editor).
