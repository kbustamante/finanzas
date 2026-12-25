# Finanzas de la casa

App del hogar para llevar pagos, ingresos, cuentas y gastos hormiga entre dos personas.

## Cómo está armada

| Parte | Dónde | Qué hace |
|---|---|---|
| Pantallas (este repo) | GitHub Pages → https://kbustamante.github.io/finanzas/ | Todo lo que se ve: pendientes, movimientos, cuentas, resumen |
| Motor | Google Apps Script (dentro de la hoja "Finanzas de la casa") | Guarda los datos, mueve saldos, PIN, alertas por correo, respaldos |
| Datos | Google Sheets "Finanzas de la casa" | Hojas: Movimientos, Cuentas, Apartados, Transferencias |

Las pantallas llaman al motor con `fetch` (POST, `text/plain`) a la URL `/exec` de Apps Script.
Cada llamada lleva el PIN; el PIN se guarda en las Propiedades del script, no en el código.

## Archivos

- `index.html`: la app completa (HTML + CSS + JS, sin dependencias).
- `manifest.json`, `sw.js`, `icon-*.png`: para instalarla en Android como app.

## Versiones

- **v2** (dic 2026): pantallas movidas a GitHub, terminar repetición de una serie, editar "este y los siguientes",
  transferencias entre cuentas, PIN fuera del código, fechas guardadas a mediodía, respaldo semanal, IA separada.
- **v1** (nov 2026): primera versión dentro de Apps Script.
