# Preguntando se llega a Sylvaris (*Sylvaris: Language Quest*)

Proyecto de videojuego desarrollado en **Unreal Engine 5.7** con **Blueprints** y el plugin **PaperZD** para la asignatura **Electiva II** (Ingeniería en Sistemas, Semestre VII — Universidad Cooperativa de Colombia).

## Tipo de juego

**Videojuego serio / educativo de aventura *top-down* 2D** (estilo RPG pixel art).

## Descripción

**Preguntando se llega a Sylvaris** es un juego educativo diseñado para facilitar el aprendizaje del idioma **inglés en niveles A1 a B1** del Marco Común Europeo de Referencia (MCER). En lugar de memorizar reglas de forma tradicional, el jugador aprende explorando un mundo interactivo, conversando con personajes y superando retos lingüísticos progresivos con retroalimentación inmediata.

## ¿Qué se hacía en el juego?

El jugador recorría distintos niveles superando mecánicas pensadas para practicar vocabulario, gramática y comprensión:

- **Exploración y diálogos interactivos:** conversar con NPCs (`NPC1`, `NPC2`, `NPC3`) para avanzar en la historia y recibir pistas en inglés.
- **Recolección por descripción:** buscar y recoger objetos en el mapa siguiendo pistas escritas.
- **Seguimiento de instrucciones:** cumplir objetivos dentro del escenario guiados por texto y audio.
- **Desafíos gramaticales y combate:** enfrentamientos con enemigos (`Enemigo01`) y un jefe (`Boss`) mediados por preguntas y respuestas.
- **Evaluación final y cuestionarios:** pantallas de diálogo y evaluación en el Nivel 4 para comprobar el aprendizaje.
- **Ambientación sonora por nivel:** música de fondo, diálogos en audio y efectos de sonido (clic, acierto, error, recolección, etc.).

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

## Estructura del proyecto

- **`actividad01.uproject`** — Archivo principal del proyecto.
- **`Config/`** — Configuración del motor, entradas, mapa inicial (`NIvel01`), GameMode (`GMTD`) y GameInstance (`GameiInstace`).
- **`Content/Niveles/`** — 4 niveles (`NIvel01.umap`, `Nivel2.umap`, `Nivel3.umap`, `Nivel4.umap`).
- **`Content/BP/`** — Blueprints principales (GameMode, GameInstance, personajes, *input mappings* y secuencias de animación).
- **`Content/Dialogo/`** — Widgets y sistemas de diálogo, avisos y cuestionarios por nivel.
- **`Content/Mundo/`** — *TileSets* y mapas base (`mapa1` a `mapa4`).
- **`Content/NPC/`** — Personajes no jugables (`NPC1`–`NPC3`), enemigo (`Enemigo01`) y jefe (`Boss`).
- **`Content/Objetos/`** — Objetos interactivos y escenario (casas, cajas, coleccionables).
- **`Content/Personajes/`** — Sprites y animaciones de los personajes.
- **`Content/Musica/`** — Música de fondo por nivel, diálogos grabados y efectos de sonido.
- **`capturas/`** — Capturas reales del juego en ejecución.

## Cómo abrir el proyecto

1. Clona este repositorio:
   ```bash
   git clone https://github.com/Juan-Camilo-Murillo-Moncaleano/Juego.git
   ```
2. Instala **Unreal Engine 5.7** y habilita el plugin **PaperZD**.
3. Abre `actividad01.uproject`. Unreal regenerará automáticamente las carpetas ignoradas (`Intermediate/`, `Saved/` y `DerivedDataCache/`).

## Nota

Las carpetas temporales generadas por Unreal (`Binaries/`, `DerivedDataCache/`, `Intermediate/` y `Saved/`) se excluyen mediante `.gitignore`.
