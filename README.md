# Oyster Chuck — Landing Page

Landing page de una sola página para **Oyster Chuck by Terramare**, servicio de barras crudas (raw bars) para eventos privados.

Archivo principal: `oyster-chuck.html` (autónomo, no requiere instalación ni servidor propio).

---

## 1. Antes de publicar: conecta el formulario

El formulario de contacto envía los mensajes a **contacto@egretta.mx** sin abrir el correo del visitante, usando el servicio gratuito [Web3Forms](https://web3forms.com).

Para activarlo necesitas tu **access key** (es gratis e ilimitada):

1. Entra a https://web3forms.com
2. Escribe `contacto@egretta.mx` y solicita la key. Llega al instante a ese correo. (No hace falta crear cuenta.)
3. Abre `oyster-chuck.html` en cualquier editor de texto.
4. Busca esta línea, cerca del inicio del bloque `<script>`:

   ```js
   var WEB3FORMS_ACCESS_KEY = 'PEGA-AQUI-TU-ACCESS-KEY';
   ```

5. Reemplaza `PEGA-AQUI-TU-ACCESS-KEY` por tu key real (deja las comillas):

   ```js
   var WEB3FORMS_ACCESS_KEY = 'a1b2c3d4-0000-0000-0000-1234567890ab';
   ```

6. Guarda el archivo.

> Mientras la key sea el texto de ejemplo, el envío fallará y mostrará un mensaje de error. En cuanto pegues la key real, el formulario queda funcionando.

---

## 2. Cómo se reciben los mensajes

Cada envío llega a `contacto@egretta.mx` con:

- **Asunto:** `Oyster Chuck / Tipo de Cliente / Nombre Apellido`
- **Cuerpo:** nombre, tipo de cliente (Particular, Empresarial, Wedding Planner o Event Planner), celular, correo y mensaje.
- **Reply-to:** el correo del cliente, así puedes responderle directo con un clic.

---

## 3. Cómo publicar

Es un solo archivo HTML. Súbelo a cualquier hosting estático:

- **Netlify** o **Vercel** — arrastra el archivo (o la carpeta) en su panel; te dan una URL al instante.
- **GitHub Pages** — sube el repositorio y activa Pages.
- **Tu propio servidor / hosting** — copia `oyster-chuck.html` a la carpeta pública. Para que sea la página de inicio, renómbralo a `index.html`.

Solo necesita conexión a internet para cargar las fuentes (Google Fonts) y los íconos (Tabler) desde sus CDN.

---

## 4. Qué incluye la página

- Logotipo "OYSTER CHUCK by Terramare" en fuente Montserrat.
- Botón de idioma **ES / EN** (traduce toda la página, incluido el formulario).
- Secciones: servicios, personalización (upgrades), cobertura y tipos de cliente.
- Botón "Contáctanos aquí" en cada tipo de cliente, que abre el formulario con el tipo ya seleccionado.
- Contacto por **WhatsApp** (442 224 7051) — abre la app en celular o WhatsApp Web en computadora.
- Diseño responsive (se adapta a celular).

---

## 5. Editar textos

Todos los textos en español e inglés están en el objeto `texts` dentro del `<script>`, al final del archivo. Cada bloque (`es:` y `en:`) tiene las mismas claves; si cambias un texto, cámbialo en ambos idiomas.

Datos de contacto a actualizar si cambian:
- Correo: busca `contacto@egretta.mx`
- WhatsApp: busca `524422247051` (formato: 52 + número a 10 dígitos, sin espacios) y `442 224 7051` (el número visible).
