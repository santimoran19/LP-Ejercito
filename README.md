# Reclutamiento Córdoba — Ejército Argentino

Landing de la División Reclutamiento y Movilización del Ejército Argentino en Córdoba Capital. Junta en un solo lugar lo que necesita alguien que quiere ingresar como Soldado Voluntario: requisitos, beneficios, documentación para descargar y cómo contactarse.

**En línea:** [reclutamientocordoba.vercel.app](https://reclutamientocordoba.vercel.app)

## Qué tiene

- **Portada** con imagen de fondo y accesos directos a requisitos e inscripción.
- **Franja de datos clave**: institución, estado de la inscripción y sede.
- **Requisitos** de ingreso (edad, estudios, salud) y **beneficios** del ingreso.
- **Documentación**: formulario DUPIE, declaración jurada de salud, sus instructivos, la directiva de tatuajes y los links oficiales para pedir los certificados de antecedentes nacional y provincial.
- **Instituciones** de formación: Colegio Militar de la Nación y Escuela de Suboficiales.
- **Contacto** por departamento, teléfonos y dirección.

## Cómo está hecho

HTML, CSS y JavaScript sin librerías ni build. Está pensado primero para el celular, que es desde donde entra la mayoría de la gente, con dos cortes para tablet (640 px) y escritorio (1024 px).

- Colores y tipografía (Saira Condensed) siguen la identidad visual del Ejército y están centralizados en variables CSS.
- La barra de navegación es transparente sobre la portada y se vuelve sólida al bajar; en el celular pasa a menú hamburguesa.
- Las tarjetas aparecen al entrar en pantalla con `IntersectionObserver`.

```
index.html
styles/style.css
scripts/script.js     navegación, menú del celular y animaciones de entrada
images/               fondo de portada y logos
views/                páginas secundarias (inscripción, contacto, ubicación), sin terminar
```

## Verlo en local

No necesita instalar nada: alcanza con abrir `index.html` en el navegador. Como es un sitio estático, se publica tal cual en Vercel, Netlify o GitHub Pages.

## Créditos

Desarrollado por Santiago Morán (2026). Los logos, imágenes e identidad visual pertenecen al Ejército Argentino.
