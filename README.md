# 🎨 Infografía Interactiva · Top 5 Design Thinking en Educación

Infografía de tipo "De lista" desarrollada en HTML y CSS puro, sin dependencias externas (excepto Google Fonts). Presenta los 5 principales beneficios del Design Thinking como metodología activa de enseñanza en educación superior.

---

## 📁 Estructura del proyecto

```
/
├── design-thinking-infographic.html   # Archivo principal (todo en uno)
└── README.md                          # Este archivo
```

> Todo el código (HTML, CSS y SVG inline) está contenido en un único archivo `.html`, listo para usar sin configuración adicional.

---

## ✨ Características interactivas

### Efecto principal — Ícono circular animado
Cada ícono está construido con dos pseudoelementos CSS (`::before` y `::after`) que representan dos semicírculos. En estado normal se muestran con opacidad reducida. Al hacer hover sobre el ítem, el segundo semicírculo rota `180deg` con `transform: rotate()` y ambos completan un círculo sólido.

### Efecto secundario — Subrayado ondulado
Al pasar el cursor sobre cada ítem, el título revela una línea ondulada animada generada con un SVG codificado en base64 como `background-image`. El movimiento se logra desplazando el `background-position` con `@keyframes waveMove`.

### Animación de entrada
Los 5 ítems aparecen de forma escalonada al cargar la página mediante `@keyframes slideIn` con `animation-delay` incremental.

### Micro-interacciones adicionales
- Badge numérico cambia de `#1F3A5F` a `#4FB3BF` en hover
- Emoji escala suavemente con `transform: scale(1.18)`
- Fondo del ítem se ilumina levemente con color teal translúcido

---

## 🎨 Paleta de colores

| Token       | HEX       | Uso                              |
|-------------|-----------|----------------------------------|
| `--navy`    | `#1F3A5F` | Fondo de header, footer y badges |
| `--teal`    | `#4FB3BF` | Acentos, hover states, ondas     |
| `--light`   | `#E8F1F2` | Fondo de página                  |
| `--white`   | `#ffffff`  | Fondo de la tarjeta principal    |

---

## 🔤 Tipografía

| Fuente             | Uso                        | Peso(s)     |
|--------------------|----------------------------|-------------|
| Playfair Display   | Títulos y heading principal | 700, 900    |
| DM Sans            | Descripciones y UI general  | 300, 400, 500 |

Fuente: [Google Fonts](https://fonts.google.com/)

---

## 🗂️ Contenido

| #  | Título                                          | Emoji |
|----|-------------------------------------------------|-------|
| 1  | Aprendizaje centrado en el estudiante           | 🎯    |
| 2  | Creatividad e innovación                        | 💡    |
| 3  | Trabajo colaborativo                            | 🤝    |
| 4  | Aprendizaje mediante la experimentación         | 🧪    |
| 5  | Pensamiento crítico y resolución de problemas   | 🔍    |

---

## 🚀 Uso

No requiere instalación ni servidor. Solo abre el archivo en cualquier navegador moderno:

```bash
# Opción 1 — doble clic en el archivo
design-thinking-infographic.html

# Opción 2 — desde terminal
open design-thinking-infographic.html        # macOS
start design-thinking-infographic.html       # Windows
xdg-open design-thinking-infographic.html    # Linux
```

### Requisitos
- Navegador moderno con soporte CSS3 (Chrome, Firefox, Edge, Safari)
- Conexión a internet para cargar Google Fonts (solo la primera vez)

---

## ♿ Accesibilidad

- Estructura semántica con `<article>`, `<header>`, `<ul>`, `<li>`, `<footer>`
- Títulos jerárquicos (`<h1>`, `<h2>`) correctamente anidados
- Texto descriptivo real (no decorativo) en todos los elementos
- Contraste de color superior a 4.5:1 en texto principal

---

## 📐 Responsive

La infografía es responsive por defecto:

| Breakpoint  | Comportamiento                              |
|-------------|---------------------------------------------|
| `> 720px`   | Ancho máximo fijo, centrado en pantalla     |
| `≤ 560px`   | Padding reducido, iconos ligeramente menores|

---

## 📄 Fuente académica

> **Design thinking as an active teaching methodology in higher education**
> DOI: [10.3389/feduc.2025.1462938](https://doi.org/10.3389/feduc.2025.1462938)

---

## 👩‍💻 Créditos

**Diseñado por:** Isabel Thibeault Gutarra  
**Desarrollado con:** HTML5 · CSS3 · SVG inline · Google Fonts  
**Generado con asistencia de:** Claude (Anthropic)
