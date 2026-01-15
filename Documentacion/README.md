# IRONMAN - Documentacion

Documentacion comercial y guia de integracion del sistema IRONMAN - Sistema Inteligente de Pagos por Transferencia Bancaria.

## Descripcion

IRONMAN es un sistema que automatiza la recepcion de pagos por transferencia bancaria mediante CVU dinamicos, validacion en tiempo real y conciliacion automatica.

Esta documentacion incluye:

- **Documento Comercial**: Que es IRONMAN, que problemas resuelve, como funciona y beneficios para el negocio
- **Guia de Integracion**: Documentacion tecnica para integrar IRONMAN en tu e-commerce (endpoints, ejemplos, estados, webhooks)

## Demo

Ver documentacion en vivo: [IRONMAN Docs en Netlify](https://tu-sitio.netlify.app)

## Estructura

```
Documentacion/
├── index.html      # Pagina principal con toda la documentacion
├── README.md       # Este archivo
└── netlify.toml    # Configuracion para Netlify (opcional)
```

## Despliegue en Netlify

### Opcion 1: Desde GitHub (Recomendado)

1. Sube este repositorio a GitHub
2. Ve a [Netlify](https://app.netlify.com)
3. Click en "Add new site" > "Import an existing project"
4. Conecta tu cuenta de GitHub
5. Selecciona el repositorio
6. Configura:
   - **Base directory**: `Documentacion` (o dejar vacio si solo subes esta carpeta)
   - **Publish directory**: `.` o `Documentacion`
7. Click en "Deploy site"

### Opcion 2: Drag & Drop

1. Ve a [Netlify Drop](https://app.netlify.com/drop)
2. Arrastra la carpeta `Documentacion` completa
3. Listo! Netlify te dara una URL

## Desarrollo Local

Simplemente abre `index.html` en tu navegador:

```bash
# En Windows
start index.html

# En Mac
open index.html

# En Linux
xdg-open index.html
```

O usa un servidor local:

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (npx)
npx serve .

# Con PHP
php -S localhost:8000
```

Luego visita `http://localhost:8000`

## Navegacion

La documentacion tiene tres secciones accesibles desde el menu principal:

- **Inicio**: Vista general y links a las secciones
- **Producto**: Documento comercial completo
- **Integracion**: Guia tecnica de integracion

Tambien se puede acceder directamente via URL:
- `#comercial` - Documento comercial
- `#integracion` - Guia de integracion

## Tecnologias

- HTML5
- CSS3 (sin frameworks)
- JavaScript Vanilla
- Responsive Design

No requiere build ni dependencias externas.

## Licencia

Este proyecto es parte de la documentacion de IRONMAN.

---

Desarrollado para el proyecto IRONMAN - Sistema de Pagos por Transferencia con integracion Multicuenta (PayCloud)
