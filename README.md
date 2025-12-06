# 🌟 **StoryTrails**

### *AI-Powered Text-to-Video Story Generator*

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Generative%20AI-Multimodal-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/LLM-Llama%203-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Diffusion-SDXL%20%7C%20SVD-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Framework-Streamlit-red?style=for-the-badge">
</p>

---

## 🎬 **What is StoryTrails?**

**StoryTrails** is an advanced multimodal AI pipeline that **automatically converts written stories into fully animated cinematic videos**.
It merges the power of **Large Language Models**, **Diffusion-based image/video generation**, **Neural TTS voice synthesis**, and **automated video editing** into one seamless system.

It transforms storytelling into a push-button experience — ideal for **educators, creators, students, parents, and content studios**.

---

## ✨ **Core Capabilities**

### 🧠 1. **LLM-Driven Creative Breakdown**

* Uses **Llama 3** to interpret the story.
* Generates **scene-wise shot descriptions**, emotions, camera movements, and visual cues.
* Produces `master_shot_list.json` for consistency.

### 🎨 2. **AI Visual Generation (Images → Animated Clips)**

* Photorealistic/illustrative images generated using **SDXL**.
* Motion generated using **Stable Video Diffusion (SVD)**.
* Produces short, coherent video clips for each scene.

### 🗣️ 3. **Neural Narration Engine**

* Utilizes **Coqui XTTS** to create natural, expressive voice narration.
* Syncs narration with scene sequences frame-accurately.

### 🎞️ 4. **Automatic Video Assembly**

* FFmpeg stitches:

  * AI video clips
  * Narration audio
  * Transitions
  * Timing cues
* Outputs a polished final movie:
  🎥 **FINAL_STORY_MOVIE.mp4**

### 🌐 5. **Interactive Web App**

* Built in **Streamlit**
* Supports:

  * Story input
  * Progress tracking
  * Preview
  * Download

---

## 🧩 **Tech Stack Overview**

| Layer                      | Technologies           |
| -------------------------- | ---------------------- |
| **Language Modeling**      | Llama 3                |
| **Scene Image Generation** | SDXL                   |
| **Video Motion Model**     | Stable Video Diffusion |
| **Narration**              | Coqui XTTS             |
| **Video Rendering**        | FFmpeg                 |
| **Frontend**               | Streamlit              |
| **Backend**                | Python                 |
| **Data format**            | JSON                   |

---

## 🏗️ **System Architecture**

```
            ┌──────────────┐
            │  Story Input  │
            └──────┬───────┘
                   │
                   ▼
        ┌──────────────────────┐
        │  Llama 3 (Scene Plan)│
        └──────┬───────────────┘
               │ master_shot_list.json
               ▼
      ┌───────────────────┐
      │ SDXL Image Engine │
      └──────┬────────────┘
             ▼
     ┌───────────────────────┐
     │ SVD Video Generator    │
     └──────┬────────────────┘
            ▼
┌──────────────────┐     ┌───────────────────┐
│ Coqui XTTS Voice │     │  FFmpeg Compiler  │
└──────────┬────────┘     └──────────┬────────┘
           │ narration.wav            │ scenes
           └───────────────┬─────────┘
                           ▼
               🎥 FINAL_STORY_MOVIE.mp4
```

---

## 📁 **Project Structure**

```
StoryTrails/
│── main.py                       # Streamlit app entry point
│── director.py                   # LLM scene extraction + planning
│── narrator.py                   # XTTS voice synthesis
│── final_editor.py               # FFmpeg-based compilation
│── project_be.py                 # Backend utility functions
│── master_shot_list.json         # Auto-generated scene metadata
│── FINAL_STORY_MOVIE.mp4         # Final output video
│── my_voice.wav                  # Generated narration
│── project_assets/               # Static resources
│── temp_scenes/                  # AI-generated temporary clips
│── __pycache__/                  # Python cache
```

---

## 🚀 **How to Run StoryTrails**

### **1. Install dependencies**

```
pip install -r requirements.txt
```

### **2. Launch Web App**

```
streamlit run main.py
```

### **3. Open Browser**

```
http://localhost:8501
```

---

## 🔮 **Future Enhancements**

* 🎭 Character consistency across multiscene videos
* 🎼 AI-generated background music
* 🧑‍🤝‍🧑 Dialogue-based multi-character support
* 📜 Auto-generated subtitles
* 🌍 Multi-language dubbing
* 🎞️ Export to YouTube/Instagram formats

---

## 👩‍💻 **Author**

**Manasi Rathod**
AI Engineer | Generative AI | Diffusion | LLMs | Multimodal Systems

If you like this project, give it a ⭐ on GitHub!

---
