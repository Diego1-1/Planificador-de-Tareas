# Planificador de Tareas — Frontend

Interfaz web interactiva desarrollada con **HTML5**, **CSS3** y **JavaScript modular (ES6+)** para gestionar tareas conectándose a una API REST en Spring Boot. Incluye validación en tiempo real en el cliente, edición en línea, cambio rápido de estado, diseño responsive y pruebas automatizadas con `node:assert`.

## Estructura del proyecto

* `Index.html`: Estructura semántica del formulario y panel de tareas.
* `Css/style.css`: Estilos, insignias de estado y diseño responsive (desktop, tablet, móvil).
* `Js/Script.js`: Lógica de UI, clase `TaskManager`, validaciones y eventos del DOM.
* `Js/api/api.js`: Cliente HTTP (`fetch`) y mapeo de datos con el backend.
* `Js/test/test.js`: Pruebas unitarias y de interfaz con `node:assert` y Mock DOM.

## Características principales

* **Creación y edición de tareas:** Formulario con modo dual (`guardar` / `actualización`) que permite cargar cualquier tarjeta existente con un clic para editar sus datos.
* **Validación en el cliente:** Verificación previa al envío (longitud mínima de campos, fecha de entrega igual o superior al día actual y selección de estado) con resaltado visual de campos inválidos y alertas accesibles (`role="alert"`).
* **Cambio rápido de estado:** Selector integrado en cada tarjeta para alternar entre `POR HACER`, `EN PROCESO`, `REVISIÓN` y `HECHO` con actualización inmediata de insignias visuales.
* **Seguridad en el renderizado:** Construcción dinámica de elementos del DOM mediante `textContent` para prevenir inyección de código (XSS).
* **Diseño Responsive:** Adaptación fluida mediante CSS Grid y Flexbox para escritorio, tablets (`<= 760px`) y dispositivos móviles (`<= 480px`).

## Requisitos y ejecución

1. Levanta el backend (`Planner_Backend`) en `http://localhost:8080` y verifica que la URL base configurada en `Js/api/api.js` apunte a `http://localhost:8080/api/tasks`.
2. Abre el frontend mediante un servidor local (requerido porque `Script.js` se carga como `<script type="module">`):
   * Con la extensión **Live Server** en VS Code (clic derecho sobre `Index.html` → *Open with Live Server*).
   * O desde la terminal en la carpeta `Planner_Frontead`: `npx serve .`
3. Accede desde el navegador a la URL local generada (por ejemplo, `http://127.0.0.1:5500/Index.html`).

## Ejecución de pruebas automatizadas

El proyecto incluye pruebas unitarias sobre `TaskManager` y pruebas de integración de interfaz (creación y eliminación de tarjetas en un DOM simulado) sin dependencias externas:

    node Js/test/test.js

## Autor

**Diego Alejandro Moreno Aldana** — [GitHub](https://github.com/Diego1-1)
