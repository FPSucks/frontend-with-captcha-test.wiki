# 📄 01 - HTML Fundamentos

## 📚 Tabla de Contenidos

1. [¿Qué es HTML?](#qué-es-html)
2. [Estructura Básica de un Documento HTML](#estructura-básica)
3. [Etiquetas Esenciales](#etiquetas-esenciales)
4. [Formularios en HTML](#formularios-en-html)
5. [Atributos Importantes](#atributos-importantes)
6. [Análisis del index.html del Proyecto](#análisis-del-proyecto)
7. [Ejercicios Prácticos](#ejercicios-prácticos)

---

## 🤔 ¿Qué es HTML?

**HTML** significa **H**yper**T**ext **M**arkup **L**anguage (Lenguaje de Marcado de Hipertexto).

### 🏗️ Analogía Simple

Imagina que estás construyendo una casa:
- **HTML** es la **estructura** (las paredes, puertas, ventanas)
- **CSS** es la **decoración** (pintura, muebles, cortinas)
- **JavaScript** es la **funcionalidad** (luz eléctrica, agua, electrodomésticos)

HTML no es un lenguaje de programación, es un lenguaje de **marcado**. Solo define la estructura del contenido.

### 💡 Recuerda
> HTML usa **etiquetas** (tags) para definir diferentes tipos de contenido. Las etiquetas se escriben entre `<` y `>`.

---

## 📋 Estructura Básica

Todo documento HTML tiene esta estructura:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Primera Página</title>
</head>
<body>
    <!-- Aquí va el contenido visible -->
    <h1>¡Hola Mundo!</h1>
</body>
</html>
```

### 📖 Explicación línea por línea:

| Línea | Explicación |
|-------|-------------|
| `<!DOCTYPE html>` | Declara que este documento es HTML5 |
| `<html lang="es">` | Etiqueta raíz, `lang="es"` indica que está en español |
| `<head>` | Contiene **metadatos** (información sobre la página) |
| `<meta charset="UTF-8">` | Define la codificación de caracteres (para acentos, ñ, etc.) |
| `<meta name="viewport"...>` | Hace la página responsive (se adapta a móviles) |
| `<title>` | Título que aparece en la pestaña del navegador |
| `<body>` | Contiene el **contenido visible** de la página |
| `<h1>` | Encabezado de nivel 1 (el más grande) |

### ⚠️ Error Común
```html
<!-- ❌ INCORRECTO: Olvidar cerrar etiquetas -->
<p>Este es un párrafo
<h1>Este es un título

<!-- ✅ CORRECTO: Siempre cierra las etiquetas -->
<p>Este es un párrafo</p>
<h1>Este es un título</h1>
```

---

## 🏷️ Etiquetas Esenciales

### 1️⃣ Encabezados (Headings)

Hay 6 niveles de encabezados, del más grande al más pequeño:

```html
<h1>Encabezado Nivel 1 - El más importante</h1>
<h2>Encabezado Nivel 2</h2>
<h3>Encabezado Nivel 3</h3>
<h4>Encabezado Nivel 4</h4>
<h5>Encabezado Nivel 5</h5>
<h6>Encabezado Nivel 6 - El más pequeño</h6>
```

### 💡 Recuerda
> Solo debe haber **un** `<h1>` por página (es el título principal).

---

### 2️⃣ Párrafos y Texto

```html
<p>Esto es un párrafo de texto.</p>

<strong>Texto en negrita (importante)</strong>
<b>Texto en negrita (visual solamente)</b>

<em>Texto en cursiva (énfasis)</em>
<i>Texto en cursiva (visual solamente)</i>

<br> <!-- Salto de línea -->
<hr> <!-- Línea horizontal -->
```

**Diferencia clave:**
- `<strong>` y `<em>` tienen **significado semántico** (importante para SEO)
- `<b>` y `<i>` son solo **visuales**

---

### 3️⃣ Contenedores

```html
<!-- DIV: Contenedor de bloque (ocupa todo el ancho) -->
<div class="contenedor">
    <p>Contenido dentro del div</p>
</div>

<!-- SPAN: Contenedor en línea (solo ocupa lo necesario) -->
<p>Este es un texto con <span style="color: red;">una palabra roja</span>.</p>
```

**Analogía:**
- `<div>` = Una caja grande que ocupa toda la fila
- `<span>` = Una caja pequeña que se ajusta al contenido

---

### 4️⃣ Enlaces e Imágenes

```html
<!-- Enlace -->
<a href="https://google.com">Ir a Google</a>
<a href="https://google.com" target="_blank">Abrir en nueva pestaña</a>

<!-- Imagen -->
<img src="foto.jpg" alt="Descripción de la imagen">
```

**Atributos importantes:**
- `href`: URL de destino (para enlaces)
- `src`: Ruta de la imagen
- `alt`: Texto alternativo (si la imagen no carga, o para lectores de pantalla)
- `target="_blank"`: Abre en nueva pestaña

---

## 📝 Formularios en HTML

Los **formularios** permiten al usuario enviar información. Son **fundamentales** para aplicaciones web.

### Estructura Básica de un Formulario

```html
<form action="/enviar" method="POST">
    <!-- Campos del formulario aquí -->
</form>
```

**Atributos del `<form>`:**
- **`action`**: URL a donde se envían los datos
- **`method`**: Cómo se envían (`GET` o `POST`)
  - **GET**: Los datos se ven en la URL (para búsquedas)
  - **POST**: Los datos son privados (para formularios de contacto, login)

---

### 🔤 Input: Campo de Texto

```html
<label for="nombre">Tu nombre:</label>
<input type="text" id="nombre" name="nombre" placeholder="Escribe tu nombre...">
```

**Partes importantes:**
- **`<label>`**: Etiqueta descriptiva (hace el formulario más accesible)
- **`for`**: Conecta la etiqueta con el input (debe coincidir con el `id`)
- **`type`**: Tipo de input (text, email, password, number, etc.)
- **`id`**: Identificador único (para CSS y JavaScript)
- **`name`**: Nombre del campo (se usa al enviar el formulario)
- **`placeholder`**: Texto de ejemplo que desaparece al escribir

### 💡 Recuerda
> El atributo **`name`** es obligatorio si quieres enviar los datos del formulario.

---

### 📧 Tipos de Input Comunes

```html
<!-- Texto simple -->
<input type="text" name="nombre">

<!-- Email (valida que sea un email) -->
<input type="email" name="correo">

<!-- Contraseña (oculta los caracteres) -->
<input type="password" name="contrasena">

<!-- Número -->
<input type="number" name="edad" min="0" max="120">

<!-- Teléfono -->
<input type="tel" name="telefono">

<!-- Fecha -->
<input type="date" name="nacimiento">

<!-- Checkbox (casilla de verificación) -->
<input type="checkbox" name="acepto" id="acepto">
<label for="acepto">Acepto los términos</label>

<!-- Radio (selección única) -->
<input type="radio" name="genero" value="masculino" id="masc">
<label for="masc">Masculino</label>
<input type="radio" name="genero" value="femenino" id="fem">
<label for="fem">Femenino</label>
```

---

### 📝 Textarea: Área de Texto

Para mensajes largos:

```html
<label for="mensaje">Tu mensaje:</label>
<textarea 
    id="mensaje" 
    name="mensaje" 
    rows="5" 
    cols="30" 
    placeholder="Escribe tu mensaje aquí..."
></textarea>
```

**Diferencias con `<input>`:**
- Permite **múltiples líneas** de texto
- Tiene etiquetas de apertura **y cierre** (no es auto-cerrada)
- Usa `rows` y `cols` para el tamaño

---

### 🔽 Select: Menú Desplegable

```html
<label for="pais">Selecciona tu país:</label>
<select id="pais" name="pais">
    <option value="">-- Elige una opción --</option>
    <option value="mx">México</option>
    <option value="es">España</option>
    <option value="ar">Argentina</option>
    <option value="co" selected>Colombia</option>
</select>
```

**Atributos:**
- **`selected`**: Opción seleccionada por defecto
- **`value`**: Valor que se envía al servidor (puede ser diferente del texto visible)

---

### 🔘 Button: Botones

```html
<!-- Botón de envío (submit) -->
<button type="submit">Enviar Formulario</button>

<!-- Botón normal (no envía el formulario) -->
<button type="button">Click Aquí</button>

<!-- Botón de reset (borra todos los campos) -->
<button type="reset">Limpiar</button>
```

### ⚠️ Error Común
```html
<!-- ❌ Si no especificas type, por defecto es "submit" -->
<button>Click</button> <!-- Esto enviará el formulario -->

<!-- ✅ Si no quieres enviar, usa type="button" -->
<button type="button">Click</button>
```

---

## 🏷️ Atributos Importantes

### 🆔 id vs class

```html
<!-- ID: Único (solo puede haber uno con ese id en toda la página) -->
<div id="header">Encabezado principal</div>

<!-- CLASS: Reutilizable (muchos elementos pueden tener la misma clase) -->
<div class="card">Tarjeta 1</div>
<div class="card">Tarjeta 2</div>
<div class="card special">Tarjeta 3 con dos clases</div>
```

**Analogía:**
- **id** = Tu número de identificación (único en el país)
- **class** = Tu profesión (muchas personas pueden ser doctores)

### 💡 Recuerda
> Usa **`id`** para elementos únicos.  
> Usa **`class`** para estilos reutilizables.

---

### ✅ required: Campo Obligatorio

```html
<input type="text" name="nombre" required>
```

El navegador **no permitirá** enviar el formulario si este campo está vacío.

---

### 📏 Validaciones con Atributos

```html
<!-- Máximo y mínimo de caracteres -->
<input type="text" name="usuario" minlength="3" maxlength="20">

<!-- Máximo y mínimo de números -->
<input type="number" name="edad" min="18" max="100">

<!-- Patrón personalizado (regex) -->
<input type="text" name="codigo" pattern="[A-Z]{3}-[0-9]{3}">
```

---

## 🔍 Análisis del Proyecto

Ahora vamos a analizar el **index.html** del proyecto línea por línea:

### 📄 Encabezado del Documento

```html
<!DOCTYPE html>
<!-- Comentarios: no se ven en la página, solo en el código -->
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ReCaptcha Implementation</title>
    
    <!-- Enlazar hoja de estilos CSS -->
    <link rel="stylesheet" href="../css/styles.css">
    
    <!-- Favicon (icono de la pestaña) -->
    <link rel="shortcut icon" href="https://www.gstatic.com/recaptcha/api2/logo_48.png" type="image/x-icon">
    
    <!-- Script de Google reCAPTCHA -->
    <script src="https://www.google.com/recaptcha/api.js" async defer></script>
</head>
```

**Puntos clave:**
- `async defer` en el script: Carga el script **sin bloquear** la página
- `../css/styles.css`: Los `..` significan "subir un directorio"

---

### 🎨 Estructura del Body

```html
<body>
    <div class="container">
        <div class="content">
            <!-- Encabezado del formulario -->
            <div id="form-header">
                <h1 class="title">Contact Form</h1>
                <p class="subtitle">Please fill in your information...</p>
            </div>
```

**Observa:**
- Estructura en **capas**: `container` → `content` → `form-header`
- Esto permite un **control preciso** del diseño con CSS
- Usa tanto **id** (`form-header`) como **class** (`title`, `subtitle`)

---

### 📝 El Formulario

```html
<div class="form-container">
    <form action="javascript:void(0)">
```

**¿Por qué `action="javascript:void(0)"`?**
- Normalmente `action` apunta a una URL del servidor
- Aquí lo manejamos con JavaScript, así que usamos `void(0)` para **prevenir el envío tradicional**

---

### 👤 Campos de Nombre

```html
<div class="name-inputs">
    <label for="first_name">Your name:</label>
    <input type="text" name="first_name" id="firstname" placeholder="First Name...">
    <input type="text" name="last_name" id="lastname" placeholder="Last Name...">
</div>
```

**Observa:**
- Un solo `<label>` para ambos inputs
- Usa **Grid CSS** para alinearlos (lo veremos en CSS Fundamentos)
- `for="first_name"` pero `id="firstname"` → ⚠️ **No coinciden** (debería ser igual)

### ⚠️ Error Encontrado
En el código real, el `for` del label dice `first_name` pero el `id` del input es `firstname`. Esto es un pequeño bug, pero no afecta la funcionalidad (solo accesibilidad).

---

### 📧 Campo de Email

```html
<div class="email-inputs">
    <label for="email">Your Email:</label>
    <input type="email" name="email" id="email" placeholder="contact@example.com">
</div>
```

**Puntos clave:**
- `type="email"`: El navegador valida automáticamente que sea un email válido
- `placeholder` muestra un ejemplo del formato esperado

---

### 📞 Campos de Teléfono

```html
<div class="phone-inputs">
    <label for="phone">Phone*:</label>
    <input 
        type="text"
        name="phone-part-one"
        id="phone-part-one"
        max="999" min="0"
        maxlength="3"
        required
        placeholder="XXX"
        inputmode="numeric"
    />
    <p>-</p>
    <input type="text" name="phone-part-two" ... />
    <p>-</p>
    <input type="text" name="phone-part-three" ... />
</div>
```

**Técnica interesante:**
- El teléfono se divide en **3 partes** (XXX-XXX-XXX)
- `maxlength="3"`: Solo permite 3 caracteres
- `inputmode="numeric"`: En móviles, muestra teclado numérico
- Los `<p>-</p>` son los guiones visuales entre números

**¿Por qué no usar `type="tel"`?**
- Porque queremos control estricto de 3 dígitos por campo
- JavaScript manejará la validación y auto-focus entre campos

---

### 🎯 Select de Asunto

```html
<div class="subject-select">
    <label for="">Message Subject*:</label>
    <select name="subject" id="msgsubject">
        <option value="feedback">Feedback</option>
        <option value="order">Order</option>
        <option value="question">Question</option>
        <option value="other" default>Other</option>
    </select>
</div>
```

**Observa:**
- `default` en la última opción (aunque el correcto es `selected`)
- El label tiene `for=""` vacío (⚠️ debería ser `for="msgsubject"`)

---

### 💬 Área de Mensaje

```html
<div class="message-box">
    <label for="message-box">Message*:</label>
    <textarea 
        name="message-box" 
        id="messagebox" 
        placeholder="Message..."
    ></textarea>
</div>
```

**Puntos clave:**
- `<textarea>` permite mensajes largos
- No especifica `rows` o `cols` (el tamaño se controla con CSS)

---

### 🤖 reCAPTCHA

```html
<div class="captcha-container">
    <label for="captcha">Verification*:</label>
    <div class="g-recaptcha" data-sitekey="6LdvhQIsAAAAAAWtd1jmue7G0rLqiHfVHMWSYii2"></div>
</div>
```

**¿Qué es esto?**
- `g-recaptcha`: Clase especial de Google
- `data-sitekey`: Tu clave pública de reCAPTCHA
- El script de Google (en el `<head>`) convierte este div en el checkbox de verificación

---

### 🚀 Botón de Envío

```html
<hr class="separator" />
<div class="button-container">
    <button type="submit" id="submitbtn">Submit Form</button>
</div>
```

**Puntos clave:**
- `type="submit"`: Al hacer click, dispara el evento `submit` del formulario
- JavaScript capturará este evento (verás cómo en JavaScript Fundamentos)

---

### 📜 Script al Final

```html
<script type="module" src="../js/main.js"></script>
</body>
</html>
```

**¿Por qué al final?**
- El navegador lee HTML de arriba a abajo
- Si el script está al principio, podría intentar manipular elementos que aún no existen
- Al final, **garantizamos** que todo el HTML ya está cargado

**`type="module"`:**
- Permite usar `import` / `export` (módulos ES6)
- Es más moderno y organizado

---

## 🎓 Ejercicios Prácticos

### Nivel 1️⃣: Básico

1. **Crea una página HTML simple** con:
   - Un título (h1)
   - Un párrafo de presentación
   - Una imagen
   - Un enlace a tu sitio favorito

2. **Crea un formulario de login** con:
   - Campo de email
   - Campo de contraseña
   - Botón de "Iniciar Sesión"

### Nivel 2️⃣: Intermedio

3. **Crea un formulario de registro** con:
   - Nombre completo
   - Email
   - Contraseña (y "Confirmar contraseña")
   - Fecha de nacimiento
   - Checkbox para "Acepto los términos"
   - Botón de "Registrarse"

4. **Añade validaciones:**
   - Todos los campos requeridos
   - Email válido
   - Contraseña mínimo 8 caracteres

### Nivel 3️⃣: Avanzado

5. **Crea un formulario de encuesta** con:
   - Nombre
   - Edad (número entre 18 y 100)
   - Género (radio buttons)
   - Intereses (checkboxes múltiples)
   - Comentarios (textarea)

---

## 📝 Resumen de Conceptos Clave

| Concepto | Palabra Clave | Descripción |
|----------|---------------|-------------|
| **Etiqueta** | `<tag>` | Elemento HTML que define contenido |
| **Atributo** | `attribute="value"` | Información adicional del elemento |
| **id** | Único | Identificador único por página |
| **class** | Reutilizable | Clase CSS para múltiples elementos |
| **form** | Formulario | Agrupa inputs para enviar datos |
| **input** | Campo | Elemento para entrada de datos |
| **label** | Etiqueta | Describe el input (accesibilidad) |
| **required** | Obligatorio | Campo que no puede estar vacío |
| **placeholder** | Ejemplo | Texto de ayuda en el input |

---

## 🔗 Siguiente Paso

¡Felicidades! Ya conoces HTML. Ahora vamos a aprender cómo **darle estilo** con CSS:

### 👉 [02 - CSS Fundamentos](./02-CSS-Fundamentos.md)

---

## 💡 Tips Finales

### Para Memorizar HTML:
- **H**ay que **T**ener **M**ucha **L**ógica
- **Tags** = Etiquetas (como etiquetas de ropa que dicen qué es)
- **Attributes** = Atributos (características adicionales)

### Recursos Útiles:
- [MDN Web Docs](https://developer.mozilla.org/es/docs/Web/HTML) - Documentación oficial
- [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- [HTML Validator](https://validator.w3.org/) - Valida tu código HTML

---

<div align="center">

**[⬅️ Volver al Home](./Home.md)** | **[Siguiente: CSS ➡️](./02-CSS-Fundamentos.md)**

</div>