[⬅ Clase 2](README_Clase2.md) | [Volver al índice](README.md)

# Clase 3 — Mundo estilo Pokémon clásico y transición al combate

> **Prerrequisito:** Esta guía parte del resultado de la [Clase 2](README_Clase2.md). Necesitas tener la escena de combate funcionando (sprites, paneles y submenú de habilidades).

En esta clase crearemos una **segunda escena**: un mapa visto desde arriba, al estilo de los **Pokémon clásicos** (Rojo/Azul, Oro/Plata), por donde nuestro **Mago (`Itachi`)** camina **casilla por casilla**. Cuando se encuentre con un enemigo, la pantalla parpadeará y se cargará automáticamente la **escena de combate que ya construimos**. Al terminar el combate, volveremos al mapa en el mismo lugar donde estábamos.

Aprenderemos:

1. **Varias escenas** y cómo cambiar entre ellas con `SceneManager.LoadScene`.
2. **Tilemaps:** cómo pintar un mapa 2D con suelo, hierba alta y obstáculos.
3. **Movimiento por cuadrícula y animación 4 direcciones** usando la hoja de sprites `MagoOverworld.png` y el **Input System** de Unity 6.
4. **Dos tipos de encuentro:** enemigos visibles en el mapa y encuentros aleatorios en la hierba alta.
5. **Pasar datos entre escenas** con una clase `static` (`DatosCombate`).

---

## Vista general del flujo

```mermaid
flowchart LR
    A["Escena Mundo<br/>(el Mago camina)"] -->|"Choca con un enemigo<br/>o pisa hierba alta"| B["DatosCombate<br/>(guarda enemigo y posición)"]
    B --> C["Transición<br/>(parpadeo + fundido)"]
    C --> D["Escena Combate<br/>(BattleManager)"]
    D -->|"Victoria o derrota"| A
```

---

## 1. Preparar las escenas

Ahora el proyecto tendrá **dos escenas**:

| Escena | Contenido |
| :--- | :--- |
| **`Mundo`** *(nueva)* | El mapa estilo Pokémon por donde camina el Mago. |
| **`Combate`** | La escena de batalla de las Clases 1 y 2 (hoy se llama `SampleScene`). |

### Paso 1.1: Renombrar la escena de combate
1. En la ventana **Project**, abre `Assets/Scenes/`.
2. Clic derecho sobre **`SampleScene`** → **Rename** → escribe **`Combate`**.
   - Hazlo **desde Unity** (no desde el explorador de Windows) para que no se pierda el archivo `.meta`.

### Paso 1.2: Crear la escena `Mundo`
1. En `Assets/Scenes/`: clic derecho → **Create** → **Scene** → **Scene** y llámala **`Mundo`**.
2. Haz doble clic en `Mundo` para abrirla.

### Paso 1.3: Registrar ambas escenas en el build
`SceneManager.LoadScene` solo puede cargar escenas que estén en la lista del build.

1. Ve a **File** → **Build Profiles** → pestaña **Scene List**.
2. Arrastra **`Mundo`** y **`Combate`** desde `Assets/Scenes/` a la lista.
3. Deja **`Mundo`** en la primera posición (índice `0`): será la escena con la que arranca el juego.

---

## 2. Descargar e importar los tiles: Kenney — Tiny Town

Para pintar el mapa usaremos el pack gratuito **[Kenney — Tiny Town](https://kenney.nl/assets/tiny-town)** (licencia CC0 / dominio público), que trae tiles pixel art de `16 × 16` px con caminos, césped, vegetación, árboles, cercas y casas al estilo RPG clásico.

### Paso 2.1: Descargar el archivo `tilemap_packed.png`
1. Entra a **[kenney.nl/assets/tiny-town](https://kenney.nl/assets/tiny-town)** y haz clic en **Download** para bajar `kenney_tiny-town.zip`.
2. Descomprime el `.zip` y entra a la carpeta **`Tilemap/`**.
3. Verás dos hojas: `tilemap.png` (con separación entre casillas) y **`tilemap_packed.png`** (sin separación). Usaremos **`tilemap_packed.png`**, porque viene lista para cortarse en una cuadrícula exacta de `16 × 16` sin márgenes.

### Paso 2.2: Importar y cortar la hoja de tiles en Unity
1. En Unity, crea la carpeta `Assets/Sprites/Mundo/` y arrastra ahí **`tilemap_packed.png`**.
2. Selecciona `tilemap_packed` y en el **Inspector** configura:
   - **Texture Type:** `Sprite (2D and UI)`
   - **Sprite Mode:** `Multiple`
   - **Pixels Per Unit:** **`16`** *(1 tile de 16 px = 1 unidad de Unity = 1 casilla)*
   - **Filter Mode:** **`Point (no filter)`** *(mantiene el pixel art nítido, sin bordes borrosos)*
   - **Compression:** `None` → clic en **Apply**.
3. En ese mismo Inspector haz clic en **Sprite Editor**:
   - Arriba abre el menú **Slice**:
     - **Type:** `Grid By Cell Size`
     - **Pixel Size:** `X = 16`, `Y = 16`
     - **Offset / Padding:** `0` en ambos
   - Haz clic en **Slice** y luego arriba a la derecha en **Apply**.

### Paso 2.3: Crear la paleta de tiles
1. Abre **Window** → **2D** → **Tile Palette**.
2. Haz clic en **Create New Palette** → escribe **`PaletaMundo`** → **Create** y guárdala en una carpeta nueva `Assets/Sprites/Mundo/Paleta/`.
3. Arrastra **`tilemap_packed`** desde la ventana **Project** hasta la cuadrícula de **Tile Palette** (si te pide carpeta para guardar los assets `.asset` de cada tile, elige `Assets/Sprites/Mundo/Paleta/`). Unity generará la paleta completa lista para pintar.

---

## 3. Construir el mapa con Tilemaps

### Paso 3.1: Crear la cuadrícula y las capas
1. En la **Hierarchy**: clic derecho → **2D Object** → **Tilemap** → **Rectangular**. Se crea un objeto **`Grid`** con un hijo `Tilemap`.
2. Renombra ese hijo a **`Suelo`** y crea dos tilemaps más dentro de `Grid` (clic derecho sobre `Grid` → **2D Object** → **Tilemap** → **Rectangular**):
   - **`Hierba`** → la hierba alta donde aparecen enemigos salvajes.
   - **`Obstaculos`** → árboles, rocas, agua, casas: casillas por las que **no** se puede caminar.
3. Configura el **Order in Layer** de cada **Tilemap Renderer**:

| Tilemap | Order in Layer |
| :--- | :---: |
| `Suelo` | `0` |
| `Hierba` | `1` |
| `Obstaculos` | `2` |

> **No necesitamos colliders en los tilemaps.** Nuestro script preguntará directamente al tilemap `Obstaculos` si una casilla tiene tile (`HasTile`). Es más simple y encaja perfecto con el movimiento por casillas.

### Paso 3.2: Pintar el mapa
1. En la **Tile Palette**, elige en **Active Tilemap** la capa que vas a pintar.
2. Usa el **pincel (B)** para pintar y el **rectángulo (U)** para rellenar áreas grandes.
3. Sugerencia de diseño (unas `30 × 20` casillas):
   - Rellena todo el `Suelo` con césped.
   - Rodea el mapa con árboles en `Obstaculos` para que el Mago no pueda salirse.
   - Pinta 2 o 3 zonas de hierba alta en `Hierba`.
   - Deja un camino libre hasta el lugar donde estará el enemigo jefe (`Drakula Oscuro`).

---

## 4. Colocar al Mago, al enemigo y la cámara

### Paso 4.1: El Mago estilo Pokémon (`MagoOverworld.png`)
En los Pokémon clásicos el personaje tiene dos gráficos distintos: un retrato grande para la batalla (`JugadorMago.png`, que ya usamos en la escena `Combate`) y un **sprite *chibi* pixel-art** para caminar por el mapa. En `Assets/Sprites/` ya cuentas con la hoja **`MagoOverworld.png`** (`1024 × 1024` px, `4 columnas × 4 filas`):

![Hoja de sprites MagoOverworld](Assets/Sprites/MagoOverworld.png)

| Fila | Recortes generados | Dirección | Orden de las 4 columnas |
| :---: | :---: | :--- | :--- |
| **1** | `MagoOverworld_0` a `_3` | **Abajo** (frente) | `0`: quieto · `1`: paso izq. · `2`: quieto · `3`: paso der. |
| **2** | `MagoOverworld_4` a `_7` | **Izquierda** (perfil) | `4`: quieto · `5`: paso 1 · `6`: quieto · `7`: paso 2 |
| **3** | `MagoOverworld_8` a `_11` | **Derecha** (perfil) | `8`: quieto · `9`: paso 1 · `10`: quieto · `11`: paso 2 |
| **4** | `MagoOverworld_12` a `_15` | **Arriba** (espaldas) | `12`: quieto · `13`: paso izq. · `14`: quieto · `15`: paso der. |

#### A. Cortar la hoja de sprites
1. En la ventana **Project**, abre `Assets/Sprites/` y selecciona **`MagoOverworld`**.
2. En el **Inspector** configura:
   - **Texture Type:** `Sprite (2D and UI)`
   - **Sprite Mode:** **`Multiple`**
   - **Pixels Per Unit:** **`160`** *(hace que el Mago mida ~`1.35` casillas de alto con escala `1`, igual que los personajes de Pokémon GBA/DS donde el cabello sobresale un poco hacia la casilla superior; si prefieres que quepa exacto en 1 casilla usa `216`)*
   - **Filter Mode:** **`Point (no filter)`** *(bordes pixel art nítidos)*
   - **Compression:** `None` → clic en **Apply**.
3. En ese mismo Inspector abre **Sprite Editor**:
   - Arriba haz clic en **Slice**:
     - **Type:** `Grid By Cell Count`
     - **Column & Row:** `C = 4`, `R = 4`
   - Haz clic en **Slice** y luego arriba a la derecha en **Apply**.
4. Si despliegas la flecha de `MagoOverworld` en la ventana **Project**, verás los 16 recortes numerados del `MagoOverworld_0` al `MagoOverworld_15`.

#### B. Colocar al Mago en la escena
1. Arrastra únicamente el primer recorte (**`MagoOverworld_0`**, mirando hacia abajo) a la raíz de la **Hierarchy** y renómbralo a **`Jugador`**.
2. En el **Inspector** de `Jugador`:
   - **Transform → Scale:** `(1, 1, 1)` *(no hace falta achicarlo gracias al `Pixels Per Unit = 160`, y `JugadorMago.png` queda intacto para el combate)*.
   - **Sprite Renderer → Order in Layer:** **`5`** *(se dibuja por encima de todos los tilemaps)*.
   - **Tag:** `Player`.
3. Colócalo sobre una casilla libre del camino.

### Paso 4.2: El enemigo jefe en el mapa (`DrakulaOverworld.png`)
Igual que con el Mago, dejamos `EnemigoDrakula.png` para la pantalla de combate y en el mapa usamos su versión *chibi* pixel-art **`DrakulaOverworld.png`** (`256 × 256` px), incluida en `Assets/Sprites/`:

![Sprite DrakulaOverworld](Assets/Sprites/DrakulaOverworld.png)

1. En la ventana **Project**, abre `Assets/Sprites/` y selecciona **`DrakulaOverworld`**.
2. En el **Inspector** configura *(como es 1 solo cuadro, **no** necesita cortarse en el Sprite Editor)*:
   - **Texture Type:** `Sprite (2D and UI)`
   - **Sprite Mode:** **`Single`**
   - **Pixels Per Unit:** **`160`** *(misma escala exacta que `MagoOverworld`)*
   - **Filter Mode:** **`Point (no filter)`**
   - **Compression:** `None` → clic en **Apply**.
3. Arrastra **`DrakulaOverworld`** a la raíz de la **Hierarchy** y renómbralo a **`EnemigoDrakula`**.
4. En el **Inspector** de `EnemigoDrakula`:
   - **Transform → Scale:** `(1, 1, 1)`
   - **Sprite Renderer → Order in Layer:** **`5`**
   - **Add Component** → **Box Collider 2D** *(sirve para detectar cuando el Mago intenta pisar su casilla)*.
5. Colócalo centrado en una casilla al final del camino.

### Paso 4.3: La cámara
1. Selecciona **`Main Camera`**:
   - **Projection:** `Orthographic`
   - **Size:** **`4.5`** *(se ven unas 9 casillas de alto, como en una Game Boy)*.
   - **Background:** negro.
2. *(Opcional, look pixel perfect)*: **Add Component** → **Pixel Perfect Camera** con **Assets Pixels Per Unit = `16`**.

### Paso 4.4: Panel de transición (fundido a negro)
1. Clic derecho en la **Hierarchy** → **UI** → **Canvas** → renómbralo a **`Transicion`**.
   - **Canvas → Sort Order:** `100` *(siempre por encima de todo)*.
2. Dentro de `Transicion`: **UI** → **Image** → renómbrala a **`PanelFundido`**.
   - **Anchor Presets** → `Alt + Shift` → **Stretch-Stretch** (cubre toda la pantalla).
   - **Color:** negro `#000000`.
   - **Add Component** → **Canvas Group** → **Alpha:** `0`.

---

## 5. Verificación: Jerarquía de la escena `Mundo`

```text
Mundo
├── Main Camera            (CamaraSeguimiento)
├── Grid
│   ├── Suelo
│   ├── Hierba
│   └── Obstaculos
├── Jugador                (MovimientoJugador)
├── EnemigoDrakula         (Box Collider 2D + EncuentroEnemigo)
├── Transicion (Canvas)    (TransicionCombate)
│   └── PanelFundido       (Image negra + Canvas Group)
└── EventSystem            (se crea solo junto con el Canvas)
```

---

## 6. Los scripts del mundo, trozo a trozo

Crea la carpeta **`Assets/Scripts/Mundo/`** y dentro los siguientes scripts.

### Trozo 1: `DatosCombate.cs` — El "puente" entre escenas
Cuando Unity cambia de escena, **destruye todos los objetos** de la escena anterior. Una clase `static` no pertenece a ningún objeto: sus datos **sobreviven al cambio de escena**. La usaremos para guardar qué enemigo encontramos y dónde estaba el Mago.

Guárdala en **`Assets/Scripts/Mundo/DatosCombate.cs`**.

```csharp
using UnityEngine;

namespace RPG
{
    public static class DatosCombate
    {
        // Enemigo del próximo combate (valores por defecto = Drakula de la Clase 2)
        public static string NombreEnemigo = "Drakula Oscuro";
        public static int AtaqueEnemigo = 20;
        public static int VidaEnemigo = 110;

        // Control del jefe visible en el mapa
        public static bool PeleandoContraJefe = false;
        public static bool JefeDerrotado = false;

        // Posición del Mago en el mapa antes de entrar al combate
        public static bool HayPosicionGuardada = false;
        public static Vector3 PosicionJugador;

        // Reinicia los datos cada vez que presionas Play en el editor
        // (NO se ejecuta al cambiar entre las escenas Mundo y Combate)
        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
        private static void ReiniciarAlDarPlay()
        {
            NombreEnemigo = "Drakula Oscuro";
            AtaqueEnemigo = 20;
            VidaEnemigo = 110;
            PeleandoContraJefe = false;
            JefeDerrotado = false;
            HayPosicionGuardada = false;
        }

        public static void PrepararCombate(string nombre, int ataque, int vida, bool esJefe, Vector3 posicionJugador)
        {
            NombreEnemigo = nombre;
            AtaqueEnemigo = ataque;
            VidaEnemigo = vida;
            PeleandoContraJefe = esJefe;
            PosicionJugador = posicionJugador;
            HayPosicionGuardada = true;
        }

        public static void RegistrarVictoria()
        {
            if (PeleandoContraJefe)
            {
                JefeDerrotado = true;
            }
        }
    }
}
```

- **`static`:** No se crean objetos con `new DatosCombate()`; se accede directamente con `DatosCombate.NombreEnemigo`.
- **`PeleandoContraJefe` y `JefeDerrotado` (`bool`):** Diferencian el combate contra el jefe visible del mapa (`true`) de los encuentros salvajes en la hierba (`false`), para que al vencer a Drakula no vuelva a aparecer.

---

### Trozo 2: `EncuentroEnemigo.cs` — Datos del enemigo jefe visible
Se coloca en **`EnemigoDrakula`**. Guarda sus estadísticas para el combate y lo oculta si ya fue derrotado.

```csharp
using UnityEngine;
using RPG;

[RequireComponent(typeof(BoxCollider2D))]
public class EncuentroEnemigo : MonoBehaviour
{
    [Header("Estadísticas para el combate")]
    [SerializeField] private string nombre = "Drakula Oscuro";
    [SerializeField] private int ataque = 20;
    [SerializeField] private int vida = 110;

    public string Nombre => nombre;
    public int Ataque => ataque;
    public int Vida => vida;

    private void Start()
    {
        // Si ya lo vencimos antes, no vuelve a aparecer en el mapa
        if (DatosCombate.JefeDerrotado)
        {
            gameObject.SetActive(false);
        }
    }
}
```

- **Propiedades de solo lectura (`=>`):** Otros scripts pueden **leer** los datos del enemigo, pero no modificarlos. ¡Encapsulamiento!

---

### Trozo 3: `TransicionCombate.cs` — Parpadeo y fundido a negro
Se coloca en el objeto **`Transicion`**. Imita el clásico parpadeo de Pokémon antes de una batalla.

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

public class TransicionCombate : MonoBehaviour
{
    [SerializeField] private CanvasGroup fundido;
    [SerializeField] private string escenaCombate = "Combate";
    [SerializeField] private int parpadeos = 3;
    [SerializeField] private float duracionFundido = 0.6f;

    private void Start()
    {
        fundido.alpha = 0f;
    }

    public void IniciarCombate()
    {
        StartCoroutine(SecuenciaTransicion());
    }

    private IEnumerator SecuenciaTransicion()
    {
        // 1. Parpadeos rápidos
        for (int i = 0; i < parpadeos; i++)
        {
            fundido.alpha = 1f;
            yield return new WaitForSeconds(0.08f);
            fundido.alpha = 0f;
            yield return new WaitForSeconds(0.08f);
        }

        // 2. Fundido progresivo a negro
        float tiempo = 0f;
        while (tiempo < duracionFundido)
        {
            tiempo += Time.deltaTime;
            fundido.alpha = tiempo / duracionFundido;
            yield return null;
        }

        // 3. Cargar la escena de combate
        SceneManager.LoadScene(escenaCombate);
    }
}
```

- **Corrutina (`IEnumerator` + `yield return`):** Permite repartir una acción en varios frames (esperar, animar) sin congelar el juego.

---

### Trozo 4: `MovimientoJugador.cs` — Caminar casilla por casilla con animación
Se coloca en **`Jugador`**. Es el corazón de la escena:

1. Lee las flechas o `WASD` con el **Input System** y gira al Mago hacia esa dirección (incluso si adelante hay un árbol, igual que en Pokémon).
2. Calcula la **casilla destino** usando el `Grid`.
3. Antes de moverse, revisa si en esa casilla hay un **enemigo** (inicia combate) o un **obstáculo** (no avanza).
4. Se desliza suavemente hasta la casilla **alternando el pie izquierdo y el pie derecho** en cada paso, y si pisa **hierba alta**, tira un "dado" para un encuentro salvaje.

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.Tilemaps;
using RPG;

[RequireComponent(typeof(SpriteRenderer))]
public class MovimientoJugador : MonoBehaviour
{
    [Header("Movimiento")]
    [SerializeField] private Grid grid;
    [SerializeField] private float velocidad = 4f;

    [Header("Sprites por dirección (4 frames por fila de MagoOverworld)")]
    [SerializeField] private Sprite[] spritesAbajo;     // MagoOverworld_0 a _3
    [SerializeField] private Sprite[] spritesIzquierda; // MagoOverworld_4 a _7
    [SerializeField] private Sprite[] spritesDerecha;   // MagoOverworld_8 a _11
    [SerializeField] private Sprite[] spritesArriba;    // MagoOverworld_12 a _15

    [Header("Tilemaps")]
    [SerializeField] private Tilemap obstaculos;
    [SerializeField] private Tilemap hierba;

    [Header("Encuentros")]
    [SerializeField] private TransicionCombate transicion;
    [SerializeField, Range(0f, 1f)] private float probabilidadEnHierba = 0.1f;

    private SpriteRenderer spriteRenderer;
    private Sprite[] framesActuales;
    private int indicePaso = 1; // alterna entre el frame 1 (pie izq.) y el 3 (pie der.)
    private bool moviendose;
    private bool enEncuentro;

    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
        framesActuales = spritesAbajo;
    }

    private void Start()
    {
        // Si volvemos de un combate, reaparecemos donde estábamos
        if (DatosCombate.HayPosicionGuardada)
        {
            transform.position = DatosCombate.PosicionJugador;
        }

        // Centrar al Mago exactamente en su casilla
        transform.position = grid.GetCellCenterWorld(grid.WorldToCell(transform.position));
        MostrarFrame(0);
    }

    private void Update()
    {
        if (moviendose || enEncuentro || Keyboard.current == null) return;

        Vector3Int direccion = LeerDireccion();
        if (direccion == Vector3Int.zero) return;

        // Girar siempre hacia la dirección pulsada
        ActualizarDireccion(direccion);

        Vector3Int celdaDestino = grid.WorldToCell(transform.position) + direccion;
        Vector3 destino = grid.GetCellCenterWorld(celdaDestino);

        // 1. ¿Hay un enemigo visible en la casilla destino?
        Collider2D otro = Physics2D.OverlapPoint(destino);
        if (otro != null && otro.TryGetComponent(out EncuentroEnemigo enemigo))
        {
            IniciarEncuentro(enemigo.Nombre, enemigo.Ataque, enemigo.Vida, true);
            return;
        }

        // 2. ¿Hay un obstáculo?
        if (obstaculos != null && obstaculos.HasTile(celdaDestino)) return;

        // 3. Casilla libre: caminar con animación
        StartCoroutine(MoverA(destino, celdaDestino));
    }

    private Vector3Int LeerDireccion()
    {
        Keyboard teclado = Keyboard.current;
        if (teclado.upArrowKey.isPressed || teclado.wKey.isPressed) return Vector3Int.up;
        if (teclado.downArrowKey.isPressed || teclado.sKey.isPressed) return Vector3Int.down;
        if (teclado.leftArrowKey.isPressed || teclado.aKey.isPressed) return Vector3Int.left;
        if (teclado.rightArrowKey.isPressed || teclado.dKey.isPressed) return Vector3Int.right;
        return Vector3Int.zero;
    }

    private void ActualizarDireccion(Vector3Int direccion)
    {
        if (direccion == Vector3Int.down) framesActuales = spritesAbajo;
        else if (direccion == Vector3Int.left) framesActuales = spritesIzquierda;
        else if (direccion == Vector3Int.right) framesActuales = spritesDerecha;
        else if (direccion == Vector3Int.up) framesActuales = spritesArriba;

        MostrarFrame(0);
    }

    private void MostrarFrame(int indice)
    {
        if (spriteRenderer != null && framesActuales != null && indice < framesActuales.Length && framesActuales[indice] != null)
        {
            spriteRenderer.sprite = framesActuales[indice];
        }
    }

    private IEnumerator MoverA(Vector3 destino, Vector3Int celda)
    {
        moviendose = true;

        // Alternar entre el frame 1 (pie izquierdo) y el 3 (pie derecho) en cada casilla
        indicePaso = (indicePaso == 1) ? 3 : 1;

        Vector3 inicio = transform.position;
        float distanciaTotal = Vector3.Distance(inicio, destino);

        while ((transform.position - destino).sqrMagnitude > 0.0001f)
        {
            transform.position = Vector3.MoveTowards(transform.position, destino, velocidad * Time.deltaTime);

            // Durante el primer 65 % del paso muestra el pie adelantado; al final vuelve a postura neutra
            float progreso = distanciaTotal > 0f ? Vector3.Distance(inicio, transform.position) / distanciaTotal : 1f;
            MostrarFrame(progreso < 0.65f ? indicePaso : 0);

            yield return null;
        }

        transform.position = destino;
        MostrarFrame(0);
        moviendose = false;

        // 4. Encuentro aleatorio en hierba alta
        if (hierba != null && hierba.HasTile(celda) && Random.value < probabilidadEnHierba)
        {
            IniciarEncuentro("Murciélago Salvaje", 12, 60, false);
        }
    }

    private void IniciarEncuentro(string nombre, int ataque, int vida, bool esJefe)
    {
        enEncuentro = true;
        DatosCombate.PrepararCombate(nombre, ataque, vida, esJefe, transform.position);
        transicion.IniciarCombate();
    }
}
```

- **Animación por código sin `Animator`:** Para movimiento por cuadrícula, controlar los frames dentro de `MoverA()` sincroniza cada paso con cada casilla exacta (primero `frame 1`, apoya en `frame 0`, siguiente casilla `frame 3`, apoya en `frame 0`), igual que en Game Boy y GBA.
- **`grid.WorldToCell` / `GetCellCenterWorld`:** Convierten entre posiciones del mundo y casillas del mapa. Así el Mago siempre queda centrado en una casilla.
- **`HasTile(celda)`:** Devuelve `true` si esa casilla del tilemap tiene un tile pintado.
- **`Random.value`:** Número aleatorio entre `0` y `1`. Con `probabilidadEnHierba = 0.1` hay un **10 %** de probabilidad de encuentro por paso.
- **`esJefe` (`true` / `false`):** Al chocar con Drakula vale `true` (para que desaparezca si ganas); en la hierba alta vale `false` (los enemigos salvajes pueden seguir apareciendo).

---

### Trozo 5: `CamaraSeguimiento.cs` — La cámara sigue al Mago
Se coloca en **`Main Camera`**.

```csharp
using UnityEngine;

public class CamaraSeguimiento : MonoBehaviour
{
    [SerializeField] private Transform objetivo;

    private void LateUpdate()
    {
        if (objetivo == null) return;

        transform.position = new Vector3(objetivo.position.x, objetivo.position.y, transform.position.z);
    }
}
```

- **`LateUpdate()`:** Se ejecuta después de todos los `Update()`. Así la cámara se mueve **después** de que el Mago ya se movió y no tiembla.

---

## 7. Ajustes en `BattleManager.cs` para conectar ambas escenas

El combate debe hacer dos cosas nuevas: **usar el enemigo que encontramos** en el mapa y **volver al mundo** cuando termine.

### Cambio 1: Nueva librería
Agrégala junto a las demás al inicio del archivo:

```csharp
using UnityEngine.SceneManagement;
```

### Cambio 2: Crear el enemigo con los datos de `DatosCombate`
En `Start()`, reemplaza la línea que crea a Drakula:

```csharp
// Antes (Clase 2)
enemigo = new Enemy("Drakula Oscuro", 20, 110, 'M');

// Ahora (Clase 3)
enemigo = new Enemy(DatosCombate.NombreEnemigo, DatosCombate.AtaqueEnemigo, DatosCombate.VidaEnemigo, 'M');
```

> Como los valores por defecto de `DatosCombate` son los de Drakula, si das **Play** directamente en la escena `Combate` sigue funcionando igual que en la Clase 2.

### Cambio 3: Volver al mapa al ganar o perder
En `TurnoEnemigo()`, agrega las llamadas marcadas con `// NUEVO`:

```csharp
    private void TurnoEnemigo()
    {
        if (enemigo.LifePoint <= 0)
        {
            textoLog.text = $"¡VICTORIA! Has vencido a {enemigo.NameChar}.";
            ActualizarUI();
            DesactivarBotones();
            DatosCombate.RegistrarVictoria();            // NUEVO
            Invoke(nameof(VolverAlMundo), 2.5f);         // NUEVO
            return;
        }

        enemigo.Attack();
        int danio = enemigo.Attackpower + (enemigo.EquippedWeapon != null ? enemigo.EquippedWeapon.BaseDamage : 0);
        jugador.TakeDamage(danio);
        textoLog.text += $"\n{enemigo.NameChar} contraataca y hace {danio} de daño.";

        if (jugador.LifePoint <= 0)
        {
            textoLog.text = "DERROTA: Has caído en batalla...";
            DesactivarBotones();
            DatosCombate.HayPosicionGuardada = false;    // NUEVO: reaparece en el inicio del mapa
            Invoke(nameof(VolverAlMundo), 2.5f);         // NUEVO
        }

        ActualizarUI();
    }
```

Y agrega este método nuevo dentro de la clase:

```csharp
    private void VolverAlMundo()
    {
        SceneManager.LoadScene("Mundo");
    }
```

- **`Invoke(nameof(Metodo), segundos)`:** Llama a un método después de un tiempo. Usamos `2.5f` para que el jugador alcance a leer el mensaje de victoria o derrota.
- **`nameof(VolverAlMundo)`:** Escribe el nombre del método de forma segura; si algún día lo renombras, el compilador te avisará.

---

## 8. Conectar todo en el Inspector

> **Tip rápido para llenar los arreglos de sprites:** Selecciona `Jugador`, haz clic en el **icono del candado 🔒** arriba a la derecha del **Inspector** para bloquearlo, selecciona en **Project** los 4 recortes con `Shift + Clic` (por ejemplo `MagoOverworld_0` al `_3`) y arrástralos de una sola vez sobre el nombre **`Sprites Abajo`**. Al terminar, vuelve a abrir el candado.

| Objeto | Componente | Campo | Qué arrastrar / escribir |
| :--- | :--- | :--- | :--- |
| `Jugador` | `MovimientoJugador` | **Grid** | `Grid` |
| | | **Sprites Abajo** | `MagoOverworld_0` a `MagoOverworld_3` |
| | | **Sprites Izquierda** | `MagoOverworld_4` a `MagoOverworld_7` |
| | | **Sprites Derecha** | `MagoOverworld_8` a `MagoOverworld_11` |
| | | **Sprites Arriba** | `MagoOverworld_12` a `MagoOverworld_15` |
| | | **Obstaculos** | `Grid/Obstaculos` |
| | | **Hierba** | `Grid/Hierba` |
| | | **Transicion** | `Transicion` |
| | | **Probabilidad En Hierba** | `0.1` |
| `EnemigoDrakula` | `EncuentroEnemigo` | **Nombre / Ataque / Vida** | `Drakula Oscuro` / `20` / `110` |
| `Transicion` | `TransicionCombate` | **Fundido** | `Transicion/PanelFundido` *(su Canvas Group)* |
| | | **Escena Combate** | `Combate` |
| `Main Camera` | `CamaraSeguimiento` | **Objetivo** | `Jugador` |

---

## 9. Probar el juego

1. Abre la escena **`Mundo`** y presiona **Play**.
2. Camina con las **flechas** o **`WASD`**: el Mago debe mirar hacia las 4 direcciones, alternar los pies al avanzar de casilla en casilla y no atravesar los obstáculos.
3. Camina por la **hierba alta**: tarde o temprano aparecerá un **Murciélago Salvaje**.
4. Camina hacia **Drakula**: al intentar pisar su casilla, la pantalla parpadea y empieza el combate.
5. Gana el combate: tras unos segundos vuelves al mapa **en la misma casilla**, y Drakula **ya no está**.

### Problemas comunes

| Problema | Solución |
| :--- | :--- |
| `Scene 'Combate' couldn't be loaded` | La escena no está en **File → Build Profiles → Scene List** o el nombre no coincide exactamente. |
| El Mago no se mueve | Revisa que el campo **Grid** de `MovimientoJugador` esté asignado y que la pestaña **Game** tenga el foco (haz clic sobre ella). |
| El Mago se desliza sin animar los pies | Verifica haber asignado los 4 arreglos (`Sprites Abajo`, `Izquierda`, `Derecha` y `Arriba`) en `MovimientoJugador`. |
| El Mago se ve gigante en el mapa | Revisa que `MagoOverworld` tenga **`Pixels Per Unit = 160`** en el Inspector y hayas pulsado **Apply**. |
| El Mago atraviesa árboles | Los árboles deben estar pintados en el tilemap **`Obstaculos`**, no en `Suelo`. |
| Drakula no inicia el combate | Falta el **Box Collider 2D** en `EnemigoDrakula`, o no está centrado en una casilla. |
| Error `InvalidOperationException` con `Input` | El proyecto usa el **nuevo Input System**: usa `Keyboard.current`, no `Input.GetKey`. |

---

## 10. Retos para seguir practicando

1. **Varios enemigos salvajes:** crea un arreglo de enemigos posibles y elige uno al azar en la hierba alta con `Random.Range`.
2. **La vida del Mago persiste:** guarda la vida del Mago en `DatosCombate` para que no se cure sola entre combates.
3. **Botón para correr (zapatillas de Pokémon):** si el jugador mantiene presionado `Left Shift`, duplica `velocidad` para correr por el mapa.
4. **Visión del enemigo:** haz que Drakula te "vea" cuando entras en su fila o columna y camine hacia ti, como los entrenadores de Pokémon.
5. **Sprite del enemigo en combate:** guarda también el `Sprite` del enemigo en `DatosCombate` y asígnalo al `Enemigo` de la escena `Combate`.

---

## 11. Código completo de referencia (`BattleManager.cs` — Clase 3)

```csharp
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;
using RPG;

public class BattleManager : MonoBehaviour
{
    [Header("Panel Jugador (Estadísticas divididas)")]
    [SerializeField] private TMPro.TMP_Text txtNombreJugador;
    [SerializeField] private TMPro.TMP_Text txtVidaJugador;
    [SerializeField] private TMPro.TMP_Text txtManaJugador;
    [SerializeField] private TMPro.TMP_Text txtArmaJugador;

    [Header("Panel Enemigo (Estadísticas divididas)")]
    [SerializeField] private TMPro.TMP_Text txtNombreEnemigo;
    [SerializeField] private TMPro.TMP_Text txtVidaEnemigo;
    [SerializeField] private TMPro.TMP_Text txtAtaqueEnemigo;
    [SerializeField] private TMPro.TMP_Text txtArmaEnemigo;

    [Header("Paneles Inferiores y Botones")]
    [SerializeField] private TMPro.TMP_Text textoLog;
    [SerializeField] private GameObject panelHabilidades;
    [SerializeField] private Button btnAtacar;
    [SerializeField] private Button btnHabilidad;

    [Header("Textos de los 3 Botones de Habilidad (Opcional)")]
    [SerializeField] private TMPro.TMP_Text txtBtnSkill0;
    [SerializeField] private TMPro.TMP_Text txtBtnSkill1;
    [SerializeField] private TMPro.TMP_Text txtBtnSkill2;

    private Character jugador;
    private Enemy enemigo;
    private int vidaMaxJugador;
    private int vidaMaxEnemigo;

    private void Start()
    {
        Wizard mago = new Wizard("Itachi", 20, 110, 'M', 30, 70, Listelement.fire);
        mago.Skills = new Skill[]
        {
            new Skill("Llamarada Ígnea", 20, 50, SkillType.Damage),
            new Skill("Luz de Curación", 15, 35, SkillType.HealHealth),
            new Skill("Meditación Arcana", 0, 30, SkillType.RestoreMana)
        };
        mago.EquipWeapon(new SpellBook("Grimorio de las Sombras", 30, 5));
        jugador = mago;
        vidaMaxJugador = jugador.LifePoint;

        enemigo = new Enemy(DatosCombate.NombreEnemigo, DatosCombate.AtaqueEnemigo, DatosCombate.VidaEnemigo, 'M');
        enemigo.EquippedWeapon = new Sword("Espada Sombra", 22, 12);
        vidaMaxEnemigo = enemigo.LifePoint;

        if (panelHabilidades != null)
        {
            panelHabilidades.SetActive(false);
        }

        ConfigurarTextosBotonesHabilidad();
        textoLog.text = $"¡Comienza el combate contra {enemigo.NameChar}!";
        ActualizarUI();
    }

    public void AbrirPanelHabilidades()
    {
        if (CombateTerminado()) return;

        if (panelHabilidades != null)
        {
            panelHabilidades.SetActive(true);
        }
    }

    public void CerrarPanelHabilidades()
    {
        if (panelHabilidades != null)
        {
            panelHabilidades.SetActive(false);
        }
    }

    public void OnClickAtacar()
    {
        if (CombateTerminado()) return;

        CerrarPanelHabilidades();

        jugador.Attack();
        int danio = jugador.Attackpower;
        if (jugador.EquippedWeapon != null)
        {
            danio += jugador.EquippedWeapon.BaseDamage;
        }

        enemigo.TakeDamage(danio);
        textoLog.text = $"{jugador.NameChar} ataca y causa {danio} de daño.";

        TurnoEnemigo();
    }

    public void OnClickHabilidad(int index)
    {
        if (CombateTerminado()) return;

        if (jugador.Skills == null || index < 0 || index >= jugador.Skills.Length) return;

        Skill skill = jugador.Skills[index];

        if (jugador is Wizard wiz && wiz.Manna < skill.Cost)
        {
            CerrarPanelHabilidades();
            textoLog.text = $"No tienes suficiente maná para {skill.Name} (requiere {skill.Cost}).";
            return;
        }

        jugador.UseSkill(index, enemigo);
        CerrarPanelHabilidades();

        switch (skill.Type)
        {
            case SkillType.Damage:
                textoLog.text = $"{jugador.NameChar} lanza {skill.Name} y causa {skill.Power} de daño.";
                break;
            case SkillType.HealHealth:
                textoLog.text = $"{jugador.NameChar} usa {skill.Name} y recupera {skill.Power} de vida.";
                break;
            case SkillType.RestoreMana:
                textoLog.text = $"{jugador.NameChar} usa {skill.Name} y recupera {skill.Power} de maná.";
                break;
        }

        TurnoEnemigo();
    }

    private void TurnoEnemigo()
    {
        if (enemigo.LifePoint <= 0)
        {
            textoLog.text = $"¡VICTORIA! Has vencido a {enemigo.NameChar}.";
            ActualizarUI();
            DesactivarBotones();
            DatosCombate.RegistrarVictoria();
            Invoke(nameof(VolverAlMundo), 2.5f);
            return;
        }

        enemigo.Attack();
        int danio = enemigo.Attackpower + (enemigo.EquippedWeapon != null ? enemigo.EquippedWeapon.BaseDamage : 0);
        jugador.TakeDamage(danio);
        textoLog.text += $"\n{enemigo.NameChar} contraataca y hace {danio} de daño.";

        if (jugador.LifePoint <= 0)
        {
            textoLog.text = "DERROTA: Has caído en batalla...";
            DesactivarBotones();
            DatosCombate.HayPosicionGuardada = false;
            Invoke(nameof(VolverAlMundo), 2.5f);
        }

        ActualizarUI();
    }

    private void VolverAlMundo()
    {
        SceneManager.LoadScene("Mundo");
    }

    private void ActualizarUI()
    {
        if (jugador is Wizard wiz)
        {
            txtNombreJugador.text = $"{wiz.NameChar}  |  Mago ({wiz.TypeElement})";
            txtManaJugador.text = $"Maná: {wiz.Manna} / 150";
        }
        else
        {
            txtNombreJugador.text = jugador.NameChar;
            txtManaJugador.text = "Maná: N/A";
        }

        txtVidaJugador.text = $"Vida: {jugador.LifePoint} / {vidaMaxJugador}";
        string armaJug = jugador.EquippedWeapon != null
            ? $"{jugador.EquippedWeapon.Name} (+{jugador.EquippedWeapon.BaseDamage})"
            : "Sin arma";
        txtArmaJugador.text = $"ATQ: {jugador.Attackpower}  |  Arma: {armaJug}";

        txtNombreEnemigo.text = enemigo.NameChar;
        txtVidaEnemigo.text = $"Vida: {enemigo.LifePoint} / {vidaMaxEnemigo}";
        txtAtaqueEnemigo.text = $"ATQ Base: {enemigo.Attackpower}";
        string armaEne = enemigo.EquippedWeapon != null
            ? $"Arma: {enemigo.EquippedWeapon.Name} (+{enemigo.EquippedWeapon.BaseDamage} Daño)"
            : "Arma: Ninguna";
        txtArmaEnemigo.text = armaEne;
    }

    private void ConfigurarTextosBotonesHabilidad()
    {
        if (jugador.Skills == null) return;

        TMPro.TMP_Text[] textos = { txtBtnSkill0, txtBtnSkill1, txtBtnSkill2 };
        for (int i = 0; i < textos.Length && i < jugador.Skills.Length; i++)
        {
            if (textos[i] != null && jugador.Skills[i] != null)
            {
                Skill s = jugador.Skills[i];
                textos[i].text = $"{i + 1}. {s.Name}\nPoder: {s.Power}  •  Maná: {s.Cost}";
            }
        }
    }

    private void DesactivarBotones()
    {
        CerrarPanelHabilidades();
        if (btnAtacar != null) btnAtacar.interactable = false;
        if (btnHabilidad != null) btnHabilidad.interactable = false;
    }

    private bool CombateTerminado() => jugador.LifePoint <= 0 || enemigo.LifePoint <= 0;
}
```
