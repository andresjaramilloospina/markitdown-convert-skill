# markitdown-convert-skill

Skill para Claude que convierte documentos heterogéneos a Markdown optimizado para modelos de IA, estima el costo en tokens por proveedor, evalúa la calidad de la conversión, y audita qué contenido visual (figuras, flujogramas, tablas gráficas) quedó excluido del Markdown — sin coste adicional de tokens.

Desarrollada sobre [Microsoft MarkItDown](https://github.com/microsoft/markitdown).

---

## ¿Qué hace?

Ante cualquier documento que se quiera ingresar a un modelo de IA (PDF, Word, PowerPoint, Excel, CSV, HTML, etc.), esta skill responde tres preguntas prácticas:

1. **¿Cuántos tokens costará?** — estimación por Claude, GPT y Gemini.
2. **¿Qué tan fiel quedó la conversión?** — score 0-100 con justificación por archivo.
3. **¿Qué se perdió en el camino?** — inventario de figuras, tablas gráficas y flujogramas que el modelo no verá si recibe solo el Markdown.

La tercera respuesta permite decidir con criterio si entregar el Markdown (más barato, ~2× menos tokens) o el PDF original (necesario cuando hay contenido visual crítico).

---

## Estructura del repositorio

```
markitdown-convert-skill/
├── SKILL.md                  # Instrucciones de uso para Claude
├── scripts/
│   └── convert.py            # Script principal de conversión y auditoría
└── references/
    └── formatos.md           # Tabla de formatos soportados y limitaciones
```

---

## Instalación

### Dependencias Python

```bash
pip install 'markitdown[all]' tiktoken pdfplumber
```

| Paquete | Rol | Sin él |
|---|---|---|
| `markitdown[all]` | Conversión de todos los formatos | La skill no funciona |
| `tiktoken` | Conteo exacto de tokens GPT | Cae a estimación heurística |
| `pdfplumber` | Auditoría de exclusiones en PDFs | La auditoría se omite con advertencia |

### Como skill de Claude

Copiar la carpeta completa a la ruta de skills de su instancia y referenciarla desde el sistema de skills de Claude. El punto de entrada es `SKILL.md`.

---

## Uso del script directamente

### Conversión por lotes

```bash
python scripts/convert.py \
  --input  "<carpeta_con_originales>" \
  --output "<carpeta_de_salida>" \
  [--recursive] \
  [--anthropic-key "<KEY>"]
```

### Navegación de carpetas (modo browse)

Para explorar la estructura de directorios antes de convertir:

```bash
python scripts/convert.py --browse "<ruta>"
```

Devuelve JSON con `current`, `parent`, `dirs`, `supported_files` y `other_files`. Útil cuando la ruta exacta no se conoce de antemano.

### Argumentos

| Argumento | Descripción |
|---|---|
| `--input` | Carpeta con los archivos originales a convertir |
| `--output` | Carpeta donde se graban los resultados (nunca dentro de `--input`) |
| `--recursive` | Recorrer subcarpetas |
| `--anthropic-key` | Clave de API de Anthropic para conteo exacto de tokens Claude |
| `--browse` | Solo listar el contenido de una carpeta y salir (no convierte) |

---

## Salidas

Por cada ejecución se generan tres archivos en `<carpeta_salida>`:

```
<salida>/
├── markdown/
│   └── <archivo>.md          # Un Markdown por cada archivo de entrada
├── REPORTE.md                # Reporte consolidado legible
└── reporte.json              # Mismos datos en JSON para automatización
```

### Contenido del REPORTE.md

- **Resumen de tokens** por modelo (GPT, Claude, Gemini), marcados como exacto o estimado.
- **Detalle por archivo**: bytes originales, tokens, score de calidad y nivel.
- **Justificación de calidad** por archivo con la razón del score.
- **⚠ Contenido excluido del Markdown** (solo PDFs): inventario de imágenes incrustadas, tablas estructuradas no convertidas, y referencias visuales sin contenido en el Markdown. Generado con `pdfplumber` localmente — costo adicional en tokens: **cero**.
- **Nota de exactitud**: indica qué columnas son estimadas y el margen típico (±10-20%).

---

## Guía de decisión: ¿Markdown o PDF al modelo?

| Necesidad | Formato a entregar al modelo |
|---|---|
| Texto de recomendaciones, criterios, evidencia | **Markdown** (mitad de tokens) |
| Tablas de texto plano preservadas por MarkItDown | **Markdown** |
| Flujogramas, diagramas, figuras clínicas | **PDF nativo** |
| Tablas gráficas de celdas no convertidas | **PDF nativo** |
| Ambas cosas en la misma consulta | **PDF nativo** (mayor costo, acceso completo) |

El factor típico de diferencia es **~2× más tokens** con PDF nativo frente a Markdown, por el overhead de procesamiento de imagen por página en los modelos multimodales.

---

## Score de calidad

| Rango | Nivel | Significado |
|---|---|---|
| 85-100 | Excelente | Extracción limpia y estructurada, sin banderas |
| 65-84 | Aceptable | Penalizaciones menores (codificación, jerarquía de títulos) |
| 40-64 | Deficiente | Salida muy corta, tablas perdidas, densidad anómala |
| 0 | Fallida | PDF escaneado sin OCR, archivo cifrado o no extraíble |

Cuando el score es bajo, el campo de justificación indica la acción correctiva concreta (por ejemplo, aplicar OCR con `ocrmypdf` antes de reconvertir).

---

## Formatos soportados

| Categoría | Extensiones |
|---|---|
| Word | `.docx`, `.doc` |
| PowerPoint | `.pptx`, `.ppt` |
| Excel | `.xlsx`, `.xls` |
| PDF | `.pdf` |
| Imágenes | `.jpg`, `.jpeg`, `.png`, `.gif` |
| Audio | `.wav`, `.mp3`, `.m4a` |
| Web / Texto | `.html`, `.htm`, `.xml`, `.json`, `.csv`, `.txt`, `.md` |
| Comprimidos | `.zip` |
| eBook | `.epub` |

Ver `references/formatos.md` para dependencias por formato y limitaciones conocidas (OCR, audio, ZIP recursivo).

---

## Limitaciones conocidas

- **PDFs escaneados**: sin OCR previo, la salida es vacía o mínima. Usar `ocrmypdf` antes de convertir.
- **Transcripción de audio**: requiere backend externo de speech-to-text; sin él, solo se extraen metadatos.
- **Maquetación compleja**: columnas, cuadros superpuestos e imágenes con leyenda incrustada no se preservan.
- **Tokenización**: GPT exacto solo con `tiktoken` operativo y acceso a red; Claude exacto solo con clave de API; Gemini siempre estimado.

---

## Honestidad de cifras

El reporte nunca presenta estimaciones como cifras exactas. Cada columna de tokens está marcada como *exacto* o *estimado*. El margen típico de la heurística es ±10-20% frente al tokenizador real de cada proveedor.

---

## Autor

Andrés Jaramillo Ospina — Cirujano General, Cali, Colombia  
Desarrollado con asistencia de Claude (Anthropic)  
Licencia: MIT
