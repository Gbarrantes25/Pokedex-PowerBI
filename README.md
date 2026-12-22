# 📊 Pokédex Dashboard

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-0078D4?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-2.0-blue.svg)]()

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Características Principales](#-características-principales)
- [Contenido del Proyecto](#-contenido-del-proyecto)
- [Herramientas y Tecnologías](#️-herramientas-y-tecnologías-utilizadas)
- [Configuración del Entorno](#️-configuración-del-entorno)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Medidas DAX Implementadas](#-medidas-dax-implementadas)
- [Vistas Previas](#️-vistas-previas-del-proyecto)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 📃 Descripción General

Dashboard interactivo de **Pokédex** desarrollado en Power BI, diseñado para explorar y analizar estadísticas base e información detallada de Pokémon, incluyendo todas sus formas y Megaevoluciones. Este proyecto transforma datos de la franquicia Pokémon en una experiencia visual interactiva mediante:

- 📊 **Vista Analítica Única:** Pokédex con vista general detallada por Pokémon y forma.
- ⚡ **Megaevoluciones:** Incluye todas las formas Mega-Evolution disponibles con indicadores visuales dinámicos (Mega Key Stone).
- 🎨 **Diseño Temático:** Interfaz inspirada en la Pokédex oficial con fondo personalizado (SVG) y colores de fondo/texto dinámicos según la región.
- 📈 **Estadísticas Base:** Análisis de los 6 stats principales (HP, ATK, DEF, SP ATK, SP DEF, SPD) y su total.
- 🖱️ **Interactividad Avanzada:** Segmentación por región, tipo y búsqueda por nombre/ID, con imágenes condicionales cargadas desde URLs externas.

---

## ✨ Características Principales

### 🔄 Transformaciones en Power Query
- Procesos de limpieza y modelado de datos para optimizar el rendimiento.
- Unificación de fuentes de datos CSV en un modelo relacional coherente.

### 📐 Modelo de Datos
- **Tablas de Dimensión:** `DimPokemon`, `DimEvolution`, `DimTypePokemon`, `DimRegion`, `DimPokemonForm`.
- **Tabla de Hechos:** `FactPokemon` (o `PokemonForms`) con información estadística y de relación.
- Relaciones optimizadas (incluyendo relaciones inactivas para tipos secundarios) para análisis multidimensional.

### 🎨 Diseño Interactivo
- Fondo de lienzo personalizado mediante archivo SVG (`Dashboard (box 3 degradado gris negro Pokemon v2).svg`).
- Segmentación de datos dinámica y filtros contextuales.
- Visualización de imágenes condicionales (Pokémon, Tipos, Evoluciones y Piedras Mega) mediante medidas DAX que devuelven URLs.

---

## 📊 Contenido del Proyecto

| Página | Descripción | Contenido Principal |
|--------|-------------|---------------------|
| **Pokédex** | Vista general y detallada | Estadísticas base, tipos, región, habilidades, descripción, cadena de evolución y formas alternativas (incluyendo Megaevoluciones). |

---

## 🛠️ Herramientas y Tecnologías Utilizadas

### Software Requerido
- **Power BI Desktop** (versión más reciente)
- Conexión a Internet (requerida para la carga de imágenes externas vía URL en los visuales)

### Fuente de Datos
- 📄 Archivos CSV en la carpeta `Data Source/`:
  - `PokemonForms.csv` (Tabla Principal)
  - `DimPokemon.csv`
  - `DimEvolution.csv`
  - `DimTypePokemon.csv`
  - `DimRegion.csv`
  - `DimPokemonForm.csv`

### Lenguajes y Tecnologías
- **DAX** - Cálculo de medidas, lógica condicional avanzada y generación dinámica de URLs para imágenes.
- **Power Query (Lenguaje M)** - Transformación, limpieza y estructuración de los datos CSV.

---

## ⚙️ Configuración del Entorno

### Prerequisitos
1. Descargar e instalar [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Asegurar una conexión a internet activa para permitir la carga de imágenes desde repositorios externos (GitHub/Wikidex).

### Paso 1: Obtener el Proyecto
1. Clonar o descargar el repositorio completo.
2. Ubicar el archivo `Pokedex v2.pbix` (o `Pokedex v2.pbip` si se prefiere el formato de proyecto de Power BI).

### Paso 2: Cargar y Actualizar Datos
1. Abrir el archivo en Power BI Desktop.
2. Navegar a la pestaña **Inicio** en la cinta de opciones.
3. Hacer clic en el botón **Actualizar** (Refresh) para cargar los datos desde los archivos CSV configurados en la carpeta `Data Source`.
4. Si las rutas de los archivos cambian, ir a **Transformar datos** > **Configuración de origen de datos** y actualizar las rutas locales.

---

## 📂 Estructura del Repositorio

```text
.
├── Data Source/                                              # Contiene los archivos fuente en formato .csv
├── Mega-Evolution/                                           # Contiene imágenes de referencia de las megavoluciones
├── Images/                                                   # Recursos visuales e iconos (ej. transparent.png, selectvalueslicer.png)
├── Dashboard (box 3 degradado gris negro Pokemon v2).svg     # Archivo de fondo personalizado para el lienzo del reporte
├── Pokedex v2.Report/                                        # Componentes del reporte (formato .pbip)
├── Pokedex v2.SemanticModel/                                 # Modelo semántico del proyecto
├── Pokedex v2.pbip                                           # Proyecto Power BI (formato nuevo)
├── Pokedex v2.pbix                                           # Archivo ejecutable de Power BI
├── .gitignore                                                # Archivo de configuración Git
└── README.md                                                 # Este archivo de documentación
```

## 🧮 Medidas DAX Implementadas
El proyecto utiliza medidas DAX avanzadas para manejar contextos únicos, calcular estadísticas y devolver URLs de imágenes dinámicas.

#### 🔍 Filtros y Contexto
<details>
<summary>Ver medidas de filtro y contexto</summary>

_FilterSlicerForm 

```dax
=COUNT(FactPokemon[IdForm])
```

_FilterTableDetails

```dax
VAR IsUniqueContext = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR EvolutionCount = DISTINCTCOUNT(FactPokemon[IdEvolution])
RETURN IF(IsUniqueContext, EvolutionCount, 0)
```

</details>

#### 📊 Estadísticas Base (Stats)
<details>
<summary>Ver medidas de estadísticas</summary>

_HP

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Hp]), 0)
RETURN result
```

_ATK

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Atk]), 0)
RETURN result
```

_DEF

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Def]), 0)
RETURN result
```

_SP ATK

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Sp Atk]), 0)
RETURN result
```

_SP DEF

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Sp Def]), 0)
RETURN result
```

_SPD

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, FactPokemon[Spd]), 0)
RETURN result
```

_TOTALSTATS

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR total = AVERAGEX(FactPokemon, [_HP] + [_ATK] + [_DEF] + [_SP ATK] + [_SP DEF] + [_SPD])
VAR result = IF(IsContextUnique, total, 0)
RETURN result
```

_SIZE

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, RELATED(DimPokemonForm[Size (cm)])), "?")
RETURN result
```

_WEIGHT

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = IF(IsContextUnique, AVERAGEX(FactPokemon, RELATED(DimPokemonForm[Weight (kg)])), "?")
RETURN result
```

</details>

#### 🖼️ Imágenes Dinámicas (URLs)
<details>
<summary>Ver medidas de imágenes</summary>

_ImgPokemonMain

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR img = "https://images.wikidexcdn.net/mwuploads/wikidex/6/6a/latest/20230115164405/Pok%C3%A9_Ball_EP.png"
VAR UrlImgPokemon = MAXX(FactPokemon, RELATED(DimPokemonForm[Url_ImgPokemonForm]))
VAR result = IF(IsContextUnique, UrlImgPokemon, img)
RETURN result
```

_ImgType1

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR ImgTransparent = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Images/transparent.png"
VAR UrlImgType = MAXX(FactPokemon, RELATED(DimTypePokemon[Url_IgType]))
VAR result = IF(IsContextUnique, UrlImgType, ImgTransparent)
RETURN result
```

_ImgType2

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR ImgTransparent = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Images/transparent.png"
VAR UrlType2 = CALCULATE(SELECTEDVALUE(DimTypePokemon[Url_IgType]), USERELATIONSHIP(FactPokemon[IdType2], DimTypePokemon[IdType]), CROSSFILTER(FactPokemon[IdType2], DimTypePokemon[IdType], BOTH))
VAR result = SWITCH(TRUE(),
    IsContextUnique && NOT(ISBLANK(UrlType2)), UrlType2,
    IsContextUnique && ISBLANK(UrlType2), ImgTransparent,
    NOT(IsContextUnique), ImgTransparent
)
RETURN result
```

_ImgEvolution

```dax
VAR Context1 = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR Context2 = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon]) && HASONEVALUE(DimEvolution[IdEvolution])
VAR ImgEmpty = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Images/selectvalueslicer.png"
VAR ImgNoEvolution = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Images/hasnoevolution.png"
VAR UrlImg = MAXX(TOPN(1, FactPokemon, FactPokemon[IdEvolution], ASC), RELATED(DimEvolution[Url_ImgEvolution]))
VAR result = SWITCH(TRUE(),
    Context1, IF(ISBLANK(UrlImg), ImgNoEvolution, UrlImg),
    Context2, IF(ISBLANK(UrlImg), ImgNoEvolution, UrlImg),
    NOT(Context1), ImgEmpty
)
RETURN result
```

_ImgkeyStoneMain

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR ImgTransparent = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Images/transparent.png"
VAR MegaKeyStone = "https://raw.githubusercontent.com/Gbarrantes25/Pokedex-PowerBI/refs/heads/main/Mega-Evolution/Piedra_activadora_serie_Pok%C3%A9mon.png"
VAR FormPokemon = MAXX(FactPokemon, RELATED(DimPokemonForm[FormPokemon]))
VAR result = IF(IsContextUnique && CONTAINSSTRING(FormPokemon, "- Mega"), MegaKeyStone, ImgTransparent)
RETURN result
```

</details>

##### 🎨 Interactividad Visual y Texto Dinámico
<details>
<summary>Ver medidas de interactividad visual</summary>

_regiontext

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR regionValue = MAXX(FactPokemon, RELATED(DimRegion[Region]))
RETURN IF(IsContextUnique, regionValue, "?")
```

_backgroundcolorregion

```dax
VAR kantobackground = "#FDE7ED"
VAR johtobackground = "#FDF6B9"
VAR hoennbackground = "#DAFDBA"
VAR sinnohbackground = "#E6F3FF"
VAR unovabackground = "#F2F2F2"
VAR kalosbackground = "#FCBAE3"
VAR alolabackground = "#FFC8B8"
VAR galarbackground = "#EBD7FC"
VAR hisuibackground = "#EBDECC"
VAR paldeabackground = "#BFC2F8"
VAR nobackground = "#ffffff00"
VAR result = SWITCH(TRUE(),
    [_regiontext] = "Kanto", kantobackground,
    [_regiontext] = "Johto", johtobackground,
    [_regiontext] = "Hoenn", hoennbackground,
    [_regiontext] = "Sinnoh", sinnohbackground,
    [_regiontext] = "Unova", unovabackground,
    [_regiontext] = "Kalos", kalosbackground,
    [_regiontext] = "Alola", alolabackground,
    [_regiontext] = "Galar", galarbackground,
    [_regiontext] = "Hisui", hisuibackground,
    [_regiontext] = "Paldea", paldeabackground,
    ISBLANK([_regiontext]), nobackground
)
RETURN result
```

_fontcolorregion

```dax
VAR kantocolorfont = "#ED124C"
VAR johtocolorfont = "#CC9300"
VAR hoenncolorfont = "#397204"
VAR sinnohcolorfont = "#0070D1"
VAR unovacolorfont = "#696969"
VAR kaloscolorfont = "#CA077C"
VAR alolacolorfont = "#FB4604"
VAR galarcolorfont = "#6D2FD0"
VAR hisuicolorfont = "#76582E"
VAR paldeacolorfont = "#141FBD"
VAR transparentfont = "#ffffff00"
VAR result = SWITCH(TRUE(),
    [_regiontext] = "Kanto", kantocolorfont,
    [_regiontext] = "Johto", johtocolorfont,
    [_regiontext] = "Hoenn", hoenncolorfont,
    [_regiontext] = "Sinnoh", sinnohcolorfont,
    [_regiontext] = "Unova", unovacolorfont,
    [_regiontext] = "Kalos", kaloscolorfont,
    [_regiontext] = "Alola", alolacolorfont,
    [_regiontext] = "Galar", galarcolorfont,
    [_regiontext] = "Hisui", hisuicolorfont,
    [_regiontext] = "Paldea", paldeacolorfont,
    ISBLANK([_regiontext]), transparentfont
)
RETURN result
```

_statstitle

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR result = "Stats base" & IF(IsContextUnique, " (" & [_TOTALSTATS] & ")", "")
RETURN result
```

_evolutiontitle

```dax
VAR IsContextUnique = HASONEVALUE(DimPokemon[IdSearch]) && HASONEVALUE(DimPokemonForm[FormPokemon])
VAR NameEvo = MINX(FactPokemon, RELATED(DimEvolution[NameEvo]))
RETURN IF(IsContextUnique && NOT(ISBLANK(NameEvo)) && LEFT(NameEvo, 5) = "Mega-", "Mega Evolution", "Evolution")
```

</details>

## 🖼️ Vistas Previas del Proyecto
<details>
<summary>📸 Ver Capturas de Pantalla</summary>

El repositorio incluye una carpeta Images con los recursos visuales utilizados en el dashboard. Para ver el diseño completo en acción, se recomienda abrir el archivo .pbix en Power BI Desktop, donde se aprecia el fondo SVG personalizado, las tarjetas de estadísticas y la cadena de evolución interactiva.
![Mega-Lucario-Z](image.png)
![Mega-Garchomp-Z](image-1.png)
</details>

<details>
<summary>🎥 Ver Video Demostrativo</summary>

   
   Ver en YouTube: https://youtu.be/4yHYE3eo5Uw?si=i_gpa0R2jH8cYpfy
</details>

## 👤 Autor
Giancarlo Barrantes Llanos

Business Intelligence Developer | Data Analyst

<a href="https://www.linkedin.com/in/gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/e0d69586-c6f9-4f66-9a3d-bc8dfa146463" /></a>
<a href="https://www.instagram.com/gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/68773029-5e0f-49da-92e9-fb93a223dd09" />
</a>
<a href="https://www.tiktok.com/@gbarrantes25"><img width="65" height="20" alt="image" src="https://github.com/user-attachments/assets/349c87c0-1f3a-4368-8517-64a6012565c0" /></a>
<a href="https://www.youtube.com/@gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/d9e2cb69-29ec-47fc-93ae-30896a7b533d" />
</a>

## 📝 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo <a href="https://mit-license.org/">LICENSE</a> para más detalles.

## ⭐ Agradecimientos
Si este proyecto te resultó útil, considera darle una ⭐ en GitHub y compartirlo con otros profesionales de Business Intelligence.

<div align="center">
   Hecho por <a href="https://gbarrantes25.github.io/">Giancarlo Barrantes Llanos</a>
</div>