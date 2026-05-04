# ✍️ AirWrite

Real-time AI handwriting recognition system using hand tracking and deep learning.

You draw letters in the air with your finger → AI converts them into text.

---

# 🚀 Features

- Real-time hand tracking
- Stroke-based character segmentation
- GRU deep learning model
- Live text prediction
- Gesture controls (clear, space, backspace)
- Webcam-based interaction

---

# 🧠 Project Pipeline

Camera → Hand Tracking → Landmark Extraction → Stroke Segmentation → Preprocessing → GRU Model → Text Output

---

# 📦 1) Installation

Install dependencies:

pip install -r requirements.txt

Recommended:
- Python 3.10 or 3.11
- Working webcam

---

# 📁 2) Dataset Structure

data/samples/<LABEL>/*.npy

Each file = one handwritten air gesture sample.

---

# 🎥 3) Record Data

python src/record_data.py --label A --count 80
python src/record_data.py --label B --count 80
python src/record_data.py --label C --count 80

Repeat for all characters in classes.txt.

---

# 🧠 4) Train Model

python src/train.py

Model will be saved in:
models/gru_airwrite_best.pt

---

# 🚀 5) Run Application

python src/run_app.py

---

# 🎮 Controls

ESC → Quit  
C → Clear text  
S → Add space  
B → Backspace  

---

# 📂 Project Structure

src/
 ├── hand_tracker.py
 ├── record_data.py
 ├── train.py
 ├── run_app.py
 ├── model.py
 ├── preprocess.py
 ├── segmentation.py

models/
 ├── hand_landmarker.task
 ├── gru_airwrite_best.pt

data/
 ├── samples/

---

# ⚙️ Models Used

- Hand Tracking: MediaPipe Tasks API
- Sequence Model: GRU (PyTorch)

---

# 🧠 Tips for Best Performance

- Use good lighting
- Keep hand stable in frame
- Avoid fast random motion
- Record clean and consistent gestures
- Collect more samples per label for better accuracy

---

# 🚀 Example Workflow

python src/record_data.py --label A --count 80
python src/record_data.py --label B --count 80
python src/train.py
python src/run_app.py

---

# 💡 What This Project Does

- Tracks your hand in real time
- Converts finger motion into structured sequences
- Predicts handwritten characters using AI
- Builds text live on screen

---

# 🔥 Future Improvements

- Word-level recognition
- Gesture commands (copy, paste, enter)
- Smoother motion filtering
- Multi-language support
- Full AI keyboard replacement

---

# 📜 License

Educational / research project

---

# ✨ Author

Built with Computer Vision + Deep Learning + MediaPipe + PyTorch
