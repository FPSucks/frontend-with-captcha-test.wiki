# 📦 04 - EasyJS API Completa

## 📚 Tabla de Contenidos

1. [Introducción a EasyJS](#introducción)
2. [🎯 Selectores](#selectores)
3. [🎨 Manipulación DOM](#manipulación-dom)
4. [👆 Eventos](#eventos)
5. [🌐 AJAX / Fetch](#ajax--fetch)
6. [📝 Utilidades de Formularios](#utilidades-de-formularios)
7. [🛠️ Utilidades Generales](#utilidades-generales)
8. [💾 Storage (LocalStorage)](#storage)
9. [Resumen y Comparación](#resumen)

---

## 🤔 Introducción a EasyJS

**EasyJS** es una micro-librería personalizada que simplifica operaciones comunes de JavaScript.

### 🎯 ¿Por qué usar EasyJS?

- ✅ **Sintaxis más corta**: `ez.$('#btn')` vs `document.querySelector('#btn')`
- ✅ **Menos código repetitivo**
- ✅ **Más fácil de leer**
- ✅ **Perfecto para aprender**

### 💡 Recuerda
> EasyJS es solo una **capa** sobre JavaScript nativo. Todo lo que hace se puede hacer con JS puro.

---

## 🎯 Selectores

Los selectores permiten **encontrar elementos** en el DOM.

---

### 📌 `ez.$()` - Seleccionar un elemento

Selecciona el **primer** elemento que coincida.

#### 🔵 Con EasyJS:
```javascript
const boton = ez.$('#submitBtn');
const card = ez.$('.card');
const titulo = ez.$('h1');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const boton = document.querySelector('#submitBtn');
const card = document.querySelector('.card');
const titulo = document.querySelector('h1');
```

#### 📖 Explicación:
- `#`: Busca por ID
- `.`: Busca por clase
- Sin prefijo: Busca por etiqueta HTML

---

### 📌 `ez.$$()` - Seleccionar todos los elementos

Selecciona **todos** los elementos que coincidan.

#### 🔵 Con EasyJS:
```javascript
const botones = ez.$$('.btn');
const inputs = ez.$$('input[type="text"]');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const botones = document.querySelectorAll('.btn');
const inputs = document.querySelectorAll('input[type="text"]');
```

#### 💡 Tip:
Devuelve un **NodeList** (similar a un array). Puedes recorrerlo con `forEach`:

```javascript
ez.$$('.btn').forEach(btn => {
    console.log(btn);
});
```

---

### 📌 `ez.id()` - Seleccionar por ID

Forma específica para seleccionar por ID.

#### 🔵 Con EasyJS:
```javascript
const formulario = ez.id('contactForm');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const formulario = document.getElementById('contactForm');
```

#### ⚙️ Diferencia con `ez.$()`:
```javascript
ez.$('#contactForm')   // Usa querySelector
ez.id('contactForm')   // Usa getElementById (sin #)
```

---

### 📌 `ez.cls()` - Seleccionar por clase

Selecciona todos los elementos con esa clase.

#### 🔵 Con EasyJS:
```javascript
const cards = ez.cls('card');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const cards = document.getElementsByClassName('card');
```

#### ⚠️ Importante:
Devuelve un **HTMLCollection** (no NodeList). Para convertir a array:

```javascript
const cardsArray = Array.from(ez.cls('card'));
```

---

### 📌 `ez.tag()` - Seleccionar por etiqueta

Selecciona todos los elementos de ese tipo de etiqueta.

#### 🔵 Con EasyJS:
```javascript
const parrafos = ez.tag('p');
const divs = ez.tag('div');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const parrafos = document.getElementsByTagName('p');
const divs = document.getElementsByTagName('div');
```

---

### 📊 Tabla Comparativa: Selectores

| EasyJS | JavaScript Puro | Resultado |
|--------|-----------------|-----------|
| `ez.$('.btn')` | `document.querySelector('.btn')` | 1 elemento |
| `ez.$$('.btn')` | `document.querySelectorAll('.btn')` | Todos los elementos |
| `ez.id('myId')` | `document.getElementById('myId')` | 1 elemento por ID |
| `ez.cls('card')` | `document.getElementsByClassName('card')` | Todos con esa clase |
| `ez.tag('p')` | `document.getElementsByTagName('p')` | Todos de esa etiqueta |

---

## 🎨 Manipulación DOM

Modificar el contenido y apariencia de elementos.

---

### 📌 `ez.create()` - Crear elemento

Crea un nuevo elemento HTML con propiedades.

#### 🔵 Con EasyJS:
```javascript
const div = ez.create('div', {
    text: 'Hola Mundo',
    class: 'card destacada',
    id: 'miCard',
    style: {
        color: 'red',
        fontSize: '20px'
    }
});

document.body.appendChild(div);
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const div = document.createElement('div');
div.textContent = 'Hola Mundo';
div.className = 'card destacada';
div.id = 'miCard';
div.style.color = 'red';
div.style.fontSize = '20px';

document.body.appendChild(div);
```

#### 💡 Propiedades especiales:
- `text`: Para textContent
- `html`: Para innerHTML
- `class`: Para className
- `style`: Para estilos (objeto)
- Cualquier otra propiedad se convierte en **atributo**

---

### 📌 `ez.html()` - Establecer/Obtener HTML

Modifica el contenido HTML de un elemento.

#### 🔵 Con EasyJS:
```javascript
// Establecer HTML
ez.html('#container', '<h1>Título</h1><p>Contenido</p>');

// También acepta elemento directo
const div = ez.$('#container');
ez.html(div, '<p>Nuevo contenido</p>');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const container = document.querySelector('#container');
container.innerHTML = '<h1>Título</h1><p>Contenido</p>';
```

#### ⚠️ Cuidado:
`innerHTML` **reemplaza** todo el contenido existente.

---

### 📌 `ez.text()` - Establecer texto

Modifica solo el **texto** (no interpreta HTML).

#### 🔵 Con EasyJS:
```javascript
ez.text('.subtitle', 'Este es el nuevo subtítulo');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const subtitle = document.querySelector('.subtitle');
subtitle.textContent = 'Este es el nuevo subtítulo';
```

#### 🆚 html() vs text():
```javascript
ez.html('#div', '<strong>Negrita</strong>');  // Se ve: Negrita (en negrita)
ez.text('#div', '<strong>Negrita</strong>');  // Se ve: <strong>Negrita</strong>
```

---

### 📌 `ez.addClass()` - Agregar clase(s)

Agrega una o más clases CSS.

#### 🔵 Con EasyJS:
```javascript
ez.addClass('#btn', 'activo');
ez.addClass('#btn', 'activo', 'destacado', 'grande');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const btn = document.querySelector('#btn');
btn.classList.add('activo');
btn.classList.add('activo', 'destacado', 'grande');
```

---

### 📌 `ez.removeClass()` - Eliminar clase(s)

Elimina una o más clases CSS.

#### 🔵 Con EasyJS:
```javascript
ez.removeClass('#btn', 'activo');
ez.removeClass('#btn', 'activo', 'destacado');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const btn = document.querySelector('#btn');
btn.classList.remove('activo');
btn.classList.remove('activo', 'destacado');
```

---

### 📌 `ez.toggleClass()` - Alternar clase

Si la clase existe la **quita**, si no existe la **agrega**.

#### 🔵 Con EasyJS:
```javascript
ez.toggleClass('.modal', 'open');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const modal = document.querySelector('.modal');
modal.classList.toggle('open');
```

#### 🎯 Uso práctico:
```javascript
// Abrir/cerrar modal con el mismo código
const btn = ez.$('#toggleBtn');
ez.on(btn, 'click', () => {
    ez.toggleClass('.modal', 'open');
});
```

---

### 📌 `ez.show()` - Mostrar elemento

Hace visible un elemento.

#### 🔵 Con EasyJS:
```javascript
ez.show('.modal');              // display: block
ez.show('.modal', 'flex');      // display: flex
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const modal = document.querySelector('.modal');
modal.style.display = 'block';
// o
modal.style.display = 'flex';
```

---

### 📌 `ez.hide()` - Ocultar elemento

Oculta un elemento (display: none).

#### 🔵 Con EasyJS:
```javascript
ez.hide('.modal');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const modal = document.querySelector('.modal');
modal.style.display = 'none';
```

---

### 📌 `ez.toggle()` - Alternar visibilidad

Muestra si está oculto, oculta si está visible.

#### 🔵 Con EasyJS:
```javascript
ez.toggle('.dropdown');
ez.toggle('.dropdown', 'flex');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const dropdown = document.querySelector('.dropdown');
if (dropdown.style.display === 'none') {
    dropdown.style.display = 'block';
} else {
    dropdown.style.display = 'none';
}
```

---

## 👆 Eventos

Escuchar y reaccionar a acciones del usuario.

---

### 📌 `ez.on()` - Agregar event listener

Escucha un evento en un elemento.

#### 🔵 Con EasyJS:
```javascript
ez.on('#btn', 'click', () => {
    console.log('Click!');
});

ez.on('#input', 'input', (e) => {
    console.log('Valor:', e.target.value);
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const btn = document.querySelector('#btn');
btn.addEventListener('click', () => {
    console.log('Click!');
});

const input = document.querySelector('#input');
input.addEventListener('input', (e) => {
    console.log('Valor:', e.target.value);
});
```

---

### 📌 `ez.onAll()` - Event listener en múltiples elementos

Aplica el mismo evento a **todos** los elementos.

#### 🔵 Con EasyJS:
```javascript
ez.onAll('.btn', 'click', (e) => {
    console.log('Botón clickeado:', e.target);
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const botones = document.querySelectorAll('.btn');
botones.forEach(btn => {
    btn.addEventListener('click', (e) => {
        console.log('Botón clickeado:', e.target);
    });
});
```

---

### 📌 `ez.off()` - Eliminar event listener

Remueve un event listener.

#### 🔵 Con EasyJS:
```javascript
const handleClick = () => console.log('Click');

ez.on('#btn', 'click', handleClick);   // Agregar
ez.off('#btn', 'click', handleClick);  // Eliminar
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const btn = document.querySelector('#btn');
const handleClick = () => console.log('Click');

btn.addEventListener('click', handleClick);
btn.removeEventListener('click', handleClick);
```

#### ⚠️ Importante:
La función debe ser **la misma referencia** para poder eliminarla.

---

### 📌 `ez.click()` - Atajo para click

Event listener específico para clicks.

#### 🔵 Con EasyJS:
```javascript
ez.click('#submitBtn', () => {
    console.log('Formulario enviado');
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const submitBtn = document.querySelector('#submitBtn');
submitBtn.addEventListener('click', () => {
    console.log('Formulario enviado');
});
```

---

### 📌 `ez.submit()` - Atajo para submit de formulario

Event listener específico para submit.

#### 🔵 Con EasyJS:
```javascript
ez.submit('form', (e) => {
    e.preventDefault();
    console.log('Formulario interceptado');
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();
    console.log('Formulario interceptado');
});
```

#### 💡 Recuerda:
**Siempre** usa `e.preventDefault()` para evitar que la página se recargue.

---

## 🌐 AJAX / Fetch

Hacer peticiones HTTP al servidor.

---

### 📌 `ez.get()` - Petición GET

Obtiene datos del servidor.

#### 🔵 Con EasyJS:
```javascript
const data = await ez.get('/api/users');
console.log(data);
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const response = await fetch('/api/users', {
    method: 'GET',
    headers: {
        'Content-Type': 'application/json'
    }
});
const data = await response.json();
console.log(data);
```

#### 🎯 Con .then():
```javascript
ez.get('/api/users')
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

---

### 📌 `ez.post()` - Petición POST

Envía datos al servidor.

#### 🔵 Con EasyJS:
```javascript
const response = await ez.post('/api/users', {
    nombre: 'Ana',
    email: 'ana@example.com'
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const response = await fetch('/api/users', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        nombre: 'Ana',
        email: 'ana@example.com'
    })
});
const data = await response.json();
```

#### 💡 EasyJS automáticamente:
- Convierte el objeto a JSON con `JSON.stringify()`
- Agrega el header `Content-Type: application/json`
- Parsea la respuesta con `.json()`

---

### 📌 `ez.put()` - Petición PUT

Actualiza datos en el servidor.

#### 🔵 Con EasyJS:
```javascript
const response = await ez.put('/api/users/1', {
    nombre: 'Ana Actualizada'
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const response = await fetch('/api/users/1', {
    method: 'PUT',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        nombre: 'Ana Actualizada'
    })
});
const data = await response.json();
```

---

### 📌 `ez.delete()` - Petición DELETE

Elimina datos del servidor.

#### 🔵 Con EasyJS:
```javascript
const response = await ez.delete('/api/users/1');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const response = await fetch('/api/users/1', {
    method: 'DELETE',
    headers: {
        'Content-Type': 'application/json'
    }
});
const data = await response.json();
```

---

### 📊 Comparación HTTP Methods

| Método | Acción | Ejemplo |
|--------|--------|---------|
| **GET** | Obtener | Listar usuarios |
| **POST** | Crear | Crear nuevo usuario |
| **PUT** | Actualizar | Modificar usuario existente |
| **DELETE** | Eliminar | Borrar usuario |

---

## 📝 Utilidades de Formularios

Trabajar con formularios de forma sencilla.

---

### 📌 `ez.formData()` - Obtener datos del formulario

Extrae todos los datos de un formulario como objeto.

#### 🔵 Con EasyJS:
```javascript
const data = ez.formData('#contactForm');
console.log(data);
// { nombre: 'Ana', email: 'ana@example.com', ... }
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const form = document.querySelector('#contactForm');
const formData = new FormData(form);
const data = {};
formData.forEach((value, key) => {
    data[key] = value;
});
console.log(data);
```

---

### 📌 `ez.val()` - Obtener/Establecer valor

Obtiene o establece el valor de un input.

#### 🔵 Con EasyJS:
```javascript
// Obtener valor
const nombre = ez.val('#nombre');

// Establecer valor
ez.val('#nombre', 'Ana García');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const inputNombre = document.querySelector('#nombre');

// Obtener
const nombre = inputNombre.value;

// Establecer
inputNombre.value = 'Ana García';
```

#### 🎯 Funciona con:
- `<input>`
- `<textarea>`
- `<select>`

---

### 📌 `ez.reset()` - Resetear formulario

Limpia todos los campos del formulario.

#### 🔵 Con EasyJS:
```javascript
ez.reset('#contactForm');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const form = document.querySelector('#contactForm');
form.reset();
```

---

## 🛠️ Utilidades Generales

Funciones útiles para el desarrollo.

---

### 📌 `ez.ready()` - Esperar que el DOM esté listo

Ejecuta código cuando el DOM está completamente cargado.

#### 🔵 Con EasyJS:
```javascript
ez.ready(() => {
    console.log('DOM listo!');
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
document.addEventListener('DOMContentLoaded', () => {
    console.log('DOM listo!');
});
```

#### 💡 Importante:
Siempre envuelve tu código en `ez.ready()` para evitar errores.

---

### 📌 `ez.wait()` - Pausar ejecución

Espera un tiempo determinado (como `sleep`).

#### 🔵 Con EasyJS:
```javascript
console.log('Inicio');
await ez.wait(2000);  // Espera 2 segundos
console.log('2 segundos después');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
console.log('Inicio');
await new Promise(resolve => setTimeout(resolve, 2000));
console.log('2 segundos después');
```

#### 🎯 Uso práctico:
```javascript
async function animacion() {
    ez.show('.mensaje');
    await ez.wait(3000);
    ez.hide('.mensaje');
}
```

---

### 📌 `ez.log()` - Console.log atajo

Atajo para console.log.

#### 🔵 Con EasyJS:
```javascript
ez.log('Hola', 'mundo', { nombre: 'Ana' });
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
console.log('Hola', 'mundo', { nombre: 'Ana' });
```

---

### 📌 `ez.error()` - Console.error atajo

Atajo para console.error.

#### 🔵 Con EasyJS:
```javascript
ez.error('Error crítico:', error);
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
console.error('Error crítico:', error);
```

---

### 📌 `ez.alert()` - Mostrar alerta

Muestra un cuadro de alerta.

#### 🔵 Con EasyJS:
```javascript
ez.alert('Formulario enviado con éxito!');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
window.alert('Formulario enviado con éxito!');
// o simplemente
alert('Formulario enviado con éxito!');
```

---

### 📌 `ez.confirm()` - Cuadro de confirmación

Muestra confirmación (Aceptar/Cancelar).

#### 🔵 Con EasyJS:
```javascript
const confirmado = ez.confirm('¿Estás seguro?');
if (confirmado) {
    console.log('Usuario aceptó');
}
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const confirmado = window.confirm('¿Estás seguro?');
if (confirmado) {
    console.log('Usuario aceptó');
}
```

---

### 📌 `ez.prompt()` - Cuadro de entrada

Solicita al usuario ingresar texto.

#### 🔵 Con EasyJS:
```javascript
const nombre = ez.prompt('¿Cuál es tu nombre?', 'Invitado');
ez.log('Hola', nombre);
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const nombre = window.prompt('¿Cuál es tu nombre?', 'Invitado');
console.log('Hola', nombre);
```

---

## 💾 Storage (LocalStorage)

Guardar datos en el navegador.

---

### 📌 `ez.save()` - Guardar en localStorage

Guarda datos permanentemente en el navegador.

#### 🔵 Con EasyJS:
```javascript
ez.save('usuario', {
    nombre: 'Ana',
    edad: 25,
    ciudad: 'Madrid'
});
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const usuario = {
    nombre: 'Ana',
    edad: 25,
    ciudad: 'Madrid'
};
localStorage.setItem('usuario', JSON.stringify(usuario));
```

#### 💡 EasyJS automáticamente:
- Convierte objetos a JSON con `JSON.stringify()`

---

### 📌 `ez.load()` - Cargar de localStorage

Carga datos guardados.

#### 🔵 Con EasyJS:
```javascript
const usuario = ez.load('usuario');
console.log(usuario);
// { nombre: 'Ana', edad: 25, ciudad: 'Madrid' }
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
const usuarioJSON = localStorage.getItem('usuario');
const usuario = usuarioJSON ? JSON.parse(usuarioJSON) : null;
console.log(usuario);
```

#### 💡 EasyJS automáticamente:
- Parsea el JSON con `JSON.parse()`
- Devuelve `null` si no existe

---

### 📌 `ez.remove()` - Eliminar de localStorage

Elimina un dato específico.

#### 🔵 Con EasyJS:
```javascript
ez.remove('usuario');
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
localStorage.removeItem('usuario');
```

---

### 📌 `ez.clear()` - Limpiar todo localStorage

Elimina **todos** los datos guardados.

#### 🔵 Con EasyJS:
```javascript
ez.clear();
```

#### 🟢 JavaScript Puro Equivalente:
```javascript
localStorage.clear();
```

#### ⚠️ Cuidado:
Esto elimina **todo** lo guardado en localStorage, no solo tus datos.

---

## 📊 Resumen y Comparación

### 🎯 Ventajas de EasyJS

| Aspecto | EasyJS | JavaScript Puro |
|---------|--------|-----------------|
| **Código** | `ez.$('#btn')` | `document.querySelector('#btn')` |
| **Tamaño** | Más corto | Más largo |
| **Legibilidad** | Más clara | Más técnica |
| **Aprendizaje** | Fácil | Requiere más conocimiento |

---

### 🎓 ¿Cuándo usar qué?

#### ✅ Usa EasyJS si:
- Estás aprendiendo JavaScript
- Quieres prototipo rápido
- El proyecto es pequeño/mediano

#### ✅ Usa JavaScript Puro si:
- Proyecto grande en equipo
- Necesitas performance máximo
- Quieres compatibilidad universal

---

### 📋 Cheatsheet Rápida

| Acción | EasyJS | JS Puro |
|--------|--------|---------|
| Seleccionar | `ez.$('.btn')` | `document.querySelector('.btn')` |
| Evento click | `ez.click('#btn', fn)` | `btn.addEventListener('click', fn)` |
| Cambiar texto | `ez.text('#p', 'Hola')` | `p.textContent = 'Hola'` |
| Agregar clase | `ez.addClass('#div', 'active')` | `div.classList.add('active')` |
| Fetch POST | `ez.post(url, data)` | `fetch(url, {method:'POST', ...})` |
| Valor input | `ez.val('#input')` | `input.value` |
| Guardar dato | `ez.save('key', obj)` | `localStorage.setItem('key', JSON.stringify(obj))` |

---

## 🎓 Ejercicios Prácticos

### Nivel 1️⃣: Conversión EasyJS → JS Puro

Convierte este código de EasyJS a JavaScript puro:

```javascript
ez.ready(() => {
    ez.click('#btn', () => {
        ez.text('#mensaje', 'Hola!');
        ez.addClass('#mensaje', 'activo');
    });
});
```

<details>
<summary>Ver Solución</summary>

```javascript
document.addEventListener('DOMContentLoaded', () => {
    const btn = document.querySelector('#btn');
    btn.addEventListener('click', () => {
        const mensaje = document.querySelector('#mensaje');
        mensaje.textContent = 'Hola!';
        mensaje.classList.add('activo');
    });
});
```
</details>

---

### Nivel 2️⃣: Crea tu mini-librería

Crea una función `miLibreria.$()` que funcione como `ez.$()`:

```javascript
const miLibreria = {
    $: (selector) => {
        // Tu código aquí
    }
};
```

<details>
<summary>Ver Solución</summary>

```javascript
const miLibreria = {
    $: (selector) => document.querySelector(selector)
};

// Uso
const boton = miLibreria.$('#btn');
```
</details>

---

## 🔗 Siguiente Paso

¡Excelente! Ya conoces toda la API de EasyJS. Ahora veamos cómo funciona **todo el proyecto junto**:

### 👉 [05 - Análisis Completo del Proyecto](./05-Proyecto-Analisis-Completo.md)

---

<div align="center">

**[⬅️ JavaScript Fundamentos](./03-JavaScript-Fundamentos.md)** | **[Home 🏠](./Home.md)** | **[Análisis Proyecto ➡️](./05-Proyecto-Analisis-Completo.md)**

</div>