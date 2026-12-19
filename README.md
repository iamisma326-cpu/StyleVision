# StyleVision — estilo y outfits asistidos por IA

> Web multipágina de moda: exploración de prendas, combinación de outfits y una herramienta que
> sugiere un look a partir de lo que el usuario elige.

**Demo:** https://style-vision.vercel.app
**Stack:** HTML · SCSS (compilado a CSS) · JavaScript vanilla · sin frameworks ni build de JS

![captura](public/assets/img/hero-modelo.webp)

## Qué incluye

- **Inicio** (`index.html`): hero, propuesta de valor y accesos.
- **Explorar** (`explorar.html`): catálogo por categorías (zapatos, bolsos, mochilas, sneakers, outfits).
- **Herramienta IA** (`herramienta-ia.html`): el usuario elige piezas y la herramienta arma un look.
- **Cómo funciona** (`como-funciona.html`): explicación del flujo.
- **Contacto** (`contacto.html`): formulario y datos.

## Por qué sin framework

El objetivo era demostrar **fundamentos de frontend sin red de seguridad**:

- SCSS con arquitectura real: `variables` → `mixins` → `componentes` → `estilos`. Se compila a
  `public/css/` con source maps, así que se puede auditar el CSS final.
- JavaScript modular con estado en memoria (`public/js/app.js`), sin dependencias externas.
- Imágenes en **`.webp` con fallback `.jpg`**: peso considerablemente menor con la misma calidad.

## Estructura

```
scss/
  variables.scss   colores, tipografía, espaciados
  mixins.scss      breakpoints y utilidades reutilizables
  componentes.scss tarjetas, botones, grids
  estilos.scss     entrada que importa todo
public/
  html/            index · explorar · herramienta-ia · como-funciona · contacto
  css/             CSS compilado (+ .map)
  js/app.js        lógica del catálogo y del generador de outfits
  assets/img/      imágenes en webp/jpg
```

## Cómo correrlo

No necesita instalación: abre `public/html/index.html` en el navegador.

Para recompilar el CSS tras editar el SCSS:

```bash
npm i -g sass
sass scss/estilos.scss public/css/estilos.css
```

## Aprendizajes

- **SCSS bien organizado evita el CSS espagueti**: con variables y mixins, cambiar la paleta es una
  línea, no una búsqueda global.
- **Vanilla JS para un catálogo con filtros**: menos peso y cero dependencias; el coste es escribir
  el render a mano.
- **WebP con fallback**: impacto directo en tiempo de carga en móvil.

---

**Autor:** Carlos Ismael Campos Espinoza · [GitHub](https://github.com/iamisma326-cpu) · [Portafolio](https://ismadev-six.vercel.app)
