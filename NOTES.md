# Objathor Asset Annotation Pipeline - System Architecture

## Overview

The Objathor asset annotation pipeline is a comprehensive system for automatically generating rich semantic annotations for 3D assets using computer vision, language models, and multimodal AI. The pipeline processes GLB files (3D models) and produces detailed JSON annotations describing physical properties, semantic categories, placement constraints, and visual descriptions.

## System Architecture Diagram

```mermaid
graph TB
    subgraph "Input Sources"
        GLB[GLB 3D Model File]
        THOR[AI2-THOR Asset Database]
        OBJ[Objaverse Assets]
    end

    subgraph "3D Rendering Pipeline"
        BLENDER[Blender Renderer]
        ANGLES[Multi-angle Views<br/>0°, 90°, 180°, 270°]
        VERIFY[Image Verification<br/>Non-white check]
    end

    subgraph "Vision-Language Processing"
        VLM[Vision Language Model<br/>GPT-4-Vision]
        PROMPT[Annotation Prompts<br/>Physical & Semantic]
        BATCH[OpenAI Batch Client<br/>Async Processing]
    end

    subgraph "Semantic Enhancement"
        SYNSET[WordNet Synset<br/>Classification]
        EMBED[Description Embeddings<br/>Nearest Neighbors]
        CLASSIFY[Semantic Classifier<br/>Category Matching]
    end

    subgraph "THOR Integration"
        CONTROLLER[AI2-THOR Controller]
        VALIDATE[3D Scene Validation]
        METADATA[THOR Metadata<br/>Physics Properties]
        RENDER_THOR[THOR Scene Renders]
    end

    subgraph "Output Processing"
        ANNOT[JSON Annotations<br/>Structured Data]
        AGGREGATE[Annotation Aggregator<br/>Multi-asset Processing]
        COMPRESS[Compressed Storage<br/>.json.gz format]
    end

    subgraph "Pipeline Orchestration"
        SYNC["Synchronous Pipeline<br/>annotate_asset()"]
        ASYNC["Asynchronous Pipeline<br/>async_annotate_asset()"]
        WORKER[Multiprocess Workers<br/>Parallel Processing]
    end

    %% Data Flow
    GLB --> BLENDER
    THOR --> CONTROLLER
    OBJ --> GLB

    BLENDER --> ANGLES
    ANGLES --> VERIFY
    VERIFY --> VLM

    VLM --> PROMPT
    PROMPT --> BATCH
    BATCH --> SYNSET

    SYNSET --> EMBED
    EMBED --> CLASSIFY
    CLASSIFY --> ANNOT

    CONTROLLER --> VALIDATE
    VALIDATE --> METADATA
    CONTROLLER --> RENDER_THOR
    RENDER_THOR --> VLM

    ANNOT --> AGGREGATE
    AGGREGATE --> COMPRESS

    SYNC --> BLENDER
    ASYNC --> BATCH
    WORKER --> SYNC
    WORKER --> ASYNC

    %% Styling
    classDef input fill:#e1f5fe
    classDef processing fill:#f3e5f5
    classDef ai fill:#fff3e0
    classDef output fill:#e8f5e8
    classDef orchestration fill:#fff8e1

    class GLB,THOR,OBJ input
    class BLENDER,ANGLES,VERIFY,CONTROLLER,VALIDATE,METADATA,RENDER_THOR processing
    class VLM,PROMPT,BATCH,SYNSET,EMBED,CLASSIFY ai
    class ANNOT,AGGREGATE,COMPRESS output
    class SYNC,ASYNC,WORKER orchestration
```

## Core Components

### 1. 3D Asset Processing Pipeline

| Component | File Location | Purpose |
|-----------|---------------|---------|
| **GLB Renderer** | `objathor/utils/blender/__init__.py` | Renders 3D models from multiple angles using Blender |
| **Image Verification** | `objathor/utils/image_processing.py` | Validates rendered images are not blank/white |
| **Asset Converter** | `objathor/asset_conversion/optimization_pipeline.py` | Converts and optimizes 3D assets for THOR |

### 2. Vision-Language Processing

| Component | File Location | Purpose |
|-----------|---------------|---------|
| **GPT Vision Interface** | `objathor/annotation/gpt_from_views.py` | Interfaces with GPT-4-Vision for image analysis |
| **Annotation Prompts** | `objathor/annotation/gpt_from_views.py:32-84` | Structured prompts for extracting object properties |
| **Batch Processing** | `objathor/dataset/openai_batch_client.py` | Manages async OpenAI API requests |

### 3. Semantic Classification

| Component | File Location | Purpose |
|-----------|---------------|---------|
| **Synset Matching** | `objathor/annotation/synset_from_description.py` | Maps descriptions to WordNet synsets |
| **Embedding Search** | `objathor/annotation/synset_from_description.py` | Finds semantically similar objects |
| **Category Classification** | `objathor/annotation/gpt_from_views.py` | Determines object categories and properties |

### 4. THOR Integration

| Component | File Location | Purpose |
|-----------|---------------|---------|
| **THOR Validator** | `objathor/asset_conversion/optimization_pipeline.py` | Validates assets in AI2-THOR scenes |
| **Metadata Extractor** | `objathor/dataset/generate_thor_object_annotations.py` | Extracts physics and geometry data |
| **Scene Renderer** | `objathor/dataset/generate_thor_object_annotations.py:119-130` | Renders objects in THOR environments |

## Data Flow Architecture

### 1. Synchronous Pipeline (`annotate_asset`)

```
GLB File � Blender Render � Image Verification � GPT-4V Analysis � Synset Classification � JSON Output
```

### 2. Asynchronous Pipeline (`async_annotate_asset`)

```
GLB File � Blender Render � Batch Request � Queue Processing � Status Monitoring � Result Aggregation � JSON Output
```

### 3. THOR Asset Pipeline (`generate_thor_object_annotations`)

```
THOR Database � Asset Loading � Scene Validation � Multi-angle Rendering � GPT Analysis � Metadata Fusion � Annotation Storage
```

## Key Data Structures

### Annotation Schema
```json
{
  "uid": "unique_identifier",
  "description": "short visual description",
  "description_long": "detailed 6-sentence description",
  "category": "object category (e.g., 'chair', 'table')",
  "synset": "WordNet synset (e.g., 'chair.n.01')",
  "height": "height in cm",
  "max_dimension": "maximum dimension in cm", 
  "mass": "approximate mass in kg",
  "materials": ["material1", "material2"],
  "composition": [0.7, 0.3],
  "receptacle": true/false,
  "frontView": 0,
  "onCeiling": true/false,
  "onWall": true/false,
  "onFloor": true/false,
  "onObject": true/false,
  "quality": 0-10,
  "scale": 1.0,
  "pose_z_rot_angle": 0.0,
  "annotation_info": {
    "vision_llm": "gpt-4-vision-preview",
    "text_llm": "gpt-4-turbo-preview"
  }
}
```

## Processing Modes

### Mode Comparison

| Feature | Synchronous | Asynchronous | THOR Assets |
|---------|-------------|--------------|-------------|
| **Speed** | Fast | Slow (batched) | Medium |
| **Cost** | Standard API | 50% discount | Standard API |
| **Scalability** | Limited | High | Medium |
| **Reliability** | Immediate feedback | Eventual consistency | Scene validation |
| **Use Case** | Single assets | Bulk processing | THOR integration |

### Status Tracking

| Status | Description | Next Action |
|--------|-------------|-------------|
| `ANNOTATION_SUCCESS` | Completed successfully | Process next asset |
| `BLENDER_RENDER_FAIL` | Rendering failed | Retry or skip |
| `JSON_DECODE_FAIL` | GPT response malformed | Retry with cleanup |
| `ANNOTATE_VIEWS_IN_PROGRESS` | Async request pending | Wait and re-check |
| `SYNSET_IN_PROGRESS` | Synset classification pending | Wait and re-check |

## Error Handling & Recovery

### Failure Modes

1. **Blender Rendering Failures**
   - Timeout after 4 minutes
   - Invalid GLB format
   - Insufficient system resources

2. **Vision Model Failures**
   - API rate limits
   - Invalid image formats  
   - Malformed JSON responses

3. **THOR Integration Failures**
   - Asset loading errors
   - Scene validation failures
   - Physics simulation issues

### Recovery Strategies

- **Retry Logic**: Automatic retries with exponential backoff
- **Graceful Degradation**: Partial annotations when some components fail
- **Status Persistence**: Track processing state across restarts
- **Error Logging**: Detailed error tracking for debugging

## Performance Characteristics

### Throughput Metrics

- **Synchronous**: ~10-15 assets/hour (single-threaded)
- **Asynchronous**: ~100-500 assets/hour (batch processing)
- **Multiprocess**: ~8x speedup with 8 workers

### Resource Usage

- **Memory**: ~2-4GB per worker process
- **Disk**: ~50MB per asset (renders + annotations)
- **Network**: ~1-5MB API requests per asset
- **Compute**: CPU-intensive Blender rendering

### Cost Analysis

- **Vision API**: ~$0.10-0.30 per asset (GPT-4V)
- **Text API**: ~$0.05-0.10 per asset (GPT-4 Turbo)
- **Batch Discount**: 50% reduction for async processing
- **Total**: ~$0.08-0.20 per asset (optimized)

## Configuration & Deployment

### Environment Variables

```bash
OPENAI_API_KEY=sk-...                    # Required for all operations
OBJATHOR_CACHE_PATH=/path/to/cache      # Asset storage location  
THOR_COMMIT_ID=specific_commit_hash     # THOR version pinning
```

### Dependencies

- **Blender**: 3D rendering engine
- **AI2-THOR**: 3D simulation environment  
- **OpenAI API**: Vision and language models
- **NumPy/PIL**: Image and array processing
- **Compress-JSON**: Efficient data storage

This system provides a robust, scalable solution for automated 3D asset annotation, combining computer vision, natural language processing, and 3D simulation to generate rich semantic descriptions suitable for AI training and simulation environments.
