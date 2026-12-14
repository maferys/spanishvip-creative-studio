# Qué tomamos de Lesson Studio

[Lesson Studio](https://github.com/maferys/spanishvip-lesson-studio) produce lecciones en Figma Slides y su método funciona. Este estudio de redes reutiliza el método, no las reglas de lecciones.

## Se adopta

1. **Brief de dirección de arte antes de diseñar.** Concepto, paleta, tipografía, motivo firma y plan por pieza. Se escribe y luego se cumple.
2. **Tipografía y color con método** (`tipografia-y-color`): pares tipográficos con roles claros, paleta 60/30/10 con neutros tintados y un solo acento saturado.
3. **Validador de contraste** (`paleta.py`): 4,5 para lectura y 3 para títulos grandes, antes de construir.
4. **Hoja de prueba**: dos propuestas lado a lado con «¿Qué años? ¡Ñandú! áéíóúü» antes de decidir. El tablero de territorios es esa hoja para redes.
5. **QA por capturas**: cada pieza se revisa con captura antes de entregar (recortes, tildes, contraste, ritmo).
6. **Texto vivo y editable** en Figma, nunca dentro de imágenes generadas.
7. **Assets con licencia clara**, registrados.
8. **Escala tipográfica** y tildes que nunca se cortan.

## No se adopta (o cambia)

- **Regla 5 de Lesson Studio** (prohibido el teal #6CC1B9 y el coral #FF7C42): es solo para lecciones. En redes los colores de marca son la identidad, así que aquí sí se pueden usar.
- **Fidelidad absoluta a un PDF**: en redes el texto se escribe para la pieza, con revisión humana antes de publicar.
- **Logo en todas las piezas**: en redes el logo va donde aporta, no en cada slide (política anti-AI-slop de Mafe).
- **Formato**: 1080×1350 (feed), 1080×1920 (historias y reels), en lugar de 1920×1080.

## Pendiente

Adaptar las skills (`brief`, `tipografia-y-color`, `qa`) y el validador a este repo cuando el territorio esté aprobado. `CLAUDE.md` se escribe después de esa aprobación.
