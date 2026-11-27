# ReUsa · Reto Cero Descartables

Landing Page responsive de **ReUsa**, producto de la startup **EcoPlastic Solutions** (HCI for UX Design, UPC, ciclo 2026-2).
ReUsa convierte el uso del envase propio en el campus en un hábito: el estudiante registra su tomatodo, taza, táper, cubiertos o bolsa con un QR, mantiene su racha, ve el residuo que evita y compite con toda la UPC. La cafetería ve cuántos clientes llegan con su envase y el personal de limpieza reporta cómo está el tacho de plásticos de su zona.

**Sitio publicado:** https://nanixari.github.io/ReUsa-HCI-UPC/
**Repositorio:** https://github.com/nanixari/ReUsa-HCI-UPC

## Estructura

```
index.html      página única con las 20 pantallas del diseño (Figma W01–W20 / M01–M20)
css/styles.css  guía de estilos (Fraunces + DM Sans, paleta ReUsa) y adaptación responsive
js/app.js       interacciones, validaciones, reglas del reto y datos guardados en el navegador
fonts/          tipografías Fraunces y DM Sans (woff2)
img/            ícono del sitio
guia.html       guía de estilos en HTML
```

No requiere instalación: es HTML, CSS y JavaScript. El QR de la cafetería se genera con la librería `qrcode-generator` (cdnjs).

## Datos de prueba

| Dato | Valor |
|---|---|
| Correo de estudiante | cualquier correo `@upc.edu.pe` |
| Código de verificación | `4821` |
| Códigos de los puntos | `3107` (bebedero Pabellón A), `2084` (bebedero Torre C), `7790` (Cafetería Central) |
| DNI del personal | 8 números |
| Código de sede | `5310` |

Los registros, puntos, racha, reportes y la sesión se guardan en el navegador (`localStorage`).

## Historias de usuario core implementadas (30)

| Perfil | Historias |
|---|---|
| Todos | HU01 |
| Estudiante | HU02, HU03, HU04, HU08, HU09, HU11, HU12, HU15, HU16, HU17, HU18, HU19, HU21, HU22, HU25, HU26, HU30, HU31, HU32, HU33, HU34, HU35, HU38 |
| Cafetería | HU05, HU41, HU43 |
| Limpieza | HU06, HU46, HU48 |

## Equipo EcoPlastic Solutions

- Cango Coral, Sting Eli
- Carhua Frias, Adriel Matias
- Guzmán Barría, Piero Omar
- Marín Gárate, Angel Marcelo
- Pinedo Tocas, Ariana Daylith
- Ruiz Calderón, Jaime Johao
