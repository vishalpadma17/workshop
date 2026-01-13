# Comic Book Audio Narration Architecture

## Architecture Diagram

```mermaid
graph TB
    subgraph "User Interface"
        A[Mobile/Web App]
    end
    
    subgraph "API Layer"
        B[Amazon API Gateway]
        C[AWS Lambda - API Handler]
    end
    
    subgraph "Storage"
        D[Amazon S3 - Comic Books]
        E[Amazon S3 - Audio Files]
        P[Amazon S3 - EPUB3 Transcripts]
        F[Amazon DynamoDB - Metadata]
    end
    
    subgraph "AI Processing Pipeline"
        G[AWS Lambda - Image Processor]
        H[Amazon Rekognition - Text Detection]
        I[Amazon Textract - Layout Analysis]
        J[Amazon Bedrock - Content Understanding]
        K[AWS Step Functions - Orchestration]
    end
    
    subgraph "Audio Generation"
        L[Amazon Polly - Text-to-Speech]
        M[AWS Lambda - Audio Processor]
        O[AWS Lambda - EPUB3 Generator]
    end
    
    subgraph "Content Delivery"
        N[Amazon CloudFront]
    end
    
    A -->|Upload Comic| B
    B --> C
    C -->|Store| D
    C -->|Trigger| K
    
    K -->|Start| G
    G -->|Extract Pages| D
    G -->|Detect Text| H
    G -->|Analyze Layout| I
    G -->|Understand Context| J
    
    J -->|Structured Content| M
    J -->|Transcript Data| O
    M -->|Generate Audio| L
    L -->|Multiple Voices| M
    M -->|Store| E
    O -->|Generate EPUB3| P
    M -->|Save Metadata| F
    O -->|Link Audio| P
    
    A -->|Request Audio| B
    B --> C
    C -->|Query| F
    C -->|Retrieve| E
    C -->|Retrieve| P
    N -->|Deliver| A
    E -.->|Cache| N
    P -.->|Cache| N
```

## Architecture Components

### 1. User Interface Layer
- **Mobile/Web App**: User-facing application for uploading comics and listening to narrations

### 2. API & Compute Layer
- **Amazon API Gateway**: RESTful API endpoints for upload, processing status, and audio retrieval
- **AWS Lambda**: Serverless functions for handling requests and processing

### 3. Storage Layer
- **Amazon S3 (Comics)**: Store uploaded comic book files
- **Amazon S3 (Audio)**: Store generated audio narrations
- **Amazon S3 (EPUB3)**: Store EPUB3 transcripts with Media Overlays
- **Amazon DynamoDB**: Store metadata (comic info, processing status, audio mappings)

### 4. AI Processing Pipeline
- **AWS Step Functions**: Orchestrate the multi-step processing workflow
- **Amazon Rekognition**: Detect and extract text from comic panels
- **Amazon Textract**: Analyze page layout and reading order
- **Amazon Bedrock**: Use Claude/LLMs to:
  - Understand context and dialogue attribution
  - Identify character speech vs narration
  - Generate scene descriptions for visual elements
  - Assign appropriate narrator voices

### 5. Audio Generation
- **Amazon Polly**: Convert text to speech with multiple neural voices
  - Different voices for different characters
  - Narrator voice for descriptions
  - Support for SSML (Speech Synthesis Markup Language)
- **AWS Lambda (Audio Processor)**: Combine multiple audio segments
- **AWS Lambda (EPUB3 Generator)**: Create EPUB3 files with:
  - Structured transcript text
  - Media Overlays 3.0 for audio synchronization
  - Accessibility metadata
  - Character/narrator annotations

### 6. Content Delivery
- **Amazon CloudFront**: CDN for fast audio delivery globally

## Processing Flow

1. **Upload**: User uploads comic book through app
2. **Storage**: Comic stored in S3, metadata in DynamoDB
3. **Extraction**: Step Functions triggers processing pipeline
   - Extract individual pages/panels
   - Detect text using Rekognition
   - Analyze layout with Textract
4. **AI Analysis**: Bedrock processes content to:
   - Identify speakers and dialogue
   - Generate visual descriptions
   - Determine reading order
   - Assign voice profiles
5. **Audio Generation**: Polly generates audio with multiple voices
6. **EPUB3 Creation**: Lambda generates EPUB3 transcript with Media Overlays linking text to audio timestamps
7. **Assembly**: Lambda combines audio segments
8. **Delivery**: Audio and EPUB3 files stored in S3, delivered via CloudFront
9. **Playback**: User streams audio or downloads EPUB3 for offline reading

## Key Features

- **Multiple Narrators**: Different Polly voices for characters, narrator, and sound effects descriptions
- **Visual Descriptions**: AI-generated descriptions of artwork and action
- **Intelligent Processing**: Context-aware dialogue attribution
- **EPUB3 Transcripts**: Standard-compliant accessible format with:
  - Media Overlays 3.0 for text-audio synchronization
  - Semantic markup for dialogue and narration
  - Compatible with screen readers and EPUB readers
  - Offline reading support
- **Scalable**: Serverless architecture handles variable load
- **Cost-Effective**: Pay-per-use model
- **Fast Delivery**: Global CDN for low-latency streaming
