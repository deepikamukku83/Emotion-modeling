# Emotion-modeling
Rich and Prescise Emotion modelling using Expressive Speech Synthesis

```
# 🎙️ Emotional TTS System – Expressive Speech Synthesis

An end-to-end **Expressive Text-to-Speech (TTS)** pipeline that detects emotional intent from text and synthesizes emotionally expressive speech using **VITS** and **Coqui TTS** tooling.

---

## 🎯 Project Overview
Standard Text-to-Speech systems often produce flat, monotonic audio. This project bridges **Natural Language Processing (emotion detection)** and **speech synthesis** by mapping detected emotional cues to vocal style parameters before generating and post-processing the final audio waveform.

---

## ✨ Key Features
- **Text Emotion Detection:** Analyzes input text to infer emotional tone (`emotion_detector.py`).
- **Style Mapping & Voice Management:** Maps detected emotions to prosodic/style controls and speaker/voice profiles (`style_mapper.py`, `voice_manager.py`).
- **Dual Synthesis Pipeline:** Supports **VITS** training/inference (`train_vits.py`, `tts_vits.py`) as well as **Coqui TTS** synthesis utilities (`tts_coqui.py`).
- **Audio Emotion Modeling & Evaluation:** Includes scripts for training and evaluating an audio-based emotion model (`train_audio_emotion_model.py`, `evaluation_emotion.py`).
- **Audio Post-Processing:** Refines generated waveforms for cleaner output (`postprocess_audio.py`).
- **Interactive App Interface:** Provides a web/app entry point alongside a CLI inference pipeline (`app.py`, `main.py`, `infer_pipeline.py`).

---

## 📁 Project Structure
```text
Emotional_TTS_System/
├── app.py                        # Web/app interface for expressive TTS
├── main.py                       # Main entry point
├── infer_pipeline.py             # End-to-end inference pipeline
├── emotion_detector.py           # Text emotion classification module
├── style_mapper.py               # Maps emotions to speech style parameters
├── voice_manager.py              # Speaker and voice selection management
├── tts_vits.py                   # VITS speech synthesis wrapper
├── tts_coqui.py                  # Coqui TTS helper script
├── postprocess_audio.py          # Audio cleanup and post-processing
├── preprocess_dataset.py         # Dataset preprocessing utilities
├── preprocess_for_vits.py        # Formatting/preprocessing for VITS training
├── train_vits.py                 # VITS model training script
├── train_audio_emotion_model.py  # Audio emotion classifier training script
├── evaluation_emotion.py         # Evaluation script for emotion modeling
├── requirements.txt              # Python dependencies
└── out.wav                       # Sample synthesized output audio
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/deepikamukku83/Emotional_TTS_System.git](https://github.com/deepikamukku83/Emotional_TTS_System.git)
cd Emotional_TTS_System
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the application
To launch the app interface:
```bash
python app.py
```
*(If `app.py` is built with Streamlit, run `streamlit run app.py` instead.)*

To run the pipeline directly:
```bash
python main.py
```

---

## 🛠️ Tech Stack
- **Language:** Python
- **Core Pipeline:** VITS, Coqui TTS, NLP Emotion Detection, Audio Processing
- **Training & Evaluation:** Custom preprocessing, model training, and emotion evaluation scripts

---

## 👤 Author
**Deepika Mukku**  
[GitHub](https://github.com/deepikamukku83)
```

*(Just double-check that the repository name in the `git clone` URL matches the exact name on your GitHub account.)*
