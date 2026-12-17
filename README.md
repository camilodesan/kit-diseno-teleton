# Kit Diseño Teletón

Kit de diseño para Claude Code. Ayuda a crear presentaciones de PowerPoint, documentos de Word y PDF bien diseñados, en español, sobre cualquier tema: piezas de Teletón, de otro trabajo o personales.

Trae un plugin, `diseno-teleton`, con la skill `disenar-pieza`. Claude te pregunta el formato, el estilo y para quién es la pieza, te muestra la estructura, genera el archivo y lo revisa como imagen antes de entregarlo. Si le pasas una pieza existente, crea un archivo nuevo y no toca el original.

No necesitas saber diseñar ni programar.

## Instalación

En la terminal, uno después del otro:

```bash
claude plugin marketplace add camilodesan/kit-diseno-teleton
claude plugin install diseno-teleton@kit-diseno-teleton
```

O pídeselo a Claude Code: "Instala el kit de diseño corriendo estos dos comandos" y pega los comandos. Después cierra Claude Code y vuelve a abrirlo, o abre una sesión nueva.

Para crear los archivos, Claude puede pedirte permiso para instalar las librerías de Python `python-pptx` y `python-docx`. Usa LibreOffice o Chrome para revisar las piezas y convertirlas a PDF (comprobar en tu equipo).

## Cómo se usa

Pídelo con tus palabras, por ejemplo:

- "Arma una presentación de 8 láminas con estética Teletón a partir de este texto"
- "Deja este Word como minuta para jefaturas, estilo institucional sobrio, y pásalo a PDF"
- "Hazme un one-pager en PDF con los colores de mi marca: #1A5FB4 y #F6D32D"
- "Mejora el diseño de esta presentación, estilo minimalista"

También puedes llamarla directo con `/diseno-teleton:disenar-pieza`.

## Estilos

- **Teletón:** rojo y noche de la marca. Solo para piezas de Teletón.
- **Institucional sobrio:** informes formales, directorio, autoridades.
- **Editorial:** historias con fotos, memorias, resultados.
- **Minimalista:** guías, instructivos, presentaciones internas.
- **Temas de `theme-factory`**, si la tienes instalada.
- **Marca propia:** los colores, las fuentes y el logo que traigas.

El kit no trae logos ni fuentes con licencia: si la pieza lleva logo, Claude te pedirá el archivo oficial.

## Skills complementarias

Para sacarle más partido, instala también las skills de documentos y diseño de Anthropic y, si quieres, dos de código abierto de otros autores. Se instalan desde sus repositorios oficiales, no vienen en este kit. Comandos y detalle: [skills-complementarias.md](plugins/diseno-teleton/skills/disenar-pieza/skills-complementarias.md).

## Reglas de oro

1. **No inventar datos:** fechas, cifras, nombres y citas salen del material que entregas. Lo que falta queda marcado como pendiente.
2. **No pegar datos de pacientes ni beneficiarios** que no estén publicados y autorizados, ni datos de salud o de menores de edad en ninguna pieza.
3. **Revisar antes de enviar:** Claude guarda la pieza y te avisa. Nunca la envía ni la publica.

## Cómo actualizar

```bash
claude plugin marketplace update kit-diseno-teleton
claude plugin update diseno-teleton@kit-diseno-teleton
```

Para desinstalar: `claude plugin uninstall diseno-teleton@kit-diseno-teleton`.

## Cómo proponer mejoras

Abre un issue en este repositorio contando qué pediste, qué esperabas y qué pasó. Los issues son públicos: no pegues borradores sin publicar, cifras internas ni datos de personas.

## Créditos

Hecho por Camilo Bustos, con ayuda de Claude.
