# Bar La Fuente

Sitio web estático de un bar ficticio, creado como proyecto formativo. Presenta la carta, el menú del día y la información del establecimiento en varias páginas HTML con una hoja de estilos compartida.

## Contenido del sitio

- **Inicio:** presentación del Bar La Fuente.
- **Carta, menú del día, bebidas y raciones:** productos y precios.
- **Alérgenos:** información sobre alérgenos.
- **Eventos y galería:** actividades, fotografías, vídeo y audio.
- **Historia:** trayectoria del establecimiento.
- **Contacto:** datos de contacto y mapa.
- **Reservas y trabaja con nosotros:** formularios de ejemplo.
- **Preguntas frecuentes y aviso legal:** información adicional.

## Tecnologías

- HTML5
- CSS3, con Flexbox y CSS Grid para la distribución adaptable
- Imágenes en `img/` y recursos multimedia en `media/`

No se necesitan dependencias ni un proceso de compilación.

## Cómo abrirlo

Se puede abrir `index.html` directamente en un navegador. Para probarlo mediante un servidor local, desde la carpeta que contiene `sitio-con-errores` ejecuta:

```powershell
cd .\sitio-con-errores
py -m http.server 8000
```

Después, abre <http://localhost:8000>.

## Estructura

```text
sitio-con-errores/
├── index.html
├── alergenos.html
├── aviso-legal.html
├── bebidas.html
├── carta.html
├── contacto.html
├── eventos.html
├── faq.html
├── galeria.html
├── historia.html
├── menu-del-dia.html
├── raciones.html
├── reservas.html
├── trabaja.html
├── css/
│   └── estilos.css
├── img/
└── media/
    ├── ambiente.mp3
    ├── carta-bar-la-fuente.pdf
    ├── presentacion.es.vtt
    ├── presentacion.jpg
    └── presentacion.mp4
```

## Accesibilidad

Las páginas incluyen idioma español, navegación etiquetada, enlace para saltar al contenido, foco visible para teclado y alternativas de texto para las imágenes. El vídeo de Eventos dispone de subtítulos en español y una transcripción; el audio cuenta con una descripción. Los estilos respetan la preferencia del sistema para reducir el movimiento y el modo de colores forzados.

## Formularios y recursos

Los formularios son demostrativos y no están conectados a un servidor. El formulario de reservas usa un enlace `mailto`; el de empleo no envía ni almacena datos. La pista de música del bar no está incluida en `media/`, por lo que esa sección informa que no está disponible.
