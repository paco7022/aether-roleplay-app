# Aether — app de roleplay con personajes de IA

Repositorio del proyecto. De momento contiene **cuatro maquetas de frontend** para elegir dirección visual antes de escribir la app de verdad.

## Ver las maquetas

```bash
# opción 1: abrir el archivo directamente
xdg-open examples/index.html      # macOS: open examples/index.html

# opción 2: servidor local
python3 -m http.server 8080 --directory examples
# luego http://localhost:8080
```

No hay dependencias, ni build, ni node_modules. Cada archivo es HTML + CSS + un poco de JS, y las únicas peticiones externas son las tipografías de Google Fonts (si no cargan, hay fallbacks del sistema).

## Las cuatro direcciones

| # | Nombre | Mundo visual | Tipografía | Rejilla |
|---|--------|--------------|-----------|---------|
| 01 | [Nocturno](examples/01-nocturno.html) | Cine negro: tinta verdosa, latón, retratos 3:4 | Archivo + Newsreader + IBM Plex Mono | Carteles verticales |
| 02 | [Aurora](examples/02-aurora.html) | Cristal y aurora violeta, esquinas muy redondeadas | Sora + Manrope | Fichas horizontales |
| 03 | [Terminal](examples/03-terminal.html) | Consola de fósforo verde y magenta, densa | Chakra Petch + JetBrains Mono | Fichas + índice tipo tabla |
| 04 | [Biblioteca](examples/04-biblioteca.html) | Papel claro, tinta, ultramar y rojo de sello | Instrument Serif + Newsreader + Karla | Fichero editorial |

Cada maqueta incluye las mismas pantallas para que la comparación sea justa:

- **Catálogo**: cabecera con buscador, portada/hero, filtros por etiqueta y rejilla de personajes.
- **Búsqueda y filtros funcionando** sobre los mismos 12 personajes de ejemplo.
- **Chat**: click en cualquier ficha abre la conversación, con panel lateral de memoria, papel del usuario y consumo de contexto. `Esc` vuelve al catálogo.

## Decisiones comunes a las cuatro

- **Retratos generados en SVG** (degradados + silueta, con matiz distinto por personaje). Ninguna imagen externa, así que la maqueta se ve igual sin conexión y sin subir nada. En producción se sustituyen por las imágenes reales de cada personaje.
- **Contenido real, no *lorem ipsum***: doce personajes inventados con su gancho, su descripción, sus etiquetas y sus cifras.
- **Responsive** verificado de 1920 px a 390 px, sin scroll horizontal.
- **Accesibilidad**: foco visible, `aria-pressed` en los filtros, textos alternativos en los retratos y `prefers-reduced-motion` respetado.
- Cada maqueta se compromete con **un solo tema** (tres oscuras, una clara) porque la identidad forma parte de la propuesta; añadir el tema contrario a la elegida es directo, ya que todos los colores están en variables CSS al principio del archivo.

## Siguiente paso

Elegida una dirección (o una mezcla: la rejilla de la 01 con el chat de la 04, por ejemplo), se convierte en componentes reales — Next.js + Tailwind o Vite + React — con la paleta y la escala tipográfica ya definidas en las variables de cada archivo.
