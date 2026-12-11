# Ús de la llibreria Retrofit en Android (Kotlin)

## 1. Introducció

En el desenvolupament d'aplicacions Android modernes és molt habitual consumir dades des d'una **API REST**. Per facilitar aquesta tasca, una de les llibreries més utilitzades és **Retrofit**, desenvolupada per Square.

Retrofit permet:
- Fer peticions HTTP de manera senzilla
- Convertir automàticament les respostes JSON en objectes Kotlin
- Integrar-se fàcilment amb **RecyclerView**, **ViewModel** i **Corrutines**

Exemple retrofit.
https://github.com/davidfs-itic/RecyclerView

Explicació pas a pas Retrofit:
https://www.youtube.com/watch?v=2_DnhfQrwXQ


## 2. Què és Retrofit?

Retrofit és una llibreria client HTTP que:
- Defineix les crides a l'API mitjançant **interfícies**
- Utilitza **anotacions** per indicar el tipus de petició (`@GET`, `@POST`, etc.)
- Converteix les respostes (normalment JSON) en objectes Kotlin mitjançant convertidors com **Gson**

Retrofit no és una API REST, sinó una eina per **consumir-ne**.


## 3. Dependències necessàries


Cal accés a internet des de l'aplicació: (AndroidManifest.xml)
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Afegir dependències en el **build.gradle** (build.gradle Module)

De forma tradicional, present en molta documentació: (ens demanarà si volem transformar-la a format libs.version.toml)

```kotlin
dependencies {
    // Retrofit Core
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    // Converter per gestionar JSON (Generalment es fa servir GSON)
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    // (Opcional) Interceptor per poder veure els logs de les peticions (molt útil per a debug)
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
}
```

Sincronitza el projecte després d'afegir-les.


## 4. Exemple de l'API

Suposem que la nostra API té aquest endpoint:

```
GET https://api.exemple.com/items
```

I retorna una resposta JSON similar a:

```json
[
  {
    "id": 1,
    "nom": "Item 1",
    "descripcio": "Descripció del primer item"
  },
  {
    "id": 2,
    "nom": "Item 2",
    "descripcio": "Descripció del segon item"
  }
]
```


## 5. Model de dades (`Item`)

Creem una **data class** que representi l'objecte que retorna l'API:

```kotlin
data class Item(
    val id: Int,
    val nom: String,
    val descripcio: String
)
```

Els noms dels atributs han de coincidir amb els camps del JSON.



## 6. Implementació: llegir dades (GET)

### 6.1 Interfície `ItemService`

```kotlin
interface ItemService {

    @GET("items/")
    suspend fun llistaItems(): Response<List<Item>>

    @GET("items/categoria/{idcategoria}")
    suspend fun llistaItemsPerCategoria(
        @Path("idcategoria") idcategoria: Int
    ): Response<List<Item>>
}
```

#### Explicació pas a pas

- `interface ItemService`
  - Defineix el **contracte** de comunicació amb l'API.
  - Retrofit crearà automàticament la implementació.

- `@GET("items/")`
  - Indica una petició HTTP **GET** a l'endpoint `/items/`.

- `suspend fun llistaItems()`
  - És una funció **suspend**, per tant s'ha d'executar dins d'una corrutina.
  - Permet fer la crida sense bloquejar el fil principal.

- `Response<List<Item>>`
  - Conté tant les dades com la informació HTTP (codi, error, etc.).

- `@Path("idcategoria")`
  - Substitueix `{idcategoria}` per el valor rebut com a paràmetre.


### 6.2 Classe `ItemAPI` (Singleton)

```kotlin
class ItemAPI {
    companion object {
        private var mItemAPI: ItemService? = null

        @Synchronized
        fun API(): ItemService {
            if (mItemAPI == null) {

                val gsondateformat = GsonBuilder()
                    .setDateFormat("yyyy-MM-dd'T'HH:mm:ss")
                    .create()

                mItemAPI = Retrofit.Builder()
                    .addConverterFactory(GsonConverterFactory.create(gsondateformat))
                    .baseUrl("https://oracleitic.mooo.com/")
                    .build()
                    .create(ItemService::class.java)
            }
            return mItemAPI!!
        }
    }
}
```

#### Què fa aquesta classe?

Aquesta classe s'encarrega de:
- Crear **una sola instància** de Retrofit
- Garantir que totes les crides utilitzen la mateixa configuració

És un patró **Singleton**.


### 6.3 Explicació detallada

- `companion object`
  - Permet accedir a la funció `API()` sense crear un objecte `ItemAPI`.

- `private var mItemAPI`
  - Desa la instància del servei Retrofit.

- `@Synchronized`
  - Evita que dos fils creïn l'objecte al mateix temps.

- `GsonBuilder().setDateFormat(...)`
  - Permet convertir correctament dates en format ISO.

- `baseUrl(...)`
  - URL base del servidor.
  - **Sempre ha d'acabar amb `/`**.

- `create(ItemService::class.java)`
  - Retrofit genera la implementació automàticament.


### 6.4 Exemple d'ús en un ViewModel

```kotlin
viewModelScope.launch {
    try {
        val response = ItemAPI.API().llistaItems()

        if (response.isSuccessful) {
            val items = response.body() ?: emptyList()
        } else {
            Log.e("API", "Error HTTP: ${response.code()}")
        }
    } catch (e: CancellationException) {
        throw e                                   // Deixem que la cancel·lació segueixi el seu curs
    } catch (e: IOException) {
        Log.e("API", "Error de connexió", e)
    } catch (e: Exception) {
        Log.e("API", "Error inesperat", e)        // Per exemple, un JSON mal format
    }
}
```

Imports necessaris:

```kotlin
import java.io.IOException
import kotlinx.coroutines.CancellationException
```

#### Explicació

`viewModelScope.launch { ... }`

- Executa el codi dins d'una corrutina.
- `viewModelScope` està lligat al cicle de vida del ViewModel: quan el ViewModel es destrueix, la corrutina es cancel·la automàticament.
- Així no es continua fent una petició que ja no interessa ni s'intenta actualitzar una pantalla que ja no existeix.

`val response = ItemAPI.API().llistaItems()`

- Crida a l'API mitjançant Retrofit. `API()` retorna la instància Singleton del servei.
- `llistaItems()` és una funció `suspend`: mentre s'espera la resposta, la corrutina se suspèn i el fil principal queda lliure.
- La corrutina continua al fil principal. És Retrofit qui fa la petició de xarxa en els seus propis fils, i per això es pot cridar sense `withContext(Dispatchers.IO)`: és *main-safe*. Vegeu [Corrutines: Dispatchers](../Kotlin/coroutines.md#4-dispatchers-on-sexecuta-el-codi).

`if (response.isSuccessful)`

- Comprova si el servidor ha retornat un codi HTTP entre 200 i 299. Només en aquest cas es considera una resposta correcta.
- `response.body()` conté la llista d'`Item` rebuda. Pot ser `null` si el servidor no envia cos, i l'operador `?:` retorna una llista buida en aquest cas.

`else { Log.e("API", "Error HTTP: ${response.code()}") }`

- Gestiona els errors HTTP, com ara:
    - 404: recurs no trobat
    - 500: error del servidor
- `response.code()` retorna el codi HTTP.
- Com que el servei retorna `Response<T>`, Retrofit **no llança excepcions** per als errors HTTP: s'han de comprovar amb `isSuccessful`.

`catch (e: CancellationException) { throw e }`

- Quan la corrutina es cancel·la (per exemple, perquè el ViewModel s'ha destruït), la funció `suspend` llança una `CancellationException`.
- Si la capturéssim amb el `catch (e: Exception)` de més avall, la corrutina no s'assabentaria que l'han cancel·lada: escriuria un error fals al log i, si hi hagués més codi després, continuaria executant-se.
- Per això la tornem a llançar. Ha d'anar **abans** del `catch (e: Exception)`, perquè els `catch` es comproven en ordre. Vegeu [Corrutines: Gestió d'errors](../Kotlin/coroutines.md#7-gestio-derrors).

`catch (e: IOException)`

- Captura els errors de xarxa, que no són errors HTTP perquè no s'ha arribat a rebre cap resposta del servidor:
    - Sense connexió a internet
    - Timeout (`SocketTimeoutException`)
    - Error de DNS (`UnknownHostException`)
    - Servidor inabastable

`catch (e: Exception)`

- Captura la resta d'errors. Per exemple, si el servidor retorna un JSON que no correspon amb la classe `Item`, Gson llança una `JsonSyntaxException`, que no és una `IOException`.
- Sense aquest `catch`, l'app es tancaria.


## 7. Enviar i modificar dades (POST, PUT, DELETE)

Fins ara només hem llegit dades amb `GET`. Per crear, modificar o esborrar elements fem servir altres mètodes HTTP, i Retrofit té una anotació per a cadascun.

### 7.1 Endpoints d'exemple

Suposem que la nostra API també té aquests endpoints:

| Mètode | Endpoint | Què fa | Body enviat | Resposta |
|---|---|---|---|---|
| `POST` | `items/` | Crea un item | Item sense `id` | 201 i l'item creat |
| `PUT` | `items/{id}` | Modifica un item | Item modificat | 200 i l'item modificat |
| `DELETE` | `items/{id}` | Esborra un item | Cap | 204 sense contingut |


### 7.2 L'anotació `@Body`

El **body** (cos) d'una petició són les dades que enviem al servidor. Amb l'anotació `@Body` indiquem quin paràmetre s'ha d'enviar, i Gson converteix l'objecte Kotlin a JSON. És el procés invers del que fa amb les respostes.

Quan creem un item encara no té `id`, perquè l'assigna el servidor. Per això creem una altra **data class**:

```kotlin
data class ItemNou(
    val nom: String,
    val descripcio: String
)
```

Aquest objecte:

```kotlin
ItemNou(nom = "Item 3", descripcio = "Descripció del tercer item")
```

S'envia al servidor com aquest JSON:

```json
{
  "nom": "Item 3",
  "descripcio": "Descripció del tercer item"
}
```


### 7.3 Crear un element (POST)

Afegim la funció a la interfície `ItemService`:

```kotlin
@POST("items/")
suspend fun creaItem(@Body item: ItemNou): Response<Item>
```

- `@POST("items/")` indica una petició HTTP **POST** a l'endpoint `/items/`.
- `@Body item: ItemNou` és l'objecte que s'envia al body de la petició.
- `Response<Item>` conté l'item que retorna el servidor, ja amb l'`id` assignat.


### 7.4 Modificar un element (PUT)

```kotlin
@PUT("items/{id}")
suspend fun modificaItem(
    @Path("id") id: Int,
    @Body item: Item
): Response<Item>
```

Combina les dues anotacions:

- `@Path("id")` indica a la URL **quin** item volem modificar.
- `@Body` conté les **dades noves** de l'item.


### 7.5 Esborrar un element (DELETE)

```kotlin
@DELETE("items/{id}")
suspend fun esborraItem(@Path("id") id: Int): Response<Unit>
```

- No cal body: l'`id` de la URL ja indica quin item s'ha d'esborrar.
- `Response<Unit>` indica que no esperem cap dada de tornada, només el codi HTTP per saber si ha anat bé.


### 7.6 Exemple d'ús en un ViewModel

Les crides es fan igual que amb `GET`: dins d'una corrutina i comprovant `isSuccessful`.

```kotlin
fun creaItem(nom: String, descripcio: String) {
    viewModelScope.launch {
        try {
            val response = ItemAPI.API().creaItem(ItemNou(nom, descripcio))

            if (response.isSuccessful) {
                val itemCreat = response.body()
                Log.d("API", "Item creat amb id ${itemCreat?.id}")
            } else {
                Log.e("API", "Error HTTP: ${response.code()}")
            }
        } catch (e: CancellationException) {
            throw e
        } catch (e: IOException) {
            Log.e("API", "Error de connexió", e)
        } catch (e: Exception) {
            Log.e("API", "Error inesperat", e)
        }
    }
}

fun esborraItem(id: Int) {
    viewModelScope.launch {
        try {
            val response = ItemAPI.API().esborraItem(id)

            if (response.isSuccessful) {
                Log.d("API", "Item $id esborrat")
            } else {
                Log.e("API", "Error HTTP: ${response.code()}")
            }
        } catch (e: CancellationException) {
            throw e
        } catch (e: IOException) {
            Log.e("API", "Error de connexió", e)
        } catch (e: Exception) {
            Log.e("API", "Error inesperat", e)
        }
    }
}
```

El significat de cada `catch` està explicat a l'[exemple d'ús amb GET](#64-exemple-dus-en-un-viewmodel).


## 8. Veure les peticions al Logcat (logging-interceptor)

Un **interceptor** és una peça de codi per on passen totes les peticions i respostes. El [`HttpLoggingInterceptor`](https://github.com/square/okhttp/tree/master/okhttp-logging-interceptor) les escriu al Logcat, i així podem veure exactament quin JSON enviem i què ens contesta el servidor.

Cal la dependència `logging-interceptor`, que ja hem afegit a l'[apartat 3](#3-dependencies-necessaries).

### 8.1 Afegir l'interceptor

Creem l'interceptor, l'afegim a un client `OkHttpClient` i indiquem a Retrofit que faci servir aquest client:

```kotlin
class ItemAPI {
    companion object {
        private var mItemAPI: ItemService? = null

        @Synchronized
        fun API(): ItemService {
            if (mItemAPI == null) {

                val gsondateformat = GsonBuilder()
                    .setDateFormat("yyyy-MM-dd'T'HH:mm:ss")
                    .create()

                // Interceptor que escriu les peticions i respostes al Logcat
                val logging = HttpLoggingInterceptor().apply {
                    level = HttpLoggingInterceptor.Level.BODY
                }

                val client = OkHttpClient.Builder()
                    .addInterceptor(logging)
                    .build()

                mItemAPI = Retrofit.Builder()
                    .addConverterFactory(GsonConverterFactory.create(gsondateformat))
                    .baseUrl("https://oracleitic.mooo.com/")
                    .client(client) // Afegeix el client
                    .build()
                    .create(ItemService::class.java)
            }
            return mItemAPI!!
        }
    }
}
```

Imports necessaris:

```kotlin
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
```

### 8.2 Nivells de detall

| Nivell | Què mostra |
|---|---|
| `NONE` | Res |
| `BASIC` | Mètode, URL i codi de resposta |
| `HEADERS` | L'anterior i les capçaleres |
| `BODY` | L'anterior i el body de la petició i de la resposta |

### 8.3 Què es veu al Logcat

Filtrant per `okhttp`, en crear un item veurem una cosa semblant a:

```
--> POST https://oracleitic.mooo.com/items/
Content-Type: application/json; charset=UTF-8

{"nom":"Item 3","descripcio":"Descripció del tercer item"}
--> END POST

<-- 201 Created https://oracleitic.mooo.com/items/ (120ms)

{"id":3,"nom":"Item 3","descripcio":"Descripció del tercer item"}
<-- END HTTP
```

Les línies amb `-->` són el que enviem, i les línies amb `<--` el que rebem.

!!! warning "Només per a debug"
    Amb el nivell `BODY` s'escriuen al Logcat totes les dades, incloses contrasenyes i tokens. Abans de publicar l'aplicació cal treure l'interceptor o posar el nivell `NONE`.


## 9. Retrofit sense certificats (NOMES PER A DEBUG)

Si utilitzem una API, i aquesta no està configurada amb certificats vàlids, Retrofit no ens connectarà.

Caldra afegir una llibreria: okhttp3

```kotlin
dependencies {
    // altres dependències    
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
}
```


Cal fer la següent modificació a la api:

```kotlin
class ItemAPI {
    companion object {
        private var mItemAPI: ItemService? = null

        @Synchronized
        fun API(): ItemService {
            if (mItemAPI == null) {

                val gsondateformat = GsonBuilder()
                    .setDateFormat("yyyy-MM-dd'T'HH:mm:ss")
                    .create()

                // Client HTTP insegur (només per desenvolupament)
                val unsafeOkHttpClient = getUnsafeOkHttpClient()

                mItemAPI = Retrofit.Builder()
                    .addConverterFactory(GsonConverterFactory.create(gsondateformat))
                    .baseUrl("https://oracleitic.mooo.com/")
                    .client(unsafeOkHttpClient) // Afegeix el client
                    .build()
                    .create(ItemService::class.java)
            }
            return mItemAPI!!
        }

        private fun getUnsafeOkHttpClient(): OkHttpClient {
            try {
                // Crea un trust manager que NO valida certificats
                val trustAllCerts = arrayOf<TrustManager>(
                    object : X509TrustManager {
                        override fun checkClientTrusted(chain: Array<X509Certificate>, authType: String) {}
                        override fun checkServerTrusted(chain: Array<X509Certificate>, authType: String) {}
                        override fun getAcceptedIssuers(): Array<X509Certificate> = arrayOf()
                    }
                )

                // Instal·la el trust manager
                val sslContext = SSLContext.getInstance("SSL")
                sslContext.init(null, trustAllCerts, java.security.SecureRandom())
                val sslSocketFactory = sslContext.socketFactory

                return OkHttpClient.Builder()
                    .sslSocketFactory(sslSocketFactory, trustAllCerts[0] as X509TrustManager)
                    .hostnameVerifier { _, _ -> true } // Accepta qualsevol hostname
                    .build()

            } catch (e: Exception) {
                throw RuntimeException(e)
            }
        }
    }
}

```
 Amb els imports corresponents
 
```kotlin
import okhttp3.OkHttpClient
import java.security.cert.X509Certificate
import javax.net.ssl.SSLContext
import javax.net.ssl.TrustManager
import javax.net.ssl.X509TrustManager
```


## 10. Altra informació

- [Anotadors](../Kotlin/anotadors.md)
- [Corrutines](../Kotlin/coroutines.md)




[**RETROFIT 2 AVANZADO en KOTLIN - (POST, GET, MULTIPART, HEADER...) - Android Studio 2022**](https://www.youtube.com/watch?v=L3pM5YuxYp4)