# Firefox Glass Theme (Fedora Edition)

![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Firefox](https://img.shields.io/badge/Firefox-128%2B-orange) ![OS](https://img.shields.io/badge/OS-Linux%20%2F%2F%20Fedora-blue)

Tema CSS para Firefox que implementa transparencia global en la interfaz. Permite ver el fondo de escritorio a través del navegador, aplicando capas oscuras para mantener la legibilidad del texto.

Optimizado para **Fedora Linux** (Wayland/GNOME), solucionando bugs gráficos en sitios como YouTube.

![Preview](preview.png)

## ✨ Características

- **Transparencia Real:** La ventana del navegador se vuelve translúcida.
- **Soporte de Wallpaper:** (Opcional) Puedes fijar una imagen de fondo (`fondo.jpg`) para mejorar el contraste visual.
- **YouTube/Google Fix:** Elimina los fondos sólidos que rompen la inmersión en sitios web complejos.
- **UI Minimalista:** Estilizado limpio de la barra de direcciones y menús internos.

## 📋 Requisitos Previos

### Modo de Visualización (Obligatorio)

Es **vital** que Firefox esté configurado en modo oscuro para garantizar el contraste con el texto claro del tema.

- Ajustes > General > **Tema:** Selecciona **Oscuro**.

### Configuración de CSS

Habilita estas opciones en `about:config` para activar el motor CSS y las transparencias:

1.  `toolkit.legacyUserProfileCustomizations.stylesheets` -> **true** (Activa carga de CSS)
2.  `browser.tabs.allow_transparent_browser` -> **true** (Permite canales alfa)
3.  `mozilla.widget.use-argb-visuals` -> **true** (Requerido en Linux)

## 🛠️ Instalación Rápida

Abre una terminal y ejecuta este bloque para instalarlo automáticamente en tu perfil por defecto:

```bash
# 1. Entra al perfil y crea la carpeta chrome
cd ~/.mozilla/firefox/*.default-release/ && mkdir -p chrome && cd chrome

# 2. Clona el repositorio
git clone [https://github.com/TU_USUARIO/TU_REPO.git](https://github.com/TU_USUARIO/TU_REPO.git) .
```
