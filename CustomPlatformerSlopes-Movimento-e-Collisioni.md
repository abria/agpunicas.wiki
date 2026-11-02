# CustomPlatformerSlopes — Movimento e collisioni

[Torna alla panoramica](CustomPlatformerSlopes) · [Scena e risorse](CustomPlatformerSlopes-Scena-e-Risorse) · [Entità e gameplay](CustomPlatformerSlopes-Entita-e-Gameplay)

Il problema delle rampe è far camminare un corpo **AABB**, che rimane verticale, su un segmento inclinato. La strategia del prototipo consiste nel **calcolare prima lo spostamento necessario a seguire la superficie**, sottoporlo alle collisioni con il resto del mondo e infine ripristinare lo stato fisico dell'oggetto appoggiato.

La pendenza non viene trattata come un blocco rettangolare e non si applica un generico solver per corpi rigidi. Si impone un vincolo geometrico ai piedi dell'oggetto, con regole di movimento arcade. Il calcolo appartiene a `Slope`, che pianifica il passo e poi lo verifica; `DynamicObject` lo collega al ciclo di collisione, quindi Mario, nemici e power-up ereditano il comportamento.

Le figure sono tratte dalla relazione [Slope in SimplePlatformer](https://claude.ai/artifact/86ze9SdbxTd1KGXnAZWAxw), fornita dall'autore, con le etichette adattate a questo prototipo: **prepare** indica `Slope::prepareMovement()`, **finish** indica `Slope::Motion::finishMovement()` e **piano** il rettangolo pianificato prima delle altre collisioni. La spiegazione è adattata al codice di **CustomPlatformerSlopes**, che aggiunge scivolamento, collisioni discrete e gestione dell'inizio/fine dei contatti.

Se vuoi implementare un nemico, un trigger o un oggetto raccoglibile, leggi prima [Usare Contact: BEGIN, STAY ed END](Contatti-BEGIN-STAY-END): la callback è comune alle tre demo; qui approfondiamo la fisica che la alimenta.

## 1. Geometria e convenzioni

In tutte le figure **y cresce verso il basso**. Un valore di y minore indica quindi una superficie più alta. Le misure sono in unità di scena; una unità corrisponde alla dimensione nominale di un blocco, non a un pixel.

`Slope` riceve un segmento inclinato (`LineF`) e calcola internamente il rettangolo che lo contiene e `_risesRight`: true indica una salita verso destra. Il verso non dipende dall'ordine degli estremi. Nell'editor la rampa è una linea di categoria `Slope`, senza un campo JSON `risesRight`. **Solo il segmento inclinato sostiene il corpo**: base e lato verticale dell'ingombro non sono superfici solide. Nel gioco il collider è trasparente e la grafica proviene dallo sfondo; i triangoli nelle figure servono alla spiegazione geometrica.

`Slope::sweep()` e `Slope::overlap()` restituiscono `false`: il rettangolo che delimita la rampa non deve creare collisioni né nel percorso CCD né in quello discreto. Il contatto con il segmento viene risolto esplicitamente da `Slope::prepareMovement()` e `Slope::Motion::finishMovement()`, invocati da `DynamicObject`.

Nelle figure il corpo iniziale è azzurro pieno, il risultato è blu tratteggiato, il risultato senza un determinato passaggio è rosso tratteggiato, il piano ancora da correggere è grigio e il piede a monte è arancione.

### Sovrapposizione orizzontale

`overlapsX(body)` verifica l'intersezione **stretta** delle proiezioni sull'asse x:

```cpp
body.right() > rect().left() && body.left() < rect().right()
```

Toccare un estremo senza sovrapporsi non basta. Questo test non dice ancora che il corpo poggia sulla rampa: serve anche il confronto fra i piedi e la superficie.

![Sovrapposizione orizzontale: intersezione, solo contatto con l'estremo, corpo esterno](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/overlap-x.svg)

### Perché campionare sotto il piede a monte

Un AABB non ruota per seguire la pendenza. Per tenerlo interamente sopra il segmento, si campiona la superficie sotto l'angolo inferiore rivolto a monte: il destro se la rampa sale a destra, il sinistro nel caso opposto. Campionare al centro lascerebbe il lato a monte dentro la rampa.

![Quota di appoggio sotto il piede a monte nelle due orientazioni](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/surface-y.svg)

`surfaceY(body)` calcola:

```cpp
float footX = _risesRight ? body.right() : body.left();
float x = std::max(rect().left(), std::min(footX, rect().right()));
float t = (x - rect().left()) / rect().size.x;
return _risesRight ? rect().bottom() - t * rect().size.y
                   : rect().top() + t * rect().size.y;
```

Il **clamp** è parte della geometria dei raccordi: quando il piede supera un estremo, si usa la quota dell'estremo, anziché prolungare indefinitamente la retta inclinata. Questo permette di entrare da un piano, arrivare sulla sommità e uscire dalla rampa. Il clamp non crea un pavimento infinito: `overlapsX` stabilisce separatamente se esiste ancora supporto.

## 2. Le responsabilità e l'ordine di un passo

| Classe | Responsabilità |
| --- | --- |
| `MovableObject` | Integra gravità, accelerazioni, attrito e salto. Conserva velocità corrente e precedente. |
| `CollidableObject` | Annulla il movimento libero, salva `movementStartCollider()` e chiama gli hook `prepareMovement()` e `finishMovement()`. Esegue CCD o risoluzione discreta, registra i contatti e notifica BEGIN, STAY ed END. |
| `Slope` | Geometria della rampa, fattore di velocità e scivolamento. Pianifica il passo (`prepareMovement`), lo verifica (`Motion::finishMovement`) e riconosce il raccordo in cima (`joinsTop`). |
| `Slope::Motion` | Piano di un passo per un singolo corpo: supporto candidato, fattore orizzontale, scivolamento, velocità e quota pianificate. |
| `DynamicObject` | Conserva il proprio `_slopeMotion` e ridefinisce gli hook. Applica la posizione finale con `setPos()`, registra il supporto ed esclude il blocco del raccordo in `collidableWith()`. |
| `Platform` | Filtra i contatti con le piattaforme attraversabili usando `movementStartCollider()`. |

**La rampa è condivisa, il piano no.** Più corpi possono trovarsi sulla stessa `Slope`: per questo lo stato del passo non sta nella rampa, ma in un `Slope::Motion` che `DynamicObject` conserva nel proprio `_slopeMotion`. `Slope::prepareMovement()` è statica e non legge attributi protetti del corpo: riceve il corpo, un riferimento alla velocità da adattare e le informazioni sul comando. `Motion::finishMovement()` corregge una copia del collider; spostare davvero il corpo resta compito di `DynamicObject`.

| Campo di `Slope::Motion` | Significato |
| --- | --- |
| `support` | Rampa candidata all'arrivo; `nullptr` se il passo non segue una rampa. |
| `xFactor` | Fattore applicato alla velocità orizzontale per questo passo (1 = nessuna modifica). |
| `sliding` | Scivolamento passivo: la velocità orizzontale è fornita dalla rampa e rimossa dopo il passo. |
| `velocityY`, `bottom` | Velocità verticale e quota dei piedi pianificate, da confrontare con il risultato delle collisioni. |

```mermaid
flowchart TD
    A[MovableObject::update: accelerazioni e movimento libero] --> B[Annulla il movimento libero]
    B --> C[Salva movementStartCollider]
    C --> D[prepareMovement: Slope::prepareMovement restituisce il piano Motion]
    D --> F{CCD attivo?}
    F -->|Sì| G[CCD: risolvi le velocità, poi muovi]
    F -->|No| H[Muovi, rileva sovrapposizioni e correggi la posizione]
    G --> I[finishMovement: Motion::finishMovement verifica il supporto]
    H --> I
    I --> K[DynamicObject: setPos e registrazione del supporto]
    K --> J[detectContacts: notifica BEGIN, STAY, END]
```

`CollidableObject::update()` usa questo ordine per entrambi i percorsi. `dt <= 0` interrompe l'aggiornamento; la fisica congelata non entra nei passaggi delle rampe.

Il movimento libero viene annullato perché la scelta del supporto e il CCD devono partire dalla posizione iniziale. **Preparare il movimento e confermare il contatto sono due operazioni diverse**: tra le due, un muro può ridurre lo spostamento, un lift può intercettare la discesa. Le callback di Contact vengono eseguite dopo la finalizzazione: un rimbalzo richiesto dalla logica di gioco non viene quindi sovrascritto dall'allineamento alla rampa.

### Corrispondenza con il prototipo del Drive

| Nel prototipo didattico | In CustomPlatformerSlopes |
| --- | --- |
| `SlopeObject` | `Slope` |
| Prima parte di `resolveCollisions()` | `Slope::prepareMovement()`, chiamata dall'hook `DynamicObject::prepareMovement()` |
| Attributi temporanei del corpo (`_slope`, `_x_vel_factor`) | Campi di `Slope::Motion` (`support`, `xFactor`), conservati in `_slopeMotion` |
| Solver CCD della classe base | CCD **oppure** rilevazione e risoluzione AABB discreta |
| Controlli dopo il CCD e finalizzazione in `update()` | `Slope::Motion::finishMovement()`, applicata da `DynamicObject::finishMovement()` dopo il movimento effettivo |
| Scrittura di `_rect.pos` | Correzione di una copia del collider, poi `setPos()` per notificare anche l'indice spaziale della scena |
| Notifiche del contatto | Registrazione del supporto, poi notifiche BEGIN, STAY ed END |

Il nucleo geometrico conserva la stessa suddivisione e i nomi locali del refactoring didattico: `curRect`, `nextRect`, `curSlope`, `contactY`.

## 3. Prima del movimento: riconoscere il supporto

Prima dell'hook, `CollidableObject::update()` memorizza `movementStartCollider()`. `DynamicObject::prepareMovement()` sostituisce poi il piano del passo precedente con uno nuovo:

```cpp
_slopeMotion = Slope::prepareMovement(*this, _vel, _xDir == Direction::NONE, _xVelMin, dt);
```

La velocità viene adattata attraverso il riferimento `velocity`. Il terzo parametro, `released`, indica che non c'è comando orizzontale; `minSpeed` è la velocità minima sotto la quale il corpo si considera fermo. Un piano costruito da zero a ogni passo non può ereditare uno stato non aggiornato.

### Un salto deve poter staccare il corpo

Se `velocity.y < 0`, `Slope::prepareMovement()` restituisce subito un piano vuoto: nessun supporto e fattore 1. Lo stesso accade per un corpo non collidibile. La velocità negativa in questo punto rappresenta un salto o un altro moto verso l'alto, non la salita geometrica lungo una rampa: quest'ultima viene azzerata alla fine di ogni contatto confermato.

![Il moto in salita durante un salto esclude il vincolo della rampa](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/jump.svg)

Questa scelta permette anche di attraversare il triangolo dal basso. Senza la distinzione fra velocità del salto e velocità temporanea lungo la rampa, l'oggetto verrebbe riagganciato alla superficie mentre tenta di saltare.

### Supporto attuale e supporto futuro

La prima scansione trova `curSlope`, cioè la rampa che sostiene il corpo **prima** del passo. Sono necessari sovrapposizione in x e distanza verticale entro `contactTolerance = 0.01` unità di scena:

```cpp
std::abs(curRect.bottom() - slope->surfaceY(curRect)) <= contactTolerance
```

Il codice considera solo rampe vive, collidibili e accettate da entrambi gli oggetti tramite `collidableWith`. La prima rampa valida fissa il supporto corrente. La stessa scansione raccoglie in `slopes` tutte le rampe accettate, così la ricerca successiva non scorre di nuovo l'intera scena. Un corpo in caduta può non avere `curSlope` e tuttavia atterrare su una rampa durante il passo.

`curSlope` e `motion.support` non sono sinonimi: la prima guida la partenza del movimento; il secondo sarà il supporto **candidato all'arrivo**, eventualmente diverso in una valle.

## 4. Fattore di velocità e scivolamento

Con pendenza `s = height / width`, il fattore orizzontale è:

| Movimento effettivo | `motion.xFactor` |
| --- | --- |
| Salita | `1 / (1 + s)` |
| Discesa | `1 + s` |
| Velocità nulla o nessun supporto corrente | `1` |

![Fattore di velocità in salita e discesa; esempi del livello didattico](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/speed-factor.svg)

È una regola di gameplay, non una legge di conservazione dell'energia. Il verso viene dedotto da `velocity.x`, non dal comando: durante una frenata l'oggetto può ancora muoversi nel verso opposto all'input.

Il fattore agisce sullo spostamento del passo corrente:

```cpp
velocity.x *= motion.xFactor;
RectF nextRect = curRect + velocity * dt;
```

Nel prototipo GitHub, prima di costruire `nextRect`, si aggiungono due regole:

- **Rilascio in salita:** con `released` e una rampa che rallenta il moto, una decelerazione aggiuntiva di `60 * (1 + s)` unità di scena/s² smorza l'inerzia residua, prima di calcolare il fattore. Il modulo viene limitato a zero per evitare che la frenata inverta da sola il verso; sotto `minSpeed` la velocità si annulla.
- **Scivolamento passivo:** se c'è supporto, nessun comando e velocità orizzontale nulla, si usa temporaneamente `Slope::slideVelocity()`. Un comando ha precedenza e permette di ripartire in salita da fermi.

La velocità passiva lungo la superficie è `5 * min(s, 2)` unità di scena/s, quindi al massimo 10. La sua componente orizzontale ha modulo:

```cpp
5 * std::min(gradient, 2.0f) / std::sqrt(1.0f + gradient * gradient)
```

Il segno è sempre verso valle. Non si accumula un'accelerazione gravitazionale tangenziale: anche questa è una scelta arcade. `motion.sliding` distingue questo spostamento dalla velocità comandata, così da rimuoverlo completamente dopo il passo.

## 5. Seguire la rampa corrente prima di cercare quella successiva

La prima previsione di `nextRect` usa la velocità scalata, ma la sua y contiene ancora il movimento libero. Se esiste `curSlope`, si porta il fondo del rettangolo candidato sulla sua superficie:

```cpp
nextRect.pos.y += curSlope->surfaceY(nextRect) - nextRect.bottom();
```

![La sola gravità lascia il corpo sospeso durante una discesa](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/follow-descent.svg)

Da uno stato appoggiato, lo spostamento verticale prodotto dalla gravità in un passo è circa `g * dt²`, mentre il dislivello della rampa dipende da `s * dx`. Non c'è motivo che coincidano. Affidarsi alla sola gravità può quindi lasciare il corpo sospeso durante una discesa.

Qui cambia soltanto **il rettangolo candidato**, non ancora la posizione reale. La previsione aderente alla rampa serve anche per verificare correttamente l'arrivo su una pendenza adiacente.

## 6. Scegliere la superficie all'arrivo: atterraggio e valle

La seconda ricerca scorre le rampe raccolte in `slopes` e considera quelle sovrapposte in x a `nextRect`. Per ciascuna calcola `curSurfaceY`, `nextSurfaceY` e `onSurface`, che indica se i piedi erano già sulla superficie entro tolleranza.

La condizione completa è:

```cpp
curRect.bottom() <= curSurfaceY + contactTolerance &&
(nextRect.bottom() >= nextSurfaceY || onSurface) &&
nextSurfaceY < contactY
```

Le tre parti hanno responsabilità diverse:

1. Il corpo deve provenire da sopra o dalla superficie: un attraversamento dal basso non crea appoggio.
2. I piedi devono raggiungere la nuova quota, oppure il contatto deve già esistere e venire mantenuto.
3. Fra le candidate si sceglie la superficie più alta, cioè la y minore. `contactY` parte da `INFINITY`.

![Atterraggio: i piedi attraversano la quota della superficie nel passo](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/next-support-1.svg)

Questo copre l'atterraggio dopo un salto e il mantenimento dell'appoggio. Ai raccordi, il campionamento limitato agli estremi permette anche l'ingresso da un piano.

![Valle: la traiettoria sulla prima rampa raggiunge la seconda, più alta alla nuova x](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/next-support-2.svg)

Nella valle il corpo scende lungo A, ma la sua larghezza può già portare il piede opposto sopra B. La previsione del passaggio precedente lo colloca su A; il confronto mostra che B viene raggiunta ed è più alta, quindi il nuovo supporto diventa B. Usare la previsione di caduta libera può non rilevare questo attraversamento e lasciare selezionata A, portando il corpo dentro B.

**Scivolamento passivo nella valle.** Se la superficie scelta richiederebbe di salire (`contactY < curRect.bottom()`), il prototipo annulla lo spostamento orizzontale e mantiene il supporto precedente. Il corpo si arresta vicino al fondo, invece di cambiare rampa e invertire il verso di scivolamento a ogni passo. Questa regola si applica allo scivolamento passivo, non al movimento comandato.

## 7. Uscire da un estremo senza perdere la quota del raccordo

Quando nessuna rampa accetta `nextRect`, ma esisteva `curSlope`, si mantiene quest'ultima come candidata per calcolare la quota finale limitata all'estremo:

```cpp
motion.support = curSlope;
contactY = curSlope->surfaceY(nextRect);
```

![Uscita dalla rampa alla quota dell'estremo](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/endpoint.svg)

Il passo può così arrivare esattamente alla quota del pavimento o della sommità. Questo non implica un contatto permanente oltre la rampa. `Motion::finishMovement()` conferma il supporto, e quindi azzera la velocità verticale, soltanto se alla posizione finale rimane sovrapposizione orizzontale. Uscendo completamente dal segmento, il corpo prosegue senza quel supporto e la gravità continua nei passi successivi.

## 8. Tradurre il dislivello in una velocità temporanea

La geometria ha prodotto una quota desiderata per i piedi. Per utilizzare il percorso di movimento esistente si converte il dislivello in velocità:

```cpp
velocity.y = (contactY - curRect.bottom()) / dt;
```

![Lo spostamento lungo la rampa viene scomposto in dx e dy](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/displacement-velocity.svg)

Ad esempio, con `dt = 0.01`, pendenza `s = 0.5` e velocità orizzontale memorizzata 3, in salita il fattore è `2/3`: si percorrono `dx = 0.02` e `dy = -0.01`. Per questo passo `velocity.y`, cioè la `_vel.y` del corpo, vale quindi `-1`. Il corpo sta camminando sulla superficie: **quel -1 non è un impulso di salto**.

Il piano conserva `motion.velocityY` e `motion.bottom`, rispettivamente velocità verticale e quota dei piedi pianificate. Servono a confrontare il progetto del movimento con il risultato delle altre collisioni. Nel CCD può cambiare la velocità; nella risoluzione discreta può cambiare direttamente la posizione.

## 9. Il raccordo in cima: perché un blocco viene escluso

Un blocco statico alla quota della sommità continua la superficie della rampa. Lo spostamento è però una singola diagonale verso la quota campionata: quando il campionamento raggiunge il clamp, tale diagonale può tagliare lo spigolo del blocco e incontrarne il fianco.

![Il fianco del blocco raccordato può essere rilevato come un muro](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/top-seam.svg)

Durante le collisioni, `DynamicObject::collidableWith()` chiede alla rampa candidata del piano se l'oggetto la continua in cima:

```cpp
if (_slopeMotion.support && _slopeMotion.support->joinsTop(obj))
    return false;
```

`Slope::joinsTop()` considera soltanto blocchi statici non compenetrabili: le altre slope, i trigger e le `Platform` attraversabili mantengono le proprie regole. Il raccordo è riconosciuto da tre condizioni leggibili:

- `sameTop`: blocco e rampa hanno la stessa quota superiore;
- `atHighEnd`: il blocco si trova dal lato alto della rampa;
- `adjacent`: i rispettivi bordi orizzontali coincidono entro la tolleranza.

Se tutte sono vere, il blocco è escluso dai test per quel contatto candidato. **Viene escluso l'intero oggetto dai test fisici del movimento**, non soltanto una sua faccia. Alla posizione finale la rilevazione dei contatti può comunque riconoscere il blocco, per esempio quando i piedi ne hanno raggiunto la superficie: a quel punto `_slopeMotion.support` è già stato azzerato. È un'assunzione di costruzione del livello, non una regola universale per qualsiasi geometria sovrapposta. Le pareti che non soddisfano il raccordo restano solide.

## 10. Risolvere gli altri ostacoli e verificare il piano

Il movimento diagonale viene ora sottoposto al CCD oppure alla risoluzione discreta. Nel percorso CCD, la correzione usa direttamente `_vel`, evitando `velAdd()` e il relativo limite di velocità: una velocità temporaneamente aumentata dalla discesa non deve essere troncata come se fosse la velocità memorizzata.

Poi `DynamicObject::finishMovement()` affida la verifica al piano e applica il risultato:

```cpp
RectF body = sceneCollider();
Slope* support = _slopeMotion.finishMovement(body, _vel, movementStartCollider(), ceiling);
if (body.pos != sceneCollider().pos)
    setPos(pos() + (body.pos - sceneCollider().pos));
if (support)
    _contacts[support] = Direction::DOWN;
```

`Motion::finishMovement()` riceve il collider finale da correggere, la velocità risolta, il collider di partenza e `ceiling`; restituisce il supporto confermato oppure `nullptr`. Il supporto rimane quindi una candidatura da verificare: si scartano un supporto non valido o una discesa già fermata da un altro ostacolo. Un corpo non collidibile o con la fisica congelata non conferma mai l'appoggio. Le notifiche di Contact arrivano dopo questo metodo, così l'allineamento alla rampa non sovrascrive un rimbalzo o un'altra risposta di gioco.

### Una piattaforma sopra la rampa ha precedenza

![Una piattaforma intercetta la discesa prima della rampa](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/higher-platform.svg)

Se il corpo doveva scendere ma viene fermato prima, `finishMovement()` restituisce `nullptr`. In CCD può emergere già dal confronto `velocity.y < velocityY - velTolerance`; il controllo sulla quota finale `body.bottom() < bottom - contactTolerance` copre anche le correzioni di posizione del percorso discreto.

La posizione ottenuta dalle collisioni rimane valida. Riallineare comunque i piedi alla rampa significherebbe spostarli attraverso la piattaforma.

### Un soffitto blocca entrambe le componenti della salita

![Fermare solo vy farebbe avanzare il corpo dentro la rampa](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/ceiling.svg)

Durante una salita, x e y sono legate dal vincolo geometrico. Se un soffitto impedisce di raggiungere la quota prevista, fermare soltanto y permetterebbe al corpo di avanzare orizzontalmente dentro la rampa.

`DynamicObject` calcola `ceiling` dai contatti appena registrati: vale true se c'è un contatto verso l'alto con un oggetto **non compenetrabile**. `Slope` non legge i contatti del corpo, quindi riceve questa informazione come parametro. Se la salita pianificata (`velocityY < 0`) incontra il soffitto, oppure termina più in basso della quota pianificata, `finishMovement()` riporta il collider a quello di partenza, azzera **entrambe** le componenti della velocità e restituisce `nullptr`. Qui il movimento è già avvenuto, quindi serve anche il ripristino della posizione, oltre all'azzeramento della velocità; `DynamicObject` lo applica con `setPos()`.

## 11. Rimuovere il fattore orizzontale senza annullare il muro

La prima operazione di `Motion::finishMovement()` è:

```cpp
velocity.x = sliding ? 0 : velocity.x / xFactor;
```

![Senza il ripristino il fattore si accumula da un passo al successivo](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/restore-x.svg)

Si divide **la velocità risultante**, non si ripristina una copia di quella iniziale: così si conserva un'eventuale riduzione prodotta da un muro. Lasciare applicato il fattore significherebbe riapplicarlo al risultato precedente in ogni aggiornamento.

La velocità dello scivolamento passivo viene invece rimossa completamente. Se venisse conservata, l'attrito del passo successivo la tratterebbe come inerzia comandata e potrebbe introdurre effetti indesiderati, soprattutto dopo uno scivolamento bloccato. Mario usa `_slopeMotion.sliding` insieme allo spostamento effettivo per animare il cammino durante lo scivolamento.

## 12. Riallineare alla x realmente raggiunta

Il dislivello era stato calcolato per tutto il movimento orizzontale pianificato. Un muro può ridurre soltanto la componente x: la quota inizialmente prevista non corrisponde più alla posizione finale.

![Un muro accorcia dx: in salita il corpo galleggia, in discesa penetra, se la quota non viene ricalcolata](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/wall-alignment.svg)

Se la rampa è ancora valida e sovrapposta in x, si ricampiona la superficie usando il collider **finale**:

```cpp
// Motion::finishMovement(): body è una copia del collider finale
body.pos.y += support->surfaceY(body) - body.bottom();

// DynamicObject::finishMovement(): applica la correzione al corpo
setPos(pos() + (body.pos - sceneCollider().pos));
```

Questo evita il galleggiamento in salita e la compenetrazione in discesa. `Slope` corregge soltanto il rettangolo; è `DynamicObject` a spostare il corpo con `setPos()`, che mantiene informata la scena e il suo indice spaziale.

## 13. Perché `velocity.y = 0` è parte della strategia

Dopo l'allineamento viene eseguita questa istruzione **per ogni contatto con la rampa confermato**, anche quando non ci sono muri:

```cpp
velocity.y = 0;
```

Durante il passo, la componente verticale codificava il dislivello necessario a seguire la rampa. Dopo il passo deve rappresentare lo stato di un corpo appoggiato.

Se rimanesse negativa durante una salita, `midair()` potrebbe interpretare il corpo come in volo e il successivo controllo all'ingresso di `Slope::prepareMovement()` potrebbe scambiarla per un salto. Se rimanesse positiva durante una discesa, l'oggetto risulterebbe in aria e il salto da terra potrebbe essere rifiutato.

![Confronto didattico con e senza azzeramento della velocità verticale](https://raw.githubusercontent.com/abria/agpunicas/main/CustomPlatformerSlopes/docs/slopes/restore-y.svg)

*La simulazione nella figura appartiene al prototipo del Drive: usa `dt = 0.01`, gravità 24 e accelerazione orizzontale 12. Illustra il motivo dell'azzeramento; non descrive quantitativamente la traiettoria di Mario in questo prototipo, che usa altri parametri.*

Il ripristino dello stato verticale è quindi distinto dal riallineamento geometrico dopo un muro. Entrambi avvengono alla fine, ma risolvono problemi diversi.

## 14. Il contatto con la rampa: BEGIN, STAY ed END

Dal punto di vista di un'entità, una rampa usa la stessa [API Contact](Contatti-BEGIN-STAY-END) di pavimenti e piattaforme:

- all'atterraggio riceve `BEGIN`;
- durante l'appoggio e lo scivolamento riceve `STAY`;
- al salto o quando lascia la rampa riceve `END`.

Il personaggio riceve `fromDir == Direction::DOWN`; la rampa riceve `UP`. Su END la direzione è `NONE`. Non serve un handler diverso solo perché l'appoggio è inclinato.

La rampa è esclusa dai test generici della forma. Per questo `DynamicObject::finishMovement()` registra il supporto restituito dal piano, dopo l'allineamento:

```cpp
if (support)
    _contacts[support] = Direction::DOWN;
_slopeMotion.support = nullptr; // recomputed next step; recorded contacts remain
```

Questa informazione serve anche a `midair()` nella modalità discreta. Il supporto del piano torna poi `nullptr`: è il candidato temporaneo del passo, mentre il contatto resta registrato. Soltanto dopo viene eseguito `detectContacts()`, che emette BEGIN, STAY ed END. Controllare la fine dei contatti prima di registrare l'appoggio farebbe sembrare interrotto un contatto ancora valido.

## 15. Piattaforme attraversabili e modalità discreta

`Platform` lascia passare tutti i dinamici dal basso e dai lati, consentendo l'appoggio dall'alto. Il filtro usa `movementStartCollider()`, salvato da `CollidableObject::update()` prima dell'hook `prepareMovement()`: il broad phase CCD sposta temporaneamente il corpo in avanti e non deve alterare il significato della posizione di partenza. Le sottoclassi possono ridefinire l'hook senza occuparsi di questo salvataggio.

Questo evita anche che un salto in cui soltanto la testa supera la piattaforma venga scambiato per un atterraggio. `collidableWith` viene consultato da entrambe le parti, mentre i test della piattaforma ammettono soltanto una risposta verso l'alto.

Gli oggetti cinematici possono disabilitare il CCD del passeggero durante il contatto. Per questo la strategia delle rampe è integrata nei due hook comuni di `CollidableObject`, `prepareMovement()` e `finishMovement()`, che `DynamicObject` ridefinisce: non dipende esclusivamente dall'override di un solver CCD.

## 16. Tolleranze e limiti del modello

| Nome locale | Dove | Valore | Unità e scopo |
| --- | --- | --- | --- |
| `contactTolerance` | `prepareMovement`, `Motion::finishMovement` | `0.01` | Unità di scena: mantenimento dell'appoggio e confronto con la quota pianificata. |
| `velTolerance` | `Motion::finishMovement` | `0.01` | Unità di scena/s: confronto fra velocità pianificata e risolta. |
| `climbTolerance` | `Motion::finishMovement` | `0.0001` | Unità di scena: riconoscimento di una salita bloccata. |
| `tolerance` | `joinsTop` | `0.001` | Unità di scena: coincidenza dei bordi nel raccordo alto. |

Le tolleranze geometriche non devono essere confuse con quelle sulle velocità, anche quando hanno lo stesso valore numerico.

Il modello assume rampe statiche, rettilinee e con dimensioni positive; i corpi rimangono AABB e non ruotano. Per ogni dinamico, la ricerca del supporto scorre una volta tutti gli oggetti della scena; la seconda ricerca usa solo le rampe raccolte nella prima. Le query spaziali del solver generico non accelerano questa scansione.

La ricerca sulle slope usa confronti fra posizione iniziale e candidata, non un calcolo generale del primo tempo d'impatto con tutti i segmenti. Un passo abbastanza lungo da superare completamente una rampa può non avere sovrapposizione alla fine. Inoltre il riallineamento verticale finale non esegue un nuovo sweep contro tutti gli ostacoli: configurazioni strette con muro, discesa e soffitto richiedono verifiche specifiche. I raccordi alti presuppongono la continuità descritta sopra e l'esclusione riguarda l'intero blocco.

Queste scelte mantengono leggibile un controller arcade. Non equivalgono a una soluzione generale per mesh arbitrarie, rampe mobili o simulazione di corpi rigidi.

## 17. Verifiche e sorgenti

I test opzionali coprono rampe in entrambi i versi, CCD e modalità discreta, raccordi, valli, salto e atterraggio, pareti e soffitti, trigger, piattaforme attraversabili, scivolamento, rilascio in salita e due corpi con movimenti indipendenti sulla stessa rampa. Il test di integrazione carica il livello e gli asset, muove il vero Mario e verifica la serializzazione dell'editor.

```sh
cmake -S CustomPlatformerSlopes -B ../build-CustomPlatformerSlopes -DSLOPES_BUILD_TESTS=ON
cmake --build ../build-CustomPlatformerSlopes
ctest --test-dir ../build-CustomPlatformerSlopes --output-on-failure
```

Il refactoring del 23 ottobre 2026 ha reso esplicite le fasi sopra descritte. Quello del 1° novembre 2026 ha spostato pianificazione e verifica da `DynamicObject` a `Slope`, con un piano `Slope::Motion` per ogni corpo, e il salvataggio del collider di partenza in `CollidableObject`. Le regole del movimento sono rimaste le stesse.

- [Slope.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Slope.cpp): geometria, fattori, scivolamento, pianificazione, verifica del supporto e raccordi.
- [Slope.h](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Slope.h): interfaccia della rampa e significato dei campi di `Slope::Motion`.
- [DynamicObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/DynamicObject.cpp): hook di movimento, applicazione del piano, registrazione del supporto e filtro del raccordo.
- [DynamicObject.h](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/DynamicObject.h): il piano `_slopeMotion` di ciascun corpo.
- [CollidableObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/CollidableObject.cpp): ordine del passo, collider di partenza, solver e fine dei contatti.
- [MovableObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/MovableObject.cpp): integrazione e interrogazioni dello stato fisico.
- [Platform.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/Platform.cpp) e [KinematicObject.cpp](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/KinematicObject.cpp): piattaforme e passeggeri.
- [Test di regressione](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/tests/slopes.cpp) e [guida di compilazione](https://github.com/abria/agpunicas/blob/main/CustomPlatformerSlopes/README.md).
- [Figure SVG e provenienza](https://github.com/abria/agpunicas/tree/main/CustomPlatformerSlopes/docs/slopes).
