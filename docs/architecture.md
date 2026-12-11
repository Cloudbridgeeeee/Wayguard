# Wayguard — proposed AWS architecture

Wayguard is designed on AWS to process large volumes of video securely, apply privacy filters before anything is stored, and update road-segment risk as new footage and reports arrive.

## Request flow

1. Dashcam / CCTV
2. Kinesis Video
3. Rekognition blur
4. SageMaker AI
5. Location Service
6. DynamoDB
7. Officer approval
8. Bedrock brief

## Services

### Amazon Kinesis Video Streams

**Role:** Ingest dashcam and CCTV video

Securely ingests live and uploaded video from vehicles and roadside cameras, with time and location metadata attached to every clip.

### Amazon Rekognition

**Role:** Privacy filtering

Detects faces and number plates so they can be blurred before frames are stored or shown to reviewers.

### Amazon SageMaker AI

**Role:** Hazard and hotspot models

Trains and hosts hazard detection models and spatio-temporal crash-risk models, evaluated against reviewer-confirmed hazards and recorded incidents.

### Amazon Location Service

**Role:** Road segments and routes

Maps every detection to a road segment and checks planned fleet routes against current segment risk.

### Amazon S3

**Role:** Store filtered frames and history

Holds privacy-filtered frames, hazard records and incident history encrypted at rest, with short retention for raw video.

### Amazon DynamoDB

**Role:** Keep risk scores and decisions

Stores segment risk scores, hazards, patrol plans and officer decisions with fast reads for the live map.

### Amazon Bedrock

**Role:** Draft corridor briefs

Drafts plain-language corridor safety briefs from confirmed hazards and approved plans, edited by an officer before sharing.

## Principles

- **Privacy first** — Faces and plates are blurred before storage; raw video is kept only briefly.
- **Roads, not people** — Risk is scored for road segments, never for individual drivers.
- **Explainable hotspots** — Each hotspot shows the hazards and history behind it.

## Safeguards

- **Officers decide** — Wayguard recommends. Officers approve every patrol plan and repair request.
- **Privacy filtered** — Faces and number plates are blurred automatically before any frame is stored or reviewed.
- **Not for enforcement** — Wayguard is not used to identify drivers or issue fines. It predicts road risk.
- **Secure video handling** — Encrypted streams, short retention for raw footage and full access logs.

## MVP scope

We start with one high-risk corridor and the dashcams or CCTV already covering it. Wayguard detects hazards, scores segment risk, and officers review detections and patrol plans — so we can compare incidents against the previous period.

- Dashcam and CCTV upload
- Six hazard classes with privacy blur
- Segment-level risk scores
- Patrol recommendations
- Corridor safety report
