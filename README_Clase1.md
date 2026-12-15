# Introducción a Unity: Jerarquía, Canvas (UI) y `BattleManager` paso a paso

Guía paso a paso para entender cómo funciona **Unity**, cómo armar la **Jerarquía (Hierarchy)** con un **Canvas**, y cómo construir el script **`BattleManager`** **trozo a trozo** para conectar botones y textos de interfaz con tus clases de C#.

---

## 1. Conceptos básicos de Unity

Antes de crear elementos, ubica las ventanas principales del editor:

- **Hierarchy (Jerarquía):** Lista todos los objetos (`GameObject`) de la escena abierta.
- **Scene / Game:**
  - **Scene:** Vista de edición para acomodar objetos.
  - **Game:** Lo que realmente verá el jugador al presionar **Play**.
- **Inspector:** Muestra los **Componentes** del `GameObject` seleccionado (`Transform`, `Sprite Renderer`, `Canvas`, `Button`, o tus **Scripts**).
- **Project:** Archivos del proyecto dentro de `Assets/`.
- **Console:** Mensajes y errores en tiempo de ejecución.

---

## 2. Estructura objetivo de la Jerarquía

Al finalizar la preparación de la escena, tu **Hierarchy** debe verse así:

```text
SampleScene
├── Main Camera
├── UI
│   ├── TextoJugador
│   ├── TextoEnemigo
│   ├── TextoLog
│   ├── BtnAtacar
│   └── BtnHabilidad
├── EventSystem
├── Jugador
├── Enemigo
└── BattleManager
```

---

## 3. Cómo crear cada elemento de la Jerarquía

### A. `Main Camera`
Viene creada por defecto en la escena 2D y renderiza lo que se ve en la pestaña **Game**.

### B. Crear el Canvas (`UI`) y el `EventSystem`
1. Clic derecho en la **Hierarchy** → **UI** → **Canvas**.
   - Si aparece **TMP Importer**, haz clic en **Import TMP Essentials**.
   - Unity creará automáticamente **`EventSystem`** en la raíz de la Jerarquía (**déjalo afuera de `UI`**; sirve para detectar clics y eventos de teclado en toda la escena).
2. Renombra el `Canvas` a **`UI`**.
3. En **Canvas Scaler** (Inspector de `UI`), cambia `UI Scale Mode` a **Scale With Screen Size** (por ejemplo `1280 x 720` y `Match = 0.5`).

### C. Crear los textos y botones dentro de `UI`
Todos deben ser **hijos** de **`UI`**:

1. **Textos (`UI` → clic derecho → UI → Text - TextMeshPro):**
   - **`TextoJugador`**
   - **`TextoEnemigo`**
   - **`TextoLog`** (recomendado darle ancho suficiente, por ejemplo *Bottom-Stretch* con `Height = 110` y `Auto Size` o fuente `28–32` para que no se salga de la pantalla).
   - *Tip importante:* En los 3 textos, dentro de **Extra Settings**, desmarca **Raycast Target** para que nunca bloqueen los clics de los botones.
2. **Botones (`UI` → clic derecho → UI → Button - TextMeshPro):**
   - **`BtnAtacar`** (cambia el texto de su hijo `Text (TMP)` a `"Atacar"`).
   - **`BtnHabilidad`** (cambia el texto de su hijo `Text (TMP)` a `"Habilidad"`).

### D. Crear los objetos 2D (`Jugador` y `Enemigo`)
1. Clic derecho en la raíz de la **Hierarchy** → **2D Object** → **Sprites** → **Square** (o asigna un sprite `.png`/`.jpg` en `Sprite Renderer`).
2. Crea dos objetos: **`Jugador`** (por ejemplo en `X = -4`) y **`Enemigo`** (por ejemplo en `X = 4`).

### E. Crear el objeto `BattleManager`
1. Clic derecho en la raíz de la **Hierarchy** → **Create Empty**.
2. Renómbralo a **`BattleManager`**.
3. Guarda la escena con `Ctrl + S`.

---

## 4. Construyendo `BattleManager` trozo a trozo

Crea el script **`BattleManager.cs`** dentro de `Assets/Scripts/` y ve armándolo por partes para entender qué hace cada bloque.

### Trozo 1: Librerías, `[SerializeField]` y variables de la batalla
Aquí le decimos a Unity qué componentes de la escena vamos a controlar desde el script y guardamos las instancias del jugador y el enemigo.

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using Parrex;
using Mappe;
using harryppoter;
using Tetranova;

public class BattleManager : MonoBehaviour
{
    [Header("Referencias de UI")]
    [SerializeField] private TMP_Text textoJugador;
    [SerializeField] private TMP_Text textoEnemigo;
    [SerializeField] private TMP_Text textoLog;
    [SerializeField] private Button btnAtacar;
    [SerializeField] private Button btnHabilidad;

    private Character jugador;
    private Enemy enemigo;
```

- **`[SerializeField]`:** Permite que una variable `private` aparezca en el **Inspector** para arrastrarle objetos desde la Jerarquía sin romper el encapsulamiento.
- **`[Header("...")]`:** Agrega un título visual en el Inspector para mantener ordenadas las variables.

---

### Trozo 2: `Start()` — Inicializar al jugador, sus habilidades y el enemigo
`Start()` se ejecuta **una sola vez** cuando presionas **Play**. Aquí creamos al personaje, cargamos su arreglo de `Skill[]`, equipamos su arma y creamos al enemigo.

```csharp
    private void Start()
    {
        Wizard mago = new Wizard("Itachi", 20, 110, 'M', 30, 70, Listelement.fire);
        mago.Skills = new Skill[]
        {
            new Skill("Llamarada Ígnea", 20, 50, SkillType.Damage),
            new Skill("Luz de Curación", 15, 35, SkillType.HealHealth)
        };
        mago.EquipWeapon(new SpellBook("Grimorio de las Sombras", 30, 5));
        jugador = mago;

        enemigo = new Enemy("Drakula Oscuro", 20, 110, 'M');
        enemigo.EquippedWeapon = new Sword("Espada Sombra", 22, 12);

        textoLog.text = $"¡Comienza el combate contra {enemigo.NameChar}!";
        ActualizarUI();
    }
```

- Como `mago.Skills` es un arreglo, el índice **`0`** corresponde a `"Llamarada Ígnea"` y el índice **`1`** a `"Luz de Curación"`.

---

### Trozo 3: `OnClickAtacar()` — Ataque básico al pulsar el botón
Este método es `public` para que el componente **Button** de Unity pueda verlo y llamarlo desde **On Click ()**.

```csharp
    public void OnClickAtacar()
    {
        if (CombateTerminado()) return;

        jugador.Attack();
        int danio = jugador.Attackpower;
        if (jugador.EquippedWeapon != null)
        {
            danio += jugador.EquippedWeapon.BaseDamage;
        }

        enemigo.TakeDamage(danio);
        textoLog.text = $"{jugador.NameChar} ataca y hace {danio} de daño.";

        TurnoEnemigo();
    }
```

1. Verifica si el combate ya terminó (`CombateTerminado()`).
2. Suma el poder base del personaje más el daño de su arma equipada (`EquippedWeapon`).
3. Aplica el daño al enemigo (`TakeDamage`) y actualiza el mensaje en `textoLog`.
4. Llama a `TurnoEnemigo()` para revisar si ganó o si el enemigo responde.

---

### Trozo 4: `OnClickHabilidad(int index)` — Usar habilidad según el número
Recibe un parámetro `int index` que configuraremos directamente desde el botón en Unity (`0` para la primera habilidad, `1` para la segunda).

```csharp
    public void OnClickHabilidad(int index)
    {
        if (CombateTerminado()) return;

        if (jugador.Skills != null && index >= 0 && index < jugador.Skills.Length)
        {
            Skill skill = jugador.Skills[index];
            jugador.UseSkill(index, enemigo);
            textoLog.text = $"{jugador.NameChar} usó {skill.Name}.";

            TurnoEnemigo();
        }
    }
```

- Valida que `index` esté dentro del rango del arreglo `Skills` para evitar errores si se pasa un número inválido.
- Ejecuta `jugador.UseSkill(index, enemigo)` y luego pasa al turno enemigo.

---

### Trozo 5: `TurnoEnemigo()` y `ActualizarUI()` — Respuesta y refresco de textos
Aquí comprobamos si el enemigo cayó; si sigue vivo, contraataca y finalmente actualizamos los textos en pantalla.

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
        textoLog.text += $"\n{enemigo.NameChar} ataca y hace {danio} de daño.";

        if (jugador.LifePoint <= 0)
        {
            textoLog.text = "DERROTA: Has caído en batalla...";
            DesactivarBotones();
        }

        ActualizarUI();
    }

    private void ActualizarUI()
    {
        string infoMana = jugador is Wizard wiz ? $"\nManá: {wiz.Manna}" : "";
        textoJugador.text = $"{jugador.NameChar}\nVida: {jugador.LifePoint}{infoMana}";
        textoEnemigo.text = $"{enemigo.NameChar}\nVida: {enemigo.LifePoint}";
    }

    private void DesactivarBotones()
    {
        if (btnAtacar != null) btnAtacar.interactable = false;
        if (btnHabilidad != null) btnHabilidad.interactable = false;
    }

    private bool CombateTerminado() => jugador.LifePoint <= 0 || enemigo.LifePoint <= 0;
}
```

---

## 5. Conectar todo en el Inspector de Unity

1. **Asignar el script y sus referencias:**
   - Selecciona **`BattleManager`** en la **Hierarchy** y arrástrale `BattleManager.cs` al **Inspector**.
   - Arrastra desde la **Hierarchy** cada objeto a su campo `[SerializeField]`:
     - `TextoJugador` → **Texto Jugador**
     - `TextoEnemigo` → **Texto Enemigo**
     - `TextoLog` → **Texto Log**
     - `BtnAtacar` → **Btn Atacar**
     - `BtnHabilidad` → **Btn Habilidad**
2. **Conectar los eventos `On Click ()` de los botones:**
   - Selecciona **`BtnAtacar`** → componente **Button** → **On Click ()** → **`+`**:
     - Arrastra el objeto **`BattleManager`** (desde la *Hierarchy*).
     - En *No Function* elige **`BattleManager` → `OnClickAtacar ()`**.
   - Selecciona **`BtnHabilidad`** → componente **Button** → **On Click ()** → **`+`**:
     - Arrastra el objeto **`BattleManager`** (desde la *Hierarchy*).
     - En *No Function* elige **`BattleManager` → `OnClickHabilidad (int)`**.
     - En el campo numérico de abajo escribe **`0`** (o **`1`** según la habilidad que quieras probar).
3. Presiona **Play** y prueba ambos botones.

---

## 6. Código completo de referencia (`BattleManager.cs`)

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using Parrex;
using Mappe;
using harryppoter;
using Tetranova;

public class BattleManager : MonoBehaviour
{
    [Header("Referencias de UI")]
    [SerializeField] private TMP_Text textoJugador;
    [SerializeField] private TMP_Text textoEnemigo;
    [SerializeField] private TMP_Text textoLog;
    [SerializeField] private Button btnAtacar;
    [SerializeField] private Button btnHabilidad;

    private Character jugador;
    private Enemy enemigo;

    private void Start()
    {
        Wizard mago = new Wizard("Itachi", 20, 110, 'M', 30, 70, Listelement.fire);
        mago.Skills = new Skill[]
        {
            new Skill("Llamarada Ígnea", 20, 50, SkillType.Damage),
            new Skill("Luz de Curación", 15, 35, SkillType.HealHealth)
        };
        mago.EquipWeapon(new SpellBook("Grimorio de las Sombras", 30, 5));
        jugador = mago;

        enemigo = new Enemy("Drakula Oscuro", 20, 110, 'M');
        enemigo.EquippedWeapon = new Sword("Espada Sombra", 22, 12);

        textoLog.text = $"¡Comienza el combate contra {enemigo.NameChar}!";
        ActualizarUI();
    }

    public void OnClickAtacar()
    {
        if (CombateTerminado()) return;

        jugador.Attack();
        int danio = jugador.Attackpower;
        if (jugador.EquippedWeapon != null)
        {
            danio += jugador.EquippedWeapon.BaseDamage;
        }

        enemigo.TakeDamage(danio);
        textoLog.text = $"{jugador.NameChar} ataca y hace {danio} de daño.";

        TurnoEnemigo();
    }

    public void OnClickHabilidad(int index)
    {
        if (CombateTerminado()) return;

        if (jugador.Skills != null && index >= 0 && index < jugador.Skills.Length)
        {
            Skill skill = jugador.Skills[index];
            jugador.UseSkill(index, enemigo);
            textoLog.text = $"{jugador.NameChar} usó {skill.Name}.";

            TurnoEnemigo();
        }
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
        textoLog.text += $"\n{enemigo.NameChar} ataca y hace {danio} de daño.";

        if (jugador.LifePoint <= 0)
        {
            textoLog.text = "DERROTA: Has caído en batalla...";
            DesactivarBotones();
        }

        ActualizarUI();
    }

    private void ActualizarUI()
    {
        string infoMana = jugador is Wizard wiz ? $"\nManá: {wiz.Manna}" : "";
        textoJugador.text = $"{jugador.NameChar}\nVida: {jugador.LifePoint}{infoMana}";
        textoEnemigo.text = $"{enemigo.NameChar}\nVida: {enemigo.LifePoint}";
    }

    private void DesactivarBotones()
    {
        if (btnAtacar != null) btnAtacar.interactable = false;
        if (btnHabilidad != null) btnHabilidad.interactable = false;
    }

    private bool CombateTerminado() => jugador.LifePoint <= 0 || enemigo.LifePoint <= 0;
}
```
