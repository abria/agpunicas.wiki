# Editor dei livelli

Il core include un piccolo editor visuale per descrivere la geometria di un livello. L'editor non crea direttamente nemici, piattaforme o portali: salva geometrie, categorie e nomi opzionali in JSON, conservando le proprietà aggiuntive. `LevelData` legge e valida il formato comune; il loader del progetto interpreta i dati e crea le entità.

## Componenti

| Classe | Responsabilità |
| --- | --- |
| `EditorScene` | Gestisce modalità, input, griglia, camera e salvataggio |
| `EditorUI` | Mostra aiuti, coordinate, cursore e campi di testo |
| `EditableObject` | Rappresenta una forma selezionabile e serializzabile, conservando le proprietà JSON aggiuntive |
| `LevelData` | Condivide lettura, validazione, conversioni geometriche e salvataggio con i loader |

Quando si apre l'editor, `EditorScene` e `EditorUI` vengono aggiunte allo stack sopra la `GameScene`. La vista dell'editor parte dalla vista corrente del gioco e le sue variazioni vengono sincronizzate con essa.

## Forme supportate

`EditableObject` supporta tre tipi di geometria:

- rettangolo allineato agli assi (`rect`);
- rettangolo ruotato (`rotRect`);
- spezzata composta da più punti (`multiline`).

Ogni forma possiede inoltre:

- una categoria numerica, mostrata con un colore distinto;
- il nome della categoria;
- un nome libero **opzionale**, utile soltanto quando occorre identificare una regione specifica.

## Flusso di lavoro

Dal gioco, `E` apre il JSON effettivamente caricato dalla scena. Il `LevelLoader` registra questo percorso tramite `world->setJsonPath(path)`.

In modalità normale si può selezionare un oggetto con il tasto sinistro, eliminarlo con il destro e spostare la vista con il tasto centrale. Gli strumenti principali sono:

| Comando | Azione |
| --- | --- |
| `R` | Disegna un rettangolo |
| `L` | Disegna una spezzata |
| `Spazio` | Passa alla categoria successiva durante il disegno |
| `R` su categoria/oggetto | Rinomina l'elemento corrente |
| `S` | Attiva o disattiva lo snap alla griglia |
| `G` | Mostra o nasconde la griglia |
| `Ctrl+S` | Salva il JSON |
| `Q` in modalità normale | Salva ed esce dall'editor |
| `Esc` | Disattiva lo strumento o la selezione; durante la rinomina annulla il testo inserito |

`Esc` non è un comando globale di uscita: raggiunge la scena dell'editor, che è bloccante e protegge il gioco sottostante dagli stessi input. L'annullamento pulisce anche trascinamento, ridimensionamento e pan in corso.

La rotellina controlla zoom o rotazione in base allo stato. Con `Ctrl` modifica invece la dimensione delle celle della griglia.

## Formato JSON

Il file contiene `core_version`, l'elenco `categories` e gli oggetti geometrici in `objects`:

```json
{
  "core_version": "3.7.3",
  "categories": ["Static"],
  "objects": [
    {
      "category": 0,
      "rect": {
        "x": 0,
        "y": 12,
        "width": 20,
        "height": 1,
        "yUp": false
      }
    }
  ]
}
```

Per un rettangolo ruotato vengono salvati centro, dimensioni e angolo **in gradi**; `LevelData` lo converte in radianti a runtime. Per una spezzata viene salvata la sequenza dei punti. La categoria è sufficiente per la maggior parte degli oggetti: `name` viene omesso quando è vuoto. In ActionRPG rimane, per esempio, sui due portali `A` che il loader deve collegare.

Il formato è comune ai quattro prototipi. Dimensioni della scena, pixel per unità, timestep e colore di sfondo sono definiti nel loader C++ e passati al costruttore della scena; la vista iniziale è definita nella scena concreta. L'editor usa la scena già creata e non salva questi parametri. Vedi [LevelData e livelli JSON](Core-Livelli-JSON).

## Disegnare una slope

In CustomPlatformerSlopes premi `L`, scegli la categoria `Slope` con Spazio, fai clic sui due estremi e premi `Esc` per terminare. La linea determina sia la pendenza sia il verso: invertire l'ordine dei punti non cambia la rampa. Per segmenti orizzontali usa `Platform`. Le slope sono collider trasparenti sopra la grafica di sfondo.

## Dal JSON al gioco

La separazione più importante è questa:

```text
Editor -> JSON -> LevelData -> LevelLoader::loadJson() -> oggetti di gioco
```

Il core sa che una forma appartiene, per esempio, alla categoria `Portal`, ma non sa quale classe concreta istanziare. Questa associazione appartiene al caricatore del singolo motore o progetto. Di conseguenza lo stesso editor può servire giochi con regole molto diverse.

## Proprietà conservate e file salvato

L'editor aggiorna geometrie, categorie e nomi, conservando le proprietà di gioco degli oggetti, per esempio `range`, `vertical`, `content` e `patrolRect`. Queste proprietà si modificano direttamente nel JSON: non c'è un pannello dedicato. Sprite, colori e layer sono stabiliti nel C++; i colori delle categorie nell'editor servono soltanto a distinguere le forme.

Le immagini di sfondo sono create nel loader C++ e restano visibili nell'editor senza diventare regioni selezionabili. In Box2DPlatformer si modifica la polilinea `Terrain`, in ActionRPG i collider e gli spawn sopra le immagini di overworld e casa. Anche sfondi e parallassi si configurano nel C++, non nel JSON.

I JSON caricati sono **copie accanto all'eseguibile**. CMake li ricopia dai sorgenti a ogni build, anche senza modifiche C++. Dopo il salvataggio nell'editor, riporta quindi il file nel progetto prima della build successiva. Ricarica il livello o riavvia il gioco per ricreare le entità con le geometrie modificate.

## Sorgenti

- [`core/LevelData.cpp`](https://github.com/abria/agpunicas/blob/main/core/LevelData.cpp)
- [`EditorScene.h`](https://github.com/abria/agpunicas/blob/main/core/EditorScene.h)
- [`EditorScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/EditorScene.cpp)
- [`EditorUI.h`](https://github.com/abria/agpunicas/blob/main/core/EditorUI.h)
- [`EditableObject.h`](https://github.com/abria/agpunicas/blob/main/core/EditableObject.h)
- [`EditableObject.cpp`](https://github.com/abria/agpunicas/blob/main/core/EditableObject.cpp)

Prosegui con [Shader e post-processing](Core-Shader).
