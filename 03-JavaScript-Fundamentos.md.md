# 🚀 03 - JavaScript Fundamentos

## 📚 Tabla de Contenidos

1. [¿Qué es JavaScript?](#qué-es-javascript)
2. [Variables y Constantes](#variables-y-constantes)
3. [Tipos de Datos](#tipos-de-datos)
4. [Operadores](#operadores)
5. [Condicionales](#condicionales)
6. [Funciones](#funciones)
7. [Arrays (Arreglos)](#arrays)
8. [Objetos](#objetos)
9. [El DOM](#el-dom)
10. [Eventos](#eventos)
11. [Async/Await y Promesas](#async-await-y-promesas)
12. [Módulos ES6](#módulos-es6)
13. [Análisis del main.js del Proyecto](#análisis-del-proyecto)
14. [Ejercicios Prácticos](#ejercicios-prácticos)

---

## 🤔 ¿Qué es JavaScript?

**JavaScript** (JS) es un **lenguaje de programación** que da **interactividad** a las páginas web.

### 🏗️ Analogía de la Casa (Repaso)

- **HTML** = Estructura (paredes, puertas)
- **CSS** = Decoración (colores, muebles)
- **JavaScript** = Funcionalidad (luz, agua, electrodomésticos que funcionan)

### 🎯 ¿Qué puedes hacer con JavaScript?

✅ Validar formularios  
✅ Crear animaciones  
✅ Modificar contenido sin recargar la página  
✅ Hacer peticiones a servidores (AJAX)  
✅ Crear juegos  
✅ Y muchísimo más...

### 💡 Recuerda
> JavaScript **NO** es Java. Son lenguajes completamente diferentes.

---

## 📦 Variables y Constantes

Las **variables** son "cajas" donde guardamos información.

### 1️⃣ let (Variable que puede cambiar)

```javascript
let nombre = "Ana";
console.log(nombre);  // "Ana"

nombre = "María";     // Podemos cambiar el valor
console.log(nombre);  // "María"
```

---

### 2️⃣ const (Constante que NO puede cambiar)

```javascript
const edad = 25;
console.log(edad);  // 25

edad = 26;  // ❌ ERROR: No puedes cambiar una constante
```

**Cuándo usar const:**
- Cuando el valor **no va a cambiar**
- Por ejemplo: configuraciones, URLs, etc.

---

### 3️⃣ var (❌ Antiguo, evitar)

```javascript
var apellido = "García";  // Forma antigua
```

### ⚠️ Importante
> Usa **`let`** y **`const`**, no uses `var` (tiene problemas de scope).

---

### 📋 Reglas para Nombres de Variables

```javascript
// ✅ CORRECTO
let nombre;
let nombre_completo;
let nombreCompleto;  // CamelCase (recomendado)
let edad1;
let _privado;

// ❌ INCORRECTO
let 1nombre;         // No puede empezar con número
let nombre-completo; // No puede tener guiones
let let;             // No puede ser palabra reservada
let nombre completo; // No puede tener espacios
```

### 💡 Convención CamelCase
> Primera palabra minúscula, siguientes palabras con mayúscula inicial:
> `miNombreCompleto`, `numeroTelefonico`

---

## 🔢 Tipos de Datos

### 1️⃣ String (Cadena de texto)

```javascript
let saludo = "Hola";
let nombre = 'Ana';
let mensaje = `Hola ${nombre}`;  // Template literal

console.log(mensaje);  // "Hola Ana"
```

**Operaciones con strings:**

```javascript
let nombre = "Ana";
let apellido = "García";

// Concatenar (unir)
let completo = nombre + " " + apellido;  // "Ana García"
let completo2 = `${nombre} ${apellido}`; // "Ana García" (mejor)

// Longitud
console.log(nombre.length);  // 3

// Mayúsculas/minúsculas
console.log(nombre.toUpperCase());  // "ANA"
console.log(nombre.toLowerCase());  // "ana"
```

---

### 2️⃣ Number (Número)

```javascript
let entero = 42;
let decimal = 3.14;
let negativo = -10;

// Operaciones
let suma = 10 + 5;        // 15
let resta = 10 - 5;       // 5
let multiplicacion = 10 * 5;  // 50
let division = 10 / 5;    // 2
let modulo = 10 % 3;      // 1 (resto de la división)
```

---

### 3️⃣ Boolean (Verdadero/Falso)

```javascript
let esActivo = true;
let esAdmin = false;

console.log(esActivo);  // true
console.log(!esActivo); // false (el símbolo ! invierte)
```

---

### 4️⃣ Undefined y Null

```javascript
let sinDefinir;
console.log(sinDefinir);  // undefined (no tiene valor asignado)

let sinValor = null;      // null (explícitamente vacío)
```

**Diferencia:**
- **undefined**: No se ha asignado valor
- **null**: Se asignó explícitamente "sin valor"

---

### 🔍 typeof: Verificar el Tipo

```javascript
console.log(typeof "Hola");      // "string"
console.log(typeof 42);          // "number"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" (¡bug histórico de JS!)
```

---

## ➗ Operadores

### 🔢 Aritméticos

```javascript
let x = 10;
let y = 3;

console.log(x + y);   // 13 (suma)
console.log(x - y);   // 7  (resta)
console.log(x * y);   // 30 (multiplicación)
console.log(x / y);   // 3.333... (división)
console.log(x % y);   // 1  (módulo/resto)
console.log(x ** y);  // 1000 (potencia: 10³)
```

---

### ➕ Incremento y Decremento

```javascript
let contador = 0;

contador++;  // contador = contador + 1
console.log(contador);  // 1

contador--;  // contador = contador - 1
console.log(contador);  // 0

contador += 5;  // contador = contador + 5
contador -= 3;  // contador = contador - 3
contador *= 2;  // contador = contador * 2
```

---

### 🔍 Comparación

```javascript
let a = 10;
let b = "10";

// Igualdad (compara valor, convierte tipos)
console.log(a == b);   // true (10 es igual a "10" en valor)

// Igualdad estricta (compara valor Y tipo)
console.log(a === b);  // false (10 no es idéntico a "10")

// Desigualdad
console.log(a != b);   // false
console.log(a !== b);  // true

// Mayor/Menor
console.log(10 > 5);   // true
console.log(10 < 5);   // false
console.log(10 >= 10); // true
console.log(10 <= 5);  // false
```

### 💡 Recuerda
> Siempre usa **`===`** (estricta) en lugar de **`==`**.

---

### 🔗 Lógicos

```javascript
// AND (&&): Ambas condiciones deben ser verdaderas
console.log(true && true);    // true
console.log(true && false);   // false

// OR (||): Al menos una debe ser verdadera
console.log(true || false);   // true
console.log(false || false);  // false

// NOT (!): Invierte el valor
console.log(!true);           // false
console.log(!false);          // true
```

**Ejemplo práctico:**

```javascript
let edad = 20;
let tieneLicencia = true;

// Puede conducir si tiene 18+ Y licencia
let puedeConducir = edad >= 18 && tieneLicencia;
console.log(puedeConducir);  // true
```

---

## 🔀 Condicionales

### 1️⃣ if / else if / else

```javascript
let edad = 20;

if (edad >= 18) {
    console.log("Eres mayor de edad");
} else {
    console.log("Eres menor de edad");
}
```

**Múltiples condiciones:**

```javascript
let nota = 85;

if (nota >= 90) {
    console.log("A - Excelente");
} else if (nota >= 80) {
    console.log("B - Muy bien");
} else if (nota >= 70) {
    console.log("C - Bien");
} else {
    console.log("Necesitas mejorar");
}
```

---

### 2️⃣ Operador Ternario (atajo)

```javascript
let edad = 20;
let mensaje = edad >= 18 ? "Mayor de edad" : "Menor de edad";

// Equivale a:
// if (edad >= 18) {
//     mensaje = "Mayor de edad";
// } else {
//     mensaje = "Menor de edad";
// }
```

**Estructura:** `condición ? siVerdadero : siFalso`

---

### 3️⃣ switch

Útil cuando tienes **muchas opciones**:

```javascript
let dia = 3;
let nombreDia;

switch(dia) {
    case 1:
        nombreDia = "Lunes";
        break;
    case 2:
        nombreDia = "Martes";
        break;
    case 3:
        nombreDia = "Miércoles";
        break;
    default:
        nombreDia = "Otro día";
}
```

### ⚠️ Error Común
No olvides el **`break`**, o se ejecutarán todos los casos siguientes.

---

## 🔧 Funciones

Las **funciones** son bloques de código reutilizables.

### 1️⃣ Declaración de Función

```javascript
function saludar(nombre) {
    console.log("Hola " + nombre);
}

saludar("Ana");   // "Hola Ana"
saludar("Pedro"); // "Hola Pedro"
```

**Con retorno:**

```javascript
function sumar(a, b) {
    return a + b;
}

let resultado = sumar(5, 3);
console.log(resultado);  // 8
```

---

### 2️⃣ Arrow Function (Función Flecha)

Sintaxis más corta y moderna:

```javascript
// Función tradicional
function multiplicar(a, b) {
    return a * b;
}

// Arrow function equivalente
const multiplicar = (a, b) => {
    return a * b;
}

// Arrow function corta (return implícito)
const multiplicar = (a, b) => a * b;
```

**Un solo parámetro:**

```javascript
const cuadrado = x => x * x;
console.log(cuadrado(5));  // 25
```

**Sin parámetros:**

```javascript
const saludar = () => console.log("Hola");
saludar();  // "Hola"
```

---

### 🎯 Parámetros por Defecto

```javascript
function saludar(nombre = "Invitado") {
    console.log(`Hola ${nombre}`);
}

saludar("Ana");     // "Hola Ana"
saludar();          // "Hola Invitado"
```

---

## 📝 Arrays (Arreglos)

Los **arrays** son listas ordenadas de elementos.

### 📦 Crear Arrays

```javascript
let numeros = [1, 2, 3, 4, 5];
let nombres = ["Ana", "Pedro", "María"];
let mixto = [1, "Hola", true, null];  // Pueden mezclarse tipos

console.log(nombres[0]);  // "Ana" (índice 0 es el primero)
console.log(nombres[1]);  // "Pedro"
```

### 💡 Recuerda
> Los arrays empiezan en **índice 0**, no 1.

---

### 🔧 Métodos de Arrays

```javascript
let frutas = ["Manzana", "Pera"];

// Agregar al final
frutas.push("Naranja");
console.log(frutas);  // ["Manzana", "Pera", "Naranja"]

// Eliminar el último
frutas.pop();
console.log(frutas);  // ["Manzana", "Pera"]

// Agregar al inicio
frutas.unshift("Fresa");
console.log(frutas);  // ["Fresa", "Manzana", "Pera"]

// Eliminar el primero
frutas.shift();
console.log(frutas);  // ["Manzana", "Pera"]

// Longitud
console.log(frutas.length);  // 2
```

---

### 🔁 Recorrer Arrays

```javascript
let numeros = [1, 2, 3, 4, 5];

// Forma 1: for tradicional
for (let i = 0; i < numeros.length; i++) {
    console.log(numeros[i]);
}

// Forma 2: for...of (más moderno)
for (let numero of numeros) {
    console.log(numero);
}

// Forma 3: forEach
numeros.forEach(numero => {
    console.log(numero);
});
```

---

### 🎨 Métodos Avanzados

```javascript
let numeros = [1, 2, 3, 4, 5];

// map: Transforma cada elemento
let dobles = numeros.map(n => n * 2);
console.log(dobles);  // [2, 4, 6, 8, 10]

// filter: Filtra elementos
let pares = numeros.filter(n => n % 2 === 0);
console.log(pares);  // [2, 4]

// find: Encuentra el primer elemento
let mayor3 = numeros.find(n => n > 3);
console.log(mayor3);  // 4

// reduce: Reduce a un solo valor
let suma = numeros.reduce((acum, n) => acum + n, 0);
console.log(suma);  // 15
```

---

## 🧱 Objetos

Los **objetos** agrupan propiedades relacionadas.

### 📦 Crear Objetos

```javascript
let persona = {
    nombre: "Ana",
    edad: 25,
    ciudad: "Madrid",
    esEstudiante: true
};

// Acceder a propiedades
console.log(persona.nombre);     // "Ana"
console.log(persona["edad"]);    // 25

// Modificar propiedades
persona.edad = 26;

// Agregar propiedades
persona.email = "ana@example.com";
```

---

### 🔧 Métodos en Objetos

```javascript
let persona = {
    nombre: "Ana",
    edad: 25,
    
    // Método
    saludar: function() {
        console.log(`Hola, soy ${this.nombre}`);
    },
    
    // Método (sintaxis corta)
    cumpleanios() {
        this.edad++;
    }
};

persona.saludar();      // "Hola, soy Ana"
persona.cumpleanios();
console.log(persona.edad);  // 26
```

**`this`** se refiere al objeto mismo.

---

### 📋 Desestructuración

```javascript
let persona = {
    nombre: "Ana",
    edad: 25,
    ciudad: "Madrid"
};

// Extraer propiedades
const { nombre, edad } = persona;
console.log(nombre);  // "Ana"
console.log(edad);    // 25
```

**Con arrays:**

```javascript
let colores = ["rojo", "verde", "azul"];
const [primero, segundo] = colores;
console.log(primero);  // "rojo"
console.log(segundo);  // "verde"
```

---

## 🌳 El DOM

El **DOM** (Document Object Model) es la representación de HTML que JavaScript puede manipular.

### 📋 Analogía

Imagina que HTML es un documento en papel. El DOM es ese documento **digitalizado** que puedes editar con código.

---

### 🎯 Seleccionar Elementos

```javascript
// Por ID
const titulo = document.getElementById('titulo');

// Por clase (devuelve el primero)
const boton = document.querySelector('.btn');

// Por clase (devuelve todos)
const botones = document.querySelectorAll('.btn');

// Por etiqueta
const parrafos = document.getElementsByTagName('p');
```

---

### 🎨 Modificar Contenido

```javascript
// Cambiar texto
const titulo = document.getElementById('titulo');
titulo.textContent = "Nuevo título";

// Cambiar HTML
titulo.innerHTML = "<strong>Título en negrita</strong>";

// Cambiar estilos
titulo.style.color = "red";
titulo.style.fontSize = "32px";

// Agregar/quitar clases
titulo.classList.add('activo');
titulo.classList.remove('inactivo');
titulo.classList.toggle('destacado');  // Alterna (agregar/quitar)
```

---

### ➕ Crear y Agregar Elementos

```javascript
// Crear un nuevo párrafo
const p = document.createElement('p');
p.textContent = "Este es un párrafo nuevo";
p.className = "texto";

// Agregarlo al body
document.body.appendChild(p);

// Agregar a un contenedor específico
const contenedor = document.getElementById('contenedor');
contenedor.appendChild(p);
```

---

### 🗑️ Eliminar Elementos

```javascript
const elemento = document.getElementById('eliminar');
elemento.remove();
```

---

## 👆 Eventos

Los **eventos** permiten reaccionar a acciones del usuario.

### 🔘 addEventListener

```javascript
const boton = document.getElementById('miBoton');

boton.addEventListener('click', function() {
    console.log("¡Botón clickeado!");
});

// Con arrow function (más común)
boton.addEventListener('click', () => {
    console.log("¡Botón clickeado!");
});
```

---

### 🎯 Eventos Comunes

```javascript
const input = document.getElementById('nombre');

// Click
boton.addEventListener('click', () => {
    console.log("Click!");
});

// Doble click
boton.addEventListener('dblclick', () => {
    console.log("Doble click!");
});

// Mouse entra al elemento
boton.addEventListener('mouseenter', () => {
    console.log("Mouse entró");
});

// Cambio en input
input.addEventListener('input', (e) => {
    console.log("Valor:", e.target.value);
});

// Focus (input seleccionado)
input.addEventListener('focus', () => {
    console.log("Input tiene foco");
});

// Blur (input pierde foco)
input.addEventListener('blur', () => {
    console.log("Input perdió foco");
});

// Submit de formulario
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();  // Evita recargar la página
    console.log("Formulario enviado");
});
```

---

### 📦 Objeto Event

```javascript
boton.addEventListener('click', (evento) => {
    console.log(evento.target);     // Elemento que disparó el evento
    console.log(evento.type);       // Tipo de evento ("click")
    console.log(evento.clientX);    // Posición X del mouse
    console.log(evento.clientY);    // Posición Y del mouse
});
```

---

### ⚠️ preventDefault()

```javascript
// Evitar comportamiento por defecto
const enlace = document.querySelector('a');
enlace.addEventListener('click', (e) => {
    e.preventDefault();  // El enlace no navegará
    console.log("Enlace clickeado, pero no navegó");
});

const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();  // El form no se enviará
    console.log("Form interceptado");
});
```

---

## ⏳ Async/Await y Promesas

JavaScript es **asíncrono**: puede hacer varias cosas "al mismo tiempo".

### 🤔 ¿Por qué es importante?

Imagina que pides datos a un servidor. En lugar de **esperar** bloqueado, JavaScript sigue ejecutando código y luego maneja la respuesta cuando llegue.

---

### 📦 Promesas

Una **promesa** es un objeto que representa una operación que terminará en el futuro.

```javascript
// Crear una promesa
const miPromesa = new Promise((resolve, reject) => {
    const exito = true;
    
    if (exito) {
        resolve("¡Operación exitosa!");
    } else {
        reject("Hubo un error");
    }
});

// Consumir la promesa
miPromesa
    .then(resultado => {
        console.log(resultado);  // "¡Operación exitosa!"
    })
    .catch(error => {
        console.error(error);
    });
```

---

### ⏰ setTimeout (Esperar tiempo)

```javascript
console.log("Inicio");

setTimeout(() => {
    console.log("Esto se ejecuta después de 2 segundos");
}, 2000);

console.log("Fin");

// Salida:
// "Inicio"
// "Fin"
// "Esto se ejecuta después de 2 segundos"
```

---

### 🚀 async / await (Sintaxis moderna)

**async/await** hace el código asíncrono más legible:

```javascript
// Función async
async function obtenerDatos() {
    console.log("Obteniendo datos...");
    
    // await pausa hasta que la promesa se resuelva
    const respuesta = await fetch('https://api.example.com/datos');
    const datos = await respuesta.json();
    
    console.log(datos);
}

obtenerDatos();
```

**Con manejo de errores:**

```javascript
async function obtenerDatos() {
    try {
        const respuesta = await fetch('https://api.example.com/datos');
        
        if (!respuesta.ok) {
            throw new Error('Error en la petición');
        }
        
        const datos = await respuesta.json();
        console.log(datos);
        
    } catch (error) {
        console.error('Error:', error);
    }
}
```

---

### 🌐 Fetch API (Hacer peticiones HTTP)

```javascript
// GET: Obtener datos
fetch('https://api.example.com/users')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// POST: Enviar datos
fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        nombre: "Ana",
        email: "ana@example.com"
    })
})
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

---

## 📦 Módulos ES6

Los **módulos** permiten dividir el código en archivos separados.

### 📤 Exportar (export)

```javascript
// funciones.js
export function sumar(a, b) {
    return a + b;
}

export function restar(a, b) {
    return a - b;
}

export const PI = 3.14159;
```

---

### 📥 Importar (import)

```javascript
// main.js
import { sumar, restar, PI } from './funciones.js';

console.log(sumar(5, 3));   // 8
console.log(restar(5, 3));  // 2
console.log(PI);            // 3.14159
```

---

### 🌟 Export Default

```javascript
// calculadora.js
export default class Calculadora {
    sumar(a, b) {
        return a + b;
    }
}

// main.js
import Calculadora from './calculadora.js';

const calc = new Calculadora();
console.log(calc.sumar(5, 3));  // 8
```

---

### 📜 En HTML

```html
<!-- Nota el type="module" -->
<script type="module" src="main.js"></script>
```

---

## 🔍 Análisis del Proyecto

Ahora analicemos el **main.js** del proyecto:

### 📥 Importar el Módulo

```javascript
import ez from './easyjs/easyjs.mjs'
```

**Puntos clave:**
- `import`: Importa el módulo easyjs
- `ez`: Nombre con el que lo usaremos
- `from './easyjs/easyjs.mjs'`: Ruta al archivo
- `.mjs`: Extensión para módulos ES6

---

### ⏳ Esperar que el DOM esté listo

```javascript
ez.ready(() => {
    ez.log('🚀 Formulario listo!');
    // ... resto del código
});
```

**¿Por qué?**
- JavaScript puede ejecutarse **antes** de que el HTML esté cargado
- `ez.ready()` espera a que el DOM esté completo
- Equivalente a `DOMContentLoaded`

**JavaScript puro equivalente:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    console.log('🚀 Formulario listo!');
});
```

---

### 📝 Manejar el Submit del Formulario

```javascript
ez.submit('form', (e) => {
    e.preventDefault();
    // ...
});
```

**Desglose:**
- `ez.submit('form', callback)`: Escucha el evento submit
- `e.preventDefault()`: **Crucial** - evita recargar la página
- Sin `preventDefault()`, el formulario se enviaría de forma tradicional

**JavaScript puro equivalente:**
```javascript
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();
});
```

---

### 🤖 Obtener Respuesta del reCAPTCHA

```javascript
const captchaResponse = grecaptcha.getResponse();
```

**¿Qué es `grecaptcha`?**
- Es un **objeto global** que Google carga
- Viene del script: `<script src="https://www.google.com/recaptcha/api.js">`
- `getResponse()`: Obtiene el token de verificación

---

### ✅ Validar Captcha

```javascript
if (captchaResponse.length === 0) {
    ez.alert('Por favor, completa el reCAPTCHA...');
    return;
}
```

**Lógica:**
- Si `captchaResponse` está vacío (length === 0)
- Significa que el usuario **no marcó** el checkbox
- Mostramos alerta y **salimos** de la función (`return`)

---

### 📦 Obtener Valores de los Inputs

```javascript
const firstName = ez.val('#firstname');
const lastName = ez.val('#lastname');
const email = ez.val('#email');
```

**`ez.val(selector)`:**
- Obtiene el **valor** del input
- Equivalente en JS puro: `document.querySelector('#firstname').value`

**Los 3 campos del teléfono:**
```javascript
const phoneOne = ez.val('#phone-part-one');
const phoneTwo = ez.val('#phone-part-two');
const phoneThree = ez.val('#phone-part-three');
const phone = `${phoneOne}-${phoneTwo}-${phoneThree}`;
```

**Template literal:** Une los 3 valores con guiones.

---

### ✅ Validaciones

```javascript
if (!firstName || !lastName || !email || !message) {
    ez.alert('Por favor, completa todos los campos obligatorios.');
    return;
}

if (!phoneOne || !phoneTwo || !phoneThree) {
    ez.alert('Por favor, completa el número de teléfono completo.');
    return;
}
```

**Operador `||` (OR):**
- Si **cualquiera** está vacío, la condición es verdadera
- `!firstName`: "NO firstName" = firstName está vacío

---

### 📦 Crear Objeto con los Datos

```javascript
const formData = {
    firstName: firstName,
    lastName: lastName,
    fullName: `${firstName} ${lastName}`,
    email: email,
    phone: phone,
    subject: subject,
    message: message,
    captchaResponse: captchaResponse,
    timestamp: new Date().toISOString()
};
```

**Objeto JavaScript:**
- Agrupa toda la información del formulario
- `new Date().toISOString()`: Timestamp actual en formato ISO
- Este objeto se enviará al servidor

---

### 🌐 Enviar Datos al Servidor (POST)

```javascript
ez.post('/submit-form', formData)
    .then(response => {
        ez.log('✅ Respuesta del servidor:', response);
        
        if (response.success) {
            ez.alert('✅ ¡Formulario enviado con éxito!...');
            
            // Resetear formulario
            ez.reset('form');
            
            // Resetear reCAPTCHA
            grecaptcha.reset();
            
            ez.log('✨ Formulario reseteado');
        } else {
            ez.alert('❌ Error: ' + response.message);
            ez.error('Error del servidor:', response);
        }
    })
    .catch(error => {
        ez.error('💥 Error al enviar:', error);
        ez.alert('❌ Error al enviar el formulario...');
    });
```

**Flujo:**
1. `ez.post()`: Envía petición POST al servidor
2. `.then()`: Cuando la respuesta llega
3. Verifica `response.success`
4. Si es exitoso: resetea form y captcha
5. `.catch()`: Si hay error de red o servidor

---

### 🎯 UX: Auto-focus en Campos de Teléfono

```javascript
const phoneInputs = [
    { id: '#phone-part-one', next: '#phone-part-two' },
    { id: '#phone-part-two', next: '#phone-part-three', prev: '#phone-part-one' },
    { id: '#phone-part-three', prev: '#phone-part-two' }
];
```

**Estrategia:**
- Array de objetos con la configuración de cada input
- `next`: A qué input saltar cuando se llena
- `prev`: A qué input volver con backspace

---

### ⌨️ Validar Solo Números

```javascript
ez.on(currentInput, 'input', (e) => {
    // Remover cualquier carácter que no sea número
    let value = e.target.value.replace(/[^0-9]/g, '');
    
    // Limitar a 3 dígitos
    value = value.slice(0, 3);
    e.target.value = value;
    
    // Si se completaron 3 dígitos, saltar al siguiente
    if (value.length === 3 && input.next) {
        const nextInput = ez.$(input.next);
        if (nextInput) {
            nextInput.focus();
        }
    }
});
```

**Desglose:**
- `replace(/[^0-9]/g, '')`: **Regex** que elimina todo excepto números
- `slice(0, 3)`: Limita a 3 caracteres
- `nextInput.focus()`: Pone el cursor en el siguiente input (¡UX excelente!)

---

### ⌫ Backspace: Volver al Anterior

```javascript
ez.on(currentInput, 'keydown', (e) => {
    if (e.key === 'Backspace' && e.target.value === '' && input.prev) {
        const prevInput = ez.$(input.prev);
        if (prevInput) {
            prevInput.focus();
            // Posicionar cursor al final
            setTimeout(() => {
                prevInput.setSelectionRange(prevInput.value.length, prevInput.value.length);
            }, 0);
        }
    }
});
```

**Lógica:**
- Si presionas **Backspace**
- Y el input está **vacío**
- Y hay un input **previo**
- Entonces: vuelve al input anterior y posiciona el cursor al final

**`setTimeout(..., 0)`:** Truco para ejecutar después de que el focus se complete.

---

### 📋 Pegar Número (Paste)

```javascript
ez.on(currentInput, 'paste', (e) => {
    e.preventDefault();
    const pastedText = (e.clipboardData || window.clipboardData).getData('text');
    const numbers = pastedText.replace(/[^0-9]/g, '');
    
    if (numbers.length > 0) {
        // Distribuir los números en los 3 campos
        const input1 = ez.$('#phone-part-one');
        const input2 = ez.$('#phone-part-two');
        const input3 = ez.$('#phone-part-three');
        
        if (input1) input1.value = numbers.slice(0, 3);
        if (input2) input2.value = numbers.slice(3, 6);
        if (input3) input3.value = numbers.slice(6, 9);
        
        // Focus en el último campo con datos
        if (numbers.length >= 9 && input3) {
            input3.focus();
        } else if (numbers.length >= 6 && input3) {
            input3.focus();
        } else if (numbers.length >= 3 && input2) {
            input2.focus();
        }
    }
});
```

**Funcionalidad increíble:**
- Usuario copia "5551234567"
- Lo pega en **cualquier** campo del teléfono
- JavaScript **automáticamente** lo distribuye: 555-123-456
- Y mueve el foco al campo apropiado

---

## 🎓 Ejercicios Prácticos

### Nivel 1️⃣: Básico

1. **Crea un contador:**
   - Botón "+" que incremente un número
   - Botón "-" que lo decremente
   - Muestra el número en pantalla

2. **Cambiar color de fondo:**
   - Botón que cambie el color del body aleatoriamente

### Nivel 2️⃣: Intermedio

3. **Lista de tareas (To-Do List):**
   - Input para agregar tareas
   - Botón para agregar
   - Lista que muestre las tareas
   - Botón para eliminar cada tarea

4. **Validador de formulario:**
   - Validar que email tenga @
   - Validar que contraseña tenga mínimo 8 caracteres
   - Mostrar mensajes de error

### Nivel 3️⃣: Avanzado

5. **Fetch de API:**
   - Hacer petición a una API pública (ej: https://jsonplaceholder.typicode.com/users)
   - Mostrar los datos en una lista
   - Agregar loading mientras carga

6. **Reloj en tiempo real:**
   - Mostrar hora actual
   - Actualizar cada segundo
   - Formato: HH:MM:SS

---

## 📝 Resumen de Conceptos Clave

| Concepto | Palabra Clave | Descripción |
|----------|---------------|-------------|
| **Variable** | `let`, `const` | Almacena datos |
| **Función** | `function`, `=>` | Bloque de código reutilizable |
| **Array** | `[]` | Lista ordenada de elementos |
| **Objeto** | `{}` | Agrupación de propiedades |
| **DOM** | `document` | Representación de HTML |
| **Evento** | `addEventListener` | Reaccionar a acciones |
| **Async** | `async`/`await` | Código asíncrono |
| **Módulo** | `import`/`export` | Dividir código en archivos |
| **Promesa** | `Promise`, `.then()` | Operación futura |
| **Fetch** | `fetch()` | Hacer peticiones HTTP |

---

## 💡 Tips para Memorizar JavaScript

### 🎯 Variables
> **L**et **E**s **T**emporal → `let` puede cambiar
> **C**onst **O**bliga **N**o cambiar → `const` es fijo

### 🎯 Arrays empiezan en 0
> "Los programadores cuentan desde 0, no desde 1"

### 🎯 Async/Await
> **Await** = **Espera** (en español)

---

## 🔗 Siguiente Paso

¡Excelente! Ya conoces JavaScript. Ahora vamos a ver cómo funciona la librería **easyjs**:

### 👉 [04 - EasyJS API Completa](./04-EasyJS-API-Completa.md)

---

## 📚 Recursos Útiles

- [MDN JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript) - Documentación oficial
- [JavaScript.info](https://javascript.info/) - Tutorial completo
- [Eloquent JavaScript](https://eloquentjavascript.net/) - Libro gratuito
- [FreeCodeCamp](https://www.freecodecamp.org/) - Ejercicios prácticos

---

<div align="center">

**[⬅️ CSS Fundamentos](./02-CSS-Fundamentos.md)** | **[Home 🏠](./Home.md)** | **[EasyJS API ➡️](./04-EasyJS-API-Completa.md)**

</div>