# Video Duplicate Detection System Implementation Plan

- [ ] 1. Set up project structure and core interfaces
  - Create TypeScript project with proper directory structure (src/models, src/services, src/api, src/workers)
  - Define core TypeScript interfaces for VideoMetadata, FrameFeature, DuplicateResult, and ProcessingJob
  - Set up package.json with required dependencies (NestJS, ClickHouse client, pgvector client, FFmpeg bindings)
  - Configure tsconfig.json with strict TypeScript settings
  - _Requirements: 6.3, 6.4_

- [ ] 2. Implement ClickHouse database schema and connection
  - Write ClickHouse DDL scripts for videos, frames_phash, and duplicate_pairs tables
  - Create ClickHouse connection service with connection pooling and error handling
  - Implement database migration system for schema versioning
  - Write unit tests for database connection and basic CRUD operations
  - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [ ] 3. Create video metadata extraction service
  - Implement VideoMetadataExtractor class using FFmpeg to extract duration, fps, resolution, and audio presence
  - Create file validation service to verify video format and integrity
  - Write SHA1 checksum calculation for video files
  - Implement unit tests for metadata extraction with sample video files
  - _Requirements: 1.1, 5.1_

- [ ] 4. Implement frame extraction worker
  - Create FrameExtractor class using FFmpeg bindings to extract frames at 1fps
  - Implement scene-cut based frame extraction as alternative method
  - Add frame timestamp tracking and scene ID assignment
  - Write unit tests for frame extraction with different video types
  - _Requirements: 1.2_

- [ ] 5. Build pHash generation service
  - Implement pHashGenerator class using imagehash library for perceptual hashing
  - Create batch processing for multiple frames with efficient memory management
  - Add pHash validation and error handling for corrupted frames
  - Write unit tests comparing pHash consistency across similar frames
  - _Requirements: 1.2_

- [ ] 6. Create CLIP embedding generation service
  - Implement EmbeddingGenerator class using PyTorch and CLIP/ViT model
  - Set up model loading and GPU acceleration if available
  - Create batch processing for efficient embedding generation
  - Write unit tests for embedding consistency and dimensionality
  - _Requirements: 1.3_

- [ ] 7. Implement audio fingerprinting service
  - Create AudioFingerprintGenerator using Chromaprint library
  - Add audio extraction from video files using FFmpeg
  - Implement fingerprint storage and retrieval mechanisms
  - Write unit tests for audio fingerprint generation and comparison
  - _Requirements: 1.4_

- [ ] 8. Build vector database integration
  - Implement VectorStore interface with pgvector backend
  - Create embedding insertion and retrieval methods with proper indexing
  - Add vector similarity search with configurable distance metrics
  - Write integration tests for vector operations and performance benchmarks
  - _Requirements: 1.6, 6.2_

- [ ] 9. Create video ingestion orchestration service
  - Implement VideoIngestionService that coordinates all feature extraction steps
  - Add job queue integration for asynchronous processing
  - Create progress tracking and status updates for ingestion jobs
  - Write integration tests for complete ingestion pipeline
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

- [ ] 10. Implement Stage 1 coarse filtering service
  - Create CoarseFilterService with ClickHouse pHash similarity queries
  - Implement Hamming distance calculation for pHash comparison
  - Add metadata-based pre-filtering (duration, aspect ratio)
  - Write unit tests for filtering accuracy and performance
  - _Requirements: 2.1, 2.2_

- [ ] 11. Build Stage 2 vector similarity search
  - Implement VectorSearchService using ANN search on embeddings
  - Create candidate ranking based on cosine similarity scores
  - Add configurable Top-K result limiting
  - Write unit tests for vector search accuracy and recall
  - _Requirements: 2.3_

- [ ] 12. Create Stage 3 temporal alignment service
  - Implement TemporalAlignmentService with DTW algorithm for sequence alignment
  - Add Smith-Waterman algorithm for local alignment detection
  - Create overlap region identification for partial matches
  - Write unit tests for alignment accuracy with synthetic test data
  - _Requirements: 2.4, 2.5_

- [ ] 13. Build duplicate classification service
  - Implement DuplicateClassifier to determine exact/near/partial duplicate types
  - Create confidence score calculation based on multiple similarity metrics
  - Add threshold-based duplicate confirmation logic
  - Write unit tests for classification accuracy across different duplicate types
  - _Requirements: 3.1, 3.2, 3.3_

- [ ] 14. Create similarity search orchestration service
  - Implement SimilaritySearchService that coordinates all three search stages
  - Add result aggregation and ranking across multiple similarity metrics
  - Create search result caching for frequently queried videos
  - Write integration tests for complete search pipeline performance
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

- [ ] 15. Implement REST API endpoints
  - Create NestJS controllers for video upload, duplicate search, and job status
  - Implement request validation and response formatting
  - Add API documentation with OpenAPI/Swagger
  - Write API integration tests with proper error handling scenarios
  - _Requirements: 3.4, 6.4_

- [ ] 16. Build job queue and processing management
  - Implement job queue system for asynchronous video processing
  - Create job status tracking and progress reporting
  - Add job retry logic and failure handling
  - Write unit tests for job lifecycle management
  - _Requirements: 6.5_

- [ ] 17. Create error handling and monitoring
  - Implement CircuitBreaker pattern for external service calls
  - Add comprehensive error logging and metrics collection
  - Create health check endpoints for system monitoring
  - Write unit tests for error scenarios and recovery mechanisms
  - _Requirements: 4.4_

- [ ] 18. Implement performance optimization features
  - Add database query optimization with proper indexing strategies
  - Implement result caching for frequently accessed data
  - Create batch processing optimizations for large video collections
  - Write performance tests to validate P95 latency requirements
  - _Requirements: 4.1, 4.2, 4.3_

- [ ] 19. Create Docker containerization and deployment
  - Write Dockerfiles for API service, worker processes, and database components
  - Create docker-compose.yml for local development environment
  - Add environment configuration management
  - Write deployment documentation and scripts
  - _Requirements: 6.6_

- [ ] 20. Build comprehensive test suite
  - Create end-to-end tests for complete duplicate detection workflow
  - Implement performance benchmarks for ingestion and search operations
  - Add test data generation for various duplicate scenarios
  - Write integration tests for ClickHouse and vector database interactions
  - _Requirements: 4.1, 4.2_