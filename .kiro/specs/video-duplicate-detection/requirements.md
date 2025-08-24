# Video Duplicate Detection System Requirements

## Introduction

This system is designed to efficiently detect video duplicates in large-scale video libraries (100,000+ long-form videos). It identifies various duplicate patterns including exact matches, edited versions, and partial matches, building a high-performance search system based on ClickHouse.

## Requirements

### Requirement 1: Video Ingestion System

**User Story:** As a system administrator, I want to upload video files (MP4, etc.) and automatically extract features for duplicate detection, so that subsequent duplicate detection processing becomes possible.

#### Acceptance Criteria

1. WHEN a video file (MP4 format) is uploaded THEN the system SHALL execute frame extraction using FFmpeg
2. WHEN frame extraction is completed THEN the system SHALL extract frames at 1fps or scene cuts and generate pHash (64-bit integer)
3. WHEN video frames are processed THEN the system SHALL generate 512-dimensional embedding vectors using CLIP/ViT
4. WHEN the video contains audio THEN the system SHALL generate audio fingerprints using Chromaprint or similar
5. WHEN feature generation is completed THEN the system SHALL store pHash and video metadata in ClickHouse
6. WHEN embedding vectors are generated THEN the system SHALL store vectors in ANN store (pgvector, etc.)

### Requirement 2: Similarity Search System

**User Story:** As a user, I want to efficiently discover videos similar to a specified video using a staged search algorithm, so that I can quickly identify duplicate videos.

#### Acceptance Criteria

1. WHEN similarity search is requested THEN the system SHALL execute coarse filtering using pHash Hamming distance on ClickHouse
2. WHEN coarse filtering is completed THEN the system SHALL apply pre-filtering based on video duration and resolution ratio
3. WHEN pre-filtering is completed THEN the system SHALL extract Top-K candidates using ANN search on embedding vectors
4. WHEN candidates are extracted THEN the system SHALL calculate frame sequence alignment using DTW or Smith-Waterman algorithms
5. WHEN time-series alignment processing is completed THEN the system SHALL detect partial matches (clips/speed changes)

### Requirement 3: Duplicate Detection Result Output

**User Story:** As a user, I want to receive duplicate detection results in a structured format, so that I can understand the type and confidence of duplicates and take appropriate action.

#### Acceptance Criteria

1. WHEN duplicate detection processing is completed THEN the system SHALL output results including video_id_A, video_id_B, duplicate_type, confidence_score, overlap_range
2. WHEN determining duplicate_type THEN the system SHALL set one of: exact (perfect match), near (re-encoded/light editing), partial (partial match)
3. WHEN confidence_score is above threshold THEN the system SHALL confirm the pair as "duplicate"
4. WHEN result output is requested THEN the system SHALL return JSON-formatted results via API (NestJS/Hono)

### Requirement 4: Scalability Requirements

**User Story:** As a system administrator, I want to operate a system that can efficiently process 100,000+ long-form videos (average 1 hour), so that practical performance is maintained even with large-scale libraries.

#### Acceptance Criteria

1. WHEN the system processes 100,000 videos THEN storage usage SHALL be contained to tens to hundreds of GB using ClickHouse columnar compression
2. WHEN similarity search is executed THEN P95 latency SHALL complete within 10 seconds
3. WHEN generating pHash THEN the system SHALL provide options for downsampling from 1fps to Scene-cut/0.2fps
4. WHEN system load is high THEN expansion with ClickHouse cluster or sharding configuration SHALL be possible

### Requirement 5: Data Management System

**User Story:** As a system administrator, I want to efficiently manage video metadata and frame features, so that high-speed search and stable operation can be achieved.

#### Acceptance Criteria

1. WHEN a video is ingested THEN the system SHALL store video_id, duration_sec, fps, width, height, has_audio, checksum_sha1, created_at in the videos table
2. WHEN frame features are generated THEN the system SHALL store video_id, t_sec, phash64 in the frames_phash table
3. WHEN designing database schema THEN the videos table SHALL use MergeTree engine sorted by video_id
4. WHEN storing frame data THEN the frames_phash table SHALL use MergeTree engine sorted by (video_id, t_sec)

### Requirement 6: System Operations

**User Story:** As a system administrator, I want to build an easily operable system based on OSS technology stack, so that cost efficiency and maintainability can be balanced.

#### Acceptance Criteria

1. WHEN building the system THEN ClickHouse OSS SHALL be used as the primary data store
2. WHEN ANN search is required THEN one of pgvector, Qdrant, or Milvus SHALL be selectable
3. WHEN preprocessing is executed THEN FFmpeg, OpenCV, Python (imagehash, PyTorch-CLIP) SHALL be used
4. WHEN API is provided THEN NestJS or Hono framework SHALL be used
5. WHEN batch processing is required THEN job management SHALL be performed with Airflow or Temporal
6. WHEN building infrastructure THEN deployment with Docker Compose or Kubernetes SHALL be possible