# Cómo publicar la página de Lumi en un repositorio nuevo

Esta página es aparte del juego. El juego sigue en `https://aguscruz0715-ctrl.github.io/lumi/` y no se toca.

El nombre sugerido para el repositorio es **`lumi-graficacion`**. La página quedará en:

**https://aguscruz0715-ctrl.github.io/lumi-graficacion/**

**Usa exactamente ese nombre:** el archivo `qr_pagina.png` lleva a esa dirección. Si eliges otro nombre, hay que generar un QR nuevo. (El QR que aparece dentro de la página lleva al juego, no a esta página.)

> Usa **Chrome o Edge** para subir los archivos. En Firefox las carpetas no se subieron la vez pasada.

---

## 1. Crear el repositorio

1. Entra a <https://github.com> con tu cuenta `aguscruz0715-ctrl`.
2. Arriba a la derecha toca **+** → **New repository**.
3. En **Repository name** escribe: `lumi-graficacion`
4. Deja marcada la opción **Public**.
5. No marques nada más y toca **Create repository**.

## 2. Subir los archivos

1. En el repositorio nuevo toca **uploading an existing file**.
2. Abre `C:\Trabajo Graficacion\Lumi_pagina` en el Explorador de Windows.
3. Selecciona **todo lo que hay dentro** (Ctrl+A) y arrástralo a la página de GitHub:
   - `index.html`, `icono.svg`, `qr_pagina.png`, `PUBLICAR.md`
   - la carpeta `img` (4 imágenes)
   - la carpeta `descargas` (`Lumi_proyecto.zip`, `Manual_Tecnico_Lumi.pdf`, `Manual_Usuario_Lumi.pdf`)
4. **Antes de confirmar**, revisa en la lista que aparezcan con su carpeta, por ejemplo `img/menu.jpg` y `descargas/Manual_Tecnico_Lumi.pdf`. Son 11 archivos en total.
5. Toca el botón verde **Commit changes**. El manual técnico pesa 7 MB y tarda un poco.

## 3. Activar GitHub Pages

1. En el repositorio toca **Settings** → **Pages**, en el menú de la izquierda.
2. En **Source** elige **Deploy from a branch**.
3. En **Branch** elige `main` y `/ (root)`, y toca **Save**.
4. Espera 1 o 2 minutos y recarga. Arriba aparecerá: *"Your site is live at https://aguscruz0715-ctrl.github.io/lumi-graficacion/"*.

## 4. Probarlo

Abre la dirección y prueba cada botón: **Abrir el juego**, **Descargar .zip** y **Ver** y **Descargar** de cada manual. También escanea el QR con el celular.

## Si cambias un manual o el proyecto

Entra a la carpeta `descargas` del repositorio, toca **Add file → Upload files**, arrastra el archivo nuevo con **el mismo nombre** y toca **Commit changes**.
