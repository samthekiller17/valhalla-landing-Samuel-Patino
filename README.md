# Valhalla-landing

> Landing page de **Valhalla**, una startup de Medellín que audita la calidad y la seguridad del software de pymes latinoamericanas.

## Tecnologías

- HTML5 semántico
- CSS propio (sin frameworks ni JavaScript)
- Google Fonts: Inter

## Estructura

```
valhalla-landing-Samuel-Patiño/
├── index.html
├── css/
│   └── styles.css
└── assets/
    ├── img/
    └── icons/
```

## Secciones

| Sección | `id` | Contenido |
|---|---|---|
| Encabezado | `#home` | Logo y menú de navegación |
| Hero | — | Título con degradado, descripción y formulario de suscripción |
| Nosotros | `#about` | Texto, botón "Conoce más" e imagen |
| Servicios | `#services` | Publicación, Analítica y Acompañamiento |
| Preguntas y boletín | `#faq` | Preguntas desplegables y formulario del boletín |
| Testimonios | `#testimonials` | Carrusel de opiniones de clientes |
| Pie de página | — | Derechos y enlaces rápidos |

## Características

- **Responsive mobile-first:** una columna en móvil y dos columnas desde 800px. Puntos de corte en 700px, 800px y 900px.
- **Preguntas frecuentes sin JavaScript:** usan `<details>` y `<summary>`. El icono cambia de "+" a "−" al abrir cada pregunta.
- **Carrusel solo con CSS:** desplazamiento horizontal con `scroll-snap`. Los botones 1, 2 y 3 llevan a cada testimonio.
- **Accesibilidad:**
  - Enlace "Saltar al contenido principal".
  - Foco visible con `:focus-visible` para navegar con teclado.
  - Etiquetas `aria-label` y `aria-labelledby` en secciones y menús.
  - Etiquetas ocultas (`.sr-only`) en los campos de correo.
  - El scroll suave se desactiva si el usuario activó "reducir movimiento" en su sistema.
- **Variables CSS** en `:root` para colores, radios y sombras.

## Cómo verlo

1. Clona o descarga el repositorio.
2. Abre `index.html` en el navegador, o usa la extensión **Live Server** de VS Code.

## Autor

Samuel Andres Patiño Perez.