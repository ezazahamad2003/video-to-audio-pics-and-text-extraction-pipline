# 🎥 Media Extraction Pipeline

This pipeline takes an **MP4 video** (e.g., webcam footage), and extracts:

* 📷 **Image frames**
* 🔊 **Audio**
* 📝 **Text transcription** (via Deepgram)

---

## ⚙️ Overview

**Input**: `video.mp4`
**Outputs**:

* `/output/frames/`: extracted images (JPEG)
* `/output/audio.wav`: extracted audio
* `/output/transcript.txt`: transcribed text using Deepgram

---

## 📦 Requirements

Install dependencies:

```bash
pip install ffmpeg-python deepgram-sdk python-dotenv
```

Also make sure `ffmpeg` is installed on your system:

* macOS: `brew install ffmpeg`
* Ubuntu: `sudo apt install ffmpeg`
* Windows: [Install from https://ffmpeg.org/download.html](https://ffmpeg.org/download.html)

---

## 🔑 Deepgram API Key

Create a `.env` file:

```bash
DEEPGRAM_API_KEY=your_deepgram_key_here
```

Get your key from: [https://deepgram.com/](https://deepgram.com/)

---

## 📁 File Structure

```
.
├── video.mp4
├── pipeline.py
├── .env
└── output/
    ├── audio.wav
    ├── frames/
    │   ├── frame_0001.jpg
    │   ├── frame_0002.jpg
    │   └── ...
    └── transcript.txt
```

---

## 🚀 Usage

```bash
python pipeline.py --video video.mp4
```

---

## 🧠 What It Does

1. **Extract Audio**
   Converts the video audio track to WAV format.

2. **Extract Frames**
   Saves 1 frame per second (adjustable) as JPEGs.

3. **Transcribe Audio**
   Sends the WAV to Deepgram and saves the transcript.

---

## 📝 Output Example

`transcript.txt`:

```
Hi, this is a quick test video recorded on my webcam.
I'm just testing the pipeline and speaking naturally.
```

---

Let me know if you want me to generate the full `pipeline.py` too.
