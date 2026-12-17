> **Reconstrucción experimental iniciada — 2026-11-10:** se está preparando una nueva línea de HERETIC-RONIN desde cero, alineada con la arquitectura de 500M de MINIRONIN/MAXIRONIN. El checkpoint histórico descrito más abajo es únicamente un artefacto heredado para trazabilidad: **no se cargará ni continuará** en la nueva línea. La nueva arquitectura declara 500.141.056 parámetros, con todas las filas de embeddings entrenables, y un byte-level BPE de 32.768 tokens entrenado desde cero sobre particiones train autorizadas. La reconstrucción está en la [PR #29](https://github.com/orbitalronin94/HERETIC-RONIN/pull/29); no se considera terminada ni se promociona ningún modelo hasta validar workflows y holdout.

# HERETIC-RONIN
**English summary:** HERETIC-RONIN is an experimental small-language-model research laboratory studying data quality, large curated corpora, synthetic training data, training efficiency, transfer experiments, and controlled holdout evaluation. Dataset volume and falling training loss are not treated as evidence of model capability.


### MODELO LARGO. MÉTODO CORTO.

*La mosca no necesitaba pureza. Necesitaba sobrevivir.*

HERETIC-RONIN es un laboratorio experimental para estudiar cuánto aprendizaje puede extraerse de modelos pequeños mediante corpus amplios, entrenamiento eficiente, transferencia y evaluación comparativa.

Su principio es sencillo: **experimentar sin reverencia, medir sin indulgencia**. Un conjunto de datos grande no equivale automáticamente a un conjunto bueno; un checkpoint que reduce la pérdida no demuestra por sí solo más capacidad.

---

## Estado actual

| Elemento | Estado verificado |
|---|---|
| Estudiante experimental | 500.102.144 parámetros |
| Corpus Drosophila versionado | 50.000 filas sintéticas candidatas; no es la biblioteca completa |
| Estructura | 10 shards JSONL de 5.000 filas |
| Dominios actuales | Matemáticas, álgebra, lógica, programación, física, química, probabilidad, estadística, economía e ingeniería |
| Naturaleza del lote actual | Sintético y procedimental; no corpus gold |
| Corpus admitido tras auditoría source-scoped | 260.971 documentos únicos (261.039 examinados, 68 excluidos); 703.593.871 bytes de texto admitidos: base RONIN-IA 680.665.972 + Cosmopedia curada 22.927.899. Auditoría combinada [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447). |
| Objetivo de biblioteca | 500 GB de datos admitidos y trazables (objetivo, aún no alcanzado) |
| Promoción de datos | Nunca automática por volumen |
| Evaluación | Holdout separado; nunca se incorpora al entrenamiento |
| G-0 global para nuevas admisiones | **BLOQUEADO** hasta inventariar y auditar todos los splits validation/test/benchmark/holdout |

**Importante:** las 50.000 filas actuales se generaron mediante plantillas procedimentales. Los IDs distintos garantizan filas identificables, no diversidad semántica ni corrección independiente. El lote sirve como material experimental, pero no debe describirse como 50.000 ejemplos humanos verificados ni como 50.000 capacidades distintas. La propia ficha del lote documenta esta limitación.



**Alcance de G-0 (revisión 2026-11-25):** la run [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447) es source-scoped, no una auditoría completa de todos los splits protegidos. El script `scripts/audit_heretic_training_corpus.py` solo importa el artefacto train de RONIN-IA y los candidatos suministrados explícitamente; las 120 preguntas sintéticas no equivalen al inventario completo de validation/test/benchmarks/holdouts. El `training_authorized=true` histórico solo se aplica a ese subconjunto. **Ningún candidato nuevo puede pasar a admitted/training_eligible** hasta superar el G-0 completo.

## Biblioteca de datos

La biblioteca versionada se organiza en `data/`:

- `data/sources/registry.json`: catálogo de fuentes, licencias, revisiones y estado de curación.
- [`data/datasets/README.md`](data/datasets/README.md): inventario operativo de datasets admitidos, candidatos y cuarentena.
- `data/drosophila/`: corpus experimental local actualmente versionado.

- `data/drosophila/parts/`: shards JSONL de entrenamiento.
- `data/drosophila/README_01301_51300.md`: ficha y limitaciones del lote sintético de 50.000 filas.

**Drosophila es el nombre del corpus experimental, no un filtro temático biológico.** La biblioteca es generalista y multidominio. La cola de curación vigente está en [`data/drosophila/CURATION_QUEUE_2026-11-06.md`](data/drosophila/CURATION_QUEUE_2026-11-06.md); las fuentes, licencias declaradas y gates de adquisición se registran en [`data/sources/registry.json`](data/sources/registry.json). Los manifiestos train-only de RONIN-IA se recuperaron con hashes verificados. La auditoría source-scoped combinada [run 42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447) examinó 261.039 documentos (256.305 de la base RONIN-IA + 4.734 de Cosmopedia v0.1), excluyó 68 extremos duplicados y dejó 260.971 documentos admitidos. Los 4.734 textos Cosmopedia aportan 22.927.899 bytes; sumados a los 680.665.972 bytes de la base, el inventario admitido asciende a 703.593.871 bytes. La comprobación de 120 preguntas es un diagnóstico sintético, no un benchmark externo. Papers conserva alcance de autorización interna únicamente.

La biblioteca crecerá hacia **500 GB**, no hacia un número fijo de ejemplos. El tamaño anunciado por una fuente no equivale a bytes descargados ni a bytes admitidos. Mantendremos contadores separados para bytes remotos anunciados, bytes descargados, bytes íntegros, bytes tras deduplicación y bytes finalmente admitidos. Cada nuevo lote debe conservar, como mínimo:

1. Fuente y URL de origen, licencia y condiciones de redistribución.
2. Hash del material original y del shard procesado.
3. Dominio, idioma, fecha de adquisición y método de extracción.
4. Esquema validado, filas válidas y filas rechazadas.
5. Deduplicación exacta y aproximada frente a toda la biblioteca existente.
6. Filtros de calidad, contaminación, privacidad y seguridad.
7. Muestreo de revisión humana y resultados de auditoría.

### Estados de admisión

- **candidate:** descargado o generado; todavía no acreditado.
- **screened:** ha superado validaciones automáticas y controles de duplicados.
- **reviewed:** ha pasado revisión estratificada de contenido y procedencia.
- **admitted:** cumple licencia, trazabilidad, calidad y controles de contaminación.
- **rejected:** excluido con motivo registrado.

Solo los ejemplos `admitted` pueden entrar en el corpus de entrenamiento por defecto. Los candidatos no revisados no deben mezclarse silenciosamente con los admitidos.

## Objetivo de expansión: 50 GB → 500 GB

La expansión se realizará por lotes incrementales y reproducibles. La prioridad es incorporar corpus amplios con licencias permisivas verificables, procedencia conservada y diversidad real de dominios e idiomas. El volumen se mide en bytes reales, no se infiere a partir de tokens, número de filas ni tamaño anunciado por el Hub.

### Fuentes grandes registradas

El manifiesto [`data/sources/registry.json`](data/sources/registry.json) mantiene las fuentes, revisiones, licencias, restricciones, planes de adquisición y estado de admisión. Los primeros candidatos son:

- **FineWeb**: ODC-By 1.0; el subconjunto `sample-350BT` se documenta en torno a 388 GB. La licencia de la base de datos no convierte automáticamente cada página web de origen en contenido libre; se conservan los avisos y la procedencia.
- **DCLM-Baseline**: CC-BY-4.0; corpus anunciado en torno a 7,2 TB. Se seleccionarán shards acotados y se conservará atribución.
- **Common Pile v0.1**: unos 8 TB agregados de dominio público y fuentes abiertas; solo se admiten componentes con licencia individual comprobada.
- **The Stack v1.1**: unos 6 TB near-deduplicated de código con 193 licencias permisivas; cada archivo mantiene su licencia original, SPDX y atribución. No se trata como una licencia global única.

Estas cifras son tamaños publicados por los mantenedores, no bytes que ya estén almacenados en este repositorio. Todas las fuentes permanecen en estado candidato hasta fijar revisión, descargar, verificar hashes, deduplicar y auditar.

Orden de trabajo:

1. Inventariar fuentes y verificar licencias en la fuente primaria.
2. Adquirir lotes pequeños y registrar su procedencia antes de procesarlos.
3. Normalizar a un esquema JSONL común sin borrar metadatos.
4. Ejecutar validación estructural, deduplicación y filtros de calidad.
5. Auditar muestras estratificadas; rechazar fuentes que no superen los controles.
6. Integrar únicamente lotes admitidos y actualizar el manifiesto y este README.
7. Repetir hasta alcanzar 500 GB **admitidos**, no simplemente anunciados o descargados.

No se afirmará que se alcanzó el objetivo hasta que un inventario reproducible mida los bytes admitidos, publique hashes, atribuciones, auditorías y el destino de almacenamiento.

## Entrenamiento y evaluación

Los experimentos se ejecutan mediante GitHub Actions. Los workflows y scripts versionados son la fuente de verdad; este README describe el estado y las reglas, no promete una receta fija de entrenamiento.

El experimento de 500M sobre los shards Drosophila de 50k está definido en [`drosophila-50k-500m-multiseed.yml`](.github/workflows/drosophila-50k-500m-multiseed.yml). El experimento de continuación sin tutor y comparación pareada se mantiene en su workflow específico. Cada resultado debe enlazar el run y sus artefactos; no se considerará exitoso hasta inspeccionar checkpoint, logs y reporte.

Reglas experimentales:

- Separar estrictamente entrenamiento, validación y holdout.
- Comparar antes/después con los mismos IDs, configuración y condiciones.
- Registrar semilla, pasos, configuración, hashes, tiempo y recursos.
- Informar resultados por dominio y cambios de predicción.
- No promocionar checkpoints ni corpus por pérdida de entrenamiento o tamaño.
- Conservar resultados negativos y fallos de ejecución.

## Arquitectura del estudiante

El experimento de 500M utiliza una arquitectura de **500.102.144 parámetros**. Es un estudiante experimental, no una afirmación de capacidad equivalente a un modelo de 500M entrenado a gran escala. La calidad se juzga por evaluaciones externas y controles reproducibles.

## Filosofía del laboratorio

RONIN-IA y HERETIC-RONIN exploran métodos distintos. HERETIC acepta datos heterogéneos, síntesis y recetas agresivas, pero no confunde velocidad con evidencia. La herejía consiste en probar caminos no convencionales; no en rebajar los criterios para declarar una victoria.

> La única herejía imperdonable sería dejar de medir porque el resultado nos gusta.

---

## Licencias

El código de este repositorio se distribuye bajo MIT. Los datasets, checkpoints, modelos docentes y materiales externos conservan sus propias licencias, atribuciones y restricciones. La licencia MIT del repositorio no sustituye ni amplía los derechos sobre esos materiales.

**Almacenamiento:** no se subirán cientos de gigabytes al historial Git. El repositorio conservará manifiestos, scripts, hashes y reportes. Los datos binarios deberán residir en un almacenamiento externo versionado (por ejemplo, Hugging Face Datasets o un bucket de objetos compatible con S3) cuando exista un destino y credenciales configurados. GitHub Actions se utilizará para adquisición por lotes y auditorías acotadas, no como almacenamiento permanente de 500 GB.

## Biblioteca heredada y ampliación open source

### RONIN-IA: corpus que debe heredarse

El inventario de origen de RONIN-IA (6-11-2026) declara **286.464 documentos train scoped**; la cifra de 286.468 del README de origen difiere en cuatro registros NASA que el artefacto más reciente retiene por mismatch:

| Fuente | Train scoped | Derechos / límite |
|---|---:|---|
| CoVoST 2 translation-only | 270.244 | CC0-1.0; solo texto de traducción, no audio |
| ScienceVerse | 7.103 | CC-BY-4.0 / CC0 por documento; atribución por DOI |
| Mathlib4 | 8.498 | Apache-2.0; payload train-only recuperado y SHA-256 verificado |
| Literatura española | 608 | Licencia por fuente; solo train |
| NASA NTRS file-reviewed | 2 train (+4 retenidos) | Solo payloads cuyo hash/bytes coinciden con la atestación |
| Papers propios | 9 | Autorización para entrenamiento interno; no implica redistribución |

Estos 286.464 documentos son **elegibles por partición y manifiesto de origen**. La auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447) examinó el train-only RONIN-IA más la tranche Cosmopedia v0.1 suministrada expresamente, pero no enumeró todos los splits protegidos del repositorio. Por tanto, no superó el G-0 global: la autorización histórica se limita a ese subconjunto exacto y no habilita candidatos nuevos. El importador materializó 286.464 registros en el [artefacto train-only 42283514919](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42283514919) (288.668.608 bytes de artefacto). Incorpora los 8.498 registros Mathlib4 y los dos NASA train exactos. Cuatro NASA siguen retenidos por mismatch de atestación/payload; no se fuerzan a train. El estado y los bloqueos exactos se mantienen en [data/imports/README.md](data/imports/README.md).

**Regla de entrenamiento:** se heredan todas las particiones train que superen sus gates; validation, test y holdout permanecen aislados. No se reconstruyen splits perdidos a partir del dataset upstream ni se sustituyen hashes por otros calculados después.

### Nuevas bibliotecas open source prioritarias

La ampliación no se limita a fuentes sintéticas ni a Common Crawl. Se buscarán fuentes especializadas, descargables y complementarias:

| Fuente | Dominio / idioma | Licencia declarada | Adquisición prevista |
|---|---|---|---|
| [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu) | Texto educativo general, inglés | ODC-By 1.0 | Shards acotados y fijados por revisión |
| [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) | Web multilingüe, 1.000+ idiomas | ODC-By 1.0 | Priorizar español, catalán e inglés |
| [OpenWebMath](https://huggingface.co/datasets/open-web-math/open-web-math) | Matemáticas, inglés | ODC-By 1.0; aplicar también términos de Common Crawl | Corpus matemático deduplicado |
| [Cosmopedia v0.1](https://huggingface.co/datasets/HuggingFaceTB/cosmopedia) / [v2](https://huggingface.co/datasets/HuggingFaceTB/smollm-corpus) | Libros de texto, educación y ciencia | Apache-2.0 (v0.1); ODC-By 1.0 (v2) | Configs educativos y deduplicación cruzada |
| [The Stack v1.2](https://huggingface.co/datasets/bigcode/the-stack) | Código, 358 lenguajes | Licencia original por archivo; versión 1.2 incorpora exclusiones adicionales | Solo archivos con SPDX permitido; respetar opt-outs |
| [Common Pile v0.1](https://huggingface.co/collections/common-pile) | Ciencia, libros, referencia y texto general | Mixta por fuente constituyente | Solo componentes con licencia y procedencia individual verificadas |
| [Wikipedia dumps](https://dumps.wikimedia.org/) | Enciclopedia multilingüe | CC BY-SA / GFDL según contenido y versión | Conservar atribución, historial/licencia y obligaciones share-alike |
| [Project Gutenberg](https://www.gutenberg.org/) | Literatura y libros, principalmente inglés | Dominio público en EE. UU. para la mayoría; revisar país y aviso por obra | Obras individualmente verificadas |

**Primera adquisición ejecutada:** [run 42283763295](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42283763295) descargó 20.000 filas train de cuatro fuentes, con 97.008.625 bytes de texto y un artefacto de 36.722.816 bytes:
- FineWeb-Edu: 5.000 documentos.
- OpenWebMath: 5.000 documentos.
- Cosmopedia v0.1 (`auto_math_text`): 5.000 documentos.
- Cosmopedia v2: 5.000 documentos.

Las cuatro revisiones inmutables y los SHA-256 están en `data/sources/registry.json` y en el artefacto del run. La comprobación local inicial encontró 0 duplicados exactos entre esas 20.000 filas y 0 coincidencias exactas con las 120 preguntas del holdout. **No es una admisión:** la near-deduplicación, la auditoría de benchmark, la revisión humana y la comprobación de derechos por contenido siguen pendientes; el manifiesto marca `training_authorized=false`.

La licencia de una colección **no borra los derechos de cada documento**. ODC-By no convierte automáticamente cada página web en obra libre; Common Pile no tiene una licencia universal; The Stack conserva licencias por archivo. Ningún candidato cuenta como admitido por aparecer en esta tabla. La fuente primaria, su revisión inmutable, split, atribución y SHA-256 deben quedar registrados antes de usarlo.

### Entrenamiento experimental actual — 500 pasos

El piloto [run 42358300901](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42358300901) ejecuta 500 pasos de optimizador en tramos reanudables de 50. Comenzó antes de que Cosmopedia v0.1 superara la auditoría source-scoped, por lo que **no debe contabilizarse como entrenamiento con Cosmopedia**: consume el corpus base RONIN-IA ya autorizado (680.665.972 bytes). La admisión de Cosmopedia queda disponible para una siguiente ejecución, que deberá descargar el artefacto curado, verificar su SHA-256 y consumir el manifiesto/auditoría correspondientes.

La auditoría combinada [run 42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447) incluyó 4.734 filas Cosmopedia y 256.305 registros base. Detectó 9 grupos/hits exactos y 68 pares SimHash; los 68 índices excluidos pertenecen al tramo base anterior al inicio del bloque Cosmopedia, por lo que los 4.734 registros curados quedaron dentro del subconjunto autorizado. No hubo coincidencias exactas con las 120 preguntas sintéticas. Esto no demuestra ausencia semántica de contaminación ni certifica la exactitud de cada afirmación matemática.

Los próximos workflows deben mantener la comparación pareada antes/después, hashes de checkpoint, evaluación por dominio y separación estricta de holdout. No se promociona un checkpoint por pérdida de entrenamiento o por el mero hecho de haber ingerido más texto.

La cifra de 500 GB sigue siendo un objetivo de biblioteca, no una cantidad ya descargada. Los workflows y sus artefactos son la fuente de verdad; este README no declara un entrenamiento completo antes de que finalicen todos los tramos.


### Nueva fuente en adquisición — Data Provenance Initiative

El importador incorpora un piloto adicional de hasta 5.000 documentos de [Data Provenance Initiative filtered](https://huggingface.co/datasets/common-pile/data_provenance_initiative_filtered). La licencia se filtra por registro desde `metadata.license` (MIT, Apache-2.0, BSD, CC-BY-4.0 y CC0); se conservan URL de licencia, dataset de origen y procedencia. La ficha informa de 3,51 millones de filas, pero advierte de errores de metadatos y posible license laundering. Por tanto, este lote seguirá como candidato no admitido hasta revisión independiente, deduplicación global, holdout y muestra humana. La ampliación está implementada en `scripts/acquire_open_source_candidates.py`; su ejecución se realiza en GitHub Actions.


## Expansión multilingüe de transcripciones — 2026-11-07

Se añade una nueva tranche de bibliotecas de texto obtenidas de transcripciones, sin descargar ni conservar audio:

- **VoxPopuli (CC0-1.0):** seis configuraciones de idioma (español, inglés, alemán, francés, italiano y polaco), hasta 10.000 transcripciones *gold* de `train` por idioma. Se proyectan las columnas `normalized_text`, `is_gold_transcript` y `language`; se excluyen audio, identificadores de hablante, género, acento y splits validation/test. El corpus completo declara 1.255.237 filas y 18 idiomas, pero la adquisición de esta tanda está limitada a 60.000 filas. [Ficha y licencia](https://huggingface.co/datasets/facebook/voxpopuli) · [Repositorio oficial y licencia CC0 de los datos](https://github.com/facebookresearch/voxpopuli).
- **LibriSpeech ASR (CC-BY-4.0):** hasta 25.000 transcripciones de `train.clean.100` y 25.000 de `train.clean.360`. Solo se proyecta la columna `text`; quedan fuera audio, IDs de hablante/capítulo y cualquier split de validación o test. Se conserva la atribución a Panayotov et al. y OpenSLR. [Ficha del dataset](https://huggingface.co/datasets/openslr/librispeech_asr) · [Licencia y splits oficiales](https://openslr.org/12/).

**Límite de esta tranche:** hasta 110.000 registros candidatos (60.000 VoxPopuli + 50.000 LibriSpeech). La descarga fija el commit SHA de cada fuente y publica SHA-256 por archivo/configuración. Los filtros de transcripción gold y de columnas se aplican antes de serializar. Son candidatos, no datos admitidos: deben superar deduplicación cruzada, auditoría de holdout, revisión humana por idioma y comprobación final de atribución/calidad. No se habilita su uso en el entrenamiento ni se suman bytes admitidos automáticamente.

Fuentes oficiales consultadas: VoxPopuli documenta CC0 para los datos y 18 idiomas con transcripción; OpenSLR declara CC BY 4.0 para LibriSpeech. La biblioteca mantiene las licencias y procedencias por fuente, sin asumir que el permiso de una fuente cubre otras.


### Ampliación de adquisición v2 — 2026-11-07

La siguiente tranche amplía los límites de descarga sin relajar la admisión: hasta 20.000 textos científicos de arXiv (paper_text, solo licencias por artículo CC-BY-4.0 o CC0), hasta 20.000 textos de libros revisados por pares de DOAB (solo CC-BY-4.0 explícito en metadatos), hasta 15.000 secciones por fuente de Pressbooks y LibreTexts (solo CC-BY-4.0), y hasta 10.000 artículos biomédicos PubMed (CC-BY-4.0/CC0). Son máximos candidatos, no bytes adquiridos ni admitidos; los totales reales se medirán desde los manifiestos SHA-256.

La adquisición también corrige un error de sintaxis Python (true en lugar de True) que hacía fallar el script antes de iniciar cualquier descarga. Se elimina el disparador desde ramas experimentales para evitar ejecuciones duplicadas y se amplía el límite de tiempo a seis horas. CCCC queda fuera de la descarga activa: la muestra pública inspeccionada expone URL/procedencia, pero no el campo de licencia por registro que exige el filtro actual; no se aceptará hasta resolver ese mapeo.


## Corpus efectivo auditado — 2026-11-07

El corpus base ya consumido por entrenamientos anteriores comprende **256.237 documentos y 680.665.972 bytes** tras la auditoría [42288107561](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42288107561). La auditoría combinada posterior [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447) añadió Cosmopedia v0.1 curada: 4.734 documentos y 22.927.899 bytes. Resultado del subconjunto auditado: 261.039 examinados, 68 excluidos y **260.971 documentos / 703.593.871 bytes contabilizados**; no es el inventario completo de validation/test/benchmark/holdout. El piloto de 500 pasos [42358300901](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42358300901) arrancó antes de esa admisión y no consumió Cosmopedia. Los 120 ítems de holdout son un diagnóstico sintético, no un benchmark público; los derechos y autorizaciones siguen limitados por fuente.


### Nueva tanda de corpus documental (en adquisición, no admitida)

La siguiente ampliación incorpora tres candidatos de alto volumen: Spanish-PD-Books (52,1 GB publicados; se fijan dos shards (1,18 GB comprimidos) para una primera muestra), opiniones judiciales CourtListener/docketx (8,47 GB; CC0 declarado y opiniones públicas) y 76 libros OpenStax (159 MB; CC-BY-4.0 declarado por el dataset, pendiente de comprobar la licencia por libro/edición). Sus registros y gates están en `data/sources/registry.json`; los artefactos se separarán por fuente. **No se suman al corpus entrenable hasta superar revisión humana, procedencia/licencia, deduplicación global y control de holdout.**


### Candidatos de escala y patrimonio documental

Se incorporan a la adquisición experimental Common Corpus de Pleias (2,27 billones de tokens declarados, con licencia/procedencia por documento y filtro exacto), English-PD (362 GB; títulos pre-1884 según la ficha) y Spanish-PD-Newspapers (48,6 GB; corpus histórico OCR). Se toman shards limitados para inspección, no el corpus entero. Ninguno cuenta como entrenable hasta revisión de derechos por obra, OCR, muestras, deduplicación global y holdout. Detalles: `data/datasets/README.md` y `data/sources/registry.json`.


### Nuevas fuentes multilingües en evaluación

La siguiente tanda añade un slice de libros públicos en portugués brasileño y un slice cultural de German Commons. Ambos son **candidatos**, no datos entrenables: el primero requiere verificación de procedencia/obras y OCR; el segundo exige que cada licencia documental sea exactamente CC0-1.0 o CC-BY-4.0, rechazando licencias mixtas, BY-SA, NC, ND y desconocidas. El inventario operativo y los gates están en [data/datasets/README.md](data/datasets/README.md) y [data/sources/registry.json](data/sources/registry.json).


## Ampliación de fuentes — 2026-11-07

Las PR [#21](https://github.com/orbitalronin94/HERETIC-RONIN/pull/21) y [#22](https://github.com/orbitalronin94/HERETIC-RONIN/pull/22) ya están integradas. El recolector ahora prepara slices candidatos de PubMed filtrado por licencia individual, OpenThoughts3, OpenR1-Math, IFM Code/Math, CourtListener, OpenStax, Common Corpus, English-PD, Spanish-PD-Books, Spanish-PD-Newspapers, libros públicos en portugués brasileño y German Commons. Estas fuentes **no están admitidas todavía**: sus bytes no se suman al inventario ni se habilitan para entrenamiento hasta descargar, verificar integridad, revisar muestras y derechos, deduplicar globalmente y escanear el holdout.

## Estado de adquisición — 2026-11-07 14:20 CET

El inventario admitido sigue en **260.971 documentos / 703.593.871 bytes** (671,0 MiB), equivalente al **0,1407 %** del objetivo decimal de 500 GB. En esta ejecución no se ha admitido ningún byte nuevo.

La [run 42357699240](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42357699240) terminó sin alcanzar el umbral de 6,8 GB de candidatos: generó 531.963 filas y 1.670.605.627 bytes JSONL candidatos; el artefacto ZIP mide 749.837.081 bytes y su SHA-256 es `e58188d5ca788df5f330905996a5592896f090fa1f19088ac7edae728f6eb1de`. El manifiesto declara `training_authorized=false`; **0 filas y 0 bytes se añaden al corpus admitido**. Las revisiones y los hashes SHA-256 por fuente están registrados en `data/sources/registry.json`.

La [run 42366207131](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42366207131) seguía en streaming al actualizar este informe y usa el commit anterior al endurecimiento de licencias; su salida seguirá siendo candidata. Tras integrar la [PR #23](https://github.com/orbitalronin94/HERETIC-RONIN/pull/23), el commit [7f0e539](https://github.com/orbitalronin94/HERETIC-RONIN/commit/7f0e539069222682924588bf23d3fe124b9e2b1b) incorpora filtros exactos y fail-closed por registro, con 8 pruebas unitarias superadas en la [run 42377093318](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42377093318). La [run 42377212260](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42377212260) quedó en cola por la exclusión mutua de adquisición y usará ese código cuando pueda empezar.

La PR #18 del catálogo de 100 bibliotecas sigue sin integrar y no es mergeable; su diff no conecta el catálogo al script de adquisición ni acredita licencias de payload por registro. No se cuentan sus entradas como descargas ni como admisiones. Ningún candidato nuevo se atribuye al entrenamiento.

El detalle por fuente, sus licencias, manifiestos y condiciones de admisión está en [`data/datasets/README.md`](data/datasets/README.md) y [`data/sources/registry.json`](data/sources/registry.json).


Como nueva vía biomédica primaria, se ha registrado [PMC Open Access Subset](https://pmc.ncbi.nlm.nih.gov/tools/openftlist/) para un piloto futuro limitado a licencias exactas CC-BY-4.0/CC0-1.0 por artículo, usando OAI-PMH/Cloud oficiales y respetando sus límites de recuperación. No se ha descargado ni admitido material; BY-SA/BY-ND/NC, licencias desconocidas y contenido de terceros quedan fuera. El detalle y los gates están en `data/sources/registry.json`.


## Curación externa — revisión 2026-11-08

La última adquisición candidate-only [42379525699](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42379525699) produjo 780.527 filas y 4.505.001.697 bytes JSONL según su manifiesto, pero no superó la auditoría source-scoped y dejó parciales no reconciliados. **Admisiones nuevas: 0 bytes.** El inventario admitido sigue en 260.971 documentos / 703.593.871 bytes. Detalles, hashes y bloqueos: [inventario de datasets](data/datasets/README.md).

## Adquisición interrumpida y tranches diarias — 2026-11-09

La [run 42488804804](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42488804804) se ejecutó con la versión anterior del recolector y agotó el límite de seis horas antes de publicar artefactos. Los logs permiten reconciliar 17 slices completos: **629.527 filas candidatas y 2.436.847.391 bytes JSONL**. Tres slices fallaron por no alcanzar su mínimo de filas (LibreTexts, arXiv `paper_text` y LibriSpeech `train.clean.100`). No hubo artefacto ni manifiesto final; los payloads quedaron en el runner efímero y no son recuperables. **Admisiones nuevas: 0 documentos / 0 bytes.** Los hashes por slice reportados en los logs quedan en `data/sources/registry.json`, marcados como no re-verificables contra un artefacto ausente.

La versión actual del workflow divide la lista fija de fuentes en **cuatro tranches deterministas** por índice módulo 4. La ejecución diaria selecciona una tranche y `workflow_dispatch` permite seleccionar explícitamente los grupos 0–3. Cada fuente completa persiste el manifiesto candidato de forma incremental y el workflow intenta publicar el último estado aun si una fuente posterior falla. Todo sigue en `candidate_not_admitted`: la partición por tranches mejora recuperación y duración, pero no sustituye auditoría de derechos, deduplicación global, revisión humana ni G-0/holdout.

El inventario admitido no cambia: **260.971 documentos / 703.593.871 bytes**, equivalente al **0,1407 %** del objetivo de 500 GB. No se suman filas candidatas ni bytes efímeros.

### Nuevo candidato de biblioteca: EUR-Lex / CELLAR

Se ha registrado EUR-Lex/CELLAR como candidato multilingüe de legislación de la UE. No hay descarga ni admisión: los documentos jurídicos son reutilizables salvo condiciones especiales, el contenido editorial/resúmenes/textos consolidados propiedad de la UE se identifica como CC-BY-4.0 y los metadatos como CC0-1.0. Terceros y documentos con condiciones particulares quedan excluidos hasta revisión. [Aviso legal](https://eur-lex.europa.eu/content/legal-notice/legal-notice.html?locale=en) · [CELLAR/SPARQL](https://op.europa.eu/en/web/cellar/cellar-data/metadata/knowledge-graph). El estado y los gates están en `data/sources/registry.json`.


## Adquisición candidate-only — 2026-11-10

La [run 42737780473](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42737780473) completó la tranche 2/4: **152.449 filas candidatas en 7 slices y 1.144.332.790 bytes JSONL**. El artefacto ZIP tiene 397.069.719 bytes y digest SHA-256 de GitHub Actions `22428d0ae88ac63b8fc0a6887126390f3372d485beea795f0afeb11a3b38f2c9`. Fallaron tres slices: Spanish-PD-Books (954/1.000 filas mínimas), Spanish-PD-Newspapers (shard `0041.parquet` ausente) y German Commons political (0/500 filas). **Admisiones nuevas: 0 documentos / 0 bytes**; no se ejecutaron deduplicación cruzada, G-0/holdout ni aprobación humana. El inventario admitido permanece en **260.971 documentos / 703.593.871 bytes (0,1407 % de 500 GB)**. El detalle por fuente y los hashes están en [data/datasets/README.md](data/datasets/README.md) y [data/sources/registry.json](data/sources/registry.json).

La revisión también detectó que el artefacto contiene el directorio completo de staging y que el repositorio es público: los artefactos públicos de Actions son accesibles a lectores del repositorio. Por tanto, ese ZIP no equivale a una cuarentena privada. Además, `review_candidate_samples.py` imprime extractos de texto en los logs públicos del job, que tampoco son una cuarentena privada. No se ha borrado ni cancelado nada; el riesgo queda registrado para corregir el almacenamiento antes de publicar nuevos payloads no revisados.


### Corrección de publicación de candidatos — PR #30

La [PR #30](https://github.com/orbitalronin94/HERETIC-RONIN/pull/30) se integró en el commit [ca3fb47](https://github.com/orbitalronin94/HERETIC-RONIN/commit/ca3fb4714bbf94eb0cfe16b384ac04ef05cae3d6), validado por la [run 42830396419](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42830396419): compilación y suite de seguridad correctas, sin descargar datasets. En repositorios públicos, las futuras ejecuciones suben solo `OPEN-SOURCE-MANIFEST.json`; shards y muestras completos solo se publican si el repositorio es privado. El script de muestras deja de imprimir extractos en los logs y muestra únicamente recuentos. El trigger de push de adquisición queda limitado a `main`; los PR ejecutan solo validación.

La exposición histórica no desaparece: el artefacto [13737479716](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42737780473/artifacts/13737479716) figura con expiración **2027-02-08** en los metadatos de GitHub; los extractos también están en el log del job, pero su fecha exacta de retención no se ha verificado. No se han borrado artefactos ni cancelado workflows. La adquisición que ya se había disparado desde la rama antes de restringir el trigger ([run 42830186561](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42830186561)) continúa bajo la política de manifiesto público solamente; el push de `main` ([run 42830458157](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42830458157)) espera la exclusión mutua.


### Descubrimiento documental — Parlamento de Austria (2026-11-10)

Se ha localizado una fuente primaria adicional en alemán: los protocolos estenográficos del Nationalrat y Bundesrat. La ficha oficial los clasifica como *freie Werke* solo para esos dos tipos de protocolo; los metadatos/listas API están bajo CC BY 4.0. Se registra como **candidata de descubrimiento**, no como adquisición ni admisión: 0 filas y 0 bytes medidos. Quedan pendientes snapshot inmutable por documento, privacidad/terceros, revisión de calidad, deduplicación global y G-0. Detalles en [la cola de curación](data/drosophila/CURATION_QUEUE_2026-11-06.md).


### Candidato francés — debates de la Assemblée nationale (2026-11-10)

Se ha localizado el recurso oficial `an-comptes-rendus` de la XVII legislatura, con textos de debates en francés y XML. La ficha y la página oficial del Hackathon lo etiquetan como Licence Ouverte; el PDF enlazado identifica la versión 1.0. Se permite adaptación/uso comercial con atribución, pero los datos personales y derechos de terceros quedan excluidos salvo las bases expresamente previstas. Se registra como candidato, no como admisión: 0 descargas y 0 bytes. Faltan snapshot/hash, revisión de privacidad/terceros, deduplicación y G-0. [Ficha oficial](https://data.assemblee-nationale.fr/travaux-parlementaires/debats) · [licencia](https://data.assemblee-nationale.fr/content/download/28755/file/Licence_Ouverte.pdf).


## Curación de fuentes jurídicas — 2026-11-11

Se han incorporado al registro como candidatos de descubrimiento, sin descargas ni bytes admitidos, la API de legislación consolidada del BOE (LicenseRef-BOE-Reuse-2024) y la API Légifrance/DILA (LicenseRef-Etalab-Open-License-2.0). Ambas permiten reutilización comercial bajo condiciones de atribución, pero mantienen exclusiones de terceros y datos personales; Légifrance exige acceso PISTE/OAuth y deja fuera de la primera fase la jurisprudencia. El Bundestag queda bloqueado por falta de licencia explícita del payload. GovInfo queda bloqueado hasta aclarar derechos territoriales fuera de EE. UU. y excluir contenido de terceros.

La última adquisición [run 42976034496](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42976034496) se canceló al límite de seis horas: produjo 145.000 filas y 484.058.841 bytes JSONL en el runner, pero solo publicó el manifiesto. El payload fue efímero y **no se conserva**; 0 bytes admitidos. Se ajusta la partición del workflow de cuatro a ocho grupos para reducir el tamaño de cada ejecución y evitar repetir el timeout. El total admitido permanece en 703.593.871 bytes (0,141 % de 500 GB).


## Fuentes nórdicas — 2026-11-11

Se registra Stortinget como candidato noruego bajo LicenseRef-NLOD-2.0: la licencia oficial permite uso comercial y modificaciones, pero excluye datos personales sin base jurídica, confidencialidad y derechos de terceros. No hay payload descargado; se excluyen desde el inicio endpoints de personas, biografías, fotos y aportaciones de audiencias. [Condiciones](https://data.stortinget.no/om-datatjenesten/bruksvilkar/) · [NLOD 2.0](https://data.norge.no/nlod/no/2.0).

Folketinget queda bloqueado para actas: aunque sus términos generales permiten uso comercial y adaptación, la cláusula específica de las actas reserva derechos de colección a los oradores y limita las modificaciones; además, los borradores cambian sin marcar cada revisión. [Condiciones oficiales](https://www.ft.dk/dokumenter/aabne_data).


---

## Curación de biblioteca — estado verificado a 12/11/2026

- Biblioteca admitida contabilizada: **703.593.871 bytes** (671,0 MiB), según la última auditoría source-scoped [run 42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447).
- Objetivo: 500.000.000.000 bytes decimales; progreso **0,141 %**.
- Última adquisición: [run 43176267906](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43176267906), 170.000 filas / 462.861.425 bytes JSONL generados en un runner efímero. Solo se retuvo el manifiesto; 0 bytes staged durable y **0 bytes admitidos nuevos**.
- ILO y Australia se han añadido como fuentes discovery-only; Canada Justice Laws pasa a candidata discovery-only tras verificar que la ficha oficial del recurso bulk XML y el LICENSE.md del repositorio de payload, fijado en 855cdfc65207a6906c414e09a77d7f93267c5356, declaran OGL Canada v2.0; no se ha descargado ni admitido contenido.

El detalle de hashes, estados por fuente, límites de licencia, artefactos y controles pendientes está en [data/datasets/README.md](data/datasets/README.md) y [data/sources/registry.json](data/sources/registry.json). Los tamaños efímeros o anunciados nunca se suman a la biblioteca admitida.

## Curación de biblioteca — actualización verificada 2026-11-13

- **Admisiones nuevas:** 0. Total acumulado: **703.593.871 bytes** / 260.971 documentos; **0,140719 %** de 500 GB (auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447)).
- [Run 92](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43298985874): 35.000 filas / 945.924.928 bytes JSONL efímeros; solo manifiesto durable, 0 staged/admitidos. [Run 93](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43383222519): 73.736 filas / 807.461.935 bytes efímeros, repetición exacta del grupo 6 de run 87; 0 contenido único, 0 staged/admitidos. Hashes y fallos por fuente constan en `data/datasets/README.md` y el registro.
- Nuevas fuentes discovery-only: Eurostat y publicaciones OECD posteriores a 2024-07-01 con CC-BY-4.0 por obra. OpenThoughts3 queda held/desactivado hasta resolver procedencia y derechos upstream por fila.
- La rotación de ocho grupos se corrige para cubrirlos una vez cada 48 horas. El workflow no adquiere por `push`.
- En este repositorio público, el workflow exige `HERETIC_STAGING_PASSPHRASE` para descargar; sin el secreto solo genera un manifiesto `blocked_storage_gate`. Con él, el payload se cifra antes del artefacto público y se elimina el plaintext del runner. No se ha creado ni modificado ningún secreto.

Ningún candidato pasa a `training_eligible` hasta completar revisión de licencias/procedencia, calidad, privacidad, malware, deduplicación global, contaminación de holdout y G-0.


**Fortaleza del secreto de staging:** en repositorios públicos el workflow solo descarga si `HERETIC_STAGING_PASSPHRASE` tiene al menos 32 caracteres; GPG usa AES-256, SHA-512 S2K y control de integridad. Sin ese mínimo, el lote se bloquea antes de descargar.


## Curación de biblioteca — actualización verificada 2026-11-14

- **Admisiones nuevas:** 0. Total acumulado: **703.593.871 bytes** y 260.971 documentos, según la última auditoría source-scoped [run 42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447); progreso **0,140719 %** de 500 GB.
- [Run 102](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43568604566) terminó correctamente, pero el preflight bloqueó la adquisición antes de descargar: el repositorio es público y HERETIC_STAGING_PASSPHRASE estaba ausente o por debajo de 32 caracteres. Resultado: 0 filas, 0 bytes remotos/descargados/comprimidos medidos, 0 bytes staged y 0 admitidos. Solo se publicó el manifiesto [artifact 14103293875](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43568604566/artifacts/14103293875), 653 bytes ZIP, SHA-256 88c9315417f8f9cb6531c0ed8df6b7b9bb79d240bae86163c94bef75753fb5da; JSON interno 871 bytes, SHA-256 0a917a1e504cddc4373d3f5d0be3d3b74f24e47d71bc765236bbfcdfa9b658c7.
- **EuroVoc 4.24** se registra como candidato discovery-only: tesauro multidisciplinar en 24 lenguas oficiales de la UE y tres lenguas de países candidatos. Las distribuciones archivadas de 2020 aparecen como CC0-1.0, pero no se extrapola esa licencia al paquete 4.24 actual; falta confirmar la licencia de la distribución exacta antes de adquirir.
- **HUDOC / TEDH** queda bloqueado: los términos oficiales limitan la reproducción de textos a uso privado o información/educación relacionada con las actividades del Tribunal y sin cobro; otros usos, especialmente comerciales, requieren permiso previo por escrito. No se descargó.

Ningún candidato pasa a training_eligible. Los gates de licencia por activo, privacidad, seguridad, near-dedup global, contaminación de holdout y G-0 siguen siendo obligatorios.


## Curación 2026-11-14 — EEA Datahub y FAO

- **EEA Datahub / WISE**: candidato discovery-only, limitado a dos registros cuyos metadatos identifican expresamente CC-BY 4.0 y al EEA como titular: WISE Statistics–Nutrients (DOI 10.2909/c6e353a2-c004-41eb-b0c1-5a2a1da5ef3b) y WEI+ country-scale 2023 (DOI 10.2909/3c13b52b-36e5-44bc-a07f-8389d43dfd3b). La política del EEA advierte que parte de los datos fuente pertenece a terceros y puede estar sujeta a acuerdos/licencias propios; se exige rastrear los flujos WISE SoE/WISE-6 y excluir componentes externos no aclarados. No se ha descargado ningún payload.
- **FAO Publications**: bloqueado bajo los términos por defecto, que limitan la reutilización a estudio/investigación/docencia y productos no comerciales; reproducción, traducción y adaptación requieren solicitud de permiso. Solo se reconsiderará una obra concreta con licencia compatible o autorización escrita que cubra el uso previsto.
- Admisiones nuevas: **0 documentos / 0 bytes**. Ambos registros permanecen training_authorized=false y no cuentan hacia el objetivo de 500 GB.


- [Run 101](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43496984977), grupo 3/8: el preflight bloqueó antes de descargar por falta de HERETIC_STAGING_PASSPHRASE (mínimo 32 caracteres). 0 filas, 0 bytes remotos/descargados/comprimidos medidos, 0 staged y 0 admitidos. Artefacto [14071464119](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43496984977/artifacts/14071464119): ZIP 653 bytes, SHA-256 cddd161c01910852db6083f15ed157b2b4c6e2ad38308fa5ddc070b9767205b6; JSON interno 871 bytes, SHA-256 2829acd2e3d3d88cd5d58aa573fff9cfc9c9067d45dc1035e09e1c190c488b26. Hash del ZIP recalculado localmente y coincidente con GitHub; no hubo payload ni shards.


## Curación 2026-11-15 — legislación británica y registro del Consejo de la UE

- **legislation.gov.uk**: nuevo candidato discovery-only para texto legislativo central del Reino Unido y jurisdicciones descentralizadas, con OGL-UK-3.0 cuando el aviso del activo lo confirma. Se excluyen datos personales, derechos de terceros, logos/insignias y excepciones por activo. El contenido derivado de EUR-Lex queda fuera de este registro y se rige por la entrada EUR-Lex ya existente. Las contribuciones de Westlaw y British History Online requieren sus atribuciones específicas. La API expone XML versionado; cada URI/fecha, esquema y respuesta deberá fijarse y hashearse. No se ha descargado payload.
- **Council of the European Union — public register**: nuevo candidato discovery-only. La Decision (EU) 2017/1842 permite reutilización comercial y no comercial de documentos públicos producidos/held por el Consejo, con atribución y sin distorsión; excluye derechos de terceros y regímenes de acceso de Estados miembros, y se somete a privacidad y seguridad. Las condiciones adicionales por tipo de documento y el alcance de adaptación/entrenamiento deben verificarse por activo. No se ha descargado payload.
- Ambos registros: `training_authorized=false`, `count_toward_admitted_bytes=false`, filas y bytes no medidos. No son admisiones.
- [Run 43687908071](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43687908071), grupo 1/8: el preflight bloqueó antes de descargar porque el repositorio es público y `HERETIC_STAGING_PASSPHRASE` estaba ausente o por debajo de 32 caracteres. Manifiesto [artifact 14150964444](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43687908071/artifacts/14150964444), ZIP 653 bytes, SHA-256 `a2bea5f0df4fdf616328872d3774265066685b7afea70ade5ef5db260dfc516d`; JSON interno 871 bytes, SHA-256 `5a29c6d9b12146e5ba7b8e76a7a849275303a6c7e21b61ab0907fca8eb78c437`. El manifiesto declara `blocked_storage_gate`, 0 filas, 0 bytes y `training_authorized=false`.
- Admisiones nuevas: **0 documentos / 0 bytes**. Total acumulado sin cambios: **703.593.871 bytes / 260.971 documentos**, progreso **0,140719 %** de 500 GB; referencia [auditoría source-scoped 42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447).


## Curación 2026-11-15 — European Parliament Think Tank / EPRS

- Añadido **European Parliament Think Tank / EPRS** como candidato discovery-only, limitado a publicaciones cuya propia página indique expresamente CC-BY-4.0 y titularidad de la Unión Europea. Hay ejemplos verificables en publicaciones de 2025 y 2026 sobre derechos de autor/IA y retención de datos. El aviso legal general del Parlamento no se trata como una licencia CC-BY universal: cada obra debe revisarse, y figuras, tablas, citas y anexos de terceros se excluyen salvo autorización independiente.
- Se preservarán código EPRS, autoría, fecha, DOI/ISBN, idioma, página de copyright, PDF/HTML exacto y SHA-256. Sin descarga ni bytes medidos en esta ejecución.
- El candidato permanece `training_authorized=false` y `count_toward_admitted_bytes=false`; faltan revisión de cada obra, terceros, privacidad, muestras y G-0.


## Curación y descubrimiento — 2026-11-16

- **Open Research Europe** añadido como candidato discovery-only, limitado a artículos cuya propia página declara CC-BY-4.0. La política de la plataforma indica que la versión exacta de CC BY se muestra bajo el resumen y que el copyright suele permanecer en el autor o institución. Se excluyen figuras, tablas, citas, anexos y datos de terceros sin licencia independiente. Para calidad, solo se considerarán versiones con revisión por pares completada y resultado aprobado; los artículos pendientes de revisión no son entrenables. [Política editorial](https://ore.eu/editorial-policies/) · [Cómo publica](https://ore.eu/how-publishing-works) · [Ejemplo de aviso CC-BY-4.0 por artículo](https://ore.eu/ore/article/view/1453).
- El candidato no se ha descargado: revisión DOI/version, derechos de terceros, privacidad, revisión por pares, muestras y G-0 pendientes. `training_authorized=false`, `count_toward_admitted_bytes=false`.
- [Run 117](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43821600133), grupo 5/8: preflight de almacenamiento bloqueado por falta de `HERETIC_STAGING_PASSPHRASE` de al menos 32 caracteres. 0 filas, 0 bytes descargados, 0 bytes staged y 0 admitidos. Manifiesto [14204298738](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43821600133/artifacts/14204298738), 653 bytes; SHA-256 del artefacto según metadatos de GitHub: `48650002b2d9f35b79cfb96df40186235259ce507596d35681489879abd7ca0f` (no recalculado independientemente en esta ejecución).
- El total admitido no cambia: **703.593.871 bytes / 260.971 documentos**, **0,140719 %** del objetivo de 500 GB. No se suman candidatos, manifiestos ni tamaños anunciados.


## CORDIS — candidato discovery-only (2026-11-16)

Se ha registrado CORDIS únicamente para noticias y *Thematic Packs* editoriales cuya titularidad de la UE y aviso aplicable CC-BY-4.0 se confirmen en cada elemento. El aviso legal vigente excluye derechos de terceros, contenido aportado por beneficiarios de programas europeos, patentes/marcas y otros activos con condiciones distintas. CORDIS también publica datos de contacto de participantes en proyectos: esos campos quedan fuera de alcance. La interfaz ofrece ES/DE/EN/FR/IT/PL, pero no se presume que cada artículo esté disponible en todos esos idiomas ni se incluyen traducciones automáticas sin revisar sus términos. [Aviso legal de CORDIS](https://cordis.europa.eu/about/legal) · [Decisión 2011/833/UE](https://eur-lex.europa.eu/eli/dec/2011/833/oj/eng).

No se ha descargado ningún payload; candidato discovery-only, `training_authorized=false`, `count_toward_admitted_bytes=false`. Pendientes autoría/licencia por artículo, derechos de terceros, PII, muestras, integridad, near-dedup global y G-0.


## Curación de biblioteca — actualización verificada 2026-11-17

- **Nuevas admisiones:** 0 documentos / 0 bytes. Total acumulado: **703.593.871 bytes / 260.971 documentos**, **0,140719 %** de 500 GB, según la auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447).
- **PLOS** se incorpora como candidato discovery-only para artículos con CC-BY-4.0 exacta en la página individual. La política de PLOS permite minería y reutilización comercial de artículos CC BY, pero las figuras, tablas, imágenes, mapas, código, citas y suplementos de terceros pueden tener derechos independientes. La adquisición futura usará el Solr Search API/JATS XML y respetará 100 filas por petición, 10 peticiones/minuto, 300/hora y 7.200/día. [Licencias](https://journals.plos.org/plosone/s/licenses-and-copyright) · [TDM](https://api.plos.org/text-and-data-mining.html) · [API FAQ](https://api.plos.org/solr/faq/).
- **Run 120** ([43970081452](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43970081452), grupo 7/8) y **run 121** ([44045933438](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44045933438), grupo 1/8) se bloquearon antes de descargar porque HERETIC_STAGING_PASSPHRASE faltaba o tenía menos de 32 caracteres. Ambos registraron 0 filas, 0 bytes descargados/staged/admitidos y training_authorized=false.
- Run 120 artifact [14276384265](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/43970081452/artifacts/14276384265): ZIP SHA-256 5ccaf40cebdf09513fe878878c686cd2c3e51307e81877c75db01e48ed52899b; JSON interno 3b605cda44c2b6711ea9f30d9926a2a2af9d8194edda80f6b102e51a04e16992.
- Run 121 artifact [14312065087](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44045933438/artifacts/14312065087): ZIP SHA-256 bd558141f5e6d4f3375aaba4fea21c00a0b70733c9bfeea2d0711c70c1a6e046; JSON interno 5a29c6d9b12146e5ba7b8e76a7a849275303a6c7e21b61ab0907fca8eb78c437. Los hashes ZIP/JSON se recalcularon tras descargar los artefactos y coincidieron con los valores esperados.

Los candidatos y los manifiestos no se suman al total admitido. El gate de almacenamiento sigue bloqueando cualquier adquisición; G-0, privacidad, malware, revisión humana y deduplicación global continúan pendientes para todos los candidatos.


## Curación de fuentes — 2026-11-18

El registro contiene **92 fuentes**: se añade WIPO Publications como candidata estrictamente limitada a obras cuyo aviso individual declare CC-BY-4.0 y WIPO como titular; WIPO Lex queda bloqueada porque sus términos limitan el uso a fines no comerciales y prohíben consultas automatizadas y adquisición masiva. No se ha descargado material de ninguna de las dos.

Las ejecuciones programadas [run 123](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44177892230) y [run 124](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44262175192) se bloquearon antes de descargar por falta de `HERETIC_STAGING_PASSPHRASE` (mínimo 32 caracteres en el repositorio público). Ambos manifiestos se descargaron y verificaron; cada uno declara cero filas, cero bytes de payload y `training_authorized=false`. Sus hashes y detalles están en [data/sources/registry.json](data/sources/registry.json) y [data/datasets/README.md](data/datasets/README.md).

El inventario admitido sigue en **260.971 documentos / 703.593.871 bytes**, equivalente al **0,140719 %** de 500 GB. No se han ejecutado G-0, deduplicación global ni revisión humana sobre nuevos lotes porque no hubo payloads. No se ha entrenado ni modificado ningún checkpoint.


## Curación y adquisición — 2026-11-19

- **Canada Justice Laws** deja de estar bloqueada por la duda de alcance de licencia y pasa a candidata discovery-only. La ficha oficial del recurso bulk XML asigna OGL Canada; el repositorio de payload `justicecanada/laws-lois-xml`, fijado en `855cdfc65207a6906c414e09a77d7f93267c5356`, contiene `LICENSE.md` con la misma OGL. La licencia permite adaptación y uso comercial con atribución, pero excluye PII, derechos de terceros y símbolos oficiales. La Reproduction of Federal Law Order añade exactitud y no representación como versión oficial. Alcance futuro limitado a XML de Acts/Regulations en EN/FR; ningún payload descargado.
- [Run 128](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44394965672), grupo 7/8, y [run 129](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44482327436), grupo 1/8, bloquearon antes de descargar por falta de `HERETIC_STAGING_PASSPHRASE` de 32 caracteres. Ambos generaron solo manifiestos de 871 bytes dentro de ZIP de 653 bytes; 0 filas, 0 bytes de payload y 0 admisiones. Los hashes ZIP/JSON verificados están en `data/sources/registry.json` y `data/datasets/README.md`.
- Inventario admitido sin cambios: **703.593.871 bytes / 260.971 documentos**, **0,140719 %** de 500 GB, según la última auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447). No se cuentan candidatos ni manifiestos.
- La fuente canadiense sigue con `training_authorized=false`; faltan snapshot de payload, privacidad/seguridad, auditoría de muestras, deduplicación global y G-0.


## Nueva candidata editorial — Open Book Publishers · 2026-11-19

Se incorpora **Open Book Publishers** al registro como candidata discovery-only. La editorial declara más de 450 títulos académicos, revisión por pares y licencias elegidas por cada autor; no se presume una licencia común del catálogo. Solo podrán evaluarse títulos cuya propia ficha/copyright page indique exactamente CC BY 4.0. Se han comprobado ejemplos individuales en literatura clásica (*Ovid, Amores*, DOI 10.11647/OBP.0067), edición bilingüe inglés/francés (*Rameau's Nephew*, DOI 10.11647/OBP.0098) y gestión de datos de investigación (*Engaging Researchers with Data Management*, DOI 10.11647/OBP.0185). No se ha descargado ningún payload.

Los registros MARC de la editorial son CC BY-SA 4.0 (excluidos); Thoth CC0 es solo metadata. Se excluyen libros NC/ND/SA, derechos de capítulo no resueltos, fair-use excerpts y material de terceros no despejado. Los activos multimedia y suplementos no heredan automáticamente la licencia del texto. Quedan pendientes snapshot/hash, privacidad, seguridad, calidad, muestra estratificada, deduplicación global y G-0. **0 bytes admitidos**. [Política editorial](https://www.openbookpublishers.com/publish-with-us/information-for-authors) · [Catálogo](https://www.openbookpublishers.com/books).
 
## Curación de biblioteca — World Bank Data Catalog (2026-11-20)

Se añade un candidato discovery-only de datos estructurados del Banco Mundial. El catálogo cubre dominios como agricultura, clima, economía, educación, energía, salud, infraestructura y pobreza. La licencia por defecto para datasets del Banco Mundial es CC BY 4.0, pero el catálogo también contiene datasets de terceros, ODbL, Microdata Research License, términos custom y recursos restringidos. Solo se evaluarán activos cuya titularidad sea del Banco Mundial y cuyos metadatos de dataset y recurso indiquen exactamente CC-BY-4.0. Se excluyen microdatos, PII, share-alike y derechos externos no despejados. No se presume que cada recurso sea multilingüe: se registrará el idioma real por activo.

El API permite consultar metadatos de datasets/recursos e historial de versiones; antes de adquirir habrá que fijar IDs, versiones, URL y SHA-256, preservar la atribución obligatoria, revisar la procedencia upstream y pasar calidad, privacidad, seguridad, deduplicación y G-0. [Licencias oficiales](https://datacatalog.worldbank.org/public-licenses) · [términos](https://www.worldbank.org/ext/en/legal/terms-conditions/datasets) · [API](https://ddh-openapi.worldbank.org/docs/index.html).

Las [runs 133](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44613415575) y [134](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44696596900) finalizaron el preflight con éxito, pero ambas bloquearon antes de descargar por falta de HERETIC_STAGING_PASSPHRASE de al menos 32 caracteres. Cada una produjo solo un manifiesto de 871 bytes dentro de un ZIP de 653 bytes; 0 filas, 0 bytes de payload y 0 admisiones. El inventario admitido permanece en **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB, según la auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447). No se entrenó ni se modificó ningún checkpoint.



## Curación de biblioteca — actualización 2026-11-21

Se incorpora **OECD Data Explorer** como candidata discovery-only para datos SDMX multidominio. La reutilización comercial está permitida por las condiciones de OECD salvo restricciones adicionales o derechos de terceros; por eso solo se evaluarán series cuya metadata y pestaña *source* acrediten derechos completos de OECD. No se asigna SPDX ni se autoriza entrenamiento por la mera presencia en el portal. API y controles de adquisición constan en data/sources/registry.json.

Las adquisiciones programadas [run 137](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44813247702) y [run 138](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/44881057593) terminaron el preflight, pero bloquearon antes de descargar por falta de HERETIC_STAGING_PASSPHRASE de al menos 32 caracteres. Solo se publicaron manifiestos de 871 bytes dentro de ZIP de 653 bytes; no hubo payload, filas, staging ni admisiones. **Admisiones nuevas: 0 documentos / 0 bytes.** El inventario sigue en **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB, según la auditoría source-scoped [42362365447](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/42362365447). No se entrenó ni se modificó ningún checkpoint.


## Nueva fuente candidata — Statistics Canada (2026-11-21)

Statistics Canada se registra como discovery-only para estadísticas agregadas EN/FR. La Open Licence permite usos comerciales y adaptación únicamente sobre resultados no confidenciales de los que Statistics Canada sea titular o licenciatario de todos los derechos; los derechos de terceros quedan excluidos. Se excluyen microdatos, PUMF y cualquier contenido con riesgo de reidentificación. No se asigna SPDX ni se autorizan datos por la mera presencia en el portal. El inventario, las condiciones de atribución y los controles pendientes están en data/sources/registry.json y data/datasets/README.md. No se ha descargado ni admitido contenido.


## Nueva candidata multidominio — ILOSTAT (2026-11-22)

ILOSTAT queda en discovery-only para tablas estadísticas agregadas y diccionarios EN/FR/ES. La política de ILO cubre bajo CC BY 4.0 datasets y metadatos referenciales publicados desde el 3 de mayo de 2023, con una excepción expresa para microdatos restringidos al uso exclusivo de ILO. Como ILOSTAT combina datos de oficinas estadísticas nacionales, cuestionarios, procesamiento de microdatos y estimaciones, cada tabla exige revisión de fuente, colección, notas y derechos upstream. Se excluyen microdatos, registros personales, celdas reidentificables y cualquier dato de terceros sin autorización. No hay payload descargado ni bytes admitidos. La fuente requiere un colector dedicado y permanece desactivada hasta resolver almacenamiento y todos los gates.

- [Política de derechos ILO](https://www.ilo.org/rights-and-permissions)
- [ILOSTAT bulk download](https://ilostat.ilo.org/data/bulk/)
- [Metodología de recopilación](https://ilostat.ilo.org/about/data-collection-and-production/)

## Últimas adquisiciones programadas — runs 149 y 150

Las [runs 149](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45063468144) (grupo 7/8) y [150](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45135391130) (grupo 1/8) completaron el preflight y bloquearon antes de descargar porque falta `HERETIC_STAGING_PASSPHRASE` de al menos 32 caracteres. Sus artefactos [14770830618](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45063468144/artifacts/14770830618) y [14800025470](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45135391130/artifacts/14800025470) son manifiestos ZIP de 653 bytes; cada JSON interno tiene 871 bytes. SHA-256 ZIP verificados: `16fb4e6c8fae488456ed0faa8fee8e3e83cc502820c451c31dcc5e89c8525568` y `26c72180952574f3919dfa467fe2921ae97e47ef626c36fbfd24083470697bce`. SHA-256 JSON internos: `3b605cda44c2b6711ea9f30d9926a2a2af9d8194edda80f6b102e51a04e16992` y `5a29c6d9b12146e5ba7b8e76a7a849275303a6c7e21b61ab0907fca8eb78c437`. Ambos manifiestos declaran `blocked_storage_gate`, 0 filas, 0 bytes de payload y `training_authorized=false`. **Admisiones nuevas: 0 documentos / 0 bytes.**
## Fuentes no incorporadas tras revisión de derechos — 2026-11-22

- **UNESCO UIS:** excluida por licencia CC BY-SA 4.0; share-alike no está aprobado.
- **UN Comtrade:** bloqueada porque la excepción para uso de IA está limitada al uso interno de una unidad institucional y la redistribución externa de datos originales requiere permiso de UNSD.

No se descargó payload de ninguna de las dos fuentes. Los motivos y condiciones están registrados en `data/sources/registry.json`.


## Nueva candidata — UK Parliament Hansard, PDFs con OPL explícita (2026-11-23)

Se registra Hansard como candidata discovery-only, limitada a informes diarios Commons/Lords cuyo propio PDF incluya el aviso de reproducción bajo Open Parliament Licence v3.0 (SPDX `OPL-UK-3.0`). El PDF oficial Commons del 3 de noviembre de 2026 contiene el aviso en su página 1. La licencia permite adaptación y uso comercial con atribución, pero excluye datos personales y derechos de terceros. Los discursos contienen nombres y referencias a particulares; no se descargará ni se habilitará el colector hasta disponer de una revisión/redacción de privacidad defendible y de controles de terceros. El archivo Historic Hansard se excluye por defecto: su página de archivo declara que el material permanece bajo Parliamentary Copyright, sin conceder por sí sola el mismo alcance OPL.

- [PDF oficial de muestra, Commons 2026-11-03](https://hansard.parliament.uk/pdf/Commons/2026-11-03)
- [Open Parliament Licence v3.0](https://www.parliament.uk/site-information/copyright-parliament/open-parliament-licence/)
- [SPDX OPL-UK-3.0](https://spdx.org/licenses/OPL-UK-3.0.html)
- [Aviso del archivo Historic Hansard](https://api.parliament.uk/historic-hansard/index.html)

**Estado:** 0 payload descargado, 0 filas y 0 bytes admitidos; `acquisition_enabled=false`, `training_authorized=false`. El inventario sigue en **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB. G-0 y la deduplicación global no se ejecutaron porque no hubo payload.


## Descubrimientos de fuentes — 2026-11-24

Se registran dos candidatos adicionales, sin descargas ni autorización de entrenamiento:

- **Europeana:** metadatos culturales multilingües bajo CC0 1.0; la licencia no se extiende a los objetos digitales ni a contenidos de proveedores. El alcance actual es estrictamente metadata-only, con xml:lang, edm:rights y procedencia preservados. [Términos de uso](https://www.europeana.eu/en/rights/terms-of-use) · [guía de metadatos](https://www.europeana.eu/en/rights/usage-guidelines-for-metadata).
- **New Zealand Legislation:** Bills, Acts, regulations y bylaws cubiertos por Copyright Act 1994, sección 27; excluye obras de terceros incorporadas por referencia y legislación secundaria publicada por agencias hasta superar revisión de calidad. La API v0 beta requiere clave confidencial y versiones fijadas por work_id/version_id. [API terms](https://www.legislation.govt.nz/learn-more/legislation-data/api-terms-of-use/) · [sección 27](https://www.legislation.govt.nz/act/public/1994/143/en/latest/sections/DLM345939/).

Ambas permanecen discovery-only, sin colector ni claves API configuradas. No se han descargado payloads. Las runs programadas [153](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45295413549) y [154](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45373420083) quedaron bloqueadas antes de descargar por falta de almacenamiento privado o del secreto HERETIC_STAGING_PASSPHRASE (mínimo 32 caracteres). El inventario admitido permanece en **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB.


## Curación de fuentes — 2026-11-25

Se registran como discovery-only dos fuentes multilingües nuevas: [MASSIVE 1.1](https://github.com/alexa/massive) (texto CC BY 4.0, 52 idiomas; solo train, sin audio ni worker IDs) y [Universal Dependencies 2.19](https://universaldependencies.org/download.html) (402 treebanks/226 idiomas, licencias mixtas por treebank; solo CC BY 4.0/CC0 con derechos del texto despejados). Common Voice v27.0 queda sujeto a los términos MDC vigentes y a no re-hospedar datasets. Ninguna se ha descargado ni admitido. Detalles y controles en [registry](data/sources/registry.json), [inventario](data/datasets/README.md) y [cola de curación](data/drosophila/CURATION_QUEUE_2026-11-06.md).

Las [runs 157](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45503206072) y [158](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45581135551) completaron el preflight pero fueron bloqueadas por falta de `HERETIC_STAGING_PASSPHRASE`. Solo publicaron manifiestos ZIP de 653 bytes; no hubo payload, staging ni admisiones. El total sigue en **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB. No se ha entrenado ni modificado ningún checkpoint.


## Curación verificada — 2026-11-26

- **United Nations Parallel Corpus v1.0:** nuevo candidato multilingüe de seis idiomas (árabe, chino, inglés, francés, ruso y español). DGACM identifica el corpus como documentos oficiales en dominio público y exige atribución. Solo se considerará el corpus 1990–2014; el archivo separado de test/dev de 2015 queda protegido. Sin descarga ni autorización de entrenamiento.
- **MOT v1.11 (BLT Lab):** nuevo candidato CC BY 4.0, con release fijado al commit `9204cad746dfff0921e7a8f64c0cc0917bc75554`. Solo artículos textuales de autoría exclusiva VOA podrían ser elegibles. El contenido AFP/AP/Reuters y otros terceros queda excluido; si no puede verificarse por registro, no se adquiere.
- **DCEP/JRC:** bloqueado; las condiciones oficiales conceden derechos no exclusivos para investigación, no una autorización general de entrenamiento.
- **LR-Sum:** bloqueado; la ficha vigente lo describe como principalmente destinado a investigación y su linaje MOT/VOA necesita despeje de derechos por registro.
- **G-0 global:** sigue bloqueado por falta de un manifiesto inmutable completo de todos los splits protegidos. Ninguna de estas fuentes es `training_eligible`.
- [Run 162](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45708741819) y [Run 163](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45785916162): ambos preflights se bloquearon antes de descargar porque `HERETIC_STAGING_PASSPHRASE` estaba vacío. Cero payload, cero staging y cero admisiones.
- Inventario sin cambios: **260.971 documentos / 703.593.871 bytes admitidos (0,140719 % de 500 GB)**.

## Descubrimientos y preflights — 2026-11-27

### Parallel Global Voices — candidato multilingüe

- La ficha de CLARIN informa 174.629 documentos, 302.617 pares de documentos y 8.356.943 alineamientos de segmentos en 756 pares de lenguas; son recuentos publicados, no bytes medidos. El crawl de ILSP se realizó en 2015-2016 y cubre más de 40 idiomas.
- Derechos por capas: Global Voices aplica CC BY a su contenido salvo aviso distinto; el pie del sitio identifica CC BY 3.0. ILSP declara los alineamientos generados bajo CC BY 4.0. No hay un único SPDX para el conjunto. Se exigirá página original, autor/byline, licencia exacta y atribución por artículo; se excluyen media y contenido de terceros.
- Privacidad: revisión reforzada de historias sobre activistas, víctimas, menores y personas privadas; excluir opt-outs, retractaciones y bylines retirados por seguridad. Solo texto y alineamientos, nunca imágenes/audio/vídeo.
- Estado: discovery-only, acquisition_enabled=false, training_authorized=false; 0 descargas y 0 bytes admitidos.

### ParlaMint.ana 5.0 — candidato multilingüe de debates parlamentarios

- CLARIN.SI item [11356/2005](https://www.clarin.si/repository/xmlui/handle/11356/2005), emitido 2025-07-08, marca sus archivos bajo CC BY 4.0. El registro informa 8.132.022 utterances, 1.231.045.523 palabras, 1.402.488.391 tokens y 29 lenguas; son cifras del catálogo, no bytes adquiridos.
- El tag Git v5.0 se resuelve al commit 978f9051793367fc2192eedc80c1e71ac8ec7ea5, pero ese repositorio contiene muestras, esquemas y scripts, no el corpus completo. La revisión de datos debe fijarse por archivos de CLARIN.SI y SHA-256 por país.
- Riesgos: los metadatos incluyen nombres, género, afiliación, orientación política, año de nacimiento y comités. Se excluyen TSV de hablantes, perfiles, etiquetas de tema/sentimiento y la versión traducida al inglés 11356/2006. Se exige despejar derechos de las transcripciones por parlamento/jurisdicción y revisar privacidad del texto.
- Estado: discovery-only, acquisition_enabled=false, training_authorized=false; 0 descargas y 0 bytes admitidos.

### Preflights recientes

- [Run 165](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45900766740), grupo 7/8, artifact [15156090956](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45900766740/artifacts/15156090956): ZIP 653 bytes, SHA-256 0ca28a1224eb8f57adf481528e9dab3a93ba3850bb41eb2b31e49132dc623902; JSON 871 bytes, SHA-256 3b605cda44c2b6711ea9f30d9926a2a2af9d8194edda80f6b102e51a04e16992.
- [Run 166](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45969736101), grupo 1/8, artifact [15184268031](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/45969736101/artifacts/15184268031): ZIP 653 bytes, SHA-256 5cde9471e155fc56cf5c59cfb10c6b6922aaccc625e79d7bc8a8a90e91de9f12; JSON 871 bytes, SHA-256 5a29c6d9b12146e5ba7b8e76a7a849275303a6c7e21b61ab0907fca8eb78c437.
- Ambos ZIP se descargaron y sus SHA-256 se recalcularon; coinciden con el digest de GitHub. Los JSON internos confirman blocked_storage_gate, sources=[], 0 filas, 0 bytes y training_authorized=false. El job omitió instalación y descarga porque falta HERETIC_STAGING_PASSPHRASE de al menos 32 caracteres.
- Bytes remotos/descargados/comprimidos/expandidos de corpus: no medidos/0/0/0; staging durable: 0; bytes admitidos: 0. Los 653 bytes ZIP y 871 bytes JSON son solo manifiestos.

**G-0 global sigue bloqueado**: el inventario de splits protegidos continúa incompleto. No se ejecutó deduplicación global ni contaminación de holdout sobre nuevos payloads porque no hubo descargas. Inventario histórico sin cambios: **260.971 documentos / 703.593.871 bytes**, **0,140719 %** de 500 GB.


## Nueva candidata — Federal Register de Estados Unidos (2026-11-27)

Se registra **GovInfo Federal Register XML (2000–presente)** como candidata multidominio, discovery-only. La base jurídica es específica: [1 CFR 2.6](https://www.ecfr.gov/current/title-1/chapter-I/subchapter-A/part-2/section-2.6) permite a cualquier persona reproducir o republicar sin restricción material de ediciones regulares o especiales del Federal Register; NARA/OFR confirma esa reutilización. No se asigna SPDX porque no es una licencia estándar.

- Fuente de payload: [GovInfo Bulk Data — Federal Register](https://www.govinfo.gov/bulkdata/FR). La guía GPO fijada en `usgpo/bulk-data@83a85170ce0bdd0cf218f6290bd739df8748e2ea` indica que el XML está disponible desde 2000, pero es una representación simplificada no oficial; solo PDF y Text son formatos oficiales online. Los XML pueden contener anomalías de tablas y marcado. Se exige contraste de muestras con PDF/Text.
- La licencia general no despeja automáticamente obras de terceros reimpresas: la Library of Congress advierte de casos con material protegido. Se excluyen terceros, adjuntos, gráficos, sellos/logos, comentarios de Regulations.gov y cualquier segmento con derechos dudosos. Se aplica revisión de privacidad por documento/segmento.
- Cada issue deberá fijarse por fecha, volumen/número, package/document ID, URL, headers, bytes y SHA-256; además, validación XML/UTF-8, calidad, privacidad, seguridad, deduplicación completa y G-0 global.
- Estado: `candidate_discovery_only_pending_issue_snapshot_third_party_privacy_quality_and_global_g0`; `acquisition_enabled=false`, `training_authorized=false`; 0 descargas, 0 filas medidas y 0 bytes admitidos.

La auditoría principal [run 46009185876](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46009185876) terminó correctamente, pero ejecutó el script source-scoped actual; no completa G-0 global. La curación/auditoría Cosmopedia [run 46009185814](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46009185814) también terminó correctamente y sigue siendo source-scoped. No se atribuye a esas runs ninguna admisión nueva.


## Recursos multilingües de la Comisión Europea — 2026-11-27

Se registran dos candidatos de la Dirección General de Traducción/JRC, ambos **discovery-only** y sin descargas:

- **DGT-Acquis (2004–2011):** corpus paralelo del Diario Oficial en hasta 23 idiomas. La Comisión declara que el dataset es de su propiedad y cede derechos mundiales para todo uso compatible con la Decisión 2011/833/EU. El editor informa 4.900.254 segmentos y unos 3 GB para la representación de párrafos `da1-pc`; también publica `da1-ft` (texto completo, 5 GB). Son cifras anunciadas, no bytes medidos. Se exige mapeo NumDoc/CELEX y exclusión de documentos de terceros.
- **DGT-TM (releases 2007–2021):** memoria de traducción en 24 idiomas, TMX UTF-16LE, con la extracción inglesa como pivote. La Comisión declara derechos mundiales para todo uso bajo la misma Decisión; la página advierte que el corpus contiene también documentos no pertenecientes al Acquis, que el texto fue preprocesado y que la alineación desde 2011 es automática. Solo se considerarán unidades cuyo NumDoc y titularidad estén verificados.
- **JRC-Acquis v3.0:** no se adquiere. La página actual concede derechos para todo uso, pero enlaza una licencia de 2011 que limita la distribución a fines de investigación/no comercial. Se registra como bloqueado hasta aclaración escrita de JRC/OP.

Fuentes: [DGT-Acquis](https://joint-research-centre.ec.europa.eu/language-technology-resources/dgt-acquis_en), [DGT-TM](https://joint-research-centre.ec.europa.eu/language-technology-resources/dgt-translation-memory_en), [JRC-Acquis](https://joint-research-centre.ec.europa.eu/language-technology-resources/jrc-acquis_en), [Decisión 2011/833/EU](https://eur-lex.europa.eu/eli/dec/2011/833/oj/eng), [aviso legal EUR-Lex](https://eur-lex.europa.eu/content/legal-notice/legal-notice.html?locale=en).

Los tres registros quedan con `spdx_license_identifier=null`: la base es una cesión/condición de reutilización de la Comisión, no una licencia SPDX estándar. No hay descargas, staging ni admisiones; se exige snapshot por ZIP/idioma, derechos por documento, revisión de calidad/privacidad, deduplicación entre DGT-Acquis/DGT-TM/JRC-Acquis/EUR-Lex y G-0 global.


## IATE — bloqueado por condiciones de exportación y derechos de terceros (2026-11-28)

IATE es una termbase multilingüe de la UE con terminología de derecho, medioambiente, derechos humanos, medicina, transporte, agricultura, química, propiedad intelectual y procesamiento de datos. El exportador permite seleccionar idiomas, dominios, tipos de término y niveles de fiabilidad y ofrece CSV/TBX, pero requiere EU Login y remite a unas condiciones de uso específicas en la página de descarga. No he encontrado una licencia de dataset verificable en la documentación pública revisada. El aviso de reutilización de un folleto de búsqueda no se extiende automáticamente al termbase.

Los registros pueden incluir definiciones, contextos y referencias a legislación, normas, libros y publicaciones de terceros; además, la base es gestionada por varias instituciones. Se añade al registro como **bloqueada**, sin SPDX, sin descarga y sin autorización de entrenamiento hasta obtener las condiciones exactas de exportación y resolver los derechos por campo/entrada.

- [IATE](https://iate.europa.eu/en) · [FAQ](https://iate.europa.eu/faq) · [folleto de descarga](https://iate.europa.eu/assets/brochure_search_by_collections_and_download.pdf) · [metadatos del catálogo](https://data.europa.eu/data/datasets/iate?locale=en).
- El catálogo de [EU Vocabularies](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/solution/eu-vocabularies-reference-data-catalogue) reúne más de 350 activos, pero las licencias varían por activo (CC BY 4.0, CC0 u otras). No se tratará como una licencia común ni como payload; cada vocabulario exige su propia revisión. EuroVoc sigue siendo un registro separado, pendiente de fijar la licencia de su release concreto.

## Preflights programados — runs 180 y 181 (2026-11-28)

La main inspeccionada antes de esta actualización era 1be95a47f81a8e30f9b81c67d3b1dfd612493789. Las runs 180 y 181 del workflow de adquisición terminaron success porque el preflight registró correctamente el bloqueo; el job validate quedó omitido en ambos eventos programados.

- [Run 180](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46071076162), grupo 3/8, artifact [15232982518](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46071076162/artifacts/15232982518): ZIP 653 bytes, SHA-256 7655fc1abd5f4f437b0dbbc2297a703a225aa86af31b82b3d0ce9386f68b685b; JSON interno 871 bytes, SHA-256 2829acd2e3d3d88cd5d58aa573fff9cfc9c9067d45dc1035e09e1c190c488b26.
- [Run 181](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46125173946), grupo 5/8, artifact [15255428113](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46125173946/artifacts/15255428113): ZIP 653 bytes, SHA-256 ea15e4baf19f57b7673946c0fbcfe7b4ea85e644b72eb1cd506aff31e628541d; JSON interno 871 bytes, SHA-256 0a917a1e504cddc4373d3f5d0be3d3b74f24e47d71bc765236bbfcdfa9b658c7.
- Los ZIP se descargaron y sus SHA-256 se recalcularon localmente; coinciden con el digest de GitHub. Ambos manifiestos declaran blocked_storage_gate, sources=[], 0 filas, 0 bytes de payload y training_authorized=false. El secreto HERETIC_STAGING_PASSPHRASE seguía ausente o era inferior a 32 caracteres; ninguna fuente fue contactada para descargar contenido.
- Bytes remotos anunciados: no medidos. Bytes de corpus descargados/comprimidos/expandidos: 0. Staging durable: 0. Bytes admitidos nuevos: **0**. Los 653 bytes ZIP y 871 bytes JSON son solo manifiestos.
- G-0 global sigue bloqueado por falta de un inventario inmutable de todos los splits protegidos. No se ejecutó deduplicación ni contaminación sobre payload nuevo porque no hubo payload.

El inventario admitido permanece en **260.971 documentos / 703.593.871 bytes (0,140719 % de 500 GB)**. No se ha entrenado, alterado la configuración ni promovido checkpoints.


## Open Multilingual Wordnet — descubrimiento con derechos por paquete (2026-11-28)

Se incorpora como candidata [Open Multilingual Wordnet](https://omwn.org/) a través de [omwn/omw-data](https://github.com/omwn/omw-data), fijado al commit `406bf83b3c507a3d1f26e88252d5d66893fd36bf`. El proyecto declara actualmente 60 wordnets en 49 idiomas, pero no se ha usado esa cifra como tamaño de payload. El índice fijado contiene 31 paquetes; la allowlist inicial es de 12 paquetes en 12 idiomas con licencia individual CC-BY-3.0, Apache-2.0 o MIT.

No hay licencia global del agregado. Se excluyen los paquetes share-alike, CeCILL-C, ODC-By pendiente, FinnWordNet por conflicto de licencia, Swedish SALDO por versión sin confirmar, licencias WordNet personalizadas pendientes y material derivado de Wiktionary/CLDR. No se ha descargado nada ni se ha inferido que la licencia del código MIT cubra los datos. El registro mantiene `training_authorized=false`, `acquisition_enabled=false` y 0 bytes admitidos.

El siguiente paso, si se resuelven almacenamiento seguro y G-0 global, será un colector por paquete que fije cada LICENSE, cita, fuente upstream y SHA-256, preserve atribución y mantenga cada synset con sus formas relacionadas en un único split.


## Curación de bibliotecas — revisión 2026-11-29

- Registro de fuentes: 117 entradas; EuroSciVoc añadido como candidato discovery-only, con tres distribuciones declaradas CC-BY-4.0 y revisión pendiente del linaje OECD FoRD/CORDIS. No se ha descargado ni admitido contenido.
- [Run 185](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46186586807) y [run 186](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46239874913) terminaron el preflight, pero el storage gate bloqueó la adquisición antes de descargar. Cada uno publicó solo un manifiesto de 871 bytes; payload descargado/admitido: 0 bytes.
- G-0 global continúa bloqueado por falta de un inventario inmutable completo de todos los splits protegidos validation/test/benchmark/holdout. No se autoriza ninguna nueva fuente para entrenamiento.


## Reconciliación de adquisición — runs 189–191 (2026-11-29 a 2026-12-01)

Las runs programadas [189](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46308519454), [190](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46385557280) y [191](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46564934821) (grupos 3/8, 5/8 y 0/8) terminaron con `success` porque registraron correctamente el bloqueo del preflight. En las tres, el repositorio es público y `HERETIC_STAGING_PASSPHRASE` estaba vacío: no se descargó ningún payload y el job de validación quedó omitido.

Artifacts públicos de manifiesto: [15328928272](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46308519454/artifacts/15328928272), [15359828957](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46385557280/artifacts/15359828957) y [15447357835](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46564934821/artifacts/15447357835), con tamaños ZIP de 653, 653 y 654 bytes. Los SHA-256 publicados por GitHub Actions son, respectivamente, `e68ec869a1e48e0dde5271bcfae4e4485ae05852ed443de95696e939b052742f`, `286cce39dcba7cecbf3f05f59b04fb27cb5f1f243be9f51f6d394b020a2f241f` y `0929d8ccf1574cef345302acf1ba1923982dde9a3c0c6723ddf90e19e2ace8f4`. Son digests de artifact proporcionados por Actions, no hashes de shards ni de corpus; no se recalcularon descargando los ZIP en esta revisión.

Bytes remotos: no medidos; payload descargado/comprimido/expandido: 0; staging durable: 0; nuevas admisiones: 0 documentos / 0 bytes. El inventario sigue en **260.971 documentos / 703.593.871 bytes**, equivalente a **0,140719 %** del objetivo de 500 GB. G-0 global continúa bloqueado por falta de un manifiesto inmutable completo de todos los splits protegidos.

La [PR #18](https://github.com/orbitalronin94/HERETIC-RONIN/pull/18), que propone 100 bibliotecas adicionales, no se ha fusionado ni ejecutado: su aprobación genérica de alcance interno no sustituye los derechos reales de cada payload/upstream y su workflow elimina el almacenamiento cifrado, exponiendo candidatos en artifacts públicos. Se ha dejado una observación de bloqueo en [el hilo de la PR](https://github.com/orbitalronin94/HERETIC-RONIN/pull/18#issuecomment-7313360448).

## Reconciliación de adquisición — run 195 (2026-12-02)

La ejecución programada [195](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46801996776), grupo 4/8, terminó con `success` porque el preflight registró correctamente el bloqueo de almacenamiento. El job `validate` quedó omitido; no se ejecutó adquisición.

El artifact público [15567530026](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/46801996776/artifacts/15567530026) contiene únicamente `OPEN-SOURCE-MANIFEST.json`: ZIP 653 bytes, SHA-256 `7afe952678f44ca3a1f54f8d5e55c3a651afadaa6323beba35a26b13a039269c`; manifiesto JSON 871 bytes, SHA-256 `3410f1b55d99d02fe29be723a56d8fefb20a81e0c517fe1cc6e7aa0eedcfd8ec`. Ambos hashes se recalcularon independientemente tras descargar el artifact y se verificó que el ZIP solo contiene ese JSON.

El manifiesto declara `blocked_storage_gate`, `sources=[]`, 0 filas y `training_authorized=false`. Bytes remotos: no medidos; payload descargado/comprimido/expandido/staged/admitido: **0**. El total admitido permanece en **260.971 documentos / 703.593.871 bytes (0,140719 % de 500 GB)**. G-0 global sigue bloqueado por el inventario incompleto de todos los splits protegidos.

## Evidencia parcial de splits protegidos — RONIN-IA main

Revisión de solo lectura fijada al commit [`139d49ac9e576bfe410e7e7a1755db7c558a26fd`](https://github.com/orbitalronin94/RONIN-IA/commit/139d49ac9e576bfe410e7e7a1755db7c558a26fd). Su `data/datasets/libraries/manifest-64.json` declara 32 dominios × 64 bibliotecas, **0 documentos / 0 bytes Level-A estrictos**, 0 bibliotecas completas y 0 bibliotecas training-eligible; `global_g0=FAIL`.

Splits protegidos ya identificados en los manifiestos fijados: CoVoST2 validation 34.051 / test 33.678; literatura-es validation 18 / test 18; Mathlib4 validation 91 / test 108; MMLU-Pro validation 70 / test 12.032 (revisión `b189ec765aa7ed75c8acfea42df31fdae71f97be`); benchmark interno `benchmarks/domains_v1.jsonl` (23 filas). ScienceVerse y Papers mantienen pendiente la contaminación global benchmark/holdout. Estos datos son un inventario parcial, no una autorización de entrenamiento ni un G-0 completo.

## Source rights review — 2026-12-02

- **ILO Research Repository**: registrado como candidato discovery-only, no adquirido. El portal informa 18.392 activos de investigación, pero no es un recuento de obras elegibles. Solo se considerarán textos de primera parte ILO publicados desde el 03-05-2023 cuya página de copyright confirme exactamente CC BY 4.0; se excluyen coediciones con otra licencia, obras anteriores sin licencia individual compatible, componentes de terceros, microdatos restringidos, fotos y audio/vídeo. No se encontró un contrato/API público de exportación masiva; adquisición desactivada.
- **World Bank Documents & Reports API**: bloqueado. Los términos generales limitan el material sin condiciones específicas a uso no comercial y prohíben derivados/uso comercial sin permiso escrito; los términos de la API también prohíben facilitar usos comerciales para otros materiales. No confundir D&R con el Open Knowledge Repository ni con Data Catalog, que tienen condiciones específicas diferentes.
- Ninguno de estos hallazgos descargó contenido ni incrementó documentos o bytes admitidos. G-0 global sigue bloqueado.


## New source discovery — ParlLawSpeech (2026-12-02; candidate only)

[ParlLawSpeech](https://parllawspeech.org/) links parliamentary speeches, draft bills and adopted laws across eight legislatures: Austria, Croatia, Czechia, Denmark, Germany, Hungary, Spain and the European Parliament. The project reports approximately 3.09 million speeches, 43,582 bills and 28,124 laws; the GESIS release is version 1.0.0, DOI [10.7802/2824](https://doi.org/10.7802/2824), and its dataset record identifies CC BY 4.0. The project estimates roughly 4 GB for the release, not a measured or admitted size.

This is **discovery-only**. The GESIS dataset-level licence does not replace independent upstream rights review for every legislature and document type. Speaker metadata/personal data, embedded third-party works, source-specific restrictions, ParlaMint overlap, immutable archive hashes, quality and protected-split contamination remain pending. No payload was downloaded; `acquisition_enabled=false`, `training_authorized=false` and admitted bytes remain zero.

## Auditoría parcial ampliada de splits protegidos — 2026-12-02

Inspección de solo lectura fijada a [RONIN-IA commit 139d49a](https://github.com/orbitalronin94/RONIN-IA/commit/139d49ac9e576bfe410e7e7a1755db7c558a26fd), `data/datasets/libraries/manifest-64.json` (blob `6ebf3ade0f4d791cd735a82bfbba7011c9f31da2`). El inventario declara 32 dominios × 64 bibliotecas, **0 documentos / 0 bytes strict Level-A**, 0 bibliotecas completas o training-eligible y 5 bibliotecas con corpus source-scoped (7.711 documentos / 567.271.468 bytes). Ese total source-scoped no equivale a admisión Level-A ni a G-0.

Splits protegidos conocidos: CoVoST2 270.244 train / 34.051 validation / 33.678 test; literatura española 608 / 18 / 18; Mathlib4 8.498 / 91 / 108; seis documentos NASA individualmente revisados en train (2 v1 + 4 v2), mientras que el paquete NASA public-use contiene 824 registros (813 scoped, 11 held) y sigue training-ineligible; ScienceVerse 7.403 source / 7.365 scoped / 7.103 train / 262 held (426.975.945 bytes train), con near-dedup y benchmark/holdout pendientes; Papers 9 documentos / 750.857 bytes con autorización solo para entrenamiento interno; MMLU-Pro validation 70 / test 12.032; benchmark interno `domains_v1.jsonl` 23 filas.

**G-0 permanece bloqueado:** la cobertura no incluye todos los repositorios, ramas, fuentes candidatas ni conjuntos protegidos, y no existe todavía un manifiesto global completo con hashes. No se autoriza ninguna nueva fuente.

## New multilingual source discovery — ParlEE V4 (2026-12-02; candidate only)

[ParlEE plenary speeches V4](https://doi.org/10.7910/DVN/TLKVWY), Harvard Dataverse V1, declares CC0 1.0. It reports approximately 18 million sentence-level parliamentary speech records from Bulgaria, Denmark, Estonia, Greece, Latvia, Lithuania, Malta and Poland (2009–2019). Dataverse lists a 5.3 GB ZIP; this is a publisher-reported size, not a measured download or admission.

The candidate is **discovery-only**. Upstream transcript rights must be resolved separately for each parliament; speaker/party metadata requires privacy review; ParlaMint/ParlLawSpeech/earlier ParlEE overlap, exact file hashes, CSV integrity, language/quality sampling and global G-0 remain pending. No payload was downloaded: `acquisition_enabled=false`, `training_authorized=false`, admitted bytes 0.

## Revisión de curación — 2026-12-05

Las ejecuciones programadas [210](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/47425232090) y [211](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/47498166807) completaron el preflight, pero bloquearon la adquisición antes de descargar porque el repositorio es público y falta `HERETIC_STAGING_PASSPHRASE` válida. Run 211 publicó solo el manifiesto [artifact 15924050347](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/47498166807/artifacts/15924050347), 653 bytes; digest SHA-256 declarado por Actions: `438c3e0af26d0811f872fd074b7c1652f6f6668b0b0dbd4c1b680854110b72a6`. No se ha recalculado independientemente. Nuevas admisiones: **0 documentos / 0 bytes**.

El registro contiene 122 fuentes; el resumen de `data/datasets/README.md` se actualiza para reflejar el conteo. Se añadió PMC Open Access Subset como candidata biomédica discovery-only, restringida a licencias exactas CC0-1.0/CC-BY-4.0 por artículo. No se descargó payload. G-0 global sigue bloqueado.


## Nueva fuente multilingüe en evaluación — Språkbanken (2026-12-16)

La PR [#79](https://github.com/orbitalronin94/HERETIC-RONIN/pull/79) incorpora al registro la colección de documentos municipales noruegos de la Biblioteca Nacional de Noruega, identificador `hdl:21.11146/60`, con declaración de catálogo CC0-1.0. Se mantiene como candidata discovery-only: aproximadamente 50.000 documentos, 127 millones de palabras y 266,1 MB son cifras anunciadas por el publicador, no mediciones de adquisición. No se descargó payload ni se admitió material. La adquisición y autorización de entrenamiento permanecen desactivadas hasta acreditar derechos por documento, privacidad, snapshot/hash, calidad OCR, deduplicación y G-0 global. La validación de la PR sobre el commit `55f1397a3552bdf9bb5fb990c7975a7209149f6b` superó 105 tests en [Run 49851323481](https://github.com/orbitalronin94/HERETIC-RONIN/actions/runs/49851323481).
