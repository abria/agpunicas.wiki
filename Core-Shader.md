# Shader e post-processing

Il core puo applicare un effetto all'intero frame dopo avere disegnato tutte le scene. `Game` mette a disposizione tre modalita di finestra:

| Modalita | Classe | Uso |
| --- | --- | --- |
| Normale | `Window` | Rendering SDL senza post-processing |
| CPU | `CPUShaderWindow` | Effetti semplici calcolati dal processore |
| GPU | `GPUShaderWindow` | Effetti eseguiti da uno shader OpenGL |

## CPUShaderWindow

Quando e attivo uno shader CPU, il rendering segue questi passaggi:

1. tutte le scene vengono disegnate su una texture;
2. SDL legge i pixel dalla GPU alla memoria principale;
3. una funzione C++ modifica il buffer;
4. il buffer viene ricaricato in una texture;
5. la texture finale viene presentata nella finestra.

La funzione riceve puntatore ai pixel, larghezza, altezza e `pitch` in byte:

```cpp
void effect(Uint32* pixels, int width, int height, int pitch)
{
    // Elabora ogni riga rispettando pitch.
}
```

Lo shader si attiva e disattiva dinamicamente:

```cpp
auto window = dynamic_cast<CPUShaderWindow*>(Game::instance()->window());
window->setShader(effect);
// ...
window->setShader(nullptr);
```

Quando non e impostata alcuna funzione, `CPUShaderWindow` usa direttamente il normale percorso di `Window` ed evita copie inutili.

## Costo della CPU

Il numero di pixel cresce con l'area della finestra. Passare da `1280x720` a `2560x1440` significa elaborare quattro volte i pixel, oltre ai trasferimenti tra GPU e CPU. Per questo gli effetti CPU possono diventare costosi a schermo intero.

Sono indicati per effetti didattici o transitori, come una maschera circolare durante un cambio di scena. Il ciclo sui pixel deve usare il `pitch` ricevuto e limitare il lavoro alla regione realmente interessata quando possibile.

## GPUShaderWindow

`GPUShaderWindow` evita la lettura del frame da parte della CPU. Il risultato delle scene viene usato come texture da uno shader OpenGL, disegnato su un quadrilatero che copre la finestra.

Questa modalita e piu adatta a effetti continui o ad alta risoluzione, ma richiede che il progetto sia compilato con `WITH_SHADERS` e che siano disponibili OpenGL e GLEW.

## Confronto

| Aspetto | CPU | GPU |
| --- | --- | --- |
| Semplicita del codice | Maggiore | Minore |
| Trasferimento del frame | GPU -> CPU -> GPU | Resta sulla GPU |
| Prestazioni ad alta risoluzione | Limitate | Generalmente migliori |
| Dipendenze aggiuntive | Nessuna oltre SDL | OpenGL e GLEW |
| Valore didattico | Accesso diretto ai pixel | Pipeline shader reale |

Tutte le finestre del core abilitano il VSync sul renderer. Il VSync limita la presentazione dei frame, ma non elimina il costo del post-processing.

## Sorgenti

- [`Window.h`](https://github.com/abria/agpunicas/blob/main/core/Window.h)
- [`CPUShaderWindow.h`](https://github.com/abria/agpunicas/blob/main/core/CPUShaderWindow.h)
- [`CPUShaderWindow.cpp`](https://github.com/abria/agpunicas/blob/main/core/CPUShaderWindow.cpp)
- [`GPUShaderWindow.h`](https://github.com/abria/agpunicas/blob/main/core/GPUShaderWindow.h)
- [`GPUShaderWindow.cpp`](https://github.com/abria/agpunicas/blob/main/core/GPUShaderWindow.cpp)
- [`shaderUtils.h`](https://github.com/abria/agpunicas/blob/main/utils/shaderUtils.h)

Torna alla [panoramica del core](Core).
