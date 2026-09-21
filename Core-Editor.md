# Editor dei livelli

Il core include un piccolo editor visuale per descrivere la geometria di un livello. L'editor non crea direttamente nemici, piattaforme o portali: salva forme, nomi e categorie in JSON. Sarà poi il progetto a interpretare quei dati.

## Componenti

| Classe | Responsabilità |
| --- | --- |
| `EditorScene` | Gestisce modalità, input, griglia, camera e salvataggio |
| `EditorUI` | Mostra aiuti, coordinate, cursore e campi di testo |
| `EditableObject` | Rappresenta una forma selezionabile e serializzabile |

Quando si apre l'editor, `EditorScene` e `EditorUI` vengono aggiunte allo stack sopra la `GameScene`. La vista dell'editor parte dalla vista corrente del gioco e le sue variazioni vengono sincronizzate con essa.

## Forme supportate

`EditableObject` supporta tre tipi di geometria:

- rettangolo allineato agli assi (`rect`);
- rettangolo ruotato (`rotRect`);
- spezzata composta da più punti (`multiline`).

Ogni forma possiede inoltre:

- una categoria numerica, mostrata con un colore distinto;
- il nome della categoria;
- un nome libero assegnato all'oggetto.

## Flusso di lavoro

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
| `Q` | Salva ed esce dall'editor |
| `Esc` | Annulla la modalità corrente |

La rotellina controlla zoom o rotazione in base allo stato. Con `Ctrl` modifica invece la dimensione delle celle della griglia.

## Formato JSON

Il file contiene la versione del core, l'elenco delle categorie e gli oggetti geometrici:

```json
{
  "core_version": "...",
  "categories": ["Platform", "Enemy", "Portal"],
  "objects": [
    {
      "category": 0,
      "name": "floor",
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

Per un rettangolo ruotato vengono salvati centro, dimensioni e angolo; per una spezzata viene salvata la sequenza dei punti.

## Dal JSON al gioco

La separazione più importante è questa:

```text
Editor -> descrizione geometrica e categorie -> LevelLoader del progetto -> oggetti di gioco
```

Il core sa che una forma appartiene, per esempio, alla categoria `Portal`, ma non sa quale classe concreta istanziare. Questa associazione appartiene al caricatore del singolo motore o progetto. Di conseguenza lo stesso editor può servire giochi con regole molto diverse.

## Sorgenti

- [`EditorScene.h`](https://github.com/abria/agpunicas/blob/main/core/EditorScene.h)
- [`EditorScene.cpp`](https://github.com/abria/agpunicas/blob/main/core/EditorScene.cpp)
- [`EditorUI.h`](https://github.com/abria/agpunicas/blob/main/core/EditorUI.h)
- [`EditableObject.h`](https://github.com/abria/agpunicas/blob/main/core/EditableObject.h)
- [`EditableObject.cpp`](https://github.com/abria/agpunicas/blob/main/core/EditableObject.cpp)

Prosegui con [Shader e post-processing](Core-Shader).
