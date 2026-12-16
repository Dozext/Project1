# Clases POO con Unity — Mini RPG por turnos

Proyecto de aprendizaje de **Programación Orientada a Objetos (POO) en C#** aplicada a **Unity**. A lo largo de las clases construimos, paso a paso, un pequeño combate RPG por turnos (un Mago contra un Enemigo) usando clases, herencia, encapsulamiento y polimorfismo.

Este README es el **índice principal**: aquí ves cómo está organizado el repositorio y en qué orden seguir las clases. Cada clase tiene su propia guía (`README_ClaseN.md`) en esta misma carpeta, así puedes ir viendo **poco a poco cómo avanza el proyecto**.

---

## Ruta de clases

| Clase | Tema | Qué se construye | Guía |
| :---: | :--- | :--- | :---: |
| **1** | Introducción a Unity | Jerarquía, Canvas (UI), botones y primer `BattleManager` conectado a las clases de C# | [Abrir Clase 1](README_Clase1.md) |
| **2** | Sprites y UI avanzada | Fondo y personajes 2D, estadísticas divididas en paneles y submenú con los 3 tipos de habilidad | [Abrir Clase 2](README_Clase2.md) |
| **3** | Mundo estilo Pokémon | Mapa con Tilemaps, movimiento por casillas, encuentros con enemigos y transición a la escena de combate | [Abrir Clase 3](README_Clase3.md) |

> Sigue las clases **en orden**: cada una parte del resultado de la anterior.

---

## Estructura del repositorio

```text
Clases-POO-Unity/
├── README.md                  ← Estás aquí (índice principal)
├── README_Clase1.md           ← Clase 1: Unity básico, Canvas y BattleManager
├── README_Clase2.md           ← Clase 2: Sprites, paneles y submenú de habilidades
├── README_Clase3.md           ← Clase 3: Mundo estilo Pokémon y transición al combate
├── Docs/                      ← Imágenes usadas en las guías (prototipos de UI)
├── Assets/
│   ├── Scenes/
│   │   ├── Mundo.unity        ← Escena del mapa estilo Pokémon (Clase 3)
│   │   └── Combate.unity      ← Escena del combate por turnos (Clases 1 y 2)
│   ├── Scripts/
│   │   ├── BattleManager.cs   ← Conecta la UI del combate con las clases POO
│   │   ├── Mundo/             ← Movimiento por casillas, encuentros y transición (Clase 3)
│   │   └── Clases/            ← Modelo del juego en C# puro (namespace RPG)
│   │       ├── Character.cs   ← Clase base abstracta de los personajes
│   │       ├── Wizard.cs      ← Mago (hereda de Character, usa maná y elemento)
│   │       ├── Warrior.cs     ← Guerrero (hereda de Character)
│   │       ├── Enemy.cs       ← Enemigo (hereda de Character)
│   │       ├── Weapon.cs      ← Clase base abstracta de las armas
│   │       ├── Sword.cs, Axe.cs, SpellBook.cs ← Tipos de arma
│   │       ├── Skill.cs       ← Habilidades
│   │       └── SkillType.cs   ← Enum: Damage, HealHealth, RestoreMana
│   └── Sprites/               ← Fondo y personajes 2D
├── Packages/                  ← Paquetes de Unity
└── ProjectSettings/           ← Configuración del proyecto Unity
```

---

## Cómo abrir el proyecto

1. Instala **Git LFS** una sola vez en tu equipo (las imágenes se guardan con LFS):
   ```bash
   git lfs install
   ```
2. Clona el repositorio:
   ```bash
   git clone https://github.com/MaikEpz/Clases-POO-Unity.git
   ```
   Si ya lo habías clonado y las imágenes aparecen "dañadas", ejecuta `git lfs pull`.
3. Ábrelo desde **Unity Hub** → **Add** → selecciona la carpeta del proyecto.
4. Abre `Assets/Scenes/Mundo.unity` (o `Combate.unity` para ir directo a la batalla) y presiona **Play**.

---

## Cómo agregar una nueva clase

1. Crea `README_ClaseN.md` en esta misma carpeta (las imágenes que necesite van en `Docs/`).
2. Al inicio de la guía agrega la navegación: `[⬅ Clase anterior](README_ClaseX.md) | [Volver al índice](README.md)`.
3. Añade una fila a la tabla **Ruta de clases** de este README.
