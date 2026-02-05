# Knowledge Graph Pipeline

Pipeline automatizado para la extracción de entidades y construcción de grafos de conocimiento a partir de texto usando LLMs.

## 📋 Descripción

Este proyecto implementa un pipeline completo que:

1. **Procesa texto** mediante chunking inteligente con overlap configurable
2. **Extrae triples** (sujeto-predicado-objeto) usando GPT-4o-mini con prompts optimizados
3. **Normaliza y deduplica** relaciones extraídas
4. **Construye un grafo de conocimiento** usando NetworkX
5. **Visualiza interactivamente** el grafo con ipycytoscape

El sistema está diseñado para convertir documentos no estructurados en grafos de conocimiento estructurados y navegables, facilitando el análisis de relaciones complejas entre entidades.

---

## 🚀 Características

- ✅ **Extracción robusta con LLM:** Usa GPT-4o-mini con temperature=0.0 para máxima consistencia
- ✅ **Manejo de errores en cascada:** Parsing directo → Regex fallback → Validación estructural
- ✅ **Chunking configurable:** Tamaño de chunk y overlap ajustables según el caso de uso
- ✅ **Normalización inteligente:** Elimina duplicados preservando trazabilidad del chunk origen
- ✅ **Visualización interactiva:** Grafo navegable con tooltips, sizing por grado, y layouts configurables
- ✅ **Métricas de calidad:** Estadísticas del grafo (densidad, componentes conexas, distribución de grados)

---

## 📦 Instalación

### Requisitos previos

- Python 3.8+
- pip
- Cuenta de OpenAI con API key

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/HelioCastillo14/knowledge-graph-pipeline.git
cd knowledge-graph-pipeline
```

### Paso 2: Crear entorno virtual (recomendado)

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/Mac
source .venv/bin/activate
```

### Paso 3: Instalar dependencias

```bash
pip install -r requirements.txt
```

### Paso 4: Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```bash
OPENAI_API_KEY=tu-api-key-aqui
OPENAI_API_BASE=https://api.openai.com/v1
```

**⚠️ IMPORTANTE:** Nunca hagas commit del archivo `.env`. Ya está incluido en `.gitignore`.

### Paso 5: Habilitar extensión de Jupyter (si usas Jupyter)

```bash
jupyter nbextension enable --py --sys-prefix ipycytoscape
```

---

## 📚 Dependencias principales

| Librería | Versión | Propósito |
|----------|---------|-----------|
| `openai` | - | Llamadas a la API de OpenAI (GPT-4o-mini) |
| `networkx` | - | Construcción y análisis del grafo de conocimiento |
| `ipycytoscape` | - | Visualización interactiva del grafo en Jupyter |
| `pandas` | - | Manipulación de datos tabulares |
| `python-dotenv` | - | Gestión de variables de entorno |

---

## 🎯 Uso

### Ejecución básica

1. Abre Jupyter Notebook/Lab:
```bash
jupyter notebook
```

2. Navega a `notebooks/dev_notebook.ipynb`

3. Ejecuta las celdas secuencialmente

### Configuración de parámetros

#### **LLM Configuration (Celda 2)**

```python
llm_model = "gpt-4o-mini"  # Modelo de OpenAI
llm_temperature = 0.0       # 0.0 = determinístico, >0 = creativo
llm_tokens_max = 4096       # Límite de tokens en respuesta
```

#### **Chunking Configuration (Celda 4)**

```python
chunk_size = 300           # Palabras por chunk
overlap_size = 50          # Palabras de solapamiento entre chunks
```

**Recomendaciones:**
- **Textos técnicos:** `chunk_size=200-300`, `overlap_size=30-50`
- **Narrativas largas:** `chunk_size=400-500`, `overlap_size=50-100`
- **Documentos cortos:** Ajusta según longitud total

---

## 📊 Estructura del Pipeline

```
┌─────────────────────────┐
│   1. Input Text         │  ← Documento fuente
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   2. Text Chunking      │  ← Fragmentación con overlap
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   3. LLM Extraction     │  ← Llamada a GPT-4o-mini
│      (por cada chunk)   │
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   4. JSON Parsing       │  ← Parsing + validación
│      + Validation       │
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   5. Normalization      │  ← Lowercase + deduplicación
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   6. Graph Construction │  ← NetworkX DiGraph
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   7. Visualization      │  ← ipycytoscape widget
└─────────────────────────┘
```

---

## 📁 Estructura del proyecto

```
knowledge-graph-pipeline/
├── notebooks/
│   └── dev_notebook.ipynb      # Notebook principal del pipeline
├── .env.example                # Plantilla de variables de entorno
├── .gitignore                  # Archivos ignorados por Git
├── requirements.txt            # Dependencias Python
└── README.md                   # Este archivo
```

---

## 🔧 Configuración avanzada

### Personalizar prompts del LLM

Los prompts están en la **Celda 5** del notebook:

```python
extraction_system_prompt = """
Eres un experto en extracción de entidades...
[Personaliza según tu dominio]
"""

extraction_user_prompt_template = """
Extrae TODOS los triples del siguiente texto...
[Ajusta instrucciones según necesidad]
"""
```

### Ajustar estilos de visualización

En la celda de creación del widget (después de la Celda 30):

```python
cytoscape_widget.set_style([
    {
        'selector': 'node',
        'style': {
            'background-color': '#3498db',  # Color de nodos
            'width': 'data(size)',          # Tamaño por grado
            # ... más opciones
        }
    }
])
```

### Cambiar algoritmo de layout

```python
cytoscape_widget.set_layout(
    name='cose',        # Opciones: 'cose', 'circle', 'grid', 'breadthfirst'
    animate=True,
    nodeRepulsion=4000,
    idealEdgeLength=100
)
```

---

## 📈 Métricas y estadísticas

El pipeline genera automáticamente:

- **Número total de triples extraídos**
- **Triples válidos después de normalización**
- **Tasa de duplicación** (indica efectividad del overlap)
- **Chunks fallidos** (errores de parsing o API)
- **Densidad del grafo** (qué tan conectado está)
- **Componentes conexas** (subgrafos aislados)
- **Distribución de grados** (nodos más conectados)

---

## ⚠️ Limitaciones conocidas

1. **Escalabilidad:** El pipeline actual está optimizado para documentos de hasta ~10,000 palabras. Para corpus más grandes, requiere procesamiento en batch.

2. **Costos de API:** Cada chunk genera una llamada a OpenAI. Estima ~$0.001-0.003 por chunk con GPT-4o-mini.

3. **Normalización agresiva:** La conversión a lowercase puede fusionar entidades distintas (e.g., "Apple" la empresa vs "apple" la fruta).

4. **Dependencia de la calidad del prompt:** Resultados varían según la claridad de las instrucciones al LLM.

5. **Visualización:** ipycytoscape puede tener problemas de rendimiento con grafos >500 nodos. Para grafos grandes, considerar alternativas como pyvis o exportar a Gephi.

---

## 🐛 Troubleshooting

### Error: "OPENAI_API_KEY no encontrada"

**Solución:** Verifica que el archivo `.env` existe y tiene el formato correcto:
```bash
OPENAI_API_KEY=sk-...
```

### Error: "Parsing JSON falló"

**Causa:** El LLM devolvió texto mal formateado.

**Solución:** 
- Revisa el prompt (Celda 5)
- Aumenta `llm_tokens_max` si las respuestas están truncadas
- Verifica que usas `response_format={"type": "json_object"}`

### Warning: "LF will be replaced by CRLF"

**Causa:** Diferencias de line endings entre Windows/Unix.

**Solución (opcional):** Configura Git para tu entorno:
```bash
# Windows
git config --global core.autocrlf true

# Linux/Mac
git config --global core.autocrlf input
```

### El grafo no se visualiza

**Soluciones:**
1. Verifica que ejecutaste todas las celdas en orden
2. Confirma que `ipycytoscape` está instalado: `pip list | grep ipycytoscape`
3. Habilita la extensión: `jupyter nbextension enable --py --sys-prefix ipycytoscape`
4. Reinicia el kernel de Jupyter

---

## 🗺️ Roadmap

### v0.2.0 (Próximo release)
- [ ] Exportar grafo a formatos estándar (GraphML, JSON, CSV)
- [ ] Interfaz CLI para procesamiento batch
- [ ] Soporte para múltiples LLMs (Claude, Llama, etc.)
- [ ] Métricas de calidad de extracción (precisión, recall)

### v0.3.0 (Futuro)
- [ ] Sistema de embeddings para búsqueda semántica
- [ ] API REST para queries sobre el grafo
- [ ] Deduplicación semántica (vs. string matching)
- [ ] Integración con bases de datos de grafos (Neo4j, ArangoDB)

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

---

## 👤 Autor

**Helio Castillo**
- GitHub: [@HelioCastillo14](https://github.com/HelioCastillo14)
- Proyecto: [knowledge-graph-pipeline](https://github.com/HelioCastillo14/knowledge-graph-pipeline)

---

## 🙏 Agradecimientos

- OpenAI por GPT-4o-mini
- NetworkX por la librería de grafos
- La comunidad de ipycytoscape por la visualización interactiva

---

## 📞 Soporte

Si encuentras problemas o tienes preguntas:

1. Revisa la sección de [Troubleshooting](#-troubleshooting)
2. Busca en [Issues](https://github.com/HelioCastillo14/knowledge-graph-pipeline/issues) existentes
3. Abre un nuevo Issue con:
   - Descripción del problema
   - Pasos para reproducir
   - Output de error completo
   - Versión de Python y dependencias (`pip list`)

---

**Versión:** 0.1.0  
**Última actualización:** Febrero 2025