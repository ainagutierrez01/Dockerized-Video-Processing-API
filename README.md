# Dockerized Video Processing API

This repository provides a **FastAPI application** for video processing tasks using Docker and FFmpeg. The API enables operations such as resizing, chroma subsampling, extracting video info, and creating containers with multiple audio tracks, all in an isolated, reproducible Docker environment.

## Features

* **Video Resize**: Resize videos to any resolution using a Dockerized FFmpeg container.
* **Chroma Subsampling**: Convert videos to YUV 4:2:2 format for optimized color representation.
* **Video Info**: Retrieve detailed metadata using `ffprobe`.
* **BBB Container**: Trim videos, extract audio in multiple formats (WAV, AAC, MP3, AC3), and package them into a single container.
* **Track Counting**: Count audio tracks in a video.
* **Macroblocks & Motion Vectors**: Analyze video motion data for compression or research.
* **YUV Histogram**: Visualize color distributions and intensity levels in video frames.

## Getting Started

### Prerequisites

* Docker
* Python 3.10+
* FFmpeg (for local operations if needed)

### Running the API

```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`

### API Endpoints

* `GET /` – Test API health
* `GET /ffmpeg/version` – Get FFmpeg version
* `POST /video/resize` – Resize uploaded video
* `POST /video/info` – Retrieve video metadata
* `POST /video/chroma` – Apply chroma subsampling
* `POST /video/bbb-container` – Create a multi-audio container
* `POST /video/tracks` – Count audio tracks
* `POST /video/macroblocks` – Analyze macroblocks and motion vectors
* `POST /video/yuv-histogram` – Generate YUV histogram visualization


