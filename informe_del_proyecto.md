# AppPau — Registro de Medidores con SQLite y GPS

> Aplicación Android nativa en **Kotlin** para registrar, consultar e inspeccionar medidores localmente mediante **SQLite (`SQLiteOpenHelper`)**, con captura de coordenadas **GPS** en tiempo real.

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

## Tabla de contenidos
- [Descripción general](#-descripción-general)
- [Inicio rápido](#-inicio-rápido)
- [Arquitectura de pantallas](#-arquitectura-de-pantallas)
- [Esquema de datos (SQLite)](#-esquema-de-datos-sqlite)
- [Detalles de implementación](#-detalles-de-implementación)
- [Evidencia visual](#-evidencia-visual)
- [Créditos](#-créditos)

---

## Descripción general

**AppPau** resuelve el registro en campo de medidores permitiendo almacenar la información sin conexión a internet:

- **Formulario validado:** captura código, número, barrio y coordenadas (manuales o por GPS).
- **Listado dinámico:** muestra los registros ordenados del más reciente al más antiguo con vista expandible (*Ver más / Ver menos*).
- **Inspector interno:** incluye una vista directa de la tabla cruda (`SELECT * FROM medidores`).

---

## Inicio rápido

1. **Clona o descarga** este repositorio en tu equipo.
2. Ábrelo con **Android Studio**.
3. Espera a que **Gradle** sincronice (`app/build.gradle.kts` y `gradle/libs.versions.toml`).
4. Ejecuta **Run** en un emulador o dispositivo físico con permisos de ubicación habilitados.

**Permisos requeridos (`AndroidManifest.xml`):**
- `ACCESS_FINE_LOCATION`
- `ACCESS_COARSE_LOCATION`

---

## Arquitectura de pantallas

| Pantalla | Archivo principal | Rol en el flujo |
| :--- | :--- | :--- |
| **Menú principal** | `HOME.kt` · `activity_home.xml` | Acceso a *Medidores · SQLite*, *GPS* y retorno a `MainActivity`. |
| **Formulario** | `MedidorActivity.kt` · `activity_medidor.xml` | Valida campos, lee coordenadas GPS y ejecuta `INSERT`. |
| **Listado** | `ListaMedidoresActivity.kt` · `activity_lista_medidores.xml` | Lista tarjetas (`item_medidor.xml`) con detalle desplegable. |
| **Tabla cruda** | `BaseDatosActivity.kt` · `activity_base_datos.xml` | Muestra el resultado de `SELECT * FROM medidores`. |

**Navegación:**
```text
HOME ──► MedidorActivity (Guardar) ──► ListaMedidoresActivity ──► BaseDatosActivity
```

---

## Esquema de datos (SQLite)

- **Archivo:** `medidores.db`
- **Tabla:** `medidores`
- **Gestor:** `MedidoresDbHelper.kt` (patrón *Singleton*, mantiene la conexión abierta para facilitar la revisión en *Database Inspector*).

| Campo | Tipo | Notas |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Identificador único |
| `codigo` | `TEXT NOT NULL` | Ejemplo: `001-002-003` |
| `numero` | `TEXT NOT NULL` | Número del medidor |
| `barrio` | `TEXT NOT NULL` | Sector o barrio |
| `latitud` | `REAL` | Coordenada GPS o manual |
| `longitud` | `REAL` | Coordenada GPS o manual |
| `fecha` | `TEXT NOT NULL` | Formato `dd/MM/yyyy HH:mm` |

---

## Detalles de implementación

<details>
<summary><strong>1. Creación de base y Singleton (<code>MedidoresDbHelper.kt</code>)</strong></summary>

```kotlin
class MedidoresDbHelper private constructor(context: Context) :
    SQLiteOpenHelper(context, NOMBRE_BD, null, VERSION_BD) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            "CREATE TABLE $TABLA (" +
                "$COL_ID INTEGER PRIMARY KEY AUTOINCREMENT, " +
                "$COL_CODIGO TEXT NOT NULL, " +
                "$COL_NUMERO TEXT NOT NULL, " +
                "$COL_BARRIO TEXT NOT NULL, " +
                "$COL_LATITUD REAL, " +
                "$COL_LONGITUD REAL, " +
                "$COL_FECHA TEXT NOT NULL)"
        )
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS $TABLA")
        onCreate(db)
    }
}
```
</details>

<details>
<summary><strong>2. Inserción y consulta de registros</strong></summary>

- `insertar(...)` utiliza `ContentValues` para evitar inyecciones y devuelve el `id` insertado (`-1L` si falla).
- `obtenerTodos()` ordena por `id DESC` y cierra el `Cursor` con `.use { }`.
- `consultaCruda()` ejecuta `SELECT * FROM medidores ORDER BY id` para alimentar `BaseDatosActivity`.
</details>

<details>
<summary><strong>3. Lectura de ubicación GPS (<code>MedidorActivity.kt</code>)</strong></summary>

Solicita permisos en tiempo de ejecución mediante `ActivityResultContracts.RequestMultiplePermissions()` y actualiza `etLatitud` / `etLongitud` con `LocationManager` formateando a 6 decimales (`Locale.US`).
</details>

---

## Evidencia visual

| Formulario | Lista de registros | Detalle expandido | Tabla cruda SQLite |
| :---: | :---: | :---: | :---: |
| `<img width="245" height="553" alt="image" src="https://github.com/user-attachments/assets/996b81d7-0101-4c6e-a020-2699aa18545e" />
` | `<img width="246" height="555" alt="image" src="https://github.com/user-attachments/assets/dceb9a19-0c49-49a8-b298-86eef5a994d1" />
` | `<img width="251" height="554" alt="image" src="https://github.com/user-attachments/assets/904d4f4e-4fc2-4f55-9df3-9d23703b6cbe" />
` | `<img width="245" height="549" alt="image" src="https://github.com/user-attachments/assets/ba965ea9-182f-4fbb-9982-859ecc7377c7" />
` |<img width="243" height="549" alt="image" src="https://github.com/user-attachments/assets/f8f0b2c3-772e-4758-a522-98fa0677a108" />
<img width="1876" height="1050" alt="image" src="https://github.com/user-attachments/assets/8c034aa0-bf32-4dbf-b4c6-9c8ca7c7ca43" />



---

## Créditos

- **Estudiante:*PAULA LÓPEZ*
