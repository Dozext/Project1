[⬅ Clase 1](README_Clase1.md) | [Volver al índice](README.md) | [Clase 3 ➡](README_Clase3.md)

# Clase 2 — Integración de Sprites, Estadísticas Divididas y Submenú de Habilidades

> **Prerrequisito:** Esta guía continúa directamente lo visto en la [Clase 1](README_Clase1.md). Si aún no has creado tu primer `Canvas` ni conectado un botón básico con `BattleManager`, completa primero la Clase 1.

En esta segunda clase evolucionaremos nuestra escena básica hacia una interfaz de combate completa, limpia y fácil de mantener, aplicando tres mejoras clave:

1. **Integración de Sprites 2D reales:** Colocaremos el escenario de fondo y los sprites sin fondo del Mago (`Itachi`) y del Enemigo (`Drakula Oscuro`) incluidos en `Assets/Sprites/`.
2. **Estadísticas divididas en paneles:** En lugar de mostrar todo el estado de un personaje en un solo bloque de texto, separaremos **Nombre/Clase**, **Vida**, **Maná**, **Ataque** y **Arma equipada** en componentes `TMP_Text` independientes dentro de paneles organizados.
3. **Submenú interactivo para los 3 tipos de habilidad (`SkillType`):** Al pulsar **Habilidad**, se desplegará una segunda vista (`PanelHabilidades`) donde el jugador podrá elegir entre las **3 categorías de habilidad** definidas en nuestras clases (`Damage`, `HealHealth` y `RestoreMana`) o cancelar con **Volver**.

---

## Vista objetivo (Prototipos de referencia)

### Estado 1: Vista normal del turno (Acciones + Registro de Combate)
![Estado 1 - Vista normal del turno](Docs/prototipo_ui.png)

### Estado 2: Al pulsar "Habilidad" (Submenú `PanelHabilidades` activo con las 3 opciones)
![Estado 2 - Submenú de 3 habilidades](Docs/prototipo_ui_skills.png)

---

## 1. Configurar el Escenario 2D y los Sprites (`Assets/Sprites/`)

En la carpeta `Assets/Sprites/` ya cuentas con las tres imágenes listas para usar:
- `FondoBatalla.png` (`1344 × 756` px, formato 16:9)
- `JugadorMago.png` (`660 × 946` px, `.png` con fondo transparente)
- `EnemigoDrakula.png` (`978 × 880` px, `.png` con fondo transparente)

### Paso 1.1: Ajustes de importación de las imágenes
1. En la ventana **Project**, abre `Assets/Sprites/`.
2. Selecciona **`FondoBatalla`**:
   - **Texture Type:** `Sprite (2D and UI)`
   - **Compression:** `None` → clic en **Apply**.
3. Selecciona **`JugadorMago`** y **`EnemigoDrakula`**:
   - **Texture Type:** `Sprite (2D and UI)`
   - **Pixels Per Unit:** **`220`** *(esto ajusta su tamaño al mundo 2D sin tener que reducir drásticamente su escala)*
   - Despliega **Advanced** → activa **`Generate Mipmap`** *(evita bordes pixelados al escalar)*
   - **Compression:** `None` → clic en **Apply**.

### Paso 1.2: Colocar el `Fondo` detrás de los personajes
> **Importante:** El fondo debe ser un **Sprite 2D** en la raíz de la Jerarquía (afuera del Canvas `UI`). Si lo crearas como `UI → Image` dentro de un Canvas en modo *Screen Space - Overlay*, taparía a los personajes 2D.

1. Arrastra **`FondoBatalla`** desde `Assets/Sprites/` a la raíz de la **Hierarchy** y renómbralo a **`Fondo`**.
2. En el **Inspector** de `Fondo`:
   - **Transform → Position:** `(0, 0, 0)`
   - **Transform → Scale:** `(1.35, 1.35, 1)` *(cubre por completo la `Main Camera` con `Size = 5` en aspecto `16:9`)*
   - **Sprite Renderer → Order in Layer:** **`-10`** *(al ser menor que `0`, siempre se dibujará detrás de los personajes)*.

### Paso 1.3: Configurar `Jugador` y `Enemigo`
1. Selecciona **`Jugador`** en la **Hierarchy**:
   - En **Sprite Renderer → Sprite**, arrastra **`JugadorMago`**.
   - Verifica que **Color** sea **blanco (`#FFFFFF`)** (si tenía otro color, teñirá el dibujo) y **Order in Layer** sea **`0`**.
   - En **Transform**, pon **Position:** `(-4, -0.5, 0)` y **Scale:** `(1, 1, 1)`.
2. Selecciona **`Enemigo`** en la **Hierarchy**:
   - En **Sprite Renderer → Sprite**, arrastra **`EnemigoDrakula`**.
   - Verifica **Color** en **blanco (`#FFFFFF`)** y **Order in Layer** en **`0`**.
   - En **Transform**, pon **Position:** `(4, -0.5, 0)` y **Scale:** `(1, 1, 1)`.

---

## 2. Crear los Paneles de la Interfaz paso a paso

> **Nota si vienes de la Clase 1:** Si dentro de tu objeto `UI` todavía tienes los textos y botones sueltos de la práctica anterior (`TextoJugador`, `TextoEnemigo`, `TextoLog`, `BtnAtacar`, `BtnHabilidad`), puedes eliminarlos o moverlos dentro de los nuevos paneles a medida que los vayas creando en los siguientes pasos.

### Paso 2.1: Configurar la base del Canvas (`UI`)
1. En la pestaña **Game** (barra superior), selecciona una resolución **`16:9`** (por ejemplo **`1280x720`** o **`1920x1080`**) y deja **Scale** en **`1x`**.
2. Selecciona **`UI`** (tu Canvas) en la **Hierarchy** y en el componente **Canvas Scaler** configura:
   - **UI Scale Mode:** `Scale With Screen Size`
   - **Reference Resolution:** `X = 1280`, `Y = 720`
   - **Match:** **`0.5`** *(equilibra ancho y alto para que ningún panel se salga de la pantalla)*.

> **Regla de oro para todos los textos (`Text - TextMeshPro`):** En cada texto que crees, despliega **Extra Settings** y **desmarca `Raycast Target`**. Así ningún cuadro de texto bloqueará por accidente los clics de tus botones.

---

### Paso 2.2: `PanelJugador` (Estadísticas arriba a la izquierda)
1. Haz clic derecho sobre **`UI`** → **UI** → **Panel** y renómbralo a **`PanelJugador`**.
2. Por defecto un `Panel` ocupa toda la pantalla; vamos a anclarlo a la esquina superior izquierda:
   - En **Rect Transform**, haz clic en el cuadro **Anchor Presets** (arriba a la izquierda), mantén **`Alt + Shift`** y elige **Top-Left** (arriba a la izquierda).
   - Ajusta sus valores:
     - **Width:** `360` | **Height:** `150`
     - **Pos X:** `28` *(si el Pivot quedó en `0, 1`; si el Pivot está en `0.5, 0.5`, usa `Pos X: 208, Pos Y: -97`)*
   - En su componente **Image → Color**, pon un azul/gris muy oscuro semitransparente: `R: 14, G: 19, B: 30, A: 210`.
3. Crea **4 textos hijos** dentro de `PanelJugador` (clic derecho en **`PanelJugador`** → **UI** → **Text - TextMeshPro**):
   - **`TxtNombreJugador`:** Arriba (`Font Size: 22`, Negrita, color blanco). Texto de guía: `"Itachi | Mago • Fuego"`.
   - **`TxtVidaJugador`:** Mitad izquierda (`Font Size: 18`, Negrita, color verde claro `#6CEB8A`). Texto de guía: `"Vida: 110 / 110"`.
   - **`TxtManaJugador`:** Mitad derecha (`Font Size: 18`, Negrita, color celeste `#62C3FF`). Texto de guía: `"Maná: 70 / 150"`.
   - **`TxtArmaJugador`:** Fila inferior (`Font Size: 15`, color dorado claro `#FFD470`). Texto de guía: `"ATQ: 20 | Arma: Grimorio (+30)"`.

---

### Paso 2.3: `PanelEnemigo` (Estadísticas arriba a la derecha)
1. Clic derecho sobre **`UI`** → **UI** → **Panel** y renómbralo a **`PanelEnemigo`** *(o duplica `PanelJugador` con `Ctrl + D` y renómbralo)*.
2. En **Rect Transform**, abre **Anchor Presets**, mantén **`Alt + Shift`** y elige **Top-Right** (arriba a la derecha):
   - **Width:** `360` | **Height:** `150`
   - Ajusta un margen de ~`28` px respecto al borde superior derecho (`Pos X: -28, Pos Y: -22` con Pivot `1, 1`, o `Pos X: -208, Pos Y: -97` con Pivot `0.5, 0.5`).
   - En **Image → Color**, usa el mismo fondo oscuro `R: 14, G: 19, B: 30, A: 210`.
3. Crea (o renombra si duplicaste) sus **4 textos hijos**:
   - **`TxtNombreEnemigo`:** Arriba (`Font Size: 22`, Negrita, blanco). Texto: `"Drakula Oscuro"`.
   - **`TxtVidaEnemigo`:** Mitad izquierda (`Font Size: 18`, Negrita, rojo claro `#FF7676`). Texto: `"Vida: 110 / 110"`.
   - **`TxtAtaqueEnemigo`:** Mitad derecha (`Font Size: 18`, Negrita, dorado `#FFD470`). Texto: `"ATQ Base: 20"`.
   - **`TxtArmaEnemigo`:** Fila inferior (`Font Size: 15`, gris claro `#AFBAD0`). Texto: `"Arma: Espada Sombra (+22 Daño)"`.

---

### Paso 2.4: `PanelAcciones` (Botones principales abajo a la izquierda)
1. Clic derecho sobre **`UI`** → **UI** → **Panel** y renómbralo a **`PanelAcciones`**.
2. En **Rect Transform → Anchor Presets**, mantén **`Alt + Shift`** y elige **Bottom-Left** (abajo a la izquierda):
   - **Width:** `330` | **Height:** `132`
   - Sepáralo ligeramente de la esquina (`Pos X: 28, Pos Y: 24` con Pivot `0, 0`).
   - **Image → Color:** `R: 14, G: 19, B: 30, A: 210`.
3. Crea dentro de `PanelAcciones` **2 botones** (clic derecho en `PanelAcciones` → **UI** → **Button - TextMeshPro**):
   - **`BtnAtacar`:** A la izquierda (`Width: 140, Height: 78`), color rojo (`#B93A3A`), texto hijo: `"Atacar"`.
   - **`BtnHabilidad`:** A la derecha (`Width: 140, Height: 78`), color azul (`#346CC6`), texto hijo: `"Habilidad"`.

---

### Paso 2.5: `PanelLog` (Registro de combate abajo a la derecha)
1. Clic derecho sobre **`UI`** → **UI** → **Panel** y renómbralo a **`PanelLog`**.
2. En **Rect Transform → Anchor Presets**, mantén **`Alt + Shift`** y elige **Bottom-Right** (abajo a la derecha):
   - **Width:** `874` | **Height:** `132`
   - **Pos X:** `-28` | **Pos Y:** `24` *(con Pivot `1, 0`)*.
   - **Image → Color:** `R: 14, G: 19, B: 30, A: 210`.
3. Dentro de `PanelLog`, crea un **UI → Text - TextMeshPro** llamado **`TextoLog`**:
   - Estíralo dentro del panel dejando un margen interno de `20` px a cada lado (**Anchor Presets → `Alt` + Stretch-Stretch**, con `Left: 20, Right: 20, Top: 20, Bottom: 16`).
   - **Font Size:** `20` (o activa **Auto Size** con `Min: 14, Max: 22`).
   - **Wrapping:** `Normal` | **Overflow:** `Truncate`.

---

### Paso 2.6: `PanelHabilidades` (Segunda UI con los 3 tipos de `SkillType`)
Este panel ocupará **exactamente el mismo espacio que `PanelLog`**, de modo que al abrirse cubra temporalmente el registro sin tapar a los personajes, y al elegir una habilidad se oculte para mostrar de inmediato el resultado en `PanelLog`.

1. Selecciona **`PanelLog`** en la **Hierarchy** y presiona **`Ctrl + D`** para duplicarlo (así copiará su tamaño y posición exactos).
2. Renombra el duplicado a **`PanelHabilidades`** y asegúrate de que quede **debajo de `PanelLog`** en el orden de la Jerarquía (en Unity UI, los objetos más abajo en la lista se dibujan encima).
3. Borra el `TextoLog` que venía copiado dentro de `PanelHabilidades`.
4. Crea dentro de `PanelHabilidades` **4 botones** (**UI → Button - TextMeshPro**):
   - **`BtnVolver`:** Pequeño en la esquina superior derecha del panel (`Width: 95, Height: 26`), texto: `"✕ Volver"`.
   - **`BtnSkill0` (Tipo `Damage`):** A la izquierda (`Width: 265, Height: 72`), color rojizo (`#B23E2A`), texto:
     `"1. Llamarada Ígnea\n50 Daño • -20 Maná"`
   - **`BtnSkill1` (Tipo `HealHealth`):** Al centro (`Width: 265, Height: 72`), color verde (`#248A52`), texto:
     `"2. Luz de Curación\n+35 Vida • -15 Maná"`
   - **`BtnSkill2` (Tipo `RestoreMana`):** A la derecha (`Width: 265, Height: 72`), color azul (`#2C6ABC`), texto:
     `"3. Meditación Arcana\n+30 Maná • Coste 0"`
5. **Paso fundamental:** Selecciona **`PanelHabilidades`** y, arriba del todo en el **Inspector** (a la izquierda de su nombre), **desmarca su casilla de activación** para que inicie oculto.

---

## 3. Verificación: Cómo debe quedar tu Jerarquía al terminar los paneles

Una vez completados los pasos 1 y 2, revisa que tu ventana **Hierarchy** haya quedado organizada exactamente así antes de pasar al código:

```text
SampleScene
├── Main Camera
├── Fondo
├── Jugador
├── Enemigo
├── BattleManager
├── EventSystem
└── UI (Canvas)
    ├── PanelJugador
    │   ├── TxtNombreJugador
    │   ├── TxtVidaJugador
    │   ├── TxtManaJugador
    │   └── TxtArmaJugador
    ├── PanelEnemigo
    │   ├── TxtNombreEnemigo
    │   ├── TxtVidaEnemigo
    │   ├── TxtAtaqueEnemigo
    │   └── TxtArmaEnemigo
    ├── PanelAcciones
    │   ├── BtnAtacar
    │   └── BtnHabilidad
    ├── PanelLog
    │   └── TextoLog
    └── PanelHabilidades          (Empieza DESACTIVADO en el Inspector)
        ├── BtnVolver
        ├── BtnSkill0
        ├── BtnSkill1
        └── BtnSkill2
```

---

## 4. Código de `BattleManager.cs` (Clase 2) explicado trozo a trozo

Ahora actualizaremos `Assets/Scripts/BattleManager.cs` para alimentar todos los textos divididos y controlar la apertura/cierre de `PanelHabilidades`.

### Trozo 1: Referencias `[SerializeField]` divididas por paneles
Agrupamos las referencias con `[Header(...)]` para que en el Inspector sea muy fácil identificar qué texto va en cada ranura. También guardamos `vidaMaxJugador` y `vidaMaxEnemigo` para mostrar el formato `Vida actual / Vida máxima`.

```csharp
using UnityEngine;
using UnityEngine.UI;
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
```

---

### Trozo 2: `Start()` — Crear las 3 habilidades (una de cada `SkillType`)
En `SkillType` tenemos tres tipos de habilidades (`Damage`, `HealHealth` y `RestoreMana`). Aquí cargamos una de cada tipo en el arreglo `mago.Skills` (índices `0`, `1` y `2`), aseguramos que `panelHabilidades` arranque oculto y refrescamos la interfaz.

```csharp
    private void Start()
    {
        Wizard mago = new Wizard("Itachi", 20, 110, 'M', 30, 70, Listelement.fire);
        mago.Skills = new Skill[]
        {
            new Skill("Llamarada Ígnea", 20, 50, SkillType.Damage),       // index = 0
            new Skill("Luz de Curación", 15, 35, SkillType.HealHealth),   // index = 1
            new Skill("Meditación Arcana", 0, 30, SkillType.RestoreMana)  // index = 2
        };
        mago.EquipWeapon(new SpellBook("Grimorio de las Sombras", 30, 5));
        jugador = mago;
        vidaMaxJugador = jugador.LifePoint;

        enemigo = new Enemy("Drakula Oscuro", 20, 110, 'M');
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
```

---

### Trozo 3: Abrir y cerrar la segunda UI (`PanelHabilidades`)
En lugar de usar `BtnHabilidad` para lanzar directamente un ataque, ahora `BtnHabilidad` simplemente **abre el submenú**, y `BtnVolver` lo **cierra** usando `SetActive(true / false)`.

```csharp
    // Conectar al botón principal BtnHabilidad
    public void AbrirPanelHabilidades()
    {
        if (CombateTerminado()) return;

        if (panelHabilidades != null)
        {
            panelHabilidades.SetActive(true);
        }
    }

    // Conectar al botón BtnVolver dentro de PanelHabilidades
    public void CerrarPanelHabilidades()
    {
        if (panelHabilidades != null)
        {
            panelHabilidades.SetActive(false);
        }
    }
```

---

### Trozo 4: `OnClickAtacar()` y `OnClickHabilidad(int index)`
Observa qué ocurre cuando el jugador elige cualquiera de las 3 habilidades (`index = 0`, `1` o `2`):
1. Si es mago y no le alcanza el maná para esa habilidad, mostramos un aviso en `textoLog`, cerramos el submenú y **no pierde su turno**.
2. Si tiene maná suficiente, ejecuta `jugador.UseSkill(index, enemigo)`, **cierra `panelHabilidades`** automáticamente para dejar visible `PanelLog` con la descripción de lo que hizo, y pasa a `TurnoEnemigo()`.

```csharp
    // Conectar al botón BtnAtacar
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

    // Conectar a BtnSkill0 (0), BtnSkill1 (1) y BtnSkill2 (2)
    public void OnClickHabilidad(int index)
    {
        if (CombateTerminado()) return;

        if (jugador.Skills == null || index < 0 || index >= jugador.Skills.Length) return;

        Skill skill = jugador.Skills[index];

        // Validar maná antes de gastar el turno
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
```

---

### Trozo 5: `TurnoEnemigo()` y `ActualizarUI()` con textos separados
En `ActualizarUI()` repartimos cada propiedad de `jugador` y `enemigo` en su `TMP_Text` individual, además de un método auxiliar opcional que rellena automáticamente las etiquetas de los 3 botones de habilidad a partir del arreglo `Skills`.

```csharp
    private void TurnoEnemigo()
    {
        if (enemigo.LifePoint <= 0)
        {
            textoLog.text = $"¡VICTORIA! Has vencido a {enemigo.NameChar}.";
            ActualizarUI();
            DesactivarBotones();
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
        }

        ActualizarUI();
    }

    private void ActualizarUI()
    {
        // --- Estadísticas del Jugador ---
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

        // --- Estadísticas del Enemigo ---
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

---

## 5. Guía rápida de conexiones en el Inspector

### A. Campos `[SerializeField]` en el objeto `BattleManager`

| Campo en `BattleManager` | Objeto que debes arrastrar desde la `Hierarchy` |
| :--- | :--- |
| **Txt Nombre Jugador** | `UI/PanelJugador/TxtNombreJugador` |
| **Txt Vida Jugador** | `UI/PanelJugador/TxtVidaJugador` |
| **Txt Mana Jugador** | `UI/PanelJugador/TxtManaJugador` |
| **Txt Arma Jugador** | `UI/PanelJugador/TxtArmaJugador` |
| **Txt Nombre Enemigo** | `UI/PanelEnemigo/TxtNombreEnemigo` |
| **Txt Vida Enemigo** | `UI/PanelEnemigo/TxtVidaEnemigo` |
| **Txt Ataque Enemigo** | `UI/PanelEnemigo/TxtAtaqueEnemigo` |
| **Txt Arma Enemigo** | `UI/PanelEnemigo/TxtArmaEnemigo` |
| **Texto Log** | `UI/PanelLog/TextoLog` |
| **Panel Habilidades** | `UI/PanelHabilidades` *(el `GameObject` del panel)* |
| **Btn Atacar** | `UI/PanelAcciones/BtnAtacar` |
| **Btn Habilidad** | `UI/PanelAcciones/BtnHabilidad` |
| **Txt Btn Skill 0 / 1 / 2** *(opcional)* | El hijo `Text (TMP)` dentro de `BtnSkill0`, `BtnSkill1` y `BtnSkill2` |

### B. Eventos `On Click ()` de cada botón

En cada uno de los siguientes botones, agrega un evento **`+`** en **Button → On Click ()**, arrastra el objeto **`BattleManager`** desde la **Hierarchy** y selecciona el método indicado:

| Botón en la `Hierarchy` | Función a elegir en `BattleManager` | Valor del parámetro `int` |
| :--- | :--- | :---: |
| **`BtnAtacar`** | `BattleManager → OnClickAtacar ()` | — |
| **`BtnHabilidad`** | `BattleManager → AbrirPanelHabilidades ()` | — |
| **`BtnVolver`** | `BattleManager → CerrarPanelHabilidades ()` | — |
| **`BtnSkill0`** | `BattleManager → OnClickHabilidad (int)` | **`0`** *(Ataque / `Damage`)* |
| **`BtnSkill1`** | `BattleManager → OnClickHabilidad (int)` | **`1`** *(Curación / `HealHealth`)* |
| **`BtnSkill2`** | `BattleManager → OnClickHabilidad (int)` | **`2`** *(Maná / `RestoreMana`)* |

---

## 6. Código completo de referencia (`BattleManager.cs` — Clase 2)

```csharp
using UnityEngine;
using UnityEngine.UI;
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

        enemigo = new Enemy("Drakula Oscuro", 20, 110, 'M');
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
        }

        ActualizarUI();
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
