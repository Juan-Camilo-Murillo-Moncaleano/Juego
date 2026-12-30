# Sylvaris: Language Quest (`actividad01`)

Videojuego educativo 2D *top-down* desarrollado en **Unreal Engine 5.7** con Blueprints y el plugin **PaperZD**.

> Proyecto desarrollado para la asignatura **Electiva II** (Ingeniería en Sistemas, Semestre VII — Universidad Cooperativa de Colombia).

## Capturas

| Nivel 1 | Nivel 2 |
| :---: | :---: |
| ![Nivel 1](capturas/captura_nivel_1.png) | ![Nivel 2](capturas/captura_nivel_2.png) |

## Tecnologías y requisitos

- **Motor:** Unreal Engine 5.7
- **Lógica:** Blueprints (sin código C++)
- **Plugins habilitados:**
  - `PaperZD` (requerido desde Fab / Marketplace de Epic Games)
  - `ModelingToolsEditorMode` (solo editor)

## Contenido del proyecto

- **`actividad01.uproject`** — Archivo principal del proyecto.
- **`Config/`** — Configuración del motor, entradas, mapa inicial (`NIvel01`), GameMode (`GMTD`) y GameInstance (`GameiInstace`).
- **`Content/Niveles/`** — 4 niveles jugables:
  - `NIvel01.umap` (mapa por defecto)
  - `Nivel2.umap`
  - `Nivel3.umap`
  - `Nivel4.umap`
- **`Content/BP/`** — Blueprints principales (GameMode, GameInstance, personajes, input mappings y secuencias de animación).
- **`Content/Dialogo/`** — Widgets y sistemas de diálogo, avisos y cuestionarios de evaluación por nivel.
- **`Content/Mundo/`** — TileSets y mapas base (`mapa1` a `mapa4`).
- **`Content/NPC/`** — Personajes no jugables (`NPC1`, `NPC2`, `NPC3`), enemigo (`Enemigo01`) y jefe (`Boss`).
- **`Content/Objetos/`** — Objetos interactivos y escenario (casas, cajas, coleccionables).
- **`Content/Personajes/`** — Sprites y animaciones de los personajes.
- **`Content/Musica/`** — Música de fondo por nivel, diálogos grabados y efectos de sonido.

## Cómo abrir el proyecto

1. Clona este repositorio:
   ```bash
   git clone https://github.com/Juan-Camilo-Murillo-Moncaleano/Juego.git
   ```
2. Instala **Unreal Engine 5.7** y habilita el plugin **PaperZD**.
3. Haz doble clic en `actividad01.uproject`. Unreal regenerará automáticamente las carpetas ignoradas (`Intermediate/`, `Saved/` y `DerivedDataCache/`).

## Nota

Se excluyen del repositorio las carpetas generadas automáticamente (`Binaries/`, `DerivedDataCache/`, `Intermediate/` y `Saved/`) mediante `.gitignore`.
