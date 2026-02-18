# 🛡️ Violence Detection App using OpenCV + CLIP

Welcome to the **Violence Detection App** — a lightweight, AI-powered system that monitors video streams and detects violent or harmful activities in real-time using OpenCV, OpenAI's CLIP, and PyTorch.

This project demonstrates real-time video processing combined with zero-shot deep learning for intelligent safety monitoring.

---

## 🚀 Features

- 🎥 Real-time video stream analysis (webcam or video files)
- 🔍 Violence / harm detection using zero-shot CLIP model
- 📸 Automatic frame capture upon detection
- 📂 Easily configurable detection sensitivity via `settings.yaml`
- ⚙️ Modular and extensible architecture
- 🌐 Web-based interface powered by Flask
- 🧠 No model training required (zero-shot learning)

---

## 🧠 How It Works

The application uses OpenAI’s CLIP (Contrastive Language–Image Pretraining) model to compare video frames against predefined text descriptions such as:

- `"a photo of violence"`
- `"a photo of normal activity"`

### 🔎 Detection Process

1. A video frame is captured using OpenCV.
2. The frame is converted into an image embedding using CLIP.
3. Text labels are converted into text embeddings.
4. Cosine similarity is computed between image and text embeddings.
5. The label with the highest similarity score is selected.
6. A confidence threshold determines whether the frame is flagged.

### 🚦 Decision Logic

- ✅ If confidence < threshold → Frame considered **Normal**
- ⚠️ If confidence ≥ threshold → Frame flagged as **Violent**

---

## 🏗️ Project Structure

```
violence-detection-opencv/
│
├── app.py
├── model.py
├── settings.yaml
├── video1.mp4
├── video2.mp4
│
├── templates/
│   └── index.html
│
└── requirements.txt
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone <your-repo-url>
cd violence-detection-opencv
```

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

If using CLIP from GitHub:

```bash
pip install git+https://github.com/openai/CLIP.git
```

---

## ▶️ Running the App

```bash
python app.py
```

Then open your browser:

```
http://127.0.0.1:5000
```

---

## 🧪 Testing with a Specific Video

To test a specific file (e.g., `video5.mp4`), update this section in `app.py`:

```python
video_files = ['video5.mp4']
```

Restart the server and refresh the browser.

---

## 📂 Configuration

Detection sensitivity can be adjusted in:

```
settings.yaml
```

You can modify:

- Confidence threshold
- Detection labels
- Frame capture settings

---

## 📸 Automatic Frame Capture

When a violent frame is detected:

- The frame is saved automatically
- Can be extended to send alerts, emails, or notifications

---

## 🛠️ Tech Stack

- Python 3.10+
- OpenCV
- PyTorch
- OpenAI CLIP
- Flask
- NumPy

---

## 💡 Use Cases

- Smart surveillance systems
- Public safety monitoring
- Automated moderation of video content
- Workplace safety compliance
- Research and experimentation with zero-shot vision models

---

## ⚠️ Disclaimer

This system uses zero-shot classification and may not be perfectly accurate in all scenarios. It is intended for research, experimentation, and prototype-level deployments.

For production-grade systems, fine-tuning and proper dataset evaluation are recommended.

---

## 📌 Future Improvements

- Add real-time webcam toggle
- GPU acceleration support
- Confidence score visualization
- Upload video from browser
- Logging and alert system
- Fine-tuning CLIP on custom dataset

---

## 📄 License

This project is intended for educational and research purposes.
