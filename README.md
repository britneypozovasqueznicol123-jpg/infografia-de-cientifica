
<div style="padding: 2rem; text-align: center;">
  <p style="font-size: 14px; color: var(--color-text-secondary); margin-bottom: 1.5rem;">Haz clic para descargar el archivo README.md</p>
  <button id="btn" style="font-size: 15px; padding: 12px 32px; cursor: pointer; border-radius: 8px; border: 1.5px solid #1B4965; background: #1B4965; color: #fff; font-family: sans-serif;">
    Descargar README.md
  </button>
  <p id="msg" style="font-size: 12px; color: var(--color-text-secondary); margin-top: 1rem;"></p>
</div>

<script>
document.getElementById('btn').addEventListener('click', function() {
  const content = `# Infografía Interactiva — Calidad del Agua en Cultivo de Trucha

> Diseñado por **Britney Pozo Vasquez**
> Fuente: *Trout farming focusing on water quality, feeding, growth, and management*

---

## Estructura del proyecto

\`\`\`
infografia-trucha/
├── index.html
├── css/
│   └── estilos.css
├── js/
│   └── tarjetas.js
├── data/
│   └── indicadores.json
├── assets/
│   └── iconos/
│       ├── icono1.svg        ← Oxígeno disuelto crítico
│       ├── icono2svg.svg     ← Oxígeno óptimo para crecimiento
│       ├── icono3svg.svg     ← Variabilidad térmica
│       ├── icono4.svg        ← Toxicidad del amoníaco
│       ├── icono5.svg        ← Impacto de los nitritos
│       ├── icono7.svg        ← Exceso de nitratos
│       ├── icono8.svg        ← Eficiencia alimentaria
│       └── icono9.svg        ← Monitoreo continuo
└── README.md
\`\`\`

---

## Instalación y uso

1. Descarga la carpeta completa del proyecto
2. Mantén la estructura de carpetas intacta
3. Abre \`index.html\` en tu navegador

> Si usas \`fetch()\` para cargar datos o íconos, necesitas un servidor local (ver abajo).

---

## Conexión de archivos externos

### CSS — dentro del \`<head>\`

\`\`\`html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/estilos.css">
\`\`\`

### JavaScript — antes del cierre \`</body>\`

\`\`\`html
<script src="js/tarjetas.js" defer></script>
\`\`\`

### Íconos SVG desde carpeta assets/iconos/

\`\`\`js
// Opción A — etiqueta img (simple)
icon: \`<img src="assets/iconos/icono1.svg" alt="Oxígeno" width="40" height="40">\`

// Opción B — SVG inline con fetch (permite colorear con CSS)
async function loadSVG(path) {
  const res = await fetch(path);
  return await res.text();
}
\`\`\`

### Datos externos — data/indicadores.json

Descomenta en \`tarjetas.js\`:

\`\`\`js
fetch('./data/indicadores.json')
  .then(res => res.json())
  .then(data => renderCards(data))
  .catch(err => console.error('Error:', err));
\`\`\`

---

## Servidor local

Necesario cuando usas fetch() para cargar archivos locales.

| Método   | Comando                        |
|----------|--------------------------------|
| Python 3 | python -m http.server 8080     |
| Node.js  | npx serve .                    |
| VS Code  | Extensión Live Server          |

Luego abre: http://localhost:8080

---

## Paleta de colores

| Rol        | HEX     | Uso                                        |
|------------|---------|--------------------------------------------|
| Principal  | #1B4965 | Encabezados, íconos activos, texto primario|
| Secundario | #62B6CB | Fondos de tarjeta, hover, etiquetas        |
| Acento     | #CAE9FF | Bordes, textos destacados, barras          |

---

## Efectos de interacción

| Efecto           | Disparador    | CSS utilizado                               |
|------------------|---------------|---------------------------------------------|
| Elevación        | hover / focus | transform: translateY(-5px) scale(1.02)     |
| Sombra interior  | hover / clic  | box-shadow: inset 0 0 0 2px #1B4965         |
| Contenido oculto | hover / clic  | max-height: 0 → max-height: 120px           |
| Barra animada    | hover / clic  | width: 0% → width: var(--bar-pct)           |

Todas las transiciones: transition: all 0.3s ease-in-out

---

## Responsive — Mobile First

| Pantalla      | Columnas | Notas                          |
|---------------|----------|--------------------------------|
| < 480px       | 2        | Tipografía y padding reducidos |
| 480px–700px   | 2–3      | Grid auto-fit                  |
| > 700px       | 4        | Vista completa escritorio      |

---

## Accesibilidad

- tabindex="0" en todas las tarjetas para navegación por teclado
- Activación con Enter o Espacio
- h2 con clase sr-only con descripción completa para lectores de pantalla
- aria-label descriptivo en cada tarjeta

---

## Formato de indicadores.json

\`\`\`json
[
  {
    "tag": "Oxígeno disuelto",
    "title": "Umbral crítico de oxígeno",
    "value": "< 3",
    "unit": "mg/L",
    "status": "critical",
    "statusLabel": "Crítico",
    "context": "Umbral fisiológico mínimo en truchas",
    "effect": "Hipoxia severa",
    "impact": "Mortalidad inmediata en condiciones extremas",
    "barPct": "22%",
    "icon": "assets/iconos/icono1.svg"
  }
]
\`\`\`

Valores válidos para status: critical · optimal · warning · info

---

*Última actualización: Abril 2026*
`;

  const blob = new Blob([content], { type: 'text/markdown;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'README.md';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  document.getElementById('msg').textContent = '✓ Descarga iniciada — revisa tu carpeta de Descargas';
});
</script>
