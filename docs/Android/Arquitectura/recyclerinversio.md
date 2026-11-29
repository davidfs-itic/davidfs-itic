# Inversió de dependències amb el RecyclerView

A l'exemple bàsic de [RecyclerView](../Interficies/recyclerview.md) l'Adapter rep una funció (`onItemClick: (MyItem) -> Unit`) per avisar l'Activity quan es clica una fila. En aquest document veurem per què aquesta solució ja segueix el principi d'inversió de dependències (DIP), quina seria la solució incorrecta, i quan convé substituir la funció per una interfície.

Documentació oficial: [Create dynamic lists with RecyclerView](https://developer.android.com/develop/ui/views/layout/recyclerview)

## 1. Què diu el principi DIP

```text
Els mòduls d'alt nivell no han de dependre de mòduls de baix nivell.
Tots dos han de dependre d'abstraccions.
```

En el nostre cas:

- **Alt nivell**: l'Activity, que decideix què passa quan l'usuari interactua amb la llista (mostrar un detall, eliminar, cridar el ViewModel...).
- **Baix nivell**: l'Adapter i el ViewHolder, que saben pintar files i detectar clics, però no haurien de saber què s'ha de fer amb aquests clics.

La pregunta clau és: **de què depèn l'Adapter per avisar d'un clic?**

!!! info "L'Activity sí que depèn de l'Adapter"
    L'Activity crea l'Adapter (`MyAdapter(...)`), per tant en depèn. Això no és cap problema. La dependència que ens interessa és la contrària: com fa l'Adapter per comunicar-se amb qui l'ha creat.

## 2. La solució incorrecta: dependre de la classe concreta

```kotlin linenums="1"
class MyAdapter(
    private val items: List<MyItem>,
    private val activity: MainActivity          // Depèn d'una classe concreta
) : RecyclerView.Adapter<MyViewHolder>() {
    // ...
}

class MyViewHolder(
    itemView: View,
    private val activity: MainActivity
) : RecyclerView.ViewHolder(itemView) {

    fun bind(item: MyItem) {
        // ...
        itemView.setOnClickListener {
            activity.mostrarDetall(item)        // Crida un mètode concret de MainActivity
        }
    }
}
```

Problemes:

- **Acoblament fort**: l'Adapter només funciona amb `MainActivity`. Si el volem fer servir en un Fragment o en una altra Activity, no podem.
- **L'Adapter sap massa**: coneix tots els mètodes públics de l'Activity i en pot cridar qualsevol.
- **Difícil de testejar**: per provar l'Adapter necessitem una `MainActivity` real.

Aquí la dependència va de baix nivell (Adapter) a alt nivell concret (MainActivity). És el que DIP diu que hem d'evitar.

## 3. Solució 1: una funció (lambda)

És la que fem servir a l'exemple bàsic:

```kotlin linenums="1"
class MyAdapter(
    private val items: List<MyItem>,
    private val onItemClick: (MyItem) -> Unit   // Depèn d'una abstracció
) : RecyclerView.Adapter<MyViewHolder>() {
    // ...
}
```

```kotlin linenums="1"
// A l'Activity
adapter = MyAdapter(items) { item ->
    Toast.makeText(this, "Has clicat: ${item.title}", Toast.LENGTH_SHORT).show()
}
```

El tipus `(MyItem) -> Unit` és una **abstracció**: l'Adapter només sap que hi ha "alguna cosa que rep un `MyItem`". No sap si és una Activity, un Fragment o un ViewModel.

Per tant, aquesta solució **ja compleix DIP**:

- L'Adapter es pot reutilitzar en qualsevol Activity o Fragment.
- L'Activity es pot substituir sense tocar l'Adapter.
- És fàcil de testejar, sense cap mock:

```kotlin linenums="1"
var clicat: MyItem? = null
val adapter = MyAdapter(items) { clicat = it }
```

- La lògica pot sortir de l'Activity passant una referència a una funció del ViewModel:

```kotlin linenums="1"
adapter = MyAdapter(items, viewModel::onItemSelected)
```

## 4. Mites sobre la lambda

Sovint es diu que la lambda té problemes que una interfície resol. No és cert:

#### Memory leaks

Una lambda que fa servir `this` (per exemple, en un `Toast`) guarda una referència a l'Activity. Però si l'Activity implementa una interfície i fem `MyAdapter(items, this)`, l'Adapter també guarda una referència a l'Activity. **Les dues opcions són equivalents.**

De fet, en cap dels dos casos hi ha leak: l'Adapter només el referencia el RecyclerView, que forma part de les vistes de l'Activity. Quan l'Activity es destrueix, es recull tot junt.

!!! warning "Quan sí que hi hauria un leak"
    Si guardem l'Adapter (o el callback) en un objecte que viu més que l'Activity, com un `object` singleton o un ViewModel, aleshores l'Activity no es pot alliberar. Això passa igual amb una lambda que amb una interfície.

#### Single Responsibility

Si l'Activity implementa la interfície, la lògica del clic continua sent dins l'Activity, igual que amb la lambda. Canviar una lambda per una interfície no treu responsabilitats a l'Activity. El que les treu és delegar en un ViewModel, i això es pot fer amb les dues opcions.

## 5. Solució 2: una interfície amb diversos esdeveniments

La interfície té avantatges reals quan l'Adapter ha d'avisar de **diversos esdeveniments relacionats**. Per exemple, un clic, un clic llarg i un botó d'eliminar a cada fila.

Amb lambdes, l'Adapter i el ViewHolder acabarien rebent tres funcions soltes:

```kotlin linenums="1"
class MyAdapter(
    private val items: MutableList<MyItem>,
    private val onClick: (MyItem) -> Unit,
    private val onLongClick: (MyItem) -> Unit,
    private val onDelete: (MyItem) -> Unit
)
```

Amb una interfície les agrupem en un sol contracte amb nom.

### Interfície

```kotlin linenums="1"
// ItemListener.kt

/**
 * Esdeveniments que una fila del RecyclerView pot comunicar.
 * L'Adapter només coneix aquesta interfície, no qui la implementa.
 */
interface ItemListener {
    fun onClick(item: MyItem)
    fun onDelete(item: MyItem)

    // Mètode amb implementació per defecte: qui no el necessiti no l'ha d'implementar
    fun onLongClick(item: MyItem) {}
}
```

Avantatges respecte a tres lambdes:

- **Un sol paràmetre**: l'Adapter i el ViewHolder reben `listener` en lloc de tres funcions.
- **Nom i significat**: `ItemListener` documenta quins esdeveniments existeixen.
- **Mètodes opcionals**: amb una implementació per defecte (`onLongClick`), qui implementa la interfície només sobreescriu el que li cal.
- **Fàcil d'ampliar**: si afegim `onEdit`, el canvi és a la interfície i no a la llista de paràmetres de constructors.

### Layout de la fila (item_row.xml)

Afegim un botó per eliminar a la dreta de cada fila:

```xml linenums="1"
<!-- Fitxer: res/layout/item_row.xml -->
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:gravity="center_vertical"
    android:padding="16dp">

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:orientation="vertical">

        <TextView
            android:id="@+id/tvTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textStyle="bold"
            android:textSize="18sp" />

        <TextView
            android:id="@+id/tvSubtitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="14sp" />
    </LinearLayout>

    <ImageButton
        android:id="@+id/btnDelete"
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:background="?attr/selectableItemBackgroundBorderless"
        android:contentDescription="Eliminar"
        android:src="@android:drawable/ic_menu_delete" />

</LinearLayout>
```

### ViewHolder

```kotlin linenums="1"
// MyViewHolder.kt
import android.view.View
import android.widget.ImageButton
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

class MyViewHolder(
    itemView: View,
    private val listener: ItemListener
) : RecyclerView.ViewHolder(itemView) {

    private val tvTitle: TextView = itemView.findViewById(R.id.tvTitle)
    private val tvSubtitle: TextView = itemView.findViewById(R.id.tvSubtitle)
    private val btnDelete: ImageButton = itemView.findViewById(R.id.btnDelete)

    fun bind(item: MyItem) {
        tvTitle.text = item.title
        tvSubtitle.text = item.subtitle

        itemView.setOnClickListener {
            listener.onClick(item)
        }

        itemView.setOnLongClickListener {
            listener.onLongClick(item)
            true    // true = hem gestionat l'esdeveniment, no es dispara també el clic normal
        }

        btnDelete.setOnClickListener {
            listener.onDelete(item)
        }
    }
}
```

El ViewHolder detecta **què** ha passat, però no decideix **què cal fer**. Només avisa el listener.

### Adapter

```kotlin linenums="1"
// MyAdapter.kt
import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView

class MyAdapter(
    private val items: MutableList<MyItem>,
    private val listener: ItemListener
) : RecyclerView.Adapter<MyViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): MyViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_row, parent, false)
        return MyViewHolder(view, listener)
    }

    override fun getItemCount(): Int = items.size

    override fun onBindViewHolder(holder: MyViewHolder, position: Int) {
        holder.bind(items[position])
    }

    /**
     * Elimina l'element de la llista i avisa el RecyclerView.
     */
    fun removeItem(item: MyItem) {
        val index = items.indexOf(item)
        if (index != -1) {
            items.removeAt(index)
            notifyItemRemoved(index)
        }
    }
}
```

L'Adapter ofereix `removeItem()`, però **no decideix quan s'elimina**. Això ho decideix qui implementa `onDelete`. La idea d'eliminar per objecte amb `indexOf` està explicada a [Afegir i eliminar ítems](../Interficies/recyclerviewaddelete.md#eliminar-per-objecte).

### Activity

Hi ha dues maneres d'implementar la interfície.

#### Opció A: un object anònim

```kotlin linenums="1"
// MainActivity.kt
import android.os.Bundle
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView

class MainActivity : AppCompatActivity() {

    private lateinit var adapter: MyAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val recyclerView: RecyclerView = findViewById(R.id.recyclerView)
        recyclerView.layoutManager = LinearLayoutManager(this)

        adapter = MyAdapter(DataSource.items, object : ItemListener {

            override fun onClick(item: MyItem) {
                Toast.makeText(this@MainActivity, "Has clicat: ${item.title}", Toast.LENGTH_SHORT).show()
            }

            override fun onLongClick(item: MyItem) {
                Toast.makeText(this@MainActivity, item.subtitle, Toast.LENGTH_LONG).show()
            }

            override fun onDelete(item: MyItem) {
                adapter.removeItem(item)
            }
        })

        recyclerView.adapter = adapter
    }
}
```

- `object : ItemListener { ... }` crea una implementació anònima de la interfície.
- Dins l'object, `this` és l'object mateix. Per referir-nos a l'Activity escrivim `this@MainActivity`.

#### Opció B: l'Activity implementa la interfície

```kotlin linenums="1"
class MainActivity : AppCompatActivity(), ItemListener {

    private lateinit var adapter: MyAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        adapter = MyAdapter(DataSource.items, this)
        recyclerView.adapter = adapter
    }

    override fun onClick(item: MyItem) {
        Toast.makeText(this, "Has clicat: ${item.title}", Toast.LENGTH_SHORT).show()
    }

    override fun onDelete(item: MyItem) {
        adapter.removeItem(item)
    }

    // onLongClick no s'implementa: es fa servir la implementació per defecte (no fa res)
}
```

És més curt, però l'Activity passa a "ser" un `ItemListener` i exposa `onClick`, `onDelete`... com a mètodes públics. L'opció A manté aquests mètodes amagats dins l'Activity.

!!! info "Delegar en un ViewModel"
    En les dues opcions, la lògica continua sent a l'Activity. En una app real, cada mètode cridaria el ViewModel (per exemple, `viewModel.deleteItem(item)`), i l'Activity només actualitzaria la UI. Vegeu [ViewModel](./viewmodel.md).

## 6. Resum

| Opció | Compleix DIP | Quan fer-la servir |
|---|---|---|
| L'Adapter rep `MainActivity` | No | Mai |
| L'Adapter rep una lambda `(MyItem) -> Unit` | Sí | Un sol esdeveniment |
| L'Adapter rep una interfície (`ItemListener`) | Sí | Diversos esdeveniments relacionats |

Idees clau:

- El que trenca DIP és que l'Adapter depengui d'una **classe concreta**. Tant una lambda com una interfície són abstraccions.
- Lambda i interfície tenen els mateixos efectes sobre memory leaks, acoblament i testabilitat.
- La interfície guanya quan cal agrupar diversos esdeveniments, donar-los nom o oferir mètodes opcionals.
- Treure la lògica de l'Activity no depèn de triar lambda o interfície, sinó de delegar en un ViewModel.
