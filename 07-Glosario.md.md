# 📖 07 - Glosario Técnico

## 🎯 Cómo Usar Este Glosario

Busca términos alfabéticamente. Cada término incluye:
- 📝 **Definición simple**
- 💡 **Analogía o explicación**
- 💻 **Ejemplo de código** (cuando aplique)

---

## API

### 🔤 API (Application Programming Interface)

**Definición:** Interfaz que permite que dos aplicaciones se comuniquen.

**Analogía:** Como un mesero en un restaurante: tú pides (request), el mesero lleva tu orden a la cocina (servidor), y te trae la comida (response).

**Ejemplo:**
```javascript
// Llamar a una API
fetch('https://api.example.com/users')
    .then(res => res.json())
    .then(data => console.log(data));
```

---

### 🎯 Argumento

**Definición:** Valor que pasas a una función cuando la llamas.

**Ejemplo:**
```javascript
function saludar(nombre) {  // 'nombre' es el parámetro
    console.log('Hola ' + nombre);
}

saludar('Ana');  // 'Ana' es el argumento
```

---

### 🔄 Array (Arreglo)

**Definición:** Lista ordenada de elementos.

**Analogía:** Como una fila de personas numeradas (empezando desde 0).

**Ejemplo:**
```javascript
const frutas = ['Manzana', 'Pera', 'Naranja'];
console.log(frutas[0]);  // 'Manzana'
console.log(frutas.length);  // 3
```

---

### ⏳ Async (Asíncrono)

**Definición:** Código que no se ejecuta inmediatamente, sino que espera algo (como una respuesta del servidor).

**Analogía:** Como pedir pizza a domicilio: haces el pedido y sigues haciendo otras cosas mientras llega.

**Ejemplo:**
```javascript
async function obtenerDatos() {
    const data = await fetch('/api/users');
    console.log(data);
}
```

---

### 🔑 Atributo

**Definición:** Información adicional sobre un elemento HTML.

**Ejemplo:**
```html
<input type="text" id="nombre" class="campo" required>
<!--    ↑ atributos -->
```

---

## B

### 🏗️ Backend

**Definición:** Parte del servidor que procesa datos y lógica de negocio.

**Analogía:** La cocina de un restaurante (no la ves, pero prepara todo).

**Tecnologías:** Node.js, PHP, Python, Ruby, Java

---

### 📦 Box Model

**Definición:** Modelo que describe cómo se calcula el tamaño de elementos HTML.

**Componentes:** Content → Padding → Border → Margin

**Visual:**
```
┌─────────── Margin
│  ┌──────── Border
│  │  ┌───── Padding
│  │  │  ┌── Content
```

---

### 🔘 Boolean (Booleano)

**Definición:** Tipo de dato que solo puede ser `true` o `false`.

**Ejemplo:**
```javascript
const esActivo = true;
const esMayorDeEdad = edad >= 18;
```

---

## C

### 🎨 CSS (Cascading Style Sheets)

**Definición:** Lenguaje para dar estilo visual a páginas web.

**Analogía:** La decoración de una casa.

**Ejemplo:**
```css
.titulo {
    color: blue;
    font-size: 24px;
    text-align: center;
}
```

---

### 📞 Callback

**Definición:** Función que se pasa como argumento a otra función.

**Ejemplo:**
```javascript
function procesar(numero, callback) {
    const resultado = numero * 2;
    callback(resultado);
}

procesar(5, (res) => {
    console.log(res);  // 10
});
```

---

### 📝 CamelCase

**Definición:** Convención de nombres donde la primera palabra va en minúscula y las siguientes con mayúscula inicial.

**Ejemplo:**
```javascript
let miNombreCompleto = 'Ana García';
let numeroTelefonico = '555-1234';
```

---

### 🔐 Captcha

**Definición:** Sistema de verificación para confirmar que el usuario es humano, no un bot.

**Tipos:**
- reCAPTCHA v2: Checkbox "No soy un robot"
- reCAPTCHA v3: Invisible
- hCaptcha: Alternativa

---

### 📚 Clase (Class)

**En HTML/CSS:** Atributo reutilizable para aplicar estilos.

**Ejemplo:**
```html
<div class="card">Tarjeta 1</div>
<div class="card">Tarjeta 2</div>
```

```css
.card {
    border: 1px solid #ccc;
    padding: 20px;
}
```

**En JavaScript:** Plantilla para crear objetos.

**Ejemplo:**
```javascript
class Persona {
    constructor(nombre) {
        this.nombre = nombre;
    }
}

const ana = new Persona('Ana');
```

---

### 🖱️ Click Event

**Definición:** Evento que se dispara cuando el usuario hace click.

**Ejemplo:**
```javascript
const btn = document.querySelector('#btn');
btn.addEventListener('click', () => {
    console.log('¡Click!');
});
```

---

### 📦 Const

**Definición:** Forma de declarar una constante (no puede cambiar su valor).

**Ejemplo:**
```javascript
const PI = 3.14159;
PI = 3.14;  // ❌ ERROR: No se puede reasignar
```

---

### 🌐 CORS (Cross-Origin Resource Sharing)

**Definición:** Política de seguridad que controla qué sitios pueden acceder a tu API.

**Problema:** Frontend en `example.com` no puede acceder a API en `api.example.com`

**Solución:** Configurar CORS en el servidor.

---

## D

### 🗄️ Database (Base de Datos)

**Definición:** Sistema para almacenar y organizar datos.

**Tipos:**
- **SQL:** MySQL, PostgreSQL (tablas relacionadas)
- **NoSQL:** MongoDB, Firebase (documentos)

---

### 🐛 Debugging

**Definición:** Proceso de encontrar y corregir errores en el código.

**Herramientas:**
- `console.log()`
- DevTools (F12)
- Debugger statement

---

### 🎨 Display

**Definición:** Propiedad CSS que controla cómo se muestra un elemento.

**Valores comunes:**
```css
display: block;        /* Ocupa todo el ancho */
display: inline;       /* En la misma línea */
display: flex;         /* Flexbox */
display: grid;         /* Grid */
display: none;         /* Oculto */
```

---

### 🌳 DOM (Document Object Model)

**Definición:** Representación de HTML que JavaScript puede manipular.

**Analogía:** El HTML es un documento en papel, el DOM es ese documento digitalizado que puedes editar.

**Ejemplo:**
```javascript
const titulo = document.querySelector('h1');
titulo.textContent = 'Nuevo título';
```

---

## E

### 🎯 Elemento

**Definición:** Componente individual de HTML representado por etiquetas.

**Ejemplo:**
```html
<p>Esto es un elemento de párrafo</p>
<div>Esto es un elemento div</div>
```

---

### 🎪 Event (Evento)

**Definición:** Acción que ocurre en la página (click, scroll, tecla presionada, etc.).

**Eventos comunes:**
- `click` - Click del mouse
- `submit` - Envío de formulario
- `input` - Cambio en input
- `keydown` - Tecla presionada
- `load` - Página cargada

---

### 📤 Export

**Definición:** Hacer disponible código de un módulo para otros archivos.

**Ejemplo:**
```javascript
// utils.js
export function sumar(a, b) {
    return a + b;
}

export const PI = 3.14;
```

---

### 🚀 Express

**Definición:** Framework de Node.js para crear servidores web.

**Ejemplo:**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hola Mundo');
});

app.listen(3000);
```

---

## F

### 🌊 Fetch

**Definición:** Función de JavaScript para hacer peticiones HTTP.

**Ejemplo:**
```javascript
fetch('https://api.example.com/users')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

---

### 🎨 Flexbox

**Definición:** Sistema de layout CSS para alinear elementos en una dimensión.

**Ejemplo:**
```css
.container {
    display: flex;
    justify-content: center;  /* Centra horizontalmente */
    align-items: center;      /* Centra verticalmente */
}
```

---

### 📝 Formulario (Form)

**Definición:** Elemento HTML para recopilar datos del usuario.

**Ejemplo:**
```html
<form action="/submit" method="POST">
    <input type="text" name="nombre">
    <button type="submit">Enviar</button>
</form>
```

---

### 🎯 Frontend

**Definición:** Parte visible de una aplicación web con la que el usuario interactúa.

**Analogía:** El comedor de un restaurante (lo que ves).

**Tecnologías:** HTML, CSS, JavaScript, React, Vue

---

### 🔧 Función (Function)

**Definición:** Bloque de código reutilizable que realiza una tarea.

**Ejemplo:**
```javascript
function saludar(nombre) {
    return `Hola ${nombre}`;
}

const mensaje = saludar('Ana');
```

---

## G

### 🌐 GET

**Definición:** Método HTTP para **obtener** datos del servidor.

**Analogía:** Pedir ver el menú en un restaurante.

**Ejemplo:**
```javascript
fetch('/api/users')  // GET por defecto
    .then(res => res.json());
```

---

### 🏗️ Grid

**Definición:** Sistema de layout CSS para crear diseños bidimensionales (filas y columnas).

**Ejemplo:**
```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 3 columnas */
    gap: 20px;
}
```

---

## H

### 📄 HTML (HyperText Markup Language)

**Definición:** Lenguaje de marcado para crear la estructura de páginas web.

**Analogía:** El esqueleto o estructura de una casa.

**Ejemplo:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mi Página</title>
</head>
<body>
    <h1>Hola Mundo</h1>
</body>
</html>
```

---

### 🌐 HTTP (HyperText Transfer Protocol)

**Definición:** Protocolo de comunicación entre navegador y servidor.

**Métodos principales:**
- **GET:** Obtener datos
- **POST:** Enviar datos
- **PUT:** Actualizar datos
- **DELETE:** Eliminar datos

---

## I

### 🆔 ID

**Definición:** Identificador único de un elemento HTML.

**Regla:** Solo puede haber **un** elemento con ese ID en toda la página.

**Ejemplo:**
```html
<div id="header">Encabezado</div>
```

```css
#header {
    background: blue;
}
```

---

### 📥 Import

**Definición:** Traer código de otros módulos a tu archivo.

**Ejemplo:**
```javascript
import ez from './easyjs.mjs';
import { sumar, restar } from './utils.js';
```

---

## J

### 📜 JavaScript (JS)

**Definición:** Lenguaje de programación para dar funcionalidad a páginas web.

**Analogía:** La electricidad y electrodomésticos de una casa.

**Ejemplo:**
```javascript
const btn = document.querySelector('#btn');
btn.addEventListener('click', () => {
    alert('¡Hola!');
});
```

---

### 📊 JSON (JavaScript Object Notation)

**Definición:** Formato de texto para intercambiar datos.

**Características:**
- Fácil de leer
- Usado en APIs
- Basado en JavaScript

**Ejemplo:**
```json
{
    "nombre": "Ana",
    "edad": 25,
    "ciudad": "Madrid"
}
```

**Convertir:**
```javascript
const obj = { nombre: 'Ana', edad: 25 };
const json = JSON.stringify(obj);  // Objeto → JSON
const objNuevo = JSON.parse(json); // JSON → Objeto
```

---

## L

### 📌 Label

**Definición:** Etiqueta descriptiva para un input de formulario.

**Beneficio:** Mejora accesibilidad y UX.

**Ejemplo:**
```html
<label for="email">Tu email:</label>
<input type="email" id="email">
```

---

### 📝 Let

**Definición:** Forma moderna de declarar variables que pueden cambiar.

**Ejemplo:**
```javascript
let edad = 25;
edad = 26;  // ✅ Se puede cambiar
```

---

### 🔗 Link

**Definición:** Enlace para cargar recursos externos (CSS, fuentes, etc.).

**Ejemplo:**
```html
<link rel="stylesheet" href="styles.css">
<link rel="icon" href="favicon.ico">
```

---

### 💾 LocalStorage

**Definición:** Almacenamiento del navegador para guardar datos permanentemente.

**Ejemplo:**
```javascript
// Guardar
localStorage.setItem('nombre', 'Ana');

// Obtener
const nombre = localStorage.getItem('nombre');

// Eliminar
localStorage.removeItem('nombre');

// Limpiar todo
localStorage.clear();
```

---

## M

### 🎨 Margin

**Definición:** Espacio **exterior** alrededor de un elemento.

**Ejemplo:**
```css
.caja {
    margin: 20px;          /* Todos los lados */
    margin-top: 10px;      /* Solo arriba */
    margin: 10px 20px;     /* Vertical | Horizontal */
}
```

---

### 🔧 Método (Method)

**Definición:** Función que pertenece a un objeto.

**Ejemplo:**
```javascript
const persona = {
    nombre: 'Ana',
    saludar() {  // ← Método
        console.log(`Hola, soy ${this.nombre}`);
    }
};

persona.saludar();  // "Hola, soy Ana"
```

---

### 📦 Módulo (Module)

**Definición:** Archivo de JavaScript que exporta código para ser usado en otros archivos.

**Ventajas:**
- Código organizado
- Reutilizable
- Evita conflictos

---

## N

### 🚫 Null

**Definición:** Valor que representa explícitamente "sin valor".

**Ejemplo:**
```javascript
let usuario = null;  // Intencionalmente vacío
```

---

### 🔢 Number

**Definición:** Tipo de dato para números (enteros y decimales).

**Ejemplo:**
```javascript
let entero = 42;
let decimal = 3.14;
let negativo = -10;
```

---

## O

### 🧱 Objeto (Object)

**Definición:** Estructura de datos que agrupa propiedades relacionadas.

**Ejemplo:**
```javascript
const persona = {
    nombre: 'Ana',
    edad: 25,
    ciudad: 'Madrid',
    saludar() {
        console.log(`Hola, soy ${this.nombre}`);
    }
};

console.log(persona.nombre);  // 'Ana'
persona.saludar();
```

---

## P

### 🎨 Padding

**Definición:** Espacio **interior** entre el contenido y el borde.

**Ejemplo:**
```css
.caja {
    padding: 20px;         /* Todos los lados */
    padding-left: 30px;    /* Solo izquierda */
}
```

---

### 🔑 Parámetro

**Definición:** Variable en la definición de una función.

**Ejemplo:**
```javascript
function sumar(a, b) {  // 'a' y 'b' son parámetros
    return a + b;
}

sumar(5, 3);  // 5 y 3 son argumentos
```

---

### 🌐 POST

**Definición:** Método HTTP para **enviar** datos al servidor.

**Analogía:** Hacer un pedido en un restaurante.

**Ejemplo:**
```javascript
fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ nombre: 'Ana', edad: 25 })
});
```

---

### 🎁 Promesa (Promise)

**Definición:** Objeto que representa una operación asíncrona que terminará en el futuro.

**Estados:**
- **Pending:** En progreso
- **Fulfilled:** Éxito
- **Rejected:** Error

**Ejemplo:**
```javascript
fetch('/api/users')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

---

### 🎯 Propiedad (Property)

**Definición:** Par clave-valor dentro de un objeto.

**Ejemplo:**
```javascript
const coche = {
    marca: 'Toyota',    // ← propiedad
    modelo: 'Corolla',  // ← propiedad
    año: 2020           // ← propiedad
};
```

---

## R

### 🔄 reCAPTCHA

**Definición:** Sistema de Google para verificar que el usuario es humano.

**Versiones:**
- **v2:** Checkbox "No soy un robot"
- **v3:** Invisible, analiza comportamiento

---

### 🎨 Responsive

**Definición:** Diseño que se adapta a diferentes tamaños de pantalla.

**Técnicas:**
- Media queries
- Flexbox/Grid
- Viewport meta tag

**Ejemplo:**
```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}
```

---

## S

### 🎯 Scope (Ámbito)

**Definición:** Contexto donde una variable es accesible.

**Tipos:**
- **Global:** Accesible en todo el código
- **Local:** Solo dentro de una función
- **Block:** Solo dentro de un bloque `{}`

**Ejemplo:**
```javascript
let global = 'Soy global';

function prueba() {
    let local = 'Soy local';
    console.log(global);  // ✅ Accesible
    console.log(local);   // ✅ Accesible
}

console.log(global);  // ✅ Accesible
console.log(local);   // ❌ Error: no definida
```

---

### 🎯 Selector

**Definición:** Patrón para seleccionar elementos en CSS o JavaScript.

**Ejemplos:**
```css
p { }              /* Elemento */
.card { }          /* Clase */
#header { }        /* ID */
div p { }          /* Descendiente */
input[type="text"] /* Atributo */
```

---

### 🖥️ Servidor (Server)

**Definición:** Computadora que responde a peticiones de clientes.

**Analogía:** La cocina de un restaurante.

---

### 🔤 String (Cadena)

**Definición:** Tipo de dato para texto.

**Ejemplo:**
```javascript
let nombre = "Ana";
let saludo = 'Hola';
let mensaje = `Hola ${nombre}`;  // Template literal
```

---

## T

### 🏷️ Tag (Etiqueta)

**Definición:** Marcador HTML que define un elemento.

**Ejemplo:**
```html
<p>Esto es un párrafo</p>
<!--↑         ↑-->
<!-- apertura cierre-->
```

---

### ⏰ Timeout

**Definición:** Ejecutar código después de un tiempo.

**Ejemplo:**
```javascript
setTimeout(() => {
    console.log('Esto aparece después de 2 segundos');
}, 2000);
```

---

### ✨ Transition

**Definición:** Animación suave de cambios en CSS.

**Ejemplo:**
```css
.boton {
    background: blue;
    transition: all 0.3s ease;
}

.boton:hover {
    background: darkblue;  /* Cambio suave */
}
```

---

## U

### ❓ Undefined

**Definición:** Valor por defecto de variables sin asignar.

**Ejemplo:**
```javascript
let x;
console.log(x);  // undefined

let obj = { nombre: 'Ana' };
console.log(obj.edad);  // undefined (no existe)
```

---

### 🔗 URL (Uniform Resource Locator)

**Definición:** Dirección de un recurso en internet.

**Estructura:**
```
https://example.com:443/ruta/pagina?query=valor#seccion
└─┬─┘ └────┬────┘ └┬┘ └───┬───┘ └────┬────┘ └──┬──┘
proto  dominio   puerto  ruta       query   hash
```

---

## V

### 📦 Variable

**Definición:** Contenedor para almacenar datos.

**Tipos de declaración:**
```javascript
var antiguo = 'Evitar usar';
let cambiar = 'Puede cambiar';
const fijo = 'No puede cambiar';
```

---

### 📱 Viewport

**Definición:** Área visible del navegador.

**Meta tag responsive:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## Símbolos

### => (Arrow Function)

**Definición:** Sintaxis corta para definir funciones.

**Ejemplo:**
```javascript
// Función tradicional
function sumar(a, b) {
    return a + b;
}

// Arrow function
const sumar = (a, b) => a + b;
```

---

### {} (Objeto o Bloque)

**Como objeto:**
```javascript
const persona = { nombre: 'Ana', edad: 25 };
```

**Como bloque de código:**
```javascript
if (true) {
    // Bloque
}
```

---

### [] (Array)

**Definición:** Crear un array.

**Ejemplo:**
```javascript
const numeros = [1, 2, 3, 4, 5];
const frutas = ['Manzana', 'Pera'];
```

---

### ${} (Template Literal)

**Definición:** Interpolar variables en strings.

**Ejemplo:**
```javascript
const nombre = 'Ana';
const saludo = `Hola ${nombre}`;  // "Hola Ana"
```

---

## 🔗 Enlaces Rápidos

### Por Categoría

#### 📄 HTML
- [Elemento](#elemento)
- [Atributo](#atributo)
- [Tag](#tag)
- [Formulario](#formulario)
- [Label](#label)

#### 🎨 CSS
- [CSS](#css)
- [Selector](#selector)
- [Box Model](#box-model)
- [Flexbox](#flexbox)
- [Grid](#grid)
- [Margin](#margin)
- [Padding](#padding)

#### 📜 JavaScript
- [JavaScript](#javascript)
- [Variable](#variable)
- [Función](#función)
- [Array](#array)
- [Objeto](#objeto)
- [DOM](#dom)
- [Event](#event)
- [Async](#async)
- [Promesa](#promesa)

#### 🌐 Web/HTTP
- [API](#api)
- [HTTP](#http)
- [GET](#get)
- [POST](#post)
- [JSON](#json)
- [Fetch](#fetch)
- [CORS](#cors)

---

<div align="center">

## 🎉 ¡Has completado la WIKI!

**[⬅️ Recetas y Trucos](./06-Recetas-y-Trucos.md)** | **[Home 🏠](./Home.md)**

---

**Recuerda:** El aprendizaje es un viaje, no un destino. 🚀

¡Sigue practicando y construyendo proyectos!

</div>