# Velux Agency

Web de una página para Velux Agency (agencia de social media marketing).
Todo está en `index.html`: un único archivo, sin dependencias ni build. Se abre
en el navegador o se sube tal cual a cualquier hosting estático (Netlify,
Vercel, GitHub Pages, un FTP normal).

## Cómo está montada

- **Diseño**: retícula editorial de dos columnas (etiqueta fija + contenido),
  filetes de 1 px, y un tragaluz en perspectiva como único gesto gráfico del hero.
- **Tipografías**: Archivo (titulares), Newsreader (texto corrido) e IBM Plex Mono
  (etiquetas y cifras), servidas desde Google Fonts.
- **Temas**: claro y oscuro. Sigue la preferencia del sistema y respeta un
  `data-theme="light|dark"` en `<html>` si algún día quieres un selector manual.
- **Accesibilidad**: foco visible, `aria` en el menú, y las animaciones se
  desactivan con `prefers-reduced-motion`.
- **Sin analítica ni cookies de terceros**, así que hoy el aviso de cookies
  del pie no necesita banner.

## Qué tienes que cambiar antes de publicarla

Estos valores son marcadores de posición:

| Dónde | Qué |
| --- | --- |
| Sección "Cómo operamos" | Las cuatro cifras (5 cuentas, informe a 7 días, 0 permanencia, 48 h) son compromisos reales: ajústalos a lo que vayas a cumplir. |
| Bloque de contacto | `hola@veluxagency.com`, `+34 600 000 000` y el horario. |
| Pie de página | Los enlaces de Aviso legal, Privacidad y Cookies apuntan a `#`. |
| Preguntas frecuentes | Plazos, preaviso de 30 días y sectores: revísalos para que coincidan con tu contrato. |

## Formulario de contacto

Es estático: al enviar compone un correo con los datos y lo abre en el cliente
de email del visitante, y deja la dirección visible como alternativa. Si
prefieres recibirlo en una bandeja o en un CRM, sustituye el `submit` del script
por un endpoint (Formspree, Basin, una función serverless…) — el marcado del
formulario ya está listo para eso.
