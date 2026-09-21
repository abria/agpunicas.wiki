# Sprite, animazioni e testo

Uno `Sprite` non e un oggetto del mondo. E una strategia di disegno associata a un `RenderableObject`: conosce la texture e la porzione da campionare, mentre l'oggetto fornisce posizione, dimensione, layer e stato.

## Gerarchia

```mermaid
classDiagram
    Sprite <|-- AnimatedSprite
    Sprite <|-- TiledSprite
    Sprite <|-- FilledSprite
    Sprite <|-- TextSprite
```

| Classe | Quando usarla |
| --- | --- |
| `Sprite` | Una singola immagine o una regione di spritesheet. |
| `AnimatedSprite` | Una sequenza temporale di frame. |
| `TiledSprite` | Una composizione finita di tile differenti. |
| `FilledSprite` | Ripetizione della stessa tile per riempire un'area. |
| `TextSprite` | Testo rasterizzato con SDL3_ttf. |

## `Sprite`

Conserva un `SDL_Texture*` e un `RectI` sorgente. Se il rettangolo non e specificato, usa l'intera texture. `render()` applica camera, rotazione, flip e modalita `fit`, quindi chiama il renderer SDL3.

Le texture possono essere condivise da molti sprite: e il motivo per cui i progetti usano normalmente una `SpriteFactory` per caricare una spritesheet una sola volta.

## `AnimatedSprite`

Riceve:

- un vettore di rettangoli, uno per frame;
- il frame rate dell'animazione;
- un eventuale vettore di ricampionamento per cambiare ordine o ripetere frame;
- il numero di loop.

`update(dt)` avanza un indice frazionario. La classe puo essere messa in pausa, resettata, portata a un frame specifico e interrogata per sapere se l'animazione e terminata.

L'FPS dell'animazione e indipendente dagli FPS del gioco: e `dt` a mantenere corretta la velocita.

## `TiledSprite` e `FilledSprite`

`TiledSprite` percorre il rettangolo di destinazione e consuma una sequenza di tile in ordine di riga. E adatto a oggetti composti, pannelli o mappe costruite da celle diverse.

`FilledSprite` ripete sempre la stessa regione. E adatto a pattern continui, sfondi seamless e riempimenti.

Le due classi non supportano la rotazione della composizione completa.

## `TextSprite`

`TextSprite` usa `Fonts` e SDL3_ttf per creare una texture dal testo. Supporta:

- colore;
- margini;
- dimensione massima;
- allineamento orizzontale e verticale;
- stile normale, grassetto, corsivo o sottolineato.

La texture viene rigenerata soltanto quando cambiano testo o colore, perche rasterizzare un font e piu costoso di disegnare una texture gia pronta.

Il modulo richiede `WITH_TTF=ON`. Senza SDL3_ttf, il testo viene stampato sulla console una sola volta invece di essere renderizzato.

## Esempio concettuale

```cpp
auto* label = new RenderableObject(
    scene,
    RectF(0, 0, 4, 1),
    new TextSprite("Start", "Lucida"),
    10
);
```

La `Scene` possiede il `RenderableObject`; `TextSprite` si occupa soltanto del contenuto visivo.

## Sorgenti di riferimento

- [`Sprite.h`](https://github.com/abria/agpunicas/blob/main/core/Sprite.h)
- [`AnimatedSprite.h`](https://github.com/abria/agpunicas/blob/main/core/AnimatedSprite.h)
- [`TiledSprite.h`](https://github.com/abria/agpunicas/blob/main/core/TiledSprite.h)
- [`FilledSprite.h`](https://github.com/abria/agpunicas/blob/main/core/FilledSprite.h)
- [`TextSprite.h`](https://github.com/abria/agpunicas/blob/main/core/TextSprite.h)
- [`Fonts.h`](https://github.com/abria/agpunicas/blob/main/core/Fonts.h)
