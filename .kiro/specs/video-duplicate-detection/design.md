# Video Duplicate Detection System Design

## Overview

The Video Duplicate Detection System is a scalable, multi-stage pipeline designed to identify duplicate videos in large collections (100,000+ videos). The system employs a three-tier architecture combining ClickHouse for metadata and perceptual hashing, vector databases for semantic similarity, and advanced algorithms for temporal alignment.

### Key Design Principles

- **Staged Filtering**: Progressive refinement from coarse to fine-grained matching
- **Scalable Storage**: ClickHouse columnar compression for efficient storage
- **Modular Architecture**: Loosely coupled components for maintainability
- **Performance Optimization**: Sub-10 second P95 latency for similarity queries

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    A[Video Upload] --> B[Feature Extraction Service]
    B --> C[ClickHouse]
    B --> D[Vector Store]
    
    E[Similarity Search API] --> F[Stage 1: Coarse Filter]
    F --> G[Stage 2: Vector Search]
    G --> H[Stage 3: Temporal Alignment]
    
    F --> C
    G --> D
    H --> I[Results API]
    
    J[Job Queue] --> B
    K[Web Interface] --> E
```

### Component Architecture

The system consists of four primary layers:

1. **Ingestion Layer**: Video processing and feature extraction
2. **Storage Layer**: ClickHouse + Vector database
3. **Search Layer**: Multi-stage similarity detection
4. **API Layer**: REST/GraphQL interfaces

## Components and Interfaces

### 1. Video Ingestion Service

**Technology**: Node.js + TypeScript, FFmpeg, Python workers

**Responsibilities**:
- Video file validation and metadata extraction
- Frame extraction (1fps or scene-cut based)
- Feature generation (pHash, CLIP embeddings, audio fingerprints)
- Data persistence coordination

**Key Interfaces**:

```typescript
interface VideoIngestionService {
  processVideo(videoFile: Buffer, metadata: VideoMetadata): Promise<ProcessingResult>
  extractFrames(videoPath: string, method: 'fixed' | 'scene-cut'): Promise<Frame[]>
  generateFeatures(frames: Frame[]): Promise<VideoFeatures>
}

interface VideoFeatures {
  pHashes: Array<{ timestamp: number; hash: bigint }>
  embeddings: Array<{ timestamp: number; vector: Float32Array }>
  audioFingerprint?: AudioFingerprint
  metadata: VideoMetadata
}
```

### 2. Feature Extraction Workers

**Technology**: Python + OpenCV + PyTorch + imagehash

**Components**:
- **Frame Extractor**: FFmpeg wrapper for frame extraction
- **pHash Generator**: Perceptual hashing using imagehash library
- **Embedding Generator**: CLIP/ViT model for semantic embeddings
- **Audio Processor**: Chromaprint for audio fingerprinting

**Processing Pipeline**:
```python
class FeatureExtractor:
    def extract_phash(self, frame: np.ndarray) -> int
    def extract_embedding(self, frame: np.ndarray) -> np.ndarray
    def extract_audio_fingerprint(self, audio_path: str) -> AudioFingerprint
```

### 3. Storage Layer

#### ClickHouse Schema

```sql
-- Video metadata table
CREATE TABLE videos (
    video_id UInt64,
    duration_sec UInt32,
    fps Float32,
    width UInt16,
    height UInt16,
    has_audio UInt8,
    checksum_sha1 FixedString(40),
    file_size UInt64,
    created_at DateTime,
    updated_at DateTime
) ENGINE = MergeTree()
ORDER BY video_id
SETTINGS index_granularity = 8192;

-- Frame pHash table
CREATE TABLE frames_phash (
    video_id UInt64,
    t_sec UInt32,
    phash64 UInt64,
    scene_id UInt32 DEFAULT 0
) ENGINE = MergeTree()
ORDER BY (video_id, t_sec)
SETTINGS index_granularity = 8192;

-- Duplicate detection results
CREATE TABLE duplicate_pairs (
    id UInt64,
    video_id_a UInt64,
    video_id_b UInt64,
    duplicate_type Enum8('exact' = 1, 'near' = 2, 'partial' = 3),
    confidence_score Float32,
    overlap_start_a UInt32,
    overlap_end_a UInt32,
    overlap_start_b UInt32,
    overlap_end_b UInt32,
    detected_at DateTime
) ENGINE = MergeTree()
ORDER BY (video_id_a, video_id_b)
SETTINGS index_granularity = 8192;
```

#### Vector Database Integration

**Primary Option**: pgvector (PostgreSQL extension)
- Simpler deployment and maintenance
- Good performance for moderate scale
- SQL compatibility

**Alternative Options**: 
- Qdrant: Better performance at scale
- Milvus: Enterprise features

```typescript
interface VectorStore {
  insertEmbeddings(videoId: number, embeddings: EmbeddingVector[]): Promise<void>
  searchSimilar(queryVector: Float32Array, topK: number): Promise<SimilarityResult[]>
  deleteVideo(videoId: number): Promise<void>
}
```

### 4. Multi-Stage Search Engine

#### Stage 1: Coarse Filtering (ClickHouse)

```sql
-- pHash similarity using Hamming distance
SELECT 
    video_id,
    t_sec,
    phash64,
    bitXor(phash64, {query_phash}) as hamming_dist
FROM frames_phash 
WHERE hamming_dist <= {threshold}
ORDER BY hamming_dist
LIMIT 1000;

-- Metadata pre-filtering
SELECT video_id 
FROM videos 
WHERE abs(duration_sec - {query_duration}) <= {duration_threshold}
  AND abs(width/height - {query_aspect_ratio}) <= {aspect_threshold};
```

#### Stage 2: Vector Similarity (ANN Search)

```typescript
class VectorSearchService {
  async findSimilarEmbeddings(
    queryVector: Float32Array, 
    candidateVideoIds: number[],
    topK: number = 100
  ): Promise<VectorSimilarityResult[]> {
    // Use pgvector cosine similarity
    const query = `
      SELECT video_id, timestamp, embedding, 
             1 - (embedding <=> $1) as similarity
      FROM video_embeddings 
      WHERE video_id = ANY($2)
      ORDER BY embedding <=> $1
      LIMIT $3
    `;
    return this.db.query(query, [queryVector, candidateVideoIds, topK]);
  }
}
```

#### Stage 3: Temporal Alignment

```typescript
class TemporalAlignmentService {
  async calculateAlignment(
    videoA: VideoFeatures,
    videoB: VideoFeatures
  ): Promise<AlignmentResult> {
    // Dynamic Time Warping for sequence alignment
    const dtwScore = this.computeDTW(videoA.pHashes, videoB.pHashes);
    
    // Smith-Waterman for local alignment (partial matches)
    const swScore = this.computeSmithWaterman(videoA.embeddings, videoB.embeddings);
    
    return {
      dtwScore,
      swScore,
      alignmentPath: this.extractAlignmentPath(),
      overlapRegions: this.identifyOverlaps()
    };
  }
}
```

### 5. API Layer

**Technology**: NestJS with TypeScript

```typescript
@Controller('duplicates')
export class DuplicateDetectionController {
  @Post('search')
  async findDuplicates(
    @Body() request: DuplicateSearchRequest
  ): Promise<DuplicateSearchResponse> {
    const results = await this.searchService.findDuplicates(request.videoId);
    return {
      videoId: request.videoId,
      duplicates: results.map(r => ({
        videoId: r.videoId,
        duplicateType: r.type,
        confidenceScore: r.confidence,
        overlapRange: r.overlap
      }))
    };
  }

  @Post('upload')
  async uploadVideo(
    @UploadedFile() file: Express.Multer.File
  ): Promise<VideoUploadResponse> {
    const jobId = await this.ingestionService.queueVideo(file);
    return { jobId, status: 'queued' };
  }
}
```

## Data Models

### Core Data Types

```typescript
interface VideoMetadata {
  videoId: number;
  duration: number;
  fps: number;
  width: number;
  height: number;
  hasAudio: boolean;
  checksumSha1: string;
  fileSize: number;
  createdAt: Date;
}

interface FrameFeature {
  videoId: number;
  timestamp: number;
  pHash: bigint;
  embedding?: Float32Array;
  sceneId?: number;
}

interface DuplicateResult {
  videoIdA: number;
  videoIdB: number;
  duplicateType: 'exact' | 'near' | 'partial';
  confidenceScore: number;
  overlapRange: {
    startA: number;
    endA: number;
    startB: number;
    endB: number;
  };
}
```

### Processing State Management

```typescript
interface ProcessingJob {
  jobId: string;
  videoId: number;
  status: 'queued' | 'processing' | 'completed' | 'failed';
  progress: number;
  stages: {
    frameExtraction: JobStage;
    featureGeneration: JobStage;
    storage: JobStage;
  };
  createdAt: Date;
  completedAt?: Date;
}
```

## Error Handling

### Processing Pipeline Errors

1. **Video Format Errors**: Unsupported formats, corrupted files
2. **Feature Extraction Errors**: FFmpeg failures, model inference errors
3. **Storage Errors**: ClickHouse connection issues, disk space
4. **Search Errors**: Query timeouts, vector store unavailability

### Error Recovery Strategies

```typescript
class ErrorHandler {
  async handleProcessingError(error: ProcessingError, context: ProcessingContext) {
    switch (error.type) {
      case 'VIDEO_FORMAT_ERROR':
        return this.retryWithDifferentDecoder(context);
      case 'FEATURE_EXTRACTION_ERROR':
        return this.fallbackToBasicFeatures(context);
      case 'STORAGE_ERROR':
        return this.queueForRetry(context);
      default:
        return this.markAsFailed(context);
    }
  }
}
```

### Circuit Breaker Pattern

```typescript
class CircuitBreaker {
  private failureCount = 0;
  private lastFailureTime?: Date;
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';

  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (this.shouldAttemptReset()) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
}
```

## Testing Strategy

### Unit Testing

- **Feature Extraction**: Test pHash generation, embedding consistency
- **Search Algorithms**: DTW/Smith-Waterman correctness
- **Data Access**: ClickHouse query optimization
- **API Endpoints**: Request/response validation

### Integration Testing

- **End-to-End Pipeline**: Video upload → processing → search
- **Database Integration**: ClickHouse + Vector store consistency
- **Performance Testing**: Latency under load

### Test Data Strategy

```typescript
class TestDataGenerator {
  generateTestVideos(): TestVideo[] {
    return [
      this.createExactDuplicate(),
      this.createNearDuplicate(), // Re-encoded
      this.createPartialDuplicate(), // Trimmed
      this.createSpeedModified(),
      this.createUnrelatedVideo()
    ];
  }

  createSyntheticDuplicates(baseVideo: Video): Video[] {
    return [
      this.applyReencoding(baseVideo),
      this.applyTrimming(baseVideo, 0.1, 0.9),
      this.applySpeedChange(baseVideo, 1.2),
      this.applyColorAdjustment(baseVideo)
    ];
  }
}
```

### Performance Benchmarks

- **Ingestion Rate**: Target 100 videos/hour for 1-hour videos
- **Search Latency**: P95 < 10 seconds for similarity search
- **Storage Efficiency**: <1GB per hour of video content
- **Accuracy Metrics**: Precision/Recall for each duplicate type

This design provides a robust foundation for building a scalable video duplicate detection system that meets all the specified requirements while maintaining flexibility for future enhancements.