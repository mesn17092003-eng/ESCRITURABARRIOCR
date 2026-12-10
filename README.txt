# Un mensaje para tu corazón

## Archivos
- `index.html`: página web adaptable a celulares.
- `citas.json`: colección inicial de mensajes, citas y preguntas de reflexión.

## Ejecutar
No abras `index.html` directamente con doble clic: los navegadores suelen bloquear `fetch()` de archivos JSON locales.
Puedes:
1. Publicar ambos archivos juntos en GitHub Pages o Netlify, o
2. Ejecutar un servidor local desde esta carpeta con `python -m http.server 8000` y visitar `http://localhost:8000`.

## Publicar y crear el QR
1. Sube `index.html` y `citas.json` a un mismo repositorio o proyecto de hosting.
2. Publica el sitio y copia su dirección HTTPS.
3. Abre esa dirección y pulsa “Generar código QR”.
4. Prueba el QR con un teléfono que no esté conectado a tu computadora.

## Sobre la colección y las fuentes
Esta entrega contiene una colección inicial de 20 mensajes por emoción (120 en total). Incluye referencias de las Escrituras y enlaces a páginas oficiales de la Iglesia. Los elementos atribuidos a líderes están identificados expresamente como síntesis y no como citas textuales. Antes de usar públicamente, conviene cotejar la redacción exacta y los datos bibliográficos de cada referencia con la fuente enlazada.

Los fragmentos bíblicos están basados en la Reina-Valera 1909, de dominio público. Las citas breves de Libro de Mormón y Doctrina y Convenios deben consultarse en la edición oficial enlazada. Para no atribuir frases inexactas a líderes, sus entradas son resúmenes del mensaje de los discursos, no comillas textuales.

## Ampliar la colección
Cada emoción es una lista de objetos en `citas.json`. Cada objeto debe tener:
- `texto`
- `referencia`
- `fuente`
- `reflexion`
- `url`

No añadas citas textuales de líderes sin cotejar palabra por palabra el discurso oficial.
