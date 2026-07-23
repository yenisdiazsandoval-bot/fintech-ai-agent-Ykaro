# NovaBank AI Agent 🤖🏦

Agente de IA conversacional (RAG) para atención al cliente de una fintech / banco digital.
Responde preguntas de usuarios basándose **únicamente** en documentación oficial: política de
privacidad, términos y condiciones, FAQ de transacciones, política de seguridad/fraude y
tarifas/comisiones.

> ⚠️ **NovaBank es un nombre ficticio de ejemplo.** Reemplaza el contenido de `/docs` por la
> documentación real de tu fintech antes de usarlo en producción.

## 🧠 Arquitectura

```
Usuario → API (FastAPI) → Retrieval (ChromaDB + embeddings locales)
                              ↓
                    Contexto relevante recuperado
                              ↓
                    Claude (Anthropic API) → Respuesta + fuentes
```

- **Base vectorial:** ChromaDB (persistente, local, sin costo).
- **Embeddings:** `sentence-transformers` (modelo `all-MiniLM-L6-v2`, corre localmente).
- **Generación:** Claude (Anthropic API).
- **API:** FastAPI.

## 📂 Estructura del proyecto

```
fintech-ai-agent/
├── docs/                       # Documentación fuente (editable)
│   ├── politica_privacidad.md
│   ├── terminos_condiciones.md
│   ├── faq_transacciones.md
│   ├── politica_seguridad_fraude.md
│   └── tarifas_comisiones.md
├── app/
│   ├── main.py                 # API FastAPI (/chat, /health)
│   ├── rag_chain.py            # Lógica de recuperación + generación
│   ├── ingest.py               # Construye la base vectorial desde /docs
│   ├── config.py                # Configuración y prompt de sistema
│   └── models.py               # Esquemas Pydantic
├── scripts/run_ingest.sh
├── tests/test_api.py
├── vectorstore/                 # Se genera automáticamente (ignorado en git)
├── requirements.txt
├── .env.example
└── .gitignore
```

## 🚀 Puesta en marcha local

### 1. Clonar y crear entorno virtual
```bash
git clone https://github.com/TU_USUARIO/fintech-ai-agent.git
cd fintech-ai-agent
python -m venv venv
source venv/bin/activate    # En Windows: venv\Scripts\activate
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Configurar variables de entorno
```bash
cp .env.example .env
# Edita .env y coloca tu ANTHROPIC_API_KEY
```

### 4. Construir la base vectorial (ingesta de documentos)
```bash
python -m app.ingest
```
Esto lee todos los `.md` de `/docs`, los divide en fragmentos y los guarda en `/vectorstore`.
Debes volver a ejecutar este paso cada vez que edites los documentos.

### 5. Levantar la API
```bash
uvicorn app.main:app --reload --port 8000
```

### 6. Probar el agente
```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "¿Cuál es el límite diario de transferencias?"}'
```

Respuesta esperada (ejemplo):
```json
{
  "answer": "El límite diario estándar es de $5.000.000 COP para cuentas verificadas nivel 2...",
  "sources": ["faq_transacciones.md"]
}
```

## 🧪 Ejecutar pruebas
```bash
pytest tests/
```

## 🔒 Notas de seguridad importantes
- El agente está instruido (ver `app/config.py`) para **nunca** solicitar contraseñas, PIN u OTP.
- Las respuestas se limitan al contexto recuperado de los documentos oficiales para reducir alucinaciones.
- Revisa y ajusta el `SYSTEM_PROMPT` según tus políticas de cumplimiento (compliance) internas.
- Este proyecto es una base técnica de partida; antes de producción se recomienda: revisión legal
  del contenido real, pruebas de red-teaming, logging/auditoría de conversaciones y cifrado de
  la base vectorial si contiene datos sensibles.

## 📦 Cómo subir este repositorio a GitHub

```bash
git init
git add .
git commit -m "Primer commit: agente de IA RAG para NovaBank"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DEL_REPO.git
git push -u origin main
```

## 📝 Personalización
1. Reemplaza el contenido de `/docs/*.md` por tus documentos reales.
2. Ajusta `COLLECTION_NAME`, `CHUNK_SIZE`, `TOP_K` en `app/config.py` según el tamaño de tu documentación.
3. Vuelve a correr `python -m app.ingest` tras cualquier cambio en `/docs`.

## 📄 Licencia
MIT — ver [LICENSE](./LICENSE).
