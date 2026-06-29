# Portafolio Personal

Sitio web de portafolio personal desplegado con **GitHub Pages**.

## Estructura

```
portfolio/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
└── .github/
    └── workflows/
        └── deploy.yml
```

## Despliegue

El sitio se despliega automáticamente en GitHub Pages cada vez que se hace `push` a la rama `main`.

### Activar GitHub Pages (primera vez)

1. Ve a **Settings → Pages** en el repositorio.
2. En **Source**, selecciona **GitHub Actions**.
3. Guarda los cambios.

El workflow `.github/workflows/deploy.yml` se encarga del resto en cada push.

## Desarrollo local

Abre `index.html` directamente en el navegador o usa un servidor local:

```bash
npx serve .
```

## Personalización

- Edita `index.html` para cambiar tu nombre, proyectos y datos de contacto.
- Edita `css/styles.css` para ajustar colores y tipografía.
- Las variables CSS en `:root` controlan la paleta de colores.
