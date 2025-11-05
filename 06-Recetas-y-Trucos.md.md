# 💡 06 - Recetas y Trucos

## 📚 Tabla de Contenidos

1. [Mnemotécnicas](#mnemotécnicas)
2. [Atajos de Teclado](#atajos-de-teclado)
3. [Errores Comunes y Soluciones](#errores-comunes)
4. [Cheatsheets Visuales](#cheatsheets-visuales)
5. [Tips de Debugging](#tips-de-debugging)
6. [Técnicas de Aprendizaje](#técnicas-de-aprendizaje)

---

## 🧠 Mnemotécnicas

Trucos para **memorizar** conceptos fácilmente.

### 📦 Box Model

```
**M**argin → **B**order → **P**adding → **C**ontent
```

**Frase:** **"M**y **B**ig **P**urple **C**ar"

```
┌─────────── MARGIN (My)
│  ┌──────── BORDER (Big)
│  │  ┌───── PADDING (Purple)
│  │  │  ┌── CONTENT (Car)
```

---

### 🧭 Orden de Valores CSS

```
padding: 10px 20px 30px 40px;
```

**Orden:** Arriba → Derecha → Abajo → Izquierda (sentido horario)

**Frase:** **"T**ro**R**ble" (**T**op **R**ight **B**ottom **L**eft)

**Visual:**
```
        ↑ Top
         10px
         
← 40px          20px →
Left            Right

         30px
        ↓ Bottom
```

---

### 🎨 HTML, CSS, JavaScript

**Analogía de la Casa:**

| Tecnología | Analogía | Función |
|------------|----------|---------|
| **HTML** | Estructura | Paredes, puertas, ventanas |
| **CSS** | Decoración | Pintura, muebles, cortinas |
| **JavaScript** | Funcionalidad | Electricidad, agua, electrodomésticos |

**Frase:** "Primero **construyes** (HTML), luego **decoras** (CSS), finalmente **instalas servicios** (JS)"

---

### 🔤 Variables JavaScript

**let** vs **const**

- **L**et **E**s **T**emporal → Puede cambiar
- **C**onst **O**bliga **N**o cambiar → Es fija

```javascript
let edad = 25;      // Puede cambiar (cumpleaños)
edad = 26;          // ✅ OK

const PI = 3.14;    // Constante universal
PI = 3.15;          // ❌ ERROR
```

---

### 🎯 Selectores CSS

```css
#  = ID (Único como tu DNI)
.  = Clase (Reutilizable como tu profesión)
```

**Ejemplo:**
- Solo hay **un** presidente (#presidente)
- Hay muchos **doctores** (.doctor)

---

### 🌊 Async/Await

**Await** = **Espera** (en español)

```javascript
await fetch(url);  // ESPERA a que termine
```

**Sin await:**
```javascript
fetch(url);  // No espera (continúa inmediatamente)
```

---

### 📊 Flexbox vs Grid

**1D vs 2D**

- **Flex** = **1 Dirección** (fila O columna)
  - Como una **línea** de personas
  
- **Grid** = **2 Dimensiones** (filas Y columnas)
  - Como un **tablero de ajedrez**

```
FLEX (1D):
┌───┐ ┌───┐ ┌───┐ ┌───┐

GRID (2D):
┌───┬───┬───┐
├───┼───┼───┤
└───┴───┴───┘
```

---

### 🎯 GET vs POST

```
GET  = Obtener (como LEER un libro)
POST = Enviar  (como ESCRIBIR una carta)
```

**Regla:**
- **GET**: Cuando **pides** información
- **POST**: Cuando **envías** información

---

## ⌨️ Atajos de Teclado

### 🌐 Navegador (Chrome/Firefox)

| Atajo | Acción |
|-------|--------|
| `F12` o `Ctrl+Shift+I` | Abrir DevTools (Consola) |
| `Ctrl+Shift+C` | Inspeccionar elemento |
| `Ctrl+Shift+J` | Abrir consola JavaScript |
| `F5` o `Ctrl+R` | Recargar página |
| `Ctrl+Shift+R` | Recargar (ignorar caché) |
| `Ctrl+U` | Ver código fuente |
| `Ctrl++` | Zoom in |
| `Ctrl+-` | Zoom out |
| `Ctrl+0` | Zoom reset |

---

### 💻 VS Code / Editor

| Atajo | Acción |
|-------|--------|
| `Ctrl+S` | Guardar archivo |
| `Ctrl+Z` | Deshacer |
| `Ctrl+Shift+Z` | Rehacer |
| `Ctrl+F` | Buscar en archivo |
| `Ctrl+H` | Buscar y reemplazar |
| `Ctrl+/` | Comentar/descomentar línea |
| `Alt+↑/↓` | Mover línea arriba/abajo |
| `Ctrl+D` | Seleccionar siguiente coincidencia |
| `Alt+Click` | Multi-cursor |
| `Ctrl+P` | Abrir archivo rápido |
| `Ctrl+Shift+P` | Paleta de comandos |
| `Ctrl+\` | Split editor |

---

### 🐛 DevTools (Consola)

| Comando | Acción |
|---------|--------|
| `console.log()` | Imprimir en consola |
| `console.error()` | Imprimir error (rojo) |
| `console.table()` | Mostrar array/objeto como tabla |
| `$('#id')` | Atajo para `querySelector` |
| `$$('.class')` | Atajo para `querySelectorAll` |
| `clear()` | Limpiar consola |

**Ejemplo:**
```javascript
console.table([
    { nombre: 'Ana', edad: 25 },
    { nombre: 'Pedro', edad: 30 }
]);
```

---

## 🐛 Errores Comunes y Soluciones

### 1️⃣ Error: "Cannot read property of undefined"

```javascript
// ❌ ERROR
const usuario = null;
console.log(usuario.nombre);  // Cannot read property 'nombre' of null
```

**Solución:**
```javascript
// ✅ Verificar antes
if (usuario && usuario.nombre) {
    console.log(usuario.nombre);
}

// ✅ Optional chaining (moderno)
console.log(usuario?.nombre);
```

---

### 2️⃣ Error: "querySelector returns null"

```javascript
// ❌ ERROR
const btn = document.querySelector('#btn');
btn.addEventListener('click', ...);  // btn es null
```

**Causas:**
- El elemento no existe
- El script se ejecuta **antes** de que el HTML cargue

**Solución:**
```javascript
// ✅ Esperar a que el DOM esté listo
document.addEventListener('DOMContentLoaded', () => {
    const btn = document.querySelector('#btn');
    if (btn) {
        btn.addEventListener('click', ...);
    }
});
```

---

### 3️⃣ Error: "Unexpected token in JSON"

```javascript
// ❌ ERROR
const data = JSON.parse('{ nombre: "Ana" }');  // Comillas incorrectas
```

**Solución:**
```javascript
// ✅ JSON requiere comillas dobles
const data = JSON.parse('{ "nombre": "Ana" }');
```

---

### 4️⃣ Formulario se recarga al hacer submit

```javascript
// ❌ Problema
form.addEventListener('submit', () => {
    // ... código
    // La página se recarga
});
```

**Solución:**
```javascript
// ✅ preventDefault()
form.addEventListener('submit', (e) => {
    e.preventDefault();  // ← CRUCIAL
    // ... código
});
```

---

### 5️⃣ CSS no se aplica

**Checklist:**
- [ ] ¿El archivo CSS está enlazado en el HTML?
- [ ] ¿La ruta del `<link>` es correcta?
- [ ] ¿El selector CSS es correcto?
- [ ] ¿Hay otro CSS con mayor especificidad?
- [ ] ¿Recargaste con `Ctrl+Shift+R` (ignorar caché)?

**Truco:** Usa DevTools → Inspect → Ver estilos aplicados

---

### 6️⃣ Variable no definida

```javascript
// ❌ ERROR
if (true) {
    var x = 10;
}
console.log(x);  // 10 (var tiene scope de función)

if (true) {
    let y = 10;
}
console.log(y);  // ERROR: y no está definida (let tiene scope de bloque)
```

**Solución:** Usa `let` y `const`, declara variables en el scope apropiado.

---

## 📋 Cheatsheets Visuales

### 🎯 Selectores CSS

```css
/* Elemento */
p { }                  /* Todos los <p> */

/* Clase */
.card { }              /* class="card" */

/* ID */
#header { }            /* id="header" */

/* Descendiente */
div p { }              /* <p> dentro de <div> */

/* Hijo directo */
div > p { }            /* <p> hijo directo de <div> */

/* Hermano adyacente */
h1 + p { }             /* <p> inmediatamente después de <h1> */

/* Atributo */
input[type="text"] { } /* input con type="text" */

/* Pseudo-clase */
a:hover { }            /* <a> al pasar mouse */
input:focus { }        /* input seleccionado */
li:first-child { }     /* primer <li> */
li:last-child { }      /* último <li> */
li:nth-child(2) { }    /* segundo <li> */
```

---

### 🎨 Flexbox Cheatsheet

```css
.container {
    display: flex;
    
    /* Dirección */
    flex-direction: row;        /* → horizontal (default) */
    flex-direction: column;     /* ↓ vertical */
    
    /* Alineación horizontal (main axis) */
    justify-content: flex-start;   /* ←inicio */
    justify-content: center;       /* ■ centro */
    justify-content: flex-end;     /* fin→ */
    justify-content: space-between; /* ■    ■    ■ */
    justify-content: space-around;  /*  ■  ■  ■  */
    
    /* Alineación vertical (cross axis) */
    align-items: flex-start;    /* arriba */
    align-items: center;        /* centro */
    align-items: flex-end;      /* abajo */
    align-items: stretch;       /* estirar (default) */
    
    /* Envolver */
    flex-wrap: nowrap;          /* no envolver (default) */
    flex-wrap: wrap;            /* envolver a nueva línea */
    
    /* Espacio entre items */
    gap: 20px;
}
```

---

### 🏗️ Grid Cheatsheet

```css
.container {
    display: grid;
    
    /* Definir columnas */
    grid-template-columns: 200px 200px 200px;  /* 3 fijas */
    grid-template-columns: 1fr 1fr 1fr;        /* 3 iguales */
    grid-template-columns: 1fr 2fr 1fr;        /* central más grande */
    grid-template-columns: repeat(3, 1fr);     /* atajo */
    
    /* Definir filas */
    grid-template-rows: 100px auto 100px;
    
    /* Espacio entre celdas */
    gap: 20px;
    grid-gap: 20px;  /* versión antigua */
    
    /* Alineación */
    justify-items: center;   /* horizontal */
    align-items: center;     /* vertical */
}

/* Items individuales */
.item {
    grid-column: 1 / 3;   /* ocupa columnas 1-2 */
    grid-row: 1 / 2;      /* ocupa fila 1 */
}
```

---

### 📝 Métodos de Array

```javascript
let arr = [1, 2, 3, 4, 5];

// AGREGAR/ELIMINAR
arr.push(6)        // [1,2,3,4,5,6] - agregar al final
arr.pop()          // [1,2,3,4,5] - eliminar último
arr.unshift(0)     // [0,1,2,3,4,5] - agregar al inicio
arr.shift()        // [1,2,3,4,5] - eliminar primero

// BUSCAR
arr.find(n => n > 3)       // 4 - primer elemento que cumple
arr.filter(n => n > 3)     // [4,5] - todos los que cumplen
arr.includes(3)            // true - si existe
arr.indexOf(3)             // 2 - índice del elemento

// TRANSFORMAR
arr.map(n => n * 2)        // [2,4,6,8,10] - transforma cada uno
arr.reduce((sum, n) => sum + n, 0)  // 15 - suma todos

// RECORRER
arr.forEach(n => console.log(n))  // imprime cada uno

// ORDENAR
arr.sort()                 // ordena (alfabético por default)
arr.reverse()              // invierte orden
```

---

### 🌐 HTTP Status Codes

```
2xx = Éxito ✅
200 OK                 - Todo bien
201 Created            - Recurso creado

3xx = Redirección 🔄
301 Moved Permanently  - Movido permanentemente
302 Found              - Movido temporalmente

4xx = Error del Cliente ❌
400 Bad Request        - Petición incorrecta
401 Unauthorized       - No autenticado
403 Forbidden          - Sin permisos
404 Not Found          - No encontrado

5xx = Error del Servidor 💥
500 Internal Error     - Error del servidor
502 Bad Gateway        - Gateway incorrecto
503 Service Unavailable - Servicio no disponible
```

---

## 🔍 Tips de Debugging

### 1️⃣ console.log() Estratégico

```javascript
function calcular(a, b) {
    console.log('📥 Input:', { a, b });  // Ver valores de entrada
    
    const resultado = a + b;
    console.log('📊 Resultado:', resultado);  // Ver resultado
    
    return resultado;
}
```

**Usa emojis para identificar rápido:**
- 📥 Input
- 📊 Output
- ⚠️ Warning
- ❌ Error
- ✅ Success

---

### 2️⃣ Debugger Statement

```javascript
function complicada() {
    let x = 10;
    debugger;  // ← Pausa la ejecución aquí
    let y = x * 2;
    return y;
}
```

**Cómo usar:**
1. Pon `debugger;` donde quieres pausar
2. Abre DevTools (F12)
3. Ejecuta el código
4. Inspecciona variables paso a paso

---

### 3️⃣ console.table() para Arrays/Objetos

```javascript
const usuarios = [
    { nombre: 'Ana', edad: 25 },
    { nombre: 'Pedro', edad: 30 },
    { nombre: 'María', edad: 28 }
];

console.table(usuarios);
```

**Resultado:** Tabla formateada en consola (más legible)

---

### 4️⃣ Verificar si Elemento Existe

```javascript
const btn = document.querySelector('#btn');
console.log('¿Botón existe?', btn !== null);  // true/false

if (!btn) {
    console.error('❌ Botón no encontrado');
    return;
}
```

---

### 5️⃣ Network Tab (DevTools)

**Para debugging de peticiones HTTP:**

1. Abre DevTools (F12)
2. Ve a pestaña **Network**
3. Recarga la página
4. Ve todas las peticiones (HTML, CSS, JS, APIs)
5. Click en una petición → Ve:
   - Headers (encabezados)
   - Request (datos enviados)
   - Response (respuesta del servidor)

**Útil para:**
- Ver qué datos se envían al servidor
- Ver respuestas de APIs
- Debuggear errores 404, 500, etc.

---

## 🎓 Técnicas de Aprendizaje

### 1️⃣ Regla de Feynman

**Cómo aprender cualquier cosa:**

1. **Aprende** el concepto
2. **Explícalo** a alguien (o a ti misma en voz alta)
3. **Identifica** lagunas en tu explicación
4. **Vuelve** a estudiar esas partes
5. **Simplifica** tu explicación

**Ejemplo:**
- No digas: "querySelector busca elementos en el DOM usando selectores CSS"
- Mejor: "querySelector es como buscar algo en una página web diciendo 'tráeme el botón rojo'"

---

### 2️⃣ Aprender Haciendo

**No leas solo código, ESCRÍBELO:**

```javascript
// ❌ Solo leer
"Ah, entiendo cómo funciona forEach"

// ✅ Escribir y modificar
const numeros = [1, 2, 3];
numeros.forEach(n => console.log(n));

// Ahora prueba variaciones:
numeros.forEach(n => console.log(n * 2));
numeros.forEach((n, i) => console.log(i, n));
```

---

### 3️⃣ Técnica Pomodoro

**Para sesiones de estudio:**

```
1. 25 minutos de estudio enfocado 🎯
2. 5 minutos de descanso ☕
3. Repite 4 veces
4. Descanso largo de 15-30 minutos 🎮
```

**Beneficios:**
- Mantiene concentración
- Previene agotamiento
- Mejora retención

---

### 4️⃣ Carpeta de "Snippets"

**Crea tu biblioteca personal:**

```
mis-snippets/
├── centrar-div.css
├── fetch-post.js
├── validar-email.js
└── grid-3-columnas.css
```

Cada vez que resuelves algo, **guárdalo**.

---

### 5️⃣ Proyectos Pequeños

**Mejor que tutoriales largos:**

- ✅ To-Do List
- ✅ Calculadora
- ✅ Reloj digital
- ✅ Galería de imágenes
- ✅ Formulario de contacto (¡como este proyecto!)

**Cada proyecto te enseña algo nuevo.**

---

## 🎯 Recursos Útiles

### 📚 Documentación

- [MDN Web Docs](https://developer.mozilla.org/es/) - La mejor referencia
- [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- [DevDocs](https://devdocs.io/) - Documentación consolidada

### 🎮 Práctica Interactiva

- [freeCodeCamp](https://www.freecodecamp.org/) - Cursos gratis
- [Flexbox Froggy](https://flexboxfroggy.com/) - Aprende Flexbox jugando
- [Grid Garden](https://cssgridgarden.com/) - Aprende Grid jugando
- [JavaScript30](https://javascript30.com/) - 30 proyectos en 30 días

### 🎨 Inspiración de Diseño

- [CodePen](https://codepen.io/) - Ver ejemplos de código
- [CSS-Tricks](https://css-tricks.com/) - Trucos y tutoriales

---

## 💡 Mantras del Programador

### 🎯 Para Debugging

> "No es un bug, es una feature no documentada" 😄

> "Si funciona, no lo toques"

> "console.log() es tu mejor amigo"

### 🎯 Para Aprender

> "Todo desarrollador senior fue junior alguna vez"

> "Los errores son lecciones disfrazadas"

> "Google it!" (buscar en Google es válido)

### 🎯 Para Persistir

> "Si fuera fácil, todos lo harían"

> "Código que funciona > Código perfecto"

> "Termina primero, optimiza después"

---

## 🔗 Siguiente Paso

¡Ya tienes trucos para aprender más eficientemente! Ahora consulta el **glosario** cuando encuentres términos que no entiendas:

### 👉 [07 - Glosario Técnico](./07-Glosario.md)

---

<div align="center">

**[⬅️ Análisis Proyecto](./05-Proyecto-Analisis-Completo.md)** | **[Home 🏠](./Home.md)** | **[Glosario ➡️](./07-Glosario.md)**

</div>