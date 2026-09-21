# Rendering, camera e livelli

Il rendering attraversa quattro livelli distinti:

```text
Window -> Scene -> View -> RenderableObject -> Sprite
```

Separarli evita che coordinate del mondo, coordinate dello schermo e contenuto delle texture vengano confusi.

## `Window`: il dispositivo di uscita

`Window` crea `SDL_Window` e `SDL_Renderer`, abilita il blending e attiva il VSync. A ogni frame:

1. pulisce il renderer;
2. chiede alle scene di disegnarsi nell'ordine dello stack;
3. presenta il frame con `SDL_RenderPresent()`.

Il ridimensionamento aggiorna le dimensioni della finestra; gli eventi corrispondenti fanno ricalcolare i viewport delle scene.

## `View`: camera e viewport

La `View` collega due rettangoli:

- il **view rect**, espresso nelle coordinate della scena;
- il **viewport**, espresso come porzione normalizzata della finestra.

Da questi dati calcola:

- fattore di ingrandimento;
- trasformazione scena -> schermo;
- trasformazione schermo -> scena;
- correzione dell'aspect ratio;
- area di clipping.

`mapFromScene()` e usato per disegnare; `mapToScene()` serve per trasformare mouse e input grafici nel sistema del mondo.

### Culling

Prima di disegnare, `View::render()` chiede alla scena soltanto gli oggetti che intersecano il view rect. Con il quadtree attivo questa selezione evita una scansione completa del mondo.

## `RenderableObject`: presenza visiva nel mondo

`RenderableObject` estende `Object` con:

- colore e colore di sfondo;
- bordo e spessore;
- visibilita e lampeggio;
- angolo e velocita angolare;
- flip orizzontale o verticale;
- riferimento a uno `Sprite`.

Se lo sprite e nullo, l'oggetto viene disegnato come rettangolo colorato. Questo e utile per prototipi, debug e interfacce semplici.

## Ordinamento per layer

Gli oggetti visibili vengono ordinati per `layer` prima del disegno. Un valore piu alto viene disegnato dopo e quindi appare davanti.

```cpp
auto* shadow = new RenderableObject(scene, shadowRect, shadowSprite, 1);
auto* player = new RenderableObject(scene, playerRect, playerSprite, 2);
auto* effect = new RenderableObject(scene, effectRect, effectSprite, 3);
```

Il layer influenza il rendering, non la logica delle collisioni.

## `fit` e pixel art

Con `fit = true`, lo sprite viene adattato al rettangolo dell'oggetto. Con `fit = false`, il core conserva proporzioni e scala coerenti con `pixelUnitSize`, utile quando il rettangolo logico rappresenta un collider ma l'immagine deve estendersi oltre di esso.

Il filtro nearest impostato sulle texture mantiene nitida la pixel art durante l'ingrandimento.

## Aspect ratio

`Game` conserva l'aspect ratio desiderato. Le `View` possono applicarlo al proprio viewport, introducendo bande laterali o superiori invece di deformare la scena.

## Sorgenti di riferimento

- [`Window.h`](https://github.com/abria/agpunicas/blob/main/core/Window.h) e [`Window.cpp`](https://github.com/abria/agpunicas/blob/main/core/Window.cpp)
- [`View.h`](https://github.com/abria/agpunicas/blob/main/core/View.h) e [`View.cpp`](https://github.com/abria/agpunicas/blob/main/core/View.cpp)
- [`RenderableObject.h`](https://github.com/abria/agpunicas/blob/main/core/RenderableObject.h) e [`RenderableObject.cpp`](https://github.com/abria/agpunicas/blob/main/core/RenderableObject.cpp)
