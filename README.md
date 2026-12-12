# Evaluación Diagnóstica - Razonamiento Numérico (Cariamanga)

Plataforma de evaluación interactiva, estandarizada, responsiva (PC y móvil) y segura diseñada para Bachillerato General Unificado (BGU) y nivel preuniversitario.

## 🚀 Despliegue en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube estos 4 archivos a la rama principal (`main` o `master`):
   - `index.html`
   - `index.css`
   - `index.js`
   - `README.md`
3. Ve a **Settings > Pages** en tu repositorio de GitHub.
4. En **Source**, selecciona la rama donde subiste los archivos y guarda.
5. GitHub Pages te entregará la URL pública del examen.

## 📋 Características Principales

- **40 Reactivos Estandarizados con Opciones Aleatorizadas**: Cobertura de 11 temas de razonamiento numérico con respuestas distribuidas entre A, B, C y D.
- **Temporizador Estricto de 60 Minutos**: Persistente ante recargas o cierres accidentales mediante `localStorage`.
- **Control de Intentos**: Permite 1 evaluación inicial y máximo 1 intento adicional (2 intentos en total).
- **Renderizado Matemático KaTeX**: Expresiones formateadas dinámicamente con `$ ... $` y `$$ ... $$`.
- **Modo Kiosko, Anti-Fraude y Diseño Móvil**:
  - Exige registro previo de datos y pantalla completa obligatoria.
  - Bloqueo de menú contextual (clic derecho), selección de texto y combinaciones de teclas (`F12`, `Ctrl+C`, `Ctrl+V`, `PrintScreen`, etc.).
  - Detección automática de fuga de foco (`blur` / `visibilitychange`) con auto-envío al acumular 3 infracciones.
  - Interfaz adaptable para smartphones y tablets.
- **Reporte Final Detallado**: Desglose de aciertos, calificación sobre 10, porcentaje, infracciones, descarga en PDF y solucionario paso a paso.