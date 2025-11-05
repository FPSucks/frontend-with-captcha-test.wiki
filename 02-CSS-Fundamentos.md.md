# 🎨 02 - CSS Fundamentos

## 📚 Tabla de Contenidos

1. [¿Qué es CSS?](#qué-es-css)
2. [Tres Formas de Usar CSS](#tres-formas-de-usar-css)
3. [Selectores CSS](#selectores-css)
4. [El Box Model](#el-box-model)
5. [Colores y Unidades](#colores-y-unidades)
6. [Tipografía y Texto](#tipografía-y-texto)
7. [Display y Posicionamiento](#display-y-posicionamiento)
8. [Flexbox Básico](#flexbox-básico)
9. [Grid Básico](#grid-básico)
10. [Análisis del styles.css del Proyecto](#análisis-del-proyecto)
11. [Ejercicios Prácticos](#ejercicios-prácticos)

---

## 🤔 ¿Qué es CSS?

**CSS** significa **C**ascading **S**tyle **S**heets (Hojas de Estilo en Cascada).

### 🎨 Analogía Simple

Si HTML es la **estructura de una casa**, CSS es la **decoración**:
- HTML dice "aquí hay una pared, aquí una puerta"
- CSS dice "la pared es azul, la puerta es de madera, mide 2 metros"

### 💡 Recuerda
> CSS **no cambia el contenido**, solo cambia **cómo se ve** el contenido.

---

## 📝 Tres Formas de Usar CSS

### 1️⃣ CSS Externo (⭐ Recomendado)

Crear un archivo `.css` separado y enlazarlo en el HTML:

```html
<!-- En el <head> del HTML -->
<link rel="stylesheet" href="styles.css">
```

```css
/* En styles.css */
h1 {
    color: blue;
}
```

**✅ Ventajas:**
- Organizado y limpio
- Reutilizable en múltiples páginas
- Más fácil de mantener

---

### 2️⃣ CSS Interno

Dentro del `<head>` del HTML:

```html
<head>
    <style>
        h1 {
            color: blue;
        }
    </style>
</head>
```

**Cuándo usarlo:** Solo para estilos específicos de una página.

---

### 3️⃣ CSS Inline (❌ Evitar)

Directamente en el elemento:

```html
<h1 style="color: blue;">Título</h1>
```

**❌ Desventajas:**
- Difícil de mantener
- No es reutilizable
- Mezcla HTML con estilos

### ⚠️ Error Común
No uses CSS inline salvo casos muy específicos (ej: estilos generados dinámicamente con JavaScript).

---

## 🎯 Selectores CSS

Los **selectores** indican **a qué elemento** aplicar estilos.

### 1️⃣ Selector de Elemento

Selecciona **todos** los elementos de ese tipo:

```css
/* Todos los párrafos serán rojos */
p {
    color: red;
}

/* Todos los h1 serán grandes */
h1 {
    font-size: 48px;
}
```

---

### 2️⃣ Selector de Clase (.)

Selecciona elementos con esa **clase** (reutilizable):

```css
/* Todos los elementos con class="btn" */
.btn {
    background-color: blue;
    color: white;
}
```

```html
<button class="btn">Click aquí</button>
<a class="btn">Enlace con estilo de botón</a>
```

### 💡 Recuerda
> Las clases son **reutilizables**. Puedes usar la misma clase en muchos elementos.

---

### 3️⃣ Selector de ID (#)

Selecciona el elemento con ese **ID único**:

```css
/* Solo el elemento con id="header" */
#header {
    background-color: navy;
}
```

```html
<div id="header">Encabezado</div>
```

### ⚠️ Importante
> Un ID debe ser **único** en toda la página. No puedes tener dos elementos con el mismo ID.

---

### 4️⃣ Selector Universal (*)

Selecciona **todos** los elementos:

```css
/* Reiniciar márgenes y padding de TODO */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

### 5️⃣ Selectores Combinados

```css
/* Elementos con AMBAS clases */
.btn.primary {
    background-color: blue;
}

/* Párrafos DENTRO de divs */
div p {
    color: gray;
}

/* Párrafos que son HIJOS DIRECTOS de divs */
div > p {
    font-weight: bold;
}

/* Elemento que viene INMEDIATAMENTE después */
h1 + p {
    margin-top: 0;
}
```

---

### 6️⃣ Pseudo-clases

Estilos según el **estado** del elemento:

```css
/* Cuando el mouse está sobre el botón */
button:hover {
    background-color: darkblue;
}

/* Cuando el input tiene foco (está seleccionado) */
input:focus {
    border-color: blue;
}

/* El primer hijo */
li:first-child {
    font-weight: bold;
}

/* El último hijo */
li:last-child {
    border-bottom: none;
}
```

---

### 📊 Tabla de Especificidad

CSS sigue el principio de **cascada**: si hay conflicto, gana el más **específico**.

| Selector | Especificidad | Ejemplo |
|----------|---------------|---------|
| Inline style | 1000 | `<p style="...">` |
| ID | 100 | `#header` |
| Clase / Pseudo-clase | 10 | `.btn`, `:hover` |
| Elemento | 1 | `p`, `div` |

```css
/* ¿De qué color será el texto? */
p { color: red; }           /* Especificidad: 1 */
.text { color: blue; }      /* Especificidad: 10 */
#main { color: green; }     /* Especificidad: 100 */

/* Respuesta: Verde (ID gana) */
```

---

## 📦 El Box Model

Todos los elementos HTML son **cajas**. El Box Model define cómo se calcula el tamaño de estas cajas.

### 📐 Diagrama del Box Model

```
┌─────────────────────────────────────────┐
│           MARGIN (exterior)              │
│  ┌────────────────────────────────────┐ │
│  │        BORDER (borde)               │ │
│  │  ┌──────────────────────────────┐  │ │
│  │  │    PADDING (relleno interno)  │  │ │
│  │  │  ┌────────────────────────┐  │  │ │
│  │  │  │     CONTENT            │  │  │ │
│  │  │  │   (contenido real)     │  │  │ │
│  │  │  └────────────────────────┘  │  │ │
│  │  └──────────────────────────────┘  │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### 🔧 Propiedades del Box Model

```css
.caja {
    /* CONTENT (contenido) */
    width: 300px;
    height: 200px;
    
    /* PADDING (espacio interno) */
    padding: 20px;              /* Todos los lados */
    padding-top: 10px;          /* Solo arriba */
    padding-right: 15px;        /* Solo derecha */
    padding-bottom: 10px;       /* Solo abajo */
    padding-left: 15px;         /* Solo izquierda */
    padding: 10px 20px;         /* Vertical | Horizontal */
    padding: 10px 20px 15px 25px; /* Arriba | Derecha | Abajo | Izquierda */
    
    /* BORDER (borde) */
    border: 2px solid black;
    border-radius: 8px;         /* Esquinas redondeadas */
    
    /* MARGIN (espacio externo) */
    margin: 20px;               /* Todos los lados */
    margin-top: 30px;           /* Solo arriba */
    margin: 0 auto;             /* Centrar horizontalmente */
}
```

### 💡 Mnemotecnia: Orden en "Reloj"
> **Arriba → Derecha → Abajo → Izquierda** (sentido horario)
> `padding: 10px 20px 30px 40px;`

---

### 📏 box-sizing

Por defecto, `width` **no incluye** padding ni border:

```css
/* Problema: ¿Cuál es el ancho real? */
.caja {
    width: 300px;
    padding: 20px;    /* +40px (20 cada lado) */
    border: 5px;      /* +10px (5 cada lado) */
}
/* Ancho total = 350px (¡no 300px!) */
```

**Solución: box-sizing: border-box**

```css
* {
    box-sizing: border-box;
}

.caja {
    width: 300px;
    padding: 20px;
    border: 5px;
}
/* Ancho total = 300px (padding y border incluidos) */
```

### 💡 Recuerda
> **Siempre** usa `box-sizing: border-box` en tu CSS. ¡Es un salvavidas!

---

## 🎨 Colores y Unidades

### 🌈 Formas de Definir Colores

```css
/* 1. Nombre del color (limitado) */
color: red;
color: blue;
color: hotpink;

/* 2. Hexadecimal (más común) */
color: #FF0000;        /* Rojo */
color: #00FF00;        /* Verde */
color: #0000FF;        /* Azul */
color: #333;           /* Gris oscuro (shorthand de #333333) */

/* 3. RGB (Red, Green, Blue) */
color: rgb(255, 0, 0);   /* Rojo */

/* 4. RGBA (con transparencia) */
color: rgba(255, 0, 0, 0.5);  /* Rojo semi-transparente */
/*      Rojo  Verde Azul Alpha (0=invisible, 1=opaco) */

/* 5. HSL (Hue, Saturation, Lightness) */
color: hsl(0, 100%, 50%);     /* Rojo */
```

### 💡 Tip para Recordar RGB
> **R**ojo, **G**reen (verde en inglés), **B**lue (azul)
> Valores de 0 a 255

---

### 📏 Unidades de Medida

```css
/* ABSOLUTAS (fijas) */
width: 300px;          /* Píxeles (más común) */
width: 2cm;            /* Centímetros (raro en web) */

/* RELATIVAS (se adaptan) */
width: 50%;            /* 50% del elemento padre */
font-size: 2em;        /* 2 veces el tamaño del padre */
font-size: 1.5rem;     /* 1.5 veces el tamaño del root (<html>) */
width: 50vw;           /* 50% del ancho del viewport (ventana) */
height: 100vh;         /* 100% del alto del viewport */
```

**¿Cuándo usar qué?**
- **px**: Para valores fijos (bordes, sombras)
- **%**: Para anchos responsivos
- **rem**: Para tamaños de texto (mejor que em)
- **vh/vw**: Para secciones a pantalla completa

---

## ✍️ Tipografía y Texto

### 🔤 Propiedades de Fuente

```css
.texto {
    /* Familia de fuente */
    font-family: "Arial", "Helvetica", sans-serif;
    
    /* Tamaño */
    font-size: 16px;
    
    /* Peso (grosor) */
    font-weight: normal;     /* 400 */
    font-weight: bold;       /* 700 */
    font-weight: 600;        /* Número del 100 al 900 */
    
    /* Estilo */
    font-style: italic;
    font-style: normal;
    
    /* Color */
    color: #333;
    
    /* Alineación */
    text-align: left;
    text-align: center;
    text-align: right;
    text-align: justify;
    
    /* Decoración */
    text-decoration: underline;
    text-decoration: line-through;
    text-decoration: none;    /* Quitar subrayado de enlaces */
    
    /* Transformación */
    text-transform: uppercase;  /* MAYÚSCULAS */
    text-transform: lowercase;  /* minúsculas */
    text-transform: capitalize; /* Primera Letra Mayúscula */
    
    /* Espaciado entre letras */
    letter-spacing: 2px;
    
    /* Espaciado entre líneas */
    line-height: 1.5;    /* 1.5 veces el tamaño del texto */
}
```

---

### 🌐 Fuentes de Google Fonts

```html
<!-- En el <head> del HTML -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
```

```css
/* En tu CSS */
body {
    font-family: 'Montserrat', sans-serif;
}
```

**Proyecto usa:** `Montserrat` con pesos de 100 a 900.

---

## 📐 Display y Posicionamiento

### 🎯 Display

La propiedad **display** controla cómo se comporta un elemento:

```css
/* BLOCK: Ocupa todo el ancho, va en línea nueva */
div { display: block; }

/* INLINE: Solo ocupa lo necesario, en la misma línea */
span { display: inline; }

/* INLINE-BLOCK: Mezcla de ambos */
.btn { display: inline-block; }

/* FLEX: Para layouts flexibles (¡muy útil!) */
.container { display: flex; }

/* GRID: Para layouts en cuadrícula */
.grid { display: grid; }

/* NONE: Oculta el elemento (desaparece) */
.hidden { display: none; }
```

**Analogía:**
- **block** = Cada elemento es una fila completa
- **inline** = Los elementos son palabras en un párrafo
- **inline-block** = Cajas que pueden estar lado a lado

---

### 📍 Position

```css
/* STATIC: Posición normal (default) */
.normal { position: static; }

/* RELATIVE: Relativo a su posición original */
.moved {
    position: relative;
    top: 10px;      /* Se mueve 10px hacia abajo */
    left: 20px;     /* Se mueve 20px hacia la derecha */
}

/* ABSOLUTE: Relativo al padre con position */
.popup {
    position: absolute;
    top: 0;
    right: 0;
}

/* FIXED: Fijo en la ventana (no se mueve al hacer scroll) */
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
}

/* STICKY: Mezcla de relative y fixed */
.header {
    position: sticky;
    top: 0;
}
```

---

## 🧩 Flexbox Básico

**Flexbox** es perfecto para alinear elementos en **una dirección** (fila o columna).

### 🎯 Conceptos Básicos

```css
.container {
    display: flex;
    
    /* Dirección */
    flex-direction: row;         /* Horizontal (default) */
    flex-direction: column;      /* Vertical */
    
    /* Alineación horizontal (main axis) */
    justify-content: flex-start;  /* Inicio (default) */
    justify-content: center;      /* Centro */
    justify-content: flex-end;    /* Final */
    justify-content: space-between; /* Espaciado entre elementos */
    justify-content: space-around;  /* Espaciado alrededor */
    
    /* Alineación vertical (cross axis) */
    align-items: stretch;        /* Estirar (default) */
    align-items: flex-start;     /* Arriba */
    align-items: center;         /* Centro */
    align-items: flex-end;       /* Abajo */
    
    /* Permitir saltos de línea */
    flex-wrap: nowrap;           /* No (default) */
    flex-wrap: wrap;             /* Sí */
    
    /* Espacio entre elementos */
    gap: 20px;                   /* Espacio de 20px entre items */
}
```

### 📊 Diagrama Visual

```
┌─────────────────────────────────────┐
│ justify-content: center             │
│                                     │
│      ┌───┐  ┌───┐  ┌───┐          │
│      │ 1 │  │ 2 │  │ 3 │          │
│      └───┘  └───┘  └───┘          │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ justify-content: space-between      │
│                                     │
│ ┌───┐          ┌───┐          ┌───┐│
│ │ 1 │          │ 2 │          │ 3 ││
│ └───┘          └───┘          └───┘│
└─────────────────────────────────────┘
```

### 💡 Mnemotecnia
> **J**ustify-content = **J**orizontal (horizontal)
> **A**lign-items = **A**ltitud (vertical)

---

### 🎓 Ejemplo Práctico: Centrar un Div

```css
/* El truco más usado en CSS moderno */
.container {
    display: flex;
    justify-content: center;  /* Centrar horizontalmente */
    align-items: center;      /* Centrar verticalmente */
    height: 100vh;            /* Pantalla completa */
}
```

---

## 🏗️ Grid Básico

**Grid** es perfecto para layouts **bidimensionales** (filas Y columnas).

### 🎯 Conceptos Básicos

```css
.container {
    display: grid;
    
    /* Definir columnas */
    grid-template-columns: 200px 200px 200px;  /* 3 columnas fijas */
    grid-template-columns: 1fr 1fr 1fr;        /* 3 columnas iguales */
    grid-template-columns: 1fr 2fr 1fr;        /* Columna central más grande */
    grid-template-columns: repeat(3, 1fr);     /* Atajo: 3 columnas iguales */
    
    /* Definir filas */
    grid-template-rows: 100px auto 100px;
    
    /* Espacio entre celdas */
    gap: 20px;
    grid-gap: 20px;  /* Versión antigua */
}
```

### 📊 Ejemplo Visual

```css
.grid {
    display: grid;
    grid-template-columns: 150px 1fr 1fr;
    gap: 12px;
}
```

```
┌─────────┬─────────────────┬─────────────────┐
│ 150px   │      1fr        │      1fr        │
│ Label   │    Input 1      │    Input 2      │
└─────────┴─────────────────┴─────────────────┘
```

**El proyecto usa Grid para alinear labels e inputs.**

---

## 🔍 Análisis del Proyecto

Ahora analicemos el **styles.css** del proyecto:

### 🎨 Reset y Base

```css
@import url('https://fonts.googleapis.com/css2?family=Montserrat:...');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**¿Por qué hacer esto?**
- Los navegadores tienen estilos **por defecto** que varían
- Este "reset" elimina márgenes y paddings inconsistentes
- `box-sizing: border-box` facilita el cálculo de anchos

---

### 🖼️ Body: Imagen de Fondo

```css
body {
    background-image: url('/images/background.png');
    background-repeat: no-repeat;
    background-size: 'cover';
    font-family: "Montserrat", sans-serif;
    overflow-x: hidden;
    min-height: 100vh;
}
```

**Puntos clave:**
- **background-image**: Establece imagen de fondo
- **background-repeat: no-repeat**: No repite la imagen
- **background-size: cover**: La imagen cubre todo el fondo
- **overflow-x: hidden**: Evita scroll horizontal
- **min-height: 100vh**: Mínimo alto de toda la pantalla

### ⚠️ Error Encontrado
`background-size: 'cover'` tiene comillas, debería ser:
```css
background-size: cover;  /* Sin comillas */
```

---

### 🎨 Colores Básicos

```css
h1, p {
    color: #FFF;
}
```

**Uso inteligente:** Un solo selector para múltiples elementos.

---

### 📦 Container: Centrado con Flexbox

```css
.container {
    display: flex;
    justify-content: flex-start;
    align-items: center;
    width: 100vw;
    min-height: 100vh;
    padding: 40px;
}
```

**Estrategia de layout:**
- **flex** para alinear contenido
- **justify-content: flex-start**: Alineado a la izquierda
- **align-items: center**: Centrado verticalmente
- **100vw** y **100vh**: Pantalla completa

---

### 📐 Content: Limitando Ancho

```css
.content {
    display: flex;
    flex-direction: column;
    max-width: 800px;
    margin-left: 100px;
}
```

**Técnica importante:**
- **max-width**: El contenido no será más ancho que 800px (responsive)
- **flex-direction: column**: Elementos apilados verticalmente
- **margin-left**: Separación del borde izquierdo

---

### ✍️ Tipografía del Título

```css
.title {
    font-family: 56px;  /* ⚠️ ERROR: debería ser font-size */
    font-weight: bold;
    margin-bottom: 12px;
    letter-spacing: -0.5px;
}
```

### ⚠️ Error Encontrado
```css
/* ❌ INCORRECTO */
font-family: 56px;

/* ✅ CORRECTO */
font-size: 56px;
```

**letter-spacing negativo:** Acerca las letras (efecto moderno y elegante).

---

### 📝 Grid para Inputs: Alineación Perfecta

El proyecto usa **Grid** de forma inteligente para alinear labels e inputs:

```css
.name-inputs {
    display: grid;
    grid-template-columns: 150px 1fr 1fr;
    gap: 12px;
    align-items: start;
    margin-bottom: 12px;
}
```

**Estructura del Grid:**
```
┌──────────┬─────────────────┬─────────────────┐
│  150px   │       1fr       │       1fr       │
│  Label   │  First Name     │   Last Name     │
└──────────┴─────────────────┴─────────────────┘
```

**Cómo funciona:**
- **Columna 1** (150px): Label fijo
- **Columna 2** (1fr): Primer input (espacio flexible)
- **Columna 3** (1fr): Segundo input (espacio flexible)

---

### 🎯 Posicionamiento de Elementos en Grid

```css
.name-inputs label {
    grid-column: 1 / 2;  /* Columna 1 */
    margin-top: 0;
}

.name-inputs input:nth-of-type(1) {
    grid-column: 2 / 3;  /* Columna 2 */
}

.name-inputs input:nth-of-type(2) {
    grid-column: 3 / 4;  /* Columna 3 */
}
```

**grid-column: 1 / 2** significa:
- Empieza en la línea 1
- Termina en la línea 2
- = Ocupa la columna 1

---

### 📞 Phone Inputs: Grid Complejo

```css
.phone-inputs {
    display: grid;
    grid-template-columns: 150px 1fr auto 1fr auto 1fr;
    gap: 8px;
}
```

**6 columnas para:**
```
┌────────┬──────┬───┬──────┬───┬──────┐
│ Label  │ XXX  │ - │ XXX  │ - │ XXX  │
│ 150px  │ 1fr  │ auto│ 1fr │ auto│ 1fr │
└────────┴──────┴───┴──────┴───┴──────┘
```

**Brillante:** Los guiones (`-`) son `auto` (solo ocupan lo necesario).

---

### 🎨 Estilos de Inputs

```css
.form-container input[type="text"],
.form-container input[type="email"],
.form-container select,
.form-container textarea {
    font-family: "Montserrat", sans-serif;
    font-size: 15px;
    padding: 12px 16px;
    border: 1px solid rgba(255, 255, 255);
    border-radius: 4px;
    background-color: rgba(255, 255, 255, 0.95);
    outline: none;
    transition: all 0.2s ease;
}
```

**Puntos clave:**
- **padding**: Espacio interno (hace el input más grande y cómodo)
- **border-radius**: Esquinas redondeadas
- **rgba** con alpha: Fondo semi-transparente
- **outline: none**: Quita el borde azul por defecto
- **transition**: Animación suave de cambios

---

### ✨ Estado :focus

```css
.form-container input:focus,
.form-container select:focus,
.form-container textarea:focus {
    border-color: #4dc6fa;
    background-color: #fff;
    box-shadow: 0 0 0 3px rgba(77, 198, 250, 0.1);
}
```

**Efecto al hacer click:**
- Borde cambia a azul claro
- Fondo se vuelve completamente blanco
- Aparece un "glow" sutil alrededor (box-shadow)

**UX excelente:** El usuario sabe qué campo está activo.

---

### 🔽 Select Personalizado

```css
.form-container select {
    cursor: pointer;
    appearance: none;
    background-image: url("data:image/svg+xml;...");
    background-repeat: no-repeat;
    background-position: right 12px center;
    background-size: 18px;
    padding-right: 40px;
}
```

**Técnica avanzada:**
- **appearance: none**: Quita la flecha por defecto del navegador
- **background-image**: SVG inline de una flecha custom
- Más control sobre el diseño

---

### 🔘 Estilos del Botón

```css
button[type="submit"] {
    background-color: transparent;
    color: white;
    font-family: "Montserrat", sans-serif;
    font-size: 16px;
    font-weight: 600;
    padding: 14px 48px;
    border: 2px solid #FFF;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}
```

**Diseño moderno:**
- **transparent**: Fondo transparente (solo borde)
- **text-transform: uppercase**: Todo en mayúsculas
- **letter-spacing**: Espaciado entre letras (elegante)
- **cursor: pointer**: Muestra manita al pasar el mouse

---

### ✨ Hover del Botón

```css
button[type="submit"]:hover {
    background-color: rgba(255, 255, 255, 0.1);
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
```

**Efecto al pasar el mouse:**
- Fondo semi-transparente
- **transform: translateY(-2px)**: Se "eleva" 2px
- **box-shadow**: Sombra para efecto 3D

**¡Micro-interacciones que mejoran la UX!**

---

### 👆 Active del Botón

```css
button[type="submit"]:active {
    transform: translateY(0);
}
```

**Al hacer click:** El botón "baja" a su posición original (feedback táctil).

---

## 🎓 Ejercicios Prácticos

### Nivel 1️⃣: Básico

1. **Crea una tarjeta (card) con:**
   - Borde redondeado
   - Sombra
   - Padding interno
   - Título y descripción

2. **Estiliza un botón:**
   - Color de fondo
   - Texto blanco
   - Hover que cambie el color
   - Cursor pointer

### Nivel 2️⃣: Intermedio

3. **Crea un navbar con Flexbox:**
   - Logo a la izquierda
   - Menú al centro
   - Botón "Login" a la derecha

4. **Crea un formulario con Grid:**
   - Labels de 150px a la izquierda
   - Inputs ocupando el resto
   - Gap entre elementos

### Nivel 3️⃣: Avanzado

5. **Crea una galería con Grid:**
   - 3 columnas en desktop
   - 2 columnas en tablet
   - 1 columna en móvil
   - Gap uniforme

6. **Replica el estilo del botón del proyecto:**
   - Transparente con borde
   - Efecto hover con elevación
   - Efecto active (al hacer click)
   - Transición suave

---

## 📝 Resumen de Conceptos Clave

| Concepto | Palabra Clave | Descripción |
|----------|---------------|-------------|
| **Selector** | `.clase`, `#id`, `elemento` | Indica a qué aplicar estilos |
| **Box Model** | margin, padding, border | Cómo se calcula el tamaño |
| **Flexbox** | `display: flex` | Layouts en 1 dirección |
| **Grid** | `display: grid` | Layouts bidimensionales |
| **Pseudo-clase** | `:hover`, `:focus` | Estilos según estado |
| **Transition** | `transition` | Animaciones suaves |
| **Transform** | `transform` | Mover, rotar, escalar |
| **rgba** | Color + Alpha | Color con transparencia |

---

## 💡 Tips para Memorizar CSS

### 🎯 Mnemotecnia: Box Model
> **M**argin → **B**order → **P**adding → **C**ontent
> **"M**y **B**ig **P**urple **C**ar"

### 🎯 Mnemotecnia: Orden de Valores
> **T**op → **R**ight → **B**ottom → **L**eft
> **"T**ro**R**ble" (Trouble, problema)

### 🎯 Flexbox vs Grid
> **Flex** = **1D** (fila O columna)
> **Grid** = **2D** (filas Y columnas)

---

## 🔗 Siguiente Paso

¡Excelente! Ya sabes HTML y CSS. Ahora aprenderemos a dar **funcionalidad** con JavaScript:

### 👉 [03 - JavaScript Fundamentos](./03-JavaScript-Fundamentos.md)

---

## 📚 Recursos Útiles

- [CSS Tricks](https://css-tricks.com/) - Tutoriales y trucos
- [Flexbox Froggy](https://flexboxfroggy.com/) - Juego para aprender Flexbox
- [Grid Garden](https://cssgridgarden.com/) - Juego para aprender Grid
- [Can I Use](https://caniuse.com/) - Compatibilidad de propiedades
- [Google Fonts](https://fonts.google.com/) - Fuentes gratuitas

---

<div align="center">

**[⬅️ HTML Fundamentos](./01-HTML-Fundamentos.md)** | **[Home 🏠](./Home.md)** | **[JavaScript ➡️](./03-JavaScript-Fundamentos.md)**

</div>