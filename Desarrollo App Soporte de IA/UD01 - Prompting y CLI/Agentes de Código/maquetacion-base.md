---
name: maquetacion-base
description: Reglas obligatorias para la creación de proyectos web básicos en clase.
triggers:
  - "crear pagina web"
  - "nueva web"
  - "estructura html"
---

# Estándar de Maquetación Web para Clase

Cuando el usuario pida crear una estructura web o página HTML, debes seguir ESTRICTAMENTE las siguientes reglas:

## 1. Estructura de archivos
- Todo el HTML debe ir en `index.html`.
- Los estilos en `css/styles.css`.
- Los scripts en `js/main.js`.

## 2. Requisitos de HTML
- Usar siempre la etiqueta `<!DOCTYPE html>` e idioma en español `<html lang="es">`.
- Incluir etiquetas meta: `charset="UTF-8"` y `viewport`.
- Usar solo etiquetas semánticas (`<header>`, `<main>`, `<nav>`, `<footer>`). Prohibido usar `<div>` para estructurar la página principal.

## 3. Requisitos de CSS
- Incluir un reset básico al inicio (`* { box-sizing: border-box; margin: 0; padding: 0; }`).
- Usar variables CSS para los colores principales.

---

## 4. Ejemplo práctico de referencia

Cuando se active esta Skill, basate en este modelo para generar los archivos:

Estructura deseada para index.html:
- Incluir header con título y navegación.
- Incluir main con secciones principales.
- Incluir footer con información de copyright.
- Vincular correctamente css/styles.css en el head y js/main.js al final del body.

Estructura deseada para css/styles.css:
- Declarar variables para --primary-color, --bg-color y --text-color.
- Aplicar el reset universal de margin y padding.
- Estilar la fuente base del body.