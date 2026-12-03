# ProReformasVLC

Web corporativa para una empresa de reformas de Valencia, desarrollada en equipo por **Minda Huang** y **Ali Lekhal Hanifi** durante las prácticas del Grado Superior en Desarrollo de Aplicaciones Web (febrero–junio de 2026). El historial de commits recoge la autoría de cada cambio.

> Este repositorio es una copia para portfolio del proyecto original ([MiN-115-H/ProReformasVlc](https://github.com/MiN-115-H/ProReformasVlc)), con todo su historial. La demo publicada lleva un aviso visible: **no es la web oficial de la empresa**.

## Qué incluye

- **Web pública**: inicio, empresa, servicios, proyectos (álbumes de fotos por categoría) y contacto.
- **Presupuestos online**: el cliente introduce sus datos, añade conceptos con cantidad y metros cuadrados y obtiene un presupuesto orientativo con IVA, que se guarda y se puede imprimir.
- **Panel de administración**: servicios, álbumes y fotos, tipos de presupuesto, unidades, conceptos y precios, presupuestos recibidos (pendiente, aceptado o rechazado) con albarán imprimible, mensajes de contacto y usuarios.

## Tecnologías

| Parte | Tecnologías |
|-------|-------------|
| Frontend | Vue 3, Vue Router, Tailwind CSS, Vite |
| Backend | PHP 8.4, Laravel 13, Eloquent |
| Datos | MySQL / PostgreSQL / SQLite (migraciones y seeders) |
| Despliegue | Docker, Render, Vercel |

## Estructura

| Carpeta | Contenido |
|---------|-----------|
| `laravel-vue/` | La aplicación final (Laravel + Vue) |
| `web-estatica/` | Primera versión estática en HTML y Tailwind (Netlify) |
| `Front-End/`, `Maqueta Panel de Control/` | Maquetas iniciales |
| `BASE DE DATOS/` | Script SQL de la base de datos |
| `analisis_proreformasvalencia.md` | Análisis de la web anterior de la empresa |

## Ejecutar en local

```bash
cd laravel-vue
composer install
npm install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
composer run dev
```

## Demo

`render.yaml` (en la raíz) publica la aplicación completa en Render como un único servicio con SQLite. Los datos vuelven a su estado inicial cada vez que el servicio se reinicia, y la contraseña del administrador de la demo se genera en Render (variable `DEMO_ADMIN_PASSWORD`).
