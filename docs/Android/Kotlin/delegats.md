# Delegats

La paraula clau `by` de Kotlin vol dir "deixa que un altre objecte faci aquesta feina". Aquest altre objecte s'anomena **delegat**. En una **propietat delegada**, la lectura i l'escriptura de la propietat les fa el delegat (`val viewModel by viewModels()`, `var numero by remember { ... }`).

Les fem servir constantment a Android sense pensar-hi. En aquest document veurem què passa per dins.

Documentació oficial: [Delegated properties - Kotlin](https://kotlinlang.org/docs/delegated-properties.html)

## 1. La idea: delegar una propietat

Imaginem una classe de configuració on el volum i la brillantor han d'estar sempre entre 0 i 100. Sense delegats, cal repetir la mateixa lògica al setter de cada propietat:

```kotlin linenums="1"
class Configuracio {
    var volum: Int = 50
        set(value) {
            field = value.coerceIn(0, 100)   // Limita el valor entre 0 i 100
        }

    var brillantor: Int = 80
        set(value) {
            field = value.coerceIn(0, 100)   // La mateixa lògica, repetida
        }
}
```

Si una altra classe també necessita percentatges, tornarem a copiar el mateix codi. Amb un delegat, escrivim la lògica **una sola vegada** en una classe (`Percentatge`) i la reutilitzem:

```kotlin linenums="1"
class Configuracio {
    var volum: Int by Percentatge(50)
    var brillantor: Int by Percentatge(80)
}
```

```kotlin linenums="1"
val config = Configuracio()
config.volum = 150
println(config.volum)   // 100
config.volum = -20
println(config.volum)   // 0
```

Des de fora, `volum` és un `Int` normal. Però cada cop que es llegeix o s'escriu, qui respon és l'objecte `Percentatge`.

## 2. Com funciona per dins: un delegat propi

### El delegat

Un delegat és una classe amb dos mètodes:

- `getValue`: es crida quan es **llegeix** la propietat.
- `setValue`: es crida quan s'**escriu** la propietat (només per a `var`).

La manera més clara d'escriure'l és implementar la interfície `ReadWriteProperty`:

```kotlin linenums="1"
import kotlin.properties.ReadWriteProperty
import kotlin.reflect.KProperty

class Percentatge(inicial: Int = 0) : ReadWriteProperty<Any?, Int> {

    // El delegat és qui guarda el valor de veritat
    private var valor = inicial.coerceIn(0, 100)

    override fun getValue(thisRef: Any?, property: KProperty<*>): Int {
        return valor
    }

    override fun setValue(thisRef: Any?, property: KProperty<*>, value: Int) {
        valor = value.coerceIn(0, 100)
    }
}
```

- `ReadWriteProperty<Any?, Int>`: el primer tipus és la classe que conté la propietat (`Any?` vol dir que serveix per a qualsevol), i el segon és el tipus de la propietat (`Int`).
- `thisRef`: l'objecte que conté la propietat (en l'exemple, la `Configuracio`).
- `property`: informació sobre la propietat. Per exemple, `property.name` retorna `"volum"` o `"brillantor"`.
- Per a propietats `val` n'hi ha prou amb `ReadOnlyProperty`, que només té `getValue`.

### Què fa el compilador amb `by`

Quan el compilador troba `var volum: Int by Percentatge(50)`, genera aproximadament aquest codi:

```kotlin linenums="1"
class Configuracio {
    // Un camp privat amb l'objecte delegat
    private val volumDelegate = Percentatge(50)

    // La propietat crida el delegat
    var volum: Int
        get() = volumDelegate.getValue(this, ::volum)
        set(value) = volumDelegate.setValue(this, ::volum, value)
}
```

Aquesta és tota la "màgia" de `by`: llegir la propietat crida `getValue`, i escriure-la crida `setValue`.

!!! info "No cal implementar cap interfície"
    `ReadWriteProperty` és opcional. Qualsevol objecte que tingui els mètodes `getValue` i `setValue` marcats amb `operator` pot fer de delegat, fins i tot si són **funcions d'extensió** definides fora de la classe. Així és com funciona `by remember { mutableStateOf() }` a Compose (secció 4). Vegeu [Funcions d'extensió](./fextensio.md).

    ```kotlin
    operator fun getValue(thisRef: Any?, property: KProperty<*>): Int
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: Int)
    ```

## 3. by lazy: calcular el valor el primer cop

`lazy` és un delegat que ja porta la biblioteca estàndard de Kotlin. Calcula el valor **la primera vegada** que es llegeix la propietat i el guarda. Les lectures següents retornen el valor guardat sense tornar-lo a calcular.

```kotlin linenums="1"
class Informe {
    val dades: List<String> by lazy {
        println("Calculant les dades...")
        listOf("Gener", "Febrer", "Març")   // Imaginem un càlcul costós
    }
}
```

```kotlin linenums="1"
val informe = Informe()      // Encara no es calcula res
println("Informe creat")
println(informe.dades)       // "Calculant les dades..." i després la llista
println(informe.dades)       // Només la llista: ja estava calculada
```

Sortida:

```text
Informe creat
Calculant les dades...
[Gener, Febrer, Març]
[Gener, Febrer, Març]
```

Característiques:

- Només serveix per a `val`: un cop calculat, el valor no canvia.
- Si el valor no es llegeix mai, el càlcul no es fa mai.
- Per defecte és segur amb diversos fils: si dos fils hi accedeixen alhora, el bloc només s'executa una vegada.

### lazy o lateinit?

Totes dues opcions serveixen per a propietats que no es poden inicialitzar en el moment de crear l'objecte, però funcionen de manera diferent:

```kotlin linenums="1"
class MainActivity : AppCompatActivity() {

    // lateinit: prometem que l'assignarem abans d'usar-la
    private lateinit var tvTitol: TextView

    // lazy: el valor es calcula sol el primer cop que es llegeix
    private val tvResultat: TextView by lazy { findViewById(R.id.tvResultat) }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        tvTitol = findViewById(R.id.tvTitol)   // Assignació explícita
        tvResultat.text = "Hola"               // Aquí s'executa el findViewById
    }
}
```

| | `lateinit var` | `by lazy` |
|---|---|---|
| Tipus de propietat | `var` | `val` |
| Qui posa el valor | Nosaltres, des de fora (en una assignació) | El bloc de `lazy`, el primer cop que es llegeix |
| Tipus primitius (`Int`, `Boolean`...) | No | Sí |
| Si es llegeix abans d'hora | `UninitializedPropertyAccessException` | Executa el bloc en aquell moment |

!!! warning "lazy no evita els errors d'ordre"
    A l'exemple, si es llegeix `tvResultat` abans de `setContentView`, el `findViewById` retornarà `null` i l'app fallarà. `lazy` només retarda el càlcul fins al primer ús: som nosaltres qui hem de garantir que aquest primer ús arriba en el moment adequat.

## 4. Delegats a Android

### by viewModels()

```kotlin linenums="1"
class MainActivity : AppCompatActivity() {

    private val viewModel: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        viewModel.carregar()   // Primer ús: aquí es crea o es recupera el ViewModel
    }
}
```

`viewModels()` retorna un objecte `Lazy<MainViewModel>`, és a dir, funciona com un `by lazy`. És equivalent a escriure:

```kotlin linenums="1"
private val viewModel: MainViewModel by lazy {
    ViewModelProvider(this)[MainViewModel::class.java]
}
```

El primer cop que es llegeix `viewModel`, es demana el ViewModel a Android: si ja n'existia un (per exemple, després d'una rotació), es recupera; si no, se'n crea un de nou. `by activityViewModels()` funciona igual, però demana el ViewModel de l'Activity des d'un Fragment. Vegeu [ViewModel](../Arquitectura/viewmodel.md).

!!! warning "No el feu servir abans d'onCreate"
    En el moment de crear l'objecte Activity, encara no està connectada a l'aplicació i no pot donar cap ViewModel. Gràcies a `lazy`, la declaració és segura, però si llegim `viewModel` en la inicialització d'una altra propietat o en un bloc `init`, l'app fallarà.

### by remember { mutableStateOf() } a Compose

```kotlin linenums="1"
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue

@Composable
fun Comptador() {
    var numero by remember { mutableStateOf(0) }

    Button(onClick = { numero++ }) {
        Text("Premut $numero vegades")
    }
}
```

`mutableStateOf(0)` retorna un `MutableState<Int>`, que no té cap `getValue` ni `setValue` propi. Compose els afegeix com a **funcions d'extensió** marcades amb `operator`, igual que hem vist al final de la secció 2. Per això:

- Llegir `numero` crida `getValue`, que retorna `estat.value`.
- Escriure `numero++` crida `setValue`, que canvia `estat.value` i provoca la recomposició.

L'ús concret a Compose, i la comparació amb `.value`, està explicat a [Estats en Jetpack Compose](../Interficies/Jetpack_compose/estats.md#delegacio-de-propietats-amb-by).

!!! warning "Error típic: falten els imports"
    Com que `getValue` i `setValue` són funcions d'extensió, cal importar-les. Si falten els imports `androidx.compose.runtime.getValue` i `androidx.compose.runtime.setValue`, el compilador diu que `MutableState<Int>` no es pot fer servir com a delegat perquè no té el mètode `getValue`. Android Studio els afegeix amb `Alt + Enter` sobre l'error.

    Si la propietat és `val` (`val numero by remember { ... }`), només cal importar `getValue`.

## 5. Resum

| Delegat | Què fa | Quan fer-lo servir |
|---|---|---|
| Delegat propi (`ReadWriteProperty`) | Executa la nostra lògica a cada lectura o escriptura | Lògica repetida en diverses propietats |
| `by lazy` | Calcula el valor el primer cop que es llegeix | Valors costosos o que no es poden calcular en crear l'objecte |
| `by viewModels()` | Crea o recupera el ViewModel el primer cop que es fa servir | ViewModels en Activities i Fragments |
| `by remember { mutableStateOf() }` | Llegeix i escriu el `.value` d'un estat de Compose | Estat local d'un composable |

Idees clau:

- `by` vol dir "un altre objecte s'encarrega d'aquesta feina".
- Una propietat delegada crida `getValue` en llegir-la i `setValue` en escriure-la. No hi ha res més.
- `getValue` i `setValue` poden ser funcions d'extensió: per això Compose necessita els seus imports.
- `by viewModels()` és un `lazy`: el ViewModel no existeix fins que es fa servir per primer cop.
