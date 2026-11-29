# Corrutines

Una **corrutina** és un bloc de codi que es pot **pausar i reprendre** més tard sense bloquejar el fil on s'executa. A Android serveixen per fer tasques que triguen (xarxa, base de dades, fitxers, càlculs) sense congelar la interfície, i amb un codi que es llegeix de dalt a baix com si fos seqüencial.

Documentació oficial:

- [Kotlin coroutines on Android - Android Developers](https://developer.android.com/kotlin/coroutines)
- [Coroutines - Kotlin](https://kotlinlang.org/docs/coroutines-overview.html)

## 1. El problema: el fil principal

Tota app Android té un **fil principal** (main thread o UI thread). És l'únic fil que pot tocar les vistes, i és el que dibuixa la pantalla i respon als clics.

Si en aquest fil fem una tasca que triga, mentre dura:

- La pantalla no es redibuixa: l'app queda congelada.
- Els clics no responen.
- Si dura uns 5 segons, Android mostra el diàleg **ANR** (*Application Not Responding*) i l'usuari pot tancar l'app.

Exemple del problema:

```kotlin linenums="1"
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val tvResultat: TextView = findViewById(R.id.tvResultat)
        val btnCarregar: Button = findViewById(R.id.btnCarregar)

        btnCarregar.setOnClickListener {
            tvResultat.text = "Carregant..."   // No es veurà mai
            Thread.sleep(5000)                 // Simula una tasca lenta: BLOQUEJA el fil principal
            tvResultat.text = "Dades carregades"
        }
    }
}
```

Quan es prem el botó, l'app es congela 5 segons. El text "Carregant..." no apareix mai, perquè el fil principal està aturat i no pot redibuixar la pantalla.

## 2. La idea clau: suspendre no és bloquejar

### Una comparació

Pensem en un cambrer (el fil) que porta una comanda a la cuina:

- **Bloquejar**: el cambrer es queda dret a la cuina fins que el plat és a punt. Mentrestant, ningú atén les altres taules.
- **Suspendre**: el cambrer deixa la comanda i va a atendre altres taules. Quan el plat és a punt, hi torna i el porta.

Una corrutina que **suspèn** allibera el fil perquè pugui fer altres coses (com redibuixar la pantalla) i continua des del mateix punt quan la tasca ha acabat.

### Thread.sleep() contra delay()

El mateix exemple de la secció 1, amb una corrutina:

```kotlin linenums="1"
btnCarregar.setOnClickListener {
    lifecycleScope.launch {                // Crea una corrutina (s'explica a la secció 3)
        tvResultat.text = "Carregant..."   // Ara sí que es veu
        delay(5000)                        // SUSPÈN la corrutina: el fil principal queda lliure
        tvResultat.text = "Dades carregades"
    }
}
```

- `Thread.sleep(5000)` bloqueja el fil: el fil no pot fer res més durant 5 segons.
- `delay(5000)` suspèn la corrutina: el fil queda lliure, la pantalla es redibuixa i els botons responen. Al cap de 5 segons, la corrutina continua a la línia següent.

Fixeu-vos que tot el codi s'executa al **fil principal**, i per això pot tocar `tvResultat`. La corrutina no ha creat cap fil nou: simplement no l'ocupa mentre espera.

### Funcions suspend

Una funció marcada amb `suspend` és una funció que **pot suspendre's**, és a dir, que a dins crida altres funcions `suspend` (com `delay`):

```kotlin linenums="1"
suspend fun carregarDades(): String {
    delay(2000)          // delay és una funció suspend: simula una petició de xarxa sense bloquejar el fil
    return "Dades carregades"
}
```

Una funció `suspend` només es pot cridar des de:

- una corrutina (per exemple, dins de `launch { }`)
- una altra funció `suspend`

```kotlin linenums="1"
lifecycleScope.launch {
    val dades = carregarDades()   // Espera el resultat sense bloquejar el fil
    tvResultat.text = dades
}
```

!!! warning "suspend no fa el codi asíncron per art de màgia"
    Posar `suspend` a una funció no la fa executar en un altre fil. Si a dins hi ha codi bloquejant (`Thread.sleep()`, llegir un fitxer gran, un bucle de càlcul llarg), continua bloquejant el fil on s'executa. Per a aquests casos cal canviar de fil amb `withContext` (secció 4).

## 3. Llançar una corrutina: scope i launch

### Per què cal un scope

Una corrutina sempre es crea dins d'un **CoroutineScope**. L'scope és qui controla quant de temps viuen les seves corrutines: quan l'scope es cancel·la, totes les corrutines que conté també es cancel·len.

`launch` és la funció que crea una corrutina nova dins d'un scope. No retorna cap resultat: serveix per "fer una feina".

A Android no cal crear scopes: ja n'hi ha de lligats al cicle de vida.

| Scope | On es fa servir | Quan es cancel·la |
|---|---|---|
| `lifecycleScope` | Activity o Fragment | Quan l'Activity o el Fragment es destrueix |
| `viewModelScope` | ViewModel | Quan el ViewModel es destrueix (`onCleared()`) |

### lifecycleScope

```kotlin linenums="1"
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val tvResultat: TextView = findViewById(R.id.tvResultat)

        lifecycleScope.launch {
            delay(3000)
            tvResultat.text = "Han passat 3 segons"
        }
    }
}
```

Si l'usuari surt de l'Activity abans dels 3 segons, la corrutina es cancel·la sola i no intenta tocar una vista que ja no existeix.

### viewModelScope

En una app ben estructurada, la feina es fa al ViewModel, no a l'Activity:

```kotlin linenums="1"
import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

class MainViewModel : ViewModel() {

    private val _missatge = MutableLiveData<String>()
    val missatge: LiveData<String> = _missatge

    fun carregar() {
        viewModelScope.launch {
            _missatge.value = "Carregant..."
            delay(2000)   // simula una petició de xarxa
            _missatge.value = "Dades carregades"
        }
    }
}
```

L'avantatge respecte a `lifecycleScope` és que el ViewModel sobreviu a la rotació de pantalla: si l'usuari gira el mòbil mentre es carrega, la corrutina no es cancel·la i no cal tornar a començar. Vegeu [ViewModel](../Arquitectura/viewmodel.md).

!!! warning "No feu servir GlobalScope"
    `GlobalScope.launch { }` crea una corrutina que viu durant tota l'app i que ningú cancel·la. Si l'usuari surt de la pantalla, la corrutina continua treballant (malgastant bateria i dades) i pot intentar actualitzar vistes que ja no existeixen. Feu servir sempre `lifecycleScope` o `viewModelScope`.

!!! info "Dependències"
    `lifecycleScope` i `viewModelScope` venen de les llibreries `androidx.lifecycle` (`lifecycle-runtime-ktx` i `lifecycle-viewmodel-ktx`), que els projectes nous d'Android Studio ja inclouen. Aquestes llibreries ja porten `kotlinx-coroutines-android`.

## 4. Dispatchers: on s'executa el codi

Per defecte, `lifecycleScope.launch` i `viewModelScope.launch` executen la corrutina al **fil principal**. Això va bé mentre només cridem funcions que suspenen (com `delay`), però no quan hem de fer feina bloquejant.

Un **dispatcher** indica en quin fil (o grup de fils) s'executa el codi:

| Dispatcher | Per a què | Exemples |
|---|---|---|
| `Dispatchers.Main` | Tocar la UI | Actualitzar un `TextView`, mostrar un `Toast` |
| `Dispatchers.IO` | Tasques que **esperen** | Llegir o escriure fitxers, base de dades, xarxa amb llibreries bloquejants |
| `Dispatchers.Default` | Tasques que **usen la CPU** | Ordenar llistes grans, processar imatges, càlculs |

### IO o Default?

- `Dispatchers.IO` té molts fils, perquè la majoria estan aturats esperant que el disc o la xarxa responguin.
- `Dispatchers.Default` té tants fils com nuclis té el dispositiu, perquè cada fil està fent servir la CPU de debò.

### withContext: canviar de fil dins d'una corrutina

`withContext` executa un bloc de codi en un altre dispatcher, **espera** que acabi (suspenent, no bloquejant) i retorna el resultat del bloc. Després, la corrutina continua al dispatcher on era.

```kotlin linenums="1"
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val tvResultat: TextView = findViewById(R.id.tvResultat)

        lifecycleScope.launch {
            // Aquí som al fil principal
            tvResultat.text = "Llegint..."

            val text = llegirFitxer()   // Suspèn; la lectura es fa en un fil d'IO

            // Tornem a ser al fil principal: podem tocar la UI
            tvResultat.text = text
        }
    }

    // Funció main-safe: es pot cridar des del fil principal sense bloquejar-lo
    private suspend fun llegirFitxer(): String {
        val text = withContext(Dispatchers.IO) {
            File(filesDir, "notes.txt").readText()   // Lectura bloquejant, en un fil d'IO
        }
        // withContext retorna el resultat del bloc: aquí ja tornem a ser al dispatcher original
        return text
    }
}
```

Bona pràctica: posar el `withContext` **dins de la funció** que fa la feina bloquejant, no a qui la crida. Així la funció és *main-safe*: qualsevol la pot cridar des del fil principal sense haver de pensar en dispatchers.

!!! tip "No sempre cal posar Dispatchers.IO"
    Moltes llibreries modernes amb funcions `suspend` (Retrofit, Room, DataStore) ja són *main-safe*: canvien soles al fil adequat. En aquests casos podeu cridar-les directament des de `viewModelScope.launch` sense `withContext(Dispatchers.IO)`. Vegeu [Retrofit](../Llibreries/retrofit.md).

## 5. Tasques en paral·lel: async i await

Dins d'una corrutina, les crides `suspend` s'executen **una darrere l'altra**:

```kotlin linenums="1"
suspend fun carregarUsuari(): String {
    delay(2000)
    return "Anna"
}

suspend fun carregarComandes(): Int {
    delay(2000)
    return 5
}

lifecycleScope.launch {
    val usuari = carregarUsuari()      // 2 segons
    val comandes = carregarComandes()  // 2 segons més
    tvResultat.text = "$usuari té $comandes comandes"   // Total: 4 segons
}
```

Si les dues tasques no depenen l'una de l'altra, les podem fer **alhora** amb `async`:

```kotlin linenums="1"
lifecycleScope.launch {
    val usuariDeferred = async { carregarUsuari() }      // Comença ara
    val comandesDeferred = async { carregarComandes() }  // Comença ara, sense esperar l'anterior

    // await() espera el resultat de cada tasca
    val usuari: String = usuariDeferred.await()
    val comandes: Int = comandesDeferred.await()

    tvResultat.text = "$usuari té $comandes comandes"   // Total: 2 segons
}
```

- `async` crea una corrutina que **retorna un resultat**. No el retorna directament, sinó un objecte `Deferred<T>` (una "promesa" de resultat).
- `await()` suspèn fins que el resultat està disponible i el retorna.

!!! warning "async seguit d'await en el mateix scope no aporta res"
    ```kotlin
    val usuari = async { carregarUsuari() }.await()
    ```
    Això espera el resultat immediatament, i per tant és el mateix que escriure `val usuari = carregarUsuari()`, però més complicat. `async` només té sentit quan es llancen **diverses tasques** abans d'esperar-les.

    Si el que voleu és canviar de fil, tampoc cal `async(Dispatchers.IO) { ... }.await()`: feu servir `withContext(Dispatchers.IO) { ... }` (secció 4).

## 6. Cancel·lació i concurrència estructurada

### Corrutines pare i filles

Les corrutines formen un arbre:

- Un scope (`lifecycleScope`, `viewModelScope`) és el pare de les corrutines que s'hi llancen.
- Una corrutina que llança altres corrutines (amb `launch` o `async` a dins) n'és el pare.

Aquesta organització s'anomena **concurrència estructurada** i té dues regles:

- Si es cancel·la el pare, es cancel·len totes les filles.
- Un pare no acaba fins que no han acabat totes les seves filles.

És el motiu pel qual les corrutines es cancel·len soles: quan l'Activity es destrueix, `lifecycleScope` es cancel·la, i amb ell totes les corrutines que hi hem llançat. No hi ha corrutines "perdudes" treballant en segon pla.

### Cancel·lar manualment amb Job

`launch` retorna un objecte `Job`, que representa la corrutina i permet cancel·lar-la:

```kotlin linenums="1"
class MainActivity : AppCompatActivity() {

    private var job: Job? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val tvComptador: TextView = findViewById(R.id.tvComptador)

        findViewById<Button>(R.id.btnInici).setOnClickListener {
            job?.cancel()   // Si ja n'hi havia un en marxa, l'aturem
            job = lifecycleScope.launch {
                for (i in 10 downTo 0) {
                    tvComptador.text = i.toString()
                    delay(1000)
                }
            }
        }

        findViewById<Button>(R.id.btnAtura).setOnClickListener {
            job?.cancel()
        }
    }
}
```

### La cancel·lació és cooperativa

Cancel·lar una corrutina no l'atura a l'instant. Només s'atura quan arriba a un **punt de suspensió** (`delay`, `withContext`, una crida `suspend` de Retrofit o Room...). En aquell moment, la funció llança una `CancellationException` i la corrutina acaba.

Per això, un bucle de càlcul que no suspèn mai **no es pot cancel·lar**:

```kotlin linenums="1"
job = lifecycleScope.launch(Dispatchers.Default) {
    var suma = 0L
    for (i in 1..5_000_000_000L) {
        suma += i          // Cap punt de suspensió: job.cancel() no té cap efecte
    }
}
```

La solució és comprovar de tant en tant si la corrutina s'ha cancel·lat amb `ensureActive()`:

```kotlin linenums="1"
job = lifecycleScope.launch(Dispatchers.Default) {
    var suma = 0L
    for (i in 1..5_000_000_000L) {
        if (i % 1_000_000 == 0L) {
            ensureActive()  // Si s'ha cancel·lat, llança CancellationException i surt
        }
        suma += i
    }
}
```

També es pot fer servir la propietat `isActive` (`while (isActive) { ... }`) per sortir del bucle de manera controlada.

## 7. Gestió d'errors

Si dins d'una corrutina es produeix una excepció i no la capturem, l'app es tanca, igual que en codi normal. La manera més senzilla de gestionar-ho és un `try/catch` dins de la corrutina:

```kotlin linenums="1"
class MainViewModel(private val api: ApiService) : ViewModel() {

    private val _missatge = MutableLiveData<String>()
    val missatge: LiveData<String> = _missatge

    fun carregar() {
        viewModelScope.launch {
            try {
                val usuari = api.getUsuari()        // Funció suspend de Retrofit
                _missatge.value = "Hola, ${usuari.nom}"
            } catch (e: IOException) {
                _missatge.value = "No hi ha connexió"
            } catch (e: HttpException) {
                _missatge.value = "Error del servidor: ${e.code()}"
            }
        }
    }
}
```

!!! warning "Compte amb catch (e: Exception)"
    La cancel·lació funciona llançant una `CancellationException`. Si capturem `Exception` (que la inclou) i no fem res, la corrutina no s'assabenta que l'han cancel·lada i continua executant-se. Si cal capturar `Exception`, torneu a llançar la cancel·lació:
    ```kotlin
    try {
        val usuari = api.getUsuari()
        _missatge.value = "Hola, ${usuari.nom}"
    } catch (e: CancellationException) {
        throw e   // Deixem que la cancel·lació segueixi el seu curs
    } catch (e: Exception) {
        _missatge.value = "Error: ${e.message}"
    }
    ```
    Sempre que es pugui, és millor capturar les excepcions concretes (`IOException`, `HttpException`...).

## 8. Resum

| Funció | Què fa | Retorna |
|---|---|---|
| `launch` | Crea una corrutina nova per fer una feina | `Job` (per cancel·lar-la) |
| `async` | Crea una corrutina nova que calcula un resultat | `Deferred<T>` (resultat amb `await()`) |
| `withContext` | Executa un bloc en un altre dispatcher dins de la mateixa corrutina | El resultat del bloc |

Idees clau:

- El fil principal no s'ha de bloquejar mai: si ho fem, l'app es congela.
- **Suspendre no és bloquejar**: una corrutina que espera allibera el fil.
- `suspend` vol dir "pot suspendre's", no "s'executa en un altre fil".
- Les corrutines es llancen sempre dins d'un scope lligat al cicle de vida (`lifecycleScope`, `viewModelScope`), mai a `GlobalScope`.
- La feina bloquejant es fa amb `withContext(Dispatchers.IO)` o `withContext(Dispatchers.Default)`, dins de la funció que la fa.
- `async` serveix per fer tasques en paral·lel, no per esperar una sola tasca.
- La cancel·lació és automàtica gràcies a la concurrència estructurada, però és cooperativa: només s'atura als punts de suspensió.
- Els errors es gestionen amb `try/catch` dins de la corrutina, sense empassar-se la `CancellationException`.

Per continuar:

- [Flows](./flows.md): corrutines que emeten diversos valors al llarg del temps.
- [ViewModel](../Arquitectura/viewmodel.md): on es fan servir les corrutines en una app real.
