# Classes i objectes en kotlin
## Classes

- Són finals per defecte


### Absència de New

No cal posar new

```kotlin
val persona = Persona("Joan")
```

### Constructors més simples

Kotlin incorpora el constructor en la capçalera:

```kotlin
class Persona(val nom: String, var edat: Int,x:Int)
```

Si no s'acompanya var o val, la variable només s'utilitza en el constructor
### A Kotlin no cal escriure getters/setters:

Es generen automàticament segons val (només lectura) o var (mutable).

### Constructor

Init executa el codi quan l'objecte es crea:

```kotlin
class Circle(i: Int) {	
   init {
        ... 
   }
}
```

El bloc `init` forma part del **constructor primari** (el dels parèntesis a la declaració de la classe) i s'executa en construir l'objecte. No s'ha de confondre amb un **constructor secundari**, que es declara amb la paraula `constructor` quan la classe no té constructor primari (o a més d'aquest):

```kotlin
class Circle {
    constructor(i: Int) {
        ...
    }
}
```
### Getters i Setters
Es pot definir un getter (o setter) personalitzat per a una propietat. En aquest exemple, `fullName` és una propietat calculada: el seu valor es genera cada cop que s'hi accedeix a partir d'altres propietats.

```kotlin
class Person(val firstName: String, val lastName:String) {
    val fullName:String
        get() {
            return "$firstName $lastName"
        }
}
```

### Herència

- Kotlin té herència de classe amb un únic pare (single-parent class inheritance)
- Cada classe té exactament una classe pare, anomenada superclasse
- Cada subclasse hereta tots els membres de la seva superclasse, inclosos els que la superclasse mateixa ha heretat

#### Classes finals per defecte: la paraula clau `open`

A Java, qualsevol classe es pot heretar tret que es marqui explícitament com a `final`. Kotlin fa exactament el contrari: **totes les classes són `final` per defecte**, és a dir, no es poden heretar.

```kotlin
class Animal(val nom: String)

// Error de compilació: This type is final, so it cannot be inherited from
class Gos(nom: String) : Animal(nom)
```

Per permetre que una classe pugui ser heretada, cal marcar-la explícitament com a `open`:

```kotlin
open class Animal(val nom: String)

class Gos(nom: String) : Animal(nom)
```

El mateix passa amb els mètodes i les propietats: també són `final` per defecte, així que cal marcar-los com a `open` a la superclasse perquè una subclasse els pugui sobreescriure amb `override`:

```kotlin
open class Animal(val nom: String) {
    open fun fer_soroll() {
        println("Un animal fa soroll")
    }
}

class Gos(nom: String) : Animal(nom) {
    override fun fer_soroll() {
        println("$nom lladra")
    }
}
```

!!! info "Per què aquest disseny?"
    Aquest comportament és intencionat: obliga el programador a decidir explícitament quines classes i mètodes formen part de l'API pensada per ser estesa, evitant herències accidentals que en Java sovint provoquen errors difícils de detectar (el problema conegut com *fragile base class*).

## Classes especials

### Data class

Classe pensada per contenir dades

Generen automàticament:

✔ equals()
✔ hashCode()
✔ toString()
✔ copy()
✔ destructuring

```kotlin
data class Alumne(val nom: String, val edat: Int)
```
#### Pair i Triple són dataclasses predefinides:
Guarden un parell o tres valors

Accedim a les seves propietat amb .first, .second, .third
```kotlin
val bookAuthor = Pair("Harry Potter", "J.K. Rowling")
println(bookAuthor.first)
```

Pair té .to per ometre parèntesis

```kotlin
val bookAuth1 = "Harry Potter".to("J. K. Rowling")
val bookAuth2 = "Harry Potter" to "J. K. Rowling"
val map = mapOf(1 to "x", 2 to "y", 3 to "zz")
```
### Enum class

Tipus de dada predefinit per a un conjunt de valors
```kotlin
enum class Color(val r: Int, val g: Int, val b: Int) {
   RED(255, 0, 0), GREEN(0, 255, 0), BLUE(0, 0, 255)
}
println("" + Color.RED.r + " " + Color.RED.g + " " + Color.RED.b)
```

#### when amb enum

Com que el compilador coneix tots els valors possibles d'un `enum`, es pot fer servir `when` com a expressió (retornant un valor) sense necessitat de la branca `else`, sempre que es cobreixin tots els casos:

```kotlin
fun descripcio(color: Color): String = when (color) {
    Color.RED -> "Vermell"
    Color.GREEN -> "Verd"
    Color.BLUE -> "Blau"
}
```

Si més endavant s'afegeix un nou valor a l'enum i s'oblida afegir-lo al `when`, el compilador donarà error. Un `switch` de Java no ofereix aquesta garantia.

Aquesta exhaustivitat és el mateix motiu pel qual el `when` amb sealed classes tampoc necessita `else` (veure més avall): en ambdós casos el compilador coneix per endavant tot el conjunt de possibilitats.

### Sealed class

Característiques:


- Sembla a una enum, però més avançada, amb dades i comportament.
- Una sealed class no es pot estendre fora del mateix fitxer on està definida.
- Això vol dir que totes les subclasses possibles estan controlades i limitades.


```kotlin
sealed class Operacio {
    class Suma(val a: Int, val b: Int) : Operacio()
    class Resta(val a: Int, val b: Int) : Operacio()
    class Quadrat(val a: Int) : Operacio()
}
```

Les sealed classes serveixen per:

- Restringir el polimorfisme
- Garantir tractament complet a when
- Substituir enums quan es necessita informació
- Fer el codi més segur i expressiu
- Evitar errors inesperats en herències

Són ideals quan sabem tots els casos possibles
i no volem que ningú en defineixi de nous.

El compilador ens avisaria si en el when: falta algun cas, o no els posem tots 
```kotlin
fun calcula(op: Operacio): Int {
    return when(op) {
        is Operacio.Suma -> op.a + op.b
        is Operacio.Resta -> op.a - op.b
        is Operacio.Quadrat -> op.a * op.a
    }
}
```

### Sealed class amb paràmetres comuns

Quan tots els casos comparteixen alguna dada, es declara al constructor de la sealed class. Cada subclasse la rep i la passa a la classe pare, i a més pot afegir les seves pròpies dades.

Per exemple, totes les notificacions tenen un títol i un missatge, però cada tipus necessita una informació diferent:

```kotlin
sealed class Notificacio(
    val titol: String,
    val missatge: String
) {
    class Email(
        titol: String,
        missatge: String,
        val destinatari: String
    ) : Notificacio(titol, missatge)

    class Sms(
        titol: String,
        missatge: String,
        val telefon: String
    ) : Notificacio(titol, missatge)

    class Push(
        titol: String,
        missatge: String
    ) : Notificacio(titol, missatge)
}
```

- `titol` i `missatge` porten `val` només a la classe pare, que és on es defineixen les propietats.
- A les subclasses no porten `val`, perquè només es reben per passar-los al pare.
- `destinatari` i `telefon` porten `val` perquè són propietats pròpies de cada subclasse.

Els paràmetres comuns es poden fer servir directament, sense saber de quin tipus és la notificació. Per accedir als paràmetres propis cal comprovar el tipus amb `when`:

```kotlin
fun envia(notificacio: Notificacio) {
    // Comú a totes les notificacions
    println("${notificacio.titol}: ${notificacio.missatge}")

    // Específic de cada tipus
    when (notificacio) {
        is Notificacio.Email -> println("Email enviat a ${notificacio.destinatari}")
        is Notificacio.Sms -> println("SMS enviat al ${notificacio.telefon}")
        is Notificacio.Push -> println("Notificació push enviada")
    }
}
```

Com que totes són de tipus `Notificacio`, les podem guardar en una mateixa llista:

```kotlin
val pendents: List<Notificacio> = listOf(
    Notificacio.Email("Benvinguda", "Gràcies per registrar-te", "joan@exemple.com"),
    Notificacio.Sms("Codi", "El teu codi és 1234", "600123456"),
    Notificacio.Push("Avís", "Tens un missatge nou")
)

pendents.forEach { envia(it) }
```
## Interfícies

- Proporcionen un contracte al qual les classes s'hi han d'adherir (han d'implementar els mètodes)
- Poden contenir implementació per defecte (mètodes abstractes i implementats)
- Poden heretar d'altres interfícies
- Poden tenir propietats
- Permeten múltiples herències
- Poden contenir membres estàtics en forma de companion objects

```kotlin
interface Shape {
    val name:String
    fun computeArea() : Double
}
class Circle(val radius:Double) : Shape {
    override val name: String = "Cercle"
    override fun computeArea() = Math.PI * radius * radius
}
val c = Circle(3.0)
println(c.computeArea())
```

## Objectes en Kotlin
La paraula **object**: declara singletons reals

```kotlin
object Configuracio {
    val versio = "1.0"
}
```

Equivalent al patró Singleton en Java, però automàtic:

- instància única
- inicialització garantida
- accessible directament:

```kotlin
println(Configuracio.versio)
```

### Object expressions (objectes anònims)
```kotlin
val listener = object : OnClickListener {
    override fun onClick() {
        println("Click!")
    }
}
```
-> substitueix new Interface() de Java

### Companion objects (equivalent a membres estàtics)

A Kotlin no existeixen les variables estàtiques de classe (static).
En lloc seu, s’utilitza companion object:

```kotlin
class Persona {
    companion object {
        val MAX_EDAT = 120
    }
}

println(Persona.MAX_EDAT)
```
Equivalent aproximadament a:

```kotlin
public class Persona {
    public static final int MAX_EDAT = 120;
}
```
