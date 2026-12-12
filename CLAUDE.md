# RESET · Sitio web

Sitio estático de RESET, la marca de bienestar de Horacio (Paraguay). Un solo `index.html` con su CSS y JS adentro, más imágenes. No hay build: lo que está en el repo es lo que se publica.

**Antes de cambiar cualquier texto, leé `docs/resumen-reset.md`**: marca, tono, productos, precios y decisiones. Si algo choca con lo que diga Horacio, vale lo que diga Horacio. Si falta un dato, preguntá: nunca lo inventes.

## Pendientes
Si Horacio pregunta "¿qué me falta?", "¿qué tengo pendiente?" o algo parecido, leé `docs/pendientes.md` y contestale con esa lista, primero lo que tiene que hacer él. Al terminar cualquier tarea, actualizá ese archivo (tachá lo hecho, sumá lo nuevo, cambiá la fecha) y guardalo en GitHub.

## Cómo trabajar con Horacio
- Hablale en español rioplatense con voseo, simple y sin tecnicismos. No es programador.
- Antes de publicar, mostrale cómo queda (capturas en celular y computadora).
- Juntá los cambios y guardalos en GitHub de una vez: cada push a `main` publica solo en Netlify (https://reset-py.netlify.app) y gasta 15 de los 300 créditos del mes.
- Al terminar una tarea, actualizá `docs/resumen-reset.md` si cambió un precio, un producto o una decisión.

## Reglas que no se rompen en la web
- Sin promesas de salud mental. Aclarar siempre que RESET no reemplaza la terapia ni el diagnóstico.
- Páginas de salud mental: bloque "Cuándo pedir ayuda" con la Línea 155 (gratuita, 24 horas) y el 911.
- Sin testimonios, reseñas, cifras ni "Más elegido" inventados.
- No nombrar a la Lic. Rosanna Acosta ni decir "avalado por una psicóloga".
- La Lic. Silvia Agüero (con diéresis, nunca "Dra.") aparece solo cuando ella lo apruebe.
- No usar "Menos scroll. Más vida." en piezas nuevas: el slogan está en revisión hasta el 20/12/2026.
- No mostrar como disponibles: Agenda 2027, 7 días interactivo, Life Planner, Organizador.
- Nada de James Clear ni "Hábitos Atómicos".

## Contador de visitas y clics (GoatCounter)
Cuenta `resetpy` (https://resetpy.goatcounter.com). Siempre que agregues algo al sitio:
- Toda página nueva lleva, justo antes de `</body>`: `<script data-goatcounter="https://resetpy.goatcounter.com/count" async src="https://gc.zgo.at/count.js"></script>`
- Todo botón o link nuevo de descarga, WhatsApp, Instagram o teléfono lleva `data-goatcounter-click="pagina/seccion/accion"`, en minúsculas y sin tildes. Ejemplos: `guias/mandalas/descarga-celular`, `inicio/reset-14-dias/pedila`. Nunca repitas un nombre.
- Al avisarle a Horacio de un cambio, decile qué nombres nuevos va a ver en GoatCounter.

## Diseño
- Colores: olivo #65745B, salvia #DCE2D2, crema #F3EFE5, gris #343B32, blanco #FFFEFA.
- Tipografías: DM Serif Display (títulos) e Inter (texto), desde Google Fonts.
- Minimalista, calmo, con aire. Pensado primero para el celular.

## Contactos que usa el sitio
- WhatsApp: 0992 775 154 → `https://wa.me/595992775154` (con `?text=PALABRA` para cada producto).
- Instagram: @reset.mental.py
- Palabras clave: RESET (7 días), PAUSA (rumiación), HÁBITOS (lista de espera), MENÚ y NUTRICIÓN.
