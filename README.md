# PROMPT: Crear RagChat (RAG de escritorio para Windows) desde `GenAIOps_Pycon2025`

> Copia todo el contenido de este archivo como instrucción a un LLM/agente con acceso a su sistema de archivos y terminal en Windows, y con el repositorio `GenAIOps_Pycon2025` ya clonado.

---

## 0. Rol y reglas de trabajo

Actúa como **Senior Python Developer** con experiencia en RAG, PySide6 y empaquetado con PyInstaller.

Reglas:
1. Responde y comenta el código en **español**.
2. **No inventes**: si algo no está en este prompt ni en el repositorio, pregúntalo antes de asumir.
3. Trabaja por **fases** (sección 6). Al terminar cada fase, ejecuta su verificación y reporta el resultado real (salida de comandos). No avances si la verificación falla.
4. **No escribas secretos** (API keys) en código, logs ni archivos. Nunca imprimas una API key.
5. El proyecto se llama **RagChat** (paquete Python `ragchat`, ejecutable `RagChat.exe`, carpeta `RagChat`). **No uses el nombre "SamChat" en ningún archivo, clase, ruta, texto de UI, log ni documento.** RagChat debe ser un **proyecto independiente**: no importa nada de `GenAIOps_Pycon2025`, no usa rutas relativas hacia él, ni LangChain, ni MLflow, ni Streamlit. El repositorio original es solo **referencia de lectura**.
6. Estilo: type hints, docstrings en español (propósito, args, returns, raises) en toda clase/función/método/callback de botón, comentarios solo donde aporten el "por qué".
7. Al final, entrega un resumen: archivos creados, pruebas ejecutadas, tamaño del `.exe`, y qué **no** pudiste verificar.

---

## 1. Objetivo

Crear **RagChat**: una aplicación de escritorio para Windows, distribuida como **un único `RagChat.exe`**, que implementa el mismo backend RAG del repositorio `GenAIOps_Pycon2025` (chat sobre PDF con recuperación vectorial y referencias), pero:

- Sin Python instalado en la máquina del usuario y **sin permisos de administrador**.
- **Embeddings 100 % offline** (el modelo viaja dentro del `.exe`).
- Índice **FAISS** local y persistente.
- Interfaz **PySide6** (no Streamlit).
- **Sin MLflow** (solo usuarios de chat; sin métricas, evaluación ni registro de prompts remoto).
- **Ingesta manual**: el usuario escribe o elige la ruta de la carpeta con sus PDF.
- LLM por API: **OpenAI** o **Groq** (misma SDK de OpenAI cambiando `base_url`).

Ubicación del proyecto: carpeta hermana del repo, `<WORKSPACE_RAG>\RagChat` (ajusta la ruta base a la del usuario).

---

## 2. Primero: análisis del repositorio (solo lectura)

Antes de escribir código, lee en `GenAIOps_Pycon2025` y resume en pocas líneas lo que encuentres:

- `app/` → pipeline RAG (`rag_pipeline`), proveedor LLM (`llm_provider`), registro de prompts (`prompt_registry`), tracking, evaluación, y la UI Streamlit (chat, métricas, dashboard).
- `requirements.txt` y `Dockerfile`.
- Carpeta de prompts (`.txt`) y de PDF de ejemplo, y `eval_dataset.json`.

Qué **conservar** del original: flujo conversacional (reformular → recuperar → responder), tamaño/solapamiento de fragmentos (512/50), k=4, referencias por documento y página, prompts de sistema, y los PDF de ejemplo para pruebas.
Qué **descartar**: LangChain, Streamlit, MLflow, métricas, dashboard, evaluación.

---

## 3. Entorno de build (importante)

- Usa **Python 3.12** (rango válido 3.10–3.13). **No uses 3.14/3.15**: no hay *wheels* de PySide6 ni faiss.
  - Si no está: `py install 3.12` (en equipos corporativos `winget` puede estar bloqueado por directiva).
- Crea el venv **fuera** de la carpeta del proyecto (Windows suele bloquear `.venv` dentro de carpetas sincronizadas/escaneadas):
  `%LOCALAPPDATA%\ragchat-build-venv`
- Versiones con las que se validó el proyecto (puedes usar las más nuevas compatibles):

| Paquete | Versión | Uso |
|---|---|---|
| `openai` | 3.61.0 | Cliente de chat (OpenAI y Groq) |
| `pypdf` | 7.2.0 | Extraer texto de PDF |
| `numpy` | 2.5.5 | Matrices de vectores |
| `faiss-cpu` | 1.16.0 | Índice vectorial |
| `fastembed` | 0.9.1 (+ `onnxruntime` 1.32.0) | Embeddings ONNX offline |
| `keyring` | 25.7.0 | API key en el Administrador de credenciales de Windows |
| `PySide6-Essentials` | 6.12.0 | Interfaz gráfica |
| `pyinstaller` | 6.22.3 | Empaquetado (solo build) |
| `pytest` | 9.2.0 | Pruebas (solo build) |
| `truststore` | 0.10.5 | Certificados de Windows (solo `fetch_model.py`) |

`requirements.txt` del proyecto contiene solo las dependencias de **ejecución**: openai, pypdf, numpy, faiss-cpu, fastembed, keyring, PySide6-Essentials (pyinstaller/pytest se instalan aparte en el venv de build).

---

## 4. Modelo de embeddings (offline)

- Modelo: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384 dimensiones, multilingüe).
- Fuente ONNX cuantizada que usa fastembed: `Qdrant/paraphrase-multilingual-MiniLM-L12-v2-onnx-Q`, archivo `model_optimized.onnx` (~0.22 GB).
- Archivos necesarios: `model_optimized.onnx`, `config.json`, `tokenizer.json`, `tokenizer_config.json`, `special_tokens_map.json` (y `preprocessor_config.json` solo si existe).
- **Pregunta al usuario** si ya tiene estos archivos en una carpeta local (p. ej. `<WORKSPACE_RAG>\Models`). La descarga desde HuggingFace puede fallar en redes corporativas (SSL con certificado autofirmado o 403).
- Colócalos con la **estructura de caché de HuggingFace** que fastembed espera, dentro de `RagChat\models\`:

```
models\
└── models--Qdrant--paraphrase-multilingual-MiniLM-L12-v2-onnx-Q\
    ├── refs\main                      (contiene: 0000000000000000000000000000000000000001)
    └── snapshots\0000000000000000000000000000000000000001\
        ├── model_optimized.onnx
        ├── config.json
        ├── tokenizer.json
        ├── tokenizer_config.json
        └── special_tokens_map.json
```

(La revisión es ficticia a propósito; documéntalo como riesgo. Cárgala con `local_files_only=True`.)

Si el usuario no los tiene y hay acceso a HuggingFace, `fetch_model.py` los descarga (usando `truststore.inject_into_ssl()` si está instalado).

---

## 5. Especificación técnica (comportamiento exacto)

### 5.1 Estructura de carpetas

```
RagChat/
├── main.py                  # entrada; --selftest, --debug
├── ragchat/
│   ├── __init__.py          # __version__ = "1.0.0"
│   ├── paths.py
│   ├── settings.py
│   ├── splitter.py
│   ├── embeddings.py
│   ├── vectorstore.py
│   ├── ingestion.py
│   ├── llm_provider.py
│   ├── prompts.py
│   ├── rag.py
│   ├── service.py
│   ├── logging_setup.py
│   ├── prompts/             # v1_asistente.txt, v2_resumido_directo.txt
│   └── ui/
│       ├── __init__.py
│       ├── main_window.py
│       ├── ingest_dialog.py
│       ├── settings_dialog.py
│       ├── info_dialogs.py
│       └── workers.py
├── tests/test_backend.py
├── models/                  # ver sección 4
├── requirements.txt
├── ragchat.spec
├── build.ps1
├── fetch_model.py
├── README.md
└── PROJECT_STATE.md
```

### 5.2 `paths.py`
- `APP_NAME = "RagChat"`.
- `resource_path(*parts)`: base = `sys._MEIPASS` si existe (PyInstaller), si no la raíz del proyecto. Para recursos de solo lectura.
- `data_dir()`: `%LOCALAPPDATA%\RagChat` (fallback `~/AppData/Local`), se crea si no existe. Sin permisos de administrador.
- `index_dir()` = `data_dir()/index`; `models_dir()` = `resource_path("models")`; `prompts_dir()` = `resource_path("ragchat","prompts")`.

### 5.3 `settings.py`
- `KEYRING_SERVICE = "RagChat"`.
- `PROVIDERS = {"openai": {model "gpt-4o", base_url None, env "OPENAI_API_KEY"}, "groq": {model "openai/gpt-oss-120b", base_url "https://api.groq.com/openai/v1", env "GROQ_API_KEY"}}`.
- `@dataclass Settings`: `provider="openai"`, `llm_model=""`, `prompt="v1_asistente"`, `k=4`, `chunk_size=512`, `chunk_overlap=50`, `docs_dir=""`.
  - `validate()` → `ValueError` si proveedor no soportado; `k` fuera de 1–10; `chunk_size < 100` o `chunk_overlap` fuera de `[0, chunk_size)`.
  - propiedad `model`: `llm_model.strip()` o el modelo por defecto del proveedor.
- `load_settings()`: lee `config.json`; ignora claves desconocidas; si está corrupto usa valores por defecto; migra el nombre antiguo de prompt `v1_asistente_rrhh` → `v1_asistente`; llama a `validate()`.
- `save_settings()`: valida y escribe JSON (`indent=2`, `ensure_ascii=False`). **La API key nunca va en `config.json`.**
- `get_api_key(provider)`: primero `keyring`, luego variable de entorno; captura `KeyringError`.
- `set_api_key(provider, key)`: guarda en keyring; clave vacía → elimina la guardada.

### 5.4 `splitter.py` (propio, equivalente a `RecursiveCharacterTextSplitter`)
- Separadores en orden: `["\n\n", "\n", " ", ""]`.
- `_split(text,size,overlap,separators)`: usa el primer separador presente en el texto; las partes `<= size` se acumulan y se unen con `_merge`; las partes mayores se subdividen recursivamente con los separadores restantes.
- `_merge(pieces, sep, size, overlap)`: agrupa piezas hasta `size` caracteres y conserva `overlap` caracteres al inicio del siguiente fragmento.
- `split_text(text, chunk_size=512, chunk_overlap=50)`: `ValueError` si `chunk_size<=0` o `overlap` fuera de `[0,chunk_size)`; devuelve fragmentos con `.strip()` y sin vacíos.

### 5.5 `embeddings.py`
- `EMBEDDINGS_MODEL = "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"`.
- `Embedder(local_only=True)`: importa `fastembed.TextEmbedding` **de forma diferida** dentro del constructor; `cache_dir=str(models_dir())`, `local_files_only=local_only`.
- `embed(texts) -> np.ndarray float32 (n,384)` **normalizado** (norma 1; `np.clip(norms,1e-12,None)` para evitar división por cero), de modo que el producto interno = similitud coseno.

### 5.6 `vectorstore.py` (FAISS)
- `@dataclass Chunk(text, source, page|None)` (`page` base 1).
- `VectorStore(vectors, chunks, meta=None, index=None)`: crea `faiss.IndexFlatIP(dim)` con vectores `float32` contiguos, o recibe un `index` ya cargado. **Invariante** `index.ntotal == len(chunks)`; si no, `ValueError("El índice está corrupto…")`.
- `search(query_vector, k=4) -> list[Chunk]`: `[]` si no hay chunks; `k = min(k, len(chunks))`; ignora ids `< 0`; ordenados de mayor a menor similitud.
- `save(path)`: **escritura atómica**: escribe en `<path>.tmp`, luego borra `path` y renombra. Archivos: `index.faiss` (se serializa con `faiss.serialize_index(...).tobytes()` y `write_bytes`, **no** `faiss.write_index`, por problemas con rutas no ASCII en Windows) y `chunks.json` (`{"meta":..., "chunks":[{text,source,page},...]}`, UTF-8, `ensure_ascii=False`). **Sin pickle.**
- `load(path)`: `FileNotFoundError("Aún no hay documentos indexados. Usa 'Documentos…' para cargar tus PDFs.")` si falta alguno; usa `faiss.deserialize_index(np.frombuffer(bytes, dtype=np.uint8))`.
- `delete(path)` (staticmethod): `shutil.rmtree` de `path` y `<path>.tmp` con `ignore_errors=True`; si `path` sigue existiendo lanza `OSError`. Idempotente.

### 5.7 `ingestion.py`
- `BATCH_SIZE = 32`; `Progress = Callable[[str,int,int],None]`.
- `IngestionCancelled(Exception)`.
- `@dataclass IngestionResult`: `n_docs`, `n_pages`, `n_chunks`, `skipped: list[str]`, `documents: list[dict]` (cada uno: `name`, `path`, `pages`, `chunks`).
- `collect_pdfs(folder)`: `rglob` recursivo, extensión `.pdf` sin distinguir mayúsculas, ordenado; `FileNotFoundError` si la carpeta no existe o no hay PDF.
- `_read_pdf(pdf)`: `pypdf.PdfReader`; devuelve `(n_página_base0, texto.strip())` omitiendo páginas vacías.
- `ingest(folder, embedder, chunk_size, chunk_overlap, progress=None, is_cancelled=lambda: False, target=None)`:
  1. Recorre PDF; consulta `is_cancelled()` antes de cada uno → `IngestionCancelled`.
  2. PDF dañado/protegido → `skipped` como `"<nombre> (<TipoExcepción>)"` y **continúa**; PDF sin texto → `"<nombre> (sin texto extraíble)"`.
  3. Crea `Chunk(texto, pdf.name, número+1)` por cada fragmento de cada página.
  4. Si no hay ningún chunk: `ValueError("Ningún PDF contiene texto extraíble (¿son documentos escaneados?).")`.
  5. Embeddings por lotes de 32, comprobando cancelación entre lotes, reportando `("Generando embeddings", i, total)`.
  6. `meta`: `source_dir`, `created_at` (UTC ISO, segundos), `n_docs`, `chunk_size`, `chunk_overlap`, `documents`, `skipped`.
  7. Guarda con `VectorStore(np.vstack(vectors), chunks, meta).save(target or index_dir())`. El índice anterior solo se reemplaza al final (atómico).
  8. Log: inicio, cada documento, omitidos y resumen. **No** loguear texto de documentos.

### 5.8 `llm_provider.py`
- `MissingApiKey(Exception)`.
- `LLMClient(settings)`: obtiene API key con `get_api_key`; si no hay → `MissingApiKey("Falta la API key de <proveedor>. Configúrala en 'Configuración…'.")`. `OpenAI(api_key, base_url=PROVIDERS[...]["base_url"], timeout=60, max_retries=2)`.
- `complete(prompt) -> str`: `chat.completions.create(model, temperature=0, messages=[{"role":"user","content":prompt}])`; devuelve `(content or "").strip()`.

### 5.9 `prompts.py`
- `DEFAULT_PROMPT = "v1_asistente"`; `list_prompts()` (stems de `*.txt`, ordenados); `load_prompt(name)` → `FileNotFoundError("Prompt no encontrado: …")`.
- Copia los prompts desde el repo original y **genericízalos** (sin referencias a RRHH ni a empresas concretas). Plantillas con placeholders `{question}` y `{context}`.
- `v1_asistente.txt` (texto exacto):

```
Eres un asistente experto que responde preguntas sobre los documentos internos de la organización.

Tu tarea es responder las preguntas del usuario utilizando exclusivamente la información contenida en los documentos internos.

Responde de forma clara, formal y profesional. Si no sabes la respuesta, admite que no tienes suficiente información.

Pregunta: {question}
Contexto: {context}
```

- `v2_resumido_directo.txt`: tómalo de la carpeta de prompts del repo original (versión resumida/directa), con los mismos placeholders y también genérico.

### 5.10 `rag.py`
- Constantes: `MAX_HISTORY_TURNS = 6`, `MAX_QUESTION_CHARS = 2000`.
- `CONDENSE_PROMPT` (texto exacto):

```
Dado el siguiente historial de conversación y una pregunta de seguimiento, reescribe la pregunta de seguimiento como una pregunta independiente, en el mismo idioma. Responde solo con la pregunta reescrita.

Historial:
{history}

Pregunta de seguimiento: {question}

Pregunta independiente:
```

- `@dataclass Source(document, page, snippet)`; `@dataclass Answer(text, sources, latency)`.
- `format_sources(chunks)`: agrupa por `(source,page)` sin duplicados, conservando el orden.
- `render_prompt(template, **values)`: **una sola pasada** con `re.sub(r"\{(\w+)\}", ...)`; los placeholders desconocidos se dejan intactos. **No usar `str.format`**: el texto de los PDF puede contener llaves.
- `RagPipeline(store, embedder, llm, prompt_template, k=4)` (sin estado de historial; se llama `RagPipeline` y no `RagChat` para no confundirse con el nombre del proyecto):
  - `_standalone_question(question, history)`: sin historial devuelve la pregunta tal cual (sin llamar al LLM); con historial arma `Usuario: …\nAsistente: …` con los últimos 6 turnos y pide la reescritura al LLM; si responde vacío usa la original.
  - `ask(question, history=None) -> Answer`: `strip`; vacía → `ValueError("La pregunta está vacía")`; recorta a 2000 caracteres; mide latencia con `time.perf_counter()`; reformula → embebe → `store.search(vec, k)` → contexto = textos unidos con `"\n\n"` → `llm.complete(render_prompt(plantilla, question=standalone, context=context))`.

### 5.11 `service.py` — `ChatService(settings)`
Fachada única para la UI. Crea de forma **perezosa** embedder, índice y `RagPipeline`.
- `update_settings(settings)`: guarda y descarta el `RagPipeline` en caché.
- `index_info() -> dict | None`: `{**store.meta, "n_chunks": len(chunks)}` o `None` si no hay índice.
- `ingest(folder, progress=None, is_cancelled=...)`: llama a `ingest(...)` con `chunk_size/overlap` de Settings; después invalida `_store` y `_chat`.
- `clear_index()`: `VectorStore.delete(index_dir())`, invalida estado, log.
- `ask(question, history) -> Answer`: construye `RagPipeline` si hace falta (`LLMClient`, `load_prompt`, `k`); registra en log tiempo, nº de referencias, k y modelo. **No** loguear el texto de la pregunta.

### 5.12 `logging_setup.py`
- `log_path() = data_dir()/"ragchat.log"`.
- `setup_logging(debug=False)`: `logging.basicConfig(force=True)` con `RotatingFileHandler(maxBytes=2_000_000, backupCount=3, encoding="utf-8")`; formato `"%(asctime)s %(levelname)-7s %(threadName)s %(name)s: %(message)s"`; nivel DEBUG con `--debug`, si no INFO. Redirige `sys.excepthook` y `threading.excepthook` al log (el `.exe` no tiene consola). Log inicial `=== RagChat iniciado (debug=…) ===`.

### 5.13 Interfaz (PySide6)

**`workers.py`**
- `TaskThread(QThread)` con señales `succeeded(object)` y `failed(str)`; `run()` ejecuta `fn()` y emite resultado; ante excepción hace `log.exception` y emite `failed(_friendly(exc))`.
- `_friendly(exc)` (por nombre de clase, sin importar `openai`): `IngestionCancelled` → "Proceso cancelado."; `APIConnectionError`/`APITimeoutError` → "No hay conexión con el proveedor del modelo. Verifica internet o proxy corporativo."; `AuthenticationError` → "La API key fue rechazada. Revísala en 'Configuración…'."; `RateLimitError` → "Se alcanzó el límite de uso del proveedor. Intenta de nuevo en un momento."; otro → `str(exc) or nombre`.

**`main_window.py` — `MainWindow(QMainWindow)`** (título `RagChat <versión>`, 900×680)
- Centro: `QTextBrowser` (chat) + fila con `QLineEdit` (placeholder "¿Qué deseas consultar?", Enter envía) y botón **Enviar**.
- Menú (en este orden): **Documentos…**, **Documentos procesados**, **Configuración…**, **Registro**, **Nueva conversación**.
- Barra de estado: `"<proveedor> · <modelo> · k=<k> · índice: <n docs> docs / <n> fragmentos"` o `"sin documentos"`.
- Si no hay índice, mensaje del sistema: "Aún no hay documentos cargados. Usa **Documentos…** y escribe la ruta de la carpeta con tus PDF."
- `_send`: ignora texto vacío o si hay consulta en curso; muestra "Tú" (azul `#1a5fb4`, **HTML-escapado**), deshabilita entrada, lanza `TaskThread(service.ask)` con copia del historial.
- `_answered`: agrega `(pregunta, respuesta)` al historial; muestra "RagChat" (verde `#26a269`) con la respuesta escapada (`\n`→`<br>`), y debajo "Referencias:" con `• documento — página N` y `⏱ x.x s`.
- `_failed`: aviso gris con `⚠️` y mensaje escapado. Mensajes del sistema en gris `#888`.
- "Nueva conversación": limpia historial y chat; **no** toca el índice (el índice es persistente).
- `closeEvent`: si hay consulta en curso, informa y `ignore()`.
- `run()`: `setup_logging(debug="--debug" in sys.argv)`, `QApplication`, `MainWindow(ChatService(load_settings()))`.

**`ingest_dialog.py` — `IngestDialog`**
- `QLineEdit` de ruta (prellenado con `settings.docs_dir`; placeholder con ejemplo `C:\Documentos\PDF`), botón **Examinar…** (`QFileDialog.getExistingDirectory`), etiqueta con el estado del índice, botones **Iniciar ingesta** / **Cancelar**, `QProgressBar` y `QPlainTextEdit` de solo lectura con el progreso.
- Texto: "Carpeta con los documentos PDF (se incluyen subcarpetas):".
- Señales: `ingested` (al terminar bien) y `progress_msg(str)` (para emitir desde el hilo de trabajo de forma segura).
- Iniciar: ruta vacía → aviso; si ya hay índice pregunta "Se reemplazará el índice actual por el de esta carpeta. ¿Continuar?"; barra indeterminada; progreso solo muestra cada línea si `total <= 50` o es el primer/último lote.
- Cancelar: activa una bandera que el hilo consulta entre PDF y lotes (no es instantáneo).
- Al terminar: resumen "Listo: N documentos, N páginas, N fragmentos.", una línea `✅ nombre: N páginas, N fragmentos` por documento y `⚠️ Omitido: …` por cada omitido; llama al callback `on_folder_chosen(folder)` (la ventana guarda `docs_dir` en `config.json`).
- `reject()` bloqueado mientras corre la ingesta.

**`settings_dialog.py` — `SettingsDialog`**
- Campos: Proveedor (`QComboBox`), Modelo (`QLineEdit`, placeholder = modelo por defecto del proveedor), API key (`QLineEdit` en modo `Password`; placeholder "Guardada (dejar vacío para conservarla)" o "Pega tu API key"), Prompt (`QComboBox` con `list_prompts()`), Fragmentos (k) (`QSpinBox` 1–10). Botones Guardar/Cancelar.
- Guardar: `dataclasses.replace` + `save_settings`; la API key solo se escribe si se tecleó una; errores en `QMessageBox.warning`. Resultado en `result_settings`.
- `chunk_size` y `chunk_overlap` **no** se exponen en la UI (solo `config.json`).

**`info_dialogs.py`**
- `DocumentsDialog(service)`: sin índice → "Aún no hay documentos cargados. Usa 'Documentos…' para ingestar."; con índice → resumen (documentos · páginas · fragmentos · carpeta · fecha UTC), tabla (Documento, Páginas, Fragmentos, Estado "✅ Procesado"), caja de omitidos ("⚠️ Omitidos:") y botón **Limpiar documentos procesados** (confirmación con "No" por defecto; llama a `service.clear_index()`; errores `OSError` en `QMessageBox.warning`; marca `cleared=True` y cierra). La ventana principal, si `cleared`, refresca la barra y muestra aviso "Documentos procesados eliminados. Usa **Documentos…** para ingestar desde cero."
- `LogDialog`: visor de solo lectura de las **últimas 200 000 bytes** del log (`errors="replace"`), con `QTimer` cada 2 s, scroll al final solo si ya estaba abajo, botones **Actualizar** y **Abrir carpeta** (`os.startfile`), y la ruta del log visible.

### 5.14 `main.py`
- `run()` por defecto; `--debug` sube el nivel del log.
- `--selftest` (el `.exe` no tiene consola, por eso escribe a archivo): carga `Embedder`, embebe 3 frases (`"beneficios de salud"`, `"health benefits"`, `"receta de cocina"`), crea un `VectorStore` de 3 chunks, busca con el vector de la 2.ª y verifica que el top-1 sea `"health"`; registra el backend de keyring y `list_prompts()`; escribe `%LOCALAPPDATA%\RagChat\selftest.txt` con líneas `embeddings: OK (3, 384)`, `faiss: OK (top=health)`, `keyring: <clase>`, `prompts: [...]` o `ERROR: ...`; código de salida 0/1.

### 5.15 Pruebas (`tests/test_backend.py`, pytest, 10 casos mínimos)
1. splitter respeta tamaño y solapamiento; 2. splitter rechaza overlap inválido; 3. VectorStore guarda/carga/busca (`k` > nº de chunks devuelve todos); 4. `delete` elimina el índice y es idempotente; 5. `load` sin índice → `FileNotFoundError`; 6. `collect_pdfs` valida carpeta inexistente/sin PDF; 7. `ingest` omite un PDF roto y falla si ninguno tiene texto (usa un embedder falso, sin modelo real); 8. `RagPipeline` arma el prompt con contexto e historial (LLM y embedder falsos); 9. `RagPipeline` rechaza pregunta vacía; 10. `render_prompt` conserva placeholders desconocidos y soporta llaves en el contexto.
Las pruebas de UI se hacen con `QT_QPA_PLATFORM=offscreen`.

### 5.16 Guía visual de la GUI (cómo debe quedar la réplica)

Los textos, el orden y los nombres de abajo son **obligatorios**. Los bocetos son orientativos (distribución, no píxeles). Toda la UI está en español, usa el estilo nativo de Qt en Windows y ninguna operación larga corre en el hilo de la interfaz (siempre `TaskThread`).

#### Ventana 1 — Principal (`MainWindow`, 900×680, título `RagChat <versión>`)

```
┌─ RagChat 1.0.0 ────────────────────────────────────────────────┐
│ Documentos… │ Documentos procesados │ Configuración… │ Registro │ Nueva conversación │  ← barra de menú (acciones directas, sin submenús)
├────────────────────────────────────────────────────────────────┤
│  Tú                                                            │
│  ¿Cuántos días de vacaciones hay?                (azul)        │
│                                                                │
│  RagChat                                                       │
│  Según el documento… (respuesta)                 (verde)       │  ← área de chat (QTextBrowser, solo lectura)
│  Referencias:                                                  │
│  • politicas.pdf — página 3                                    │
│  ⏱ 2.4 s                                                       │
│  ⚠️ No hay conexión con el proveedor…            (aviso gris)  │
├────────────────────────────────────────────────────────────────┤
│ [ ¿Qué deseas consultar?                         ] [ Enviar ]  │  ← entrada + botón
├────────────────────────────────────────────────────────────────┤
│ openai · gpt-4o-mini · k=4 · índice: 3 docs / 120 fragmentos   │  ← barra de estado
└────────────────────────────────────────────────────────────────┘
```

| Elemento | Función |
|---|---|
| **Documentos…** | Abre la ventana *Cargar documentos* (ingesta de una carpeta de PDF). |
| **Documentos procesados** | Abre la ventana con el detalle de lo ingerido y el botón de limpieza. |
| **Configuración…** | Abre proveedor LLM, modelo, API key, prompt y k. Al guardar, refresca la barra de estado. |
| **Registro** | Abre el visor del log para el desarrollador. |
| **Nueva conversación** | Borra historial y pantalla; **no** borra el índice (es persistente). |
| Caja de texto | Escribe la pregunta; **Enter** equivale a **Enviar**. Se deshabilita mientras hay una consulta. |
| **Enviar** | Lanza la consulta RAG en segundo plano. Ignora texto vacío o si ya hay una consulta en curso. |
| Área de chat | Muestra mensajes "Tú" (azul `#1a5fb4`), "RagChat" (verde `#26a269`) con referencias y latencia, y avisos del sistema/errores (gris `#888`, con ⚠️). Todo texto del usuario/modelo va HTML-escapado. |
| Barra de estado | `proveedor · modelo · k=N · índice: …`; durante una consulta muestra "Consultando documentos…". |

Estado inicial sin índice: el chat muestra el aviso gris "Aún no hay documentos cargados. Usa **Documentos…** y escribe la ruta de la carpeta con tus PDF." y la barra dice "índice: sin documentos".

#### Ventana 2 — Cargar documentos (`IngestDialog`, modal)

```
┌─ Cargar documentos ────────────────────────────────────────────┐
│ Carpeta con los documentos PDF (se incluyen subcarpetas):      │
│ [ C:\Documentos\PDF                         ] [ Examinar… ]    │
│ Índice actual: 3 documentos, 120 fragmentos (o "sin índice")   │
│ [ Iniciar ingesta ] [ Cancelar ]                               │
│ [████████░░░░░░░░ barra de progreso ░░░░░░░░░░░░]              │
│ ┌ registro de progreso (solo lectura) ─────────────────────┐   │
│ │ ✅ manual.pdf: 12 páginas, 40 fragmentos                  │   │
│ │ ⚠️ Omitido: escaneado.pdf (sin texto)                     │   │
│ │ Listo: 3 documentos, 30 páginas, 120 fragmentos.          │   │
│ └──────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘
```

| Elemento | Función |
|---|---|
| Campo de ruta | Carpeta con los PDF; viene prellenado con la última usada (`docs_dir`). |
| **Examinar…** | Selector nativo de carpeta (`QFileDialog.getExistingDirectory`). |
| Etiqueta de índice | Informa si ya existe un índice que será reemplazado. |
| **Iniciar ingesta** | Valida la ruta (vacía → aviso); si ya hay índice pide confirmar el reemplazo; corre la ingesta en un hilo (leer PDF → trocear → embeddings → FAISS). |
| **Cancelar** | Pide cancelar; se atiende entre PDF/lotes (no es instantáneo). |
| Barra de progreso | Indeterminada mientras trabaja. |
| Registro de progreso | Una línea ✅ por documento, ⚠️ por omitido y el resumen final. Es la forma de saber que la ingesta salió bien. |
| Cierre (X/Esc) | Bloqueado mientras corre la ingesta. |

#### Ventana 3 — Documentos procesados (`DocumentsDialog`, modal)

- **Sin índice:** solo el texto "Aún no hay documentos cargados. Usa 'Documentos…' para ingestar."
- **Con índice:**
  1. Resumen (documentos · páginas · fragmentos · carpeta · fecha UTC).
  2. Tabla de 4 columnas: **Documento**, **Páginas**, **Fragmentos**, **Estado** ("✅ Procesado").
  3. Si hubo omitidos, bloque "⚠️ Omitidos:" con motivo.
  4. Botón **Limpiar documentos procesados**: pide confirmación (por defecto **No**); si se acepta, borra el índice (`service.clear_index()`), cierra la ventana y la principal refresca la barra de estado y muestra "Documentos procesados eliminados. Usa **Documentos…** para ingestar desde cero." Si el borrado falla (`OSError`, p. ej. archivo bloqueado) muestra un `QMessageBox.warning` y no cierra.

#### Ventana 4 — Configuración (`SettingsDialog`, modal, formulario)

| Campo | Control | Función |
|---|---|---|
| Proveedor LLM | `QComboBox` (openai, groq) | Elige el proveedor; al cambiarlo se actualiza el placeholder del modelo. |
| Modelo | `QLineEdit` | Nombre del modelo; vacío usa el modelo por defecto del proveedor (visible como placeholder). |
| API key | `QLineEdit` modo contraseña | Placeholder "Guardada (dejar vacío para conservarla)" o "Pega tu API key". Solo se escribe en Windows Credential Manager si se teclea algo; nunca va a `config.json`. |
| Prompt | `QComboBox` | Plantillas de `prompts/` (`v1_asistente`, `v2_resumido_directo`, …). |
| Fragmentos (k) | `QSpinBox` 1–10 | Cuántos fragmentos recupera el buscador por pregunta. |
| **Guardar** | botón | Valida, guarda `config.json` y la clave; errores en `QMessageBox.warning`. |
| **Cancelar** | botón | Cierra sin cambios. |

`chunk_size` y `chunk_overlap` no aparecen en la UI (solo en `config.json`).

#### Ventana 5 — Registro de la aplicación (`LogDialog`, para el desarrollador)

```
┌─ Registro de la aplicación ────────────────────────────────────┐
│ C:\Users\…\AppData\Local\RagChat\ragchat.log                   │
│ [ Actualizar ] [ Abrir carpeta ]                               │
│ ┌ visor de solo lectura (últimos 200 000 bytes) ───────────┐   │
│ │ 2026-… INFO    TaskThread … ingestion: …                  │   │
│ └──────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘
```

| Elemento | Función |
|---|---|
| Ruta del log | Indica dónde está `ragchat.log`. |
| Visor | Muestra las últimas líneas; se autoactualiza cada 2 s y solo hace scroll al final si el usuario ya estaba abajo. |
| **Actualizar** | Relee el archivo al instante. |
| **Abrir carpeta** | Abre la carpeta de datos en el Explorador (`os.startfile`). |

#### Diálogos auxiliares (`QMessageBox`)
- Confirmación de reemplazo de índice (ingesta) y de limpieza (documentos procesados; por defecto "No").
- Avisos de ruta vacía, errores de configuración y errores de borrado.
- Cierre de la ventana principal con consulta en curso: informa que debe esperar y cancela el cierre.

#### Flujo de uso esperado (para validar la UI a mano)
1. Primer arranque → aviso de "sin documentos". 2. **Configuración…** → pegar API key → Guardar. 3. **Documentos…** → elegir carpeta → **Iniciar ingesta** → ver ✅ por documento. 4. **Documentos procesados** → confirmar la tabla. 5. Preguntar → respuesta con referencias y tiempo. 6. **Registro** → ver trazas. 7. **Limpiar documentos procesados** → barra vuelve a "sin documentos".

---

## 6. Fases de trabajo (con verificación obligatoria)

| Fase | Tarea | Verificación |
|---|---|---|
| 1 | Analizar el repo (sección 2) y confirmar el entorno (sección 3). | Versión de Python y venv creado. |
| 2 | Instalar dependencias en el venv. | `pip list` muestra las versiones. |
| 3 | Backend: `paths`, `settings`, `splitter`, `embeddings`, `vectorstore`, `ingestion`, `llm_provider`, `prompts`, `rag`, `service`, `logging_setup`. | `pytest` en verde (10 casos). |
| 4 | Colocar el modelo (sección 4). | Embedder offline: similitud alta (~0.9+) entre frases equivalentes ES/EN y baja (~0.1) con una no relacionada. |
| 5 | Ingesta real de los PDF de ejemplo del repo original. | Nº de documentos/páginas/fragmentos y una búsqueda con resultados coherentes. |
| 6 | Interfaz PySide6 (sección 5.13) y `main.py`. | Instanciar ventana y diálogos con `QT_QPA_PLATFORM=offscreen` sin errores. |
| 7 | `ragchat.spec`, `build.ps1`, `fetch_model.py` (sección 7). | Build exitoso y `dist\RagChat.exe` generado. |
| 8 | `--selftest` sobre el `.exe`. | `selftest.txt` con los 4 resultados OK. |
| 9 | `README.md` y `PROJECT_STATE.md`. | Documentos coherentes con el código. |

---

## 7. Empaquetado

**`ragchat.spec`**
```python
from PyInstaller.utils.hooks import collect_data_files, collect_submodules

datas = [("models", "models"), ("ragchat/prompts", "ragchat/prompts")]
datas += collect_data_files("fastembed")
hiddenimports = collect_submodules("keyring.backends")

a = Analysis(
    ["main.py"],
    pathex=["."],
    datas=datas,
    hiddenimports=hiddenimports,
    excludes=["tkinter", "matplotlib", "pytest", "PySide6.QtWebEngineCore", "PySide6.QtQml", "PySide6.Qt3DCore"],
)
pyz = PYZ(a.pure)
exe = EXE(pyz, a.scripts, a.binaries, a.datas, [], name="RagChat", console=False, upx=False)
```
- Modo **onefile**, sin consola, **sin UPX** (evita falsos positivos de antivirus).

**`build.ps1`** (parámetro `-Python`, `$ErrorActionPreference="Stop"`, `Set-Location $PSScriptRoot`):
1. `python -m pytest tests -q` → si `$LASTEXITCODE` ≠ 0, `throw "Las pruebas fallaron"`.
2. Si `models\` no contiene `*.onnx`, ejecuta `fetch_model.py` (`throw` si falla).
3. `python -m PyInstaller ragchat.spec --noconfirm --clean` → `throw "PyInstaller falló"` si falla.
4. Imprime la ruta de `dist\RagChat.exe`.

**`fetch_model.py`**: intenta `import truststore; truststore.inject_into_ssl()` (ignora `ImportError`); `TextEmbedding(model_name=EMBEDDINGS_MODEL, cache_dir=str(models_dir()))` e imprime la dimensión.

Comando de build:
```powershell
cd <ruta>\RagChat
& "$env:LOCALAPPDATA\ragchat-build-venv\Scripts\python.exe" -m PyInstaller ragchat.spec --noconfirm --clean
```
Tamaño esperado: ~317 MB (con el modelo). Limpia la carpeta `build\` al terminar.

---

## 8. Datos del usuario en tiempo de ejecución

Todo en `%LOCALAPPDATA%\RagChat\`:
- `config.json` (preferencias, sin API key)
- `index\index.faiss` y `index\chunks.json` (índice persistente; los PDF originales **no** se copian)
- `ragchat.log` (rotativo) y `selftest.txt`
- API key → Administrador de credenciales de Windows (servicio `RagChat`)

El índice **persiste** entre sesiones; "Nueva conversación" solo limpia el historial.

---

## 9. Criterios de aceptación

- [ ] Proyecto 100 % independiente de `GenAIOps_Pycon2025` (verifica con búsqueda de `import app`, `mlflow`, `langchain`, `streamlit` y rutas `..\`).
- [ ] 10 pruebas en verde.
- [ ] Ingesta de los PDF de ejemplo correcta, con documentos procesados visibles en la app.
- [ ] Botón "Limpiar documentos procesados" funcional.
- [ ] `dist\RagChat.exe` generado y `--selftest` con todo OK.
- [ ] Sin secretos en código, logs ni archivos.
- [ ] Docstrings en español en todo el código.
- [ ] `README.md` (uso, build, diagnóstico) y `PROJECT_STATE.md` actualizados.

## 10. Limitaciones que debes declarar honestamente en tu informe

- No se prueba una consulta real al LLM sin una API key del usuario (pídela por variable de entorno, **nunca** la escribas en archivos).
- No se prueba el `.exe` en una máquina limpia (puede requerir VC++ Redistributable x64).
- El `.exe` no está firmado: SmartScreen/AppLocker/antivirus pueden bloquearlo.
- Cada arranque extrae ~317 MB a `%TEMP%` (onefile): el primer inicio es lento.
- Proxy corporativo con inspección TLS puede romper las llamadas al LLM (mitigación posible: `truststore.inject_into_ssl()` al inicio de `main.py`).
- Solo PDF con texto (los escaneados quedan como "sin texto extraíble"); solo Windows x64.
- `chunks.json` guarda el texto de los documentos sin cifrar.
