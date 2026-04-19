# Lemoncode Módulo 8 · Cloud · Render (Despliegue Manual)

Ejercicio **opcional** del Máster Frontend de Lemoncode (Módulo 8 — Cloud)
Despliegue **manual** de una aplicación frontend en **Render** como Static Site

## Aplicación desplegada

Este repositorio **no contiene el código fuente**. El servicio en Render
está conectado directamente al repo
[Portfolio](https://github.com/SergioSuarezGil/Portfolio), que contiene la
aplicación real

**URL del despliegue:**
https://lemoncode-mod8-cloud-render-manual.onrender.com

## Arquitectura

- **Tipo de servicio:** Render **Static Site**
- **Plan:** Free
- **Hosting:** CDN global de Render con HTTPS automático

## Configuración en Render

1. [dashboard.render.com](https://dashboard.render.com) → **New → Static Site**.
2. Conectar la cuenta de GitHub y seleccionar el repo
   [Portfolio](https://github.com/SergioSuarezGil/Portfolio)
3. Configuración:
   - **Name:** `lemoncode-mod8-cloud-render-manual`
   - **Branch:** `main`
   - **Build Command:** `npm ci && npm run build`
   - **Publish Directory:** `dist`
   - **Auto-Deploy:** `No`

## Despliegue manual

Como `Auto-Deploy = No`, cada nuevo deploy requiere lanzarse desde el dashboard:

```
1. Dashboard de Render → Static Site → botón "Manual Deploy"
2. Render clona el repo, ejecuta `npm ci && npm run build`
3. Sirve el contenido de `dist/` por CDN
```

## Autor

Sergio Suárez — [@SergioSuarezGil](https://github.com/SergioSuarezGil)
