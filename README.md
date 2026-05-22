# Smart Voice Bus Schedule Assistant Using Speech Recognition, NLP, and Text-to-Speech

An AI-powered multilingual voice assistant for public transportation that helps users retrieve bus routes, timings, and arrival information using natural voice queries in Tamil and English.

---

## 📌 Project Overview

Public transportation users often struggle to obtain accurate bus information, especially in unfamiliar locations. Traditional systems rely on manual enquiry counters or typing-based applications.

This project introduces a **voice-enabled smart transportation assistant** that uses:

* Speech-to-Text (STT)
* Natural Language Processing (NLP)
* Bus Route Analytics
* Text-to-Speech (TTS)

The assistant allows users to ask bus-related questions naturally through voice and receive intelligent voice responses.

---

## 🚀 Features

* 🎤 Voice-based bus enquiry system
* 🗣️ Tamil and English mixed query support
* 🔍 Bus route and timing identification
* 🚌 Route bus and town bus support
* ⏰ Next bus arrival estimation
* 🔊 Voice response generation
* 🤖 AI-powered conversational interaction
* ♿ Improved accessibility for elderly and visually impaired users

---

## 🛠️ Technologies Used

| Technology        | Purpose                |
| ----------------- | ---------------------- |
| Python            | Core development       |
| Whisper STT       | Speech Recognition     |
| NLP               | Query understanding    |
| gTTS              | Text-to-Speech         |
| Pandas            | Dataset processing     |
| Regex             | Entity extraction      |
| Streamlit / Flask | User Interface         |
| Machine Learning  | Intelligent prediction |

---

## 🧠 System Architecture

The system follows the workflow below:

1. User speaks a bus-related query
2. Whisper converts speech to text
3. NLP extracts:

   * Source
   * Destination
   * Bus number
   * User intent
4. Query engine searches the dataset
5. System generates a response
6. gTTS converts text response into speech

---

## 📂 Dataset

The project uses a hybrid transportation dataset containing:

* Tamil Nadu SETC route bus data
* Synthetic town bus dataset
* District-wise bus information

### Dataset Fields

* Route Number
* Source
* Destination
* Departure Time
* Bus Type
* Route Length

---

## 🎯 Supported Queries

### English Queries

* “Bus from Chennai to Madurai”
* “Next bus to Coimbatore”
* “What time does bus 192UD arrive?”

### Tamil Queries

* “192UD bus எப்போ வரும்?”
* “கோயம்புத்தூர் போகும் பஸ் எது?”

### Mixed Queries

* “Madurai bus timing சொல்லு”

---

## 📸 Modules

### 1. Speech-to-Text Module

Converts user voice into text using Whisper.

### 2. NLP Module

Identifies:

* Intent
* Bus number
* Source
* Destination

### 3. Query Engine

Searches transportation dataset and retrieves relevant bus details.

### 4. Text-to-Speech Module

Generates voice responses using gTTS.

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/smart-voice-bus-assistant.git
cd smart-voice-bus-assistant
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python app.py
```

or

```bash
streamlit run app.py
```

---

## 📦 Requirements

Example dependencies:

```txt
openai-whisper
gtts
speechrecognition
pandas
numpy
streamlit
flask
scikit-learn
```

---

## 🔮 Future Enhancements

* Real-time TNSTC/SETC API integration
* GPS-based nearest bus stop detection
* Live bus tracking
* Android and iOS deployment
* WhatsApp and Telegram integration
* AI chatbot enhancement
* Traffic-aware route optimization
* Cloud deployment

---

## 📚 Applications

* Smart Transportation Systems
* Smart City Applications
* Voice-enabled Public Services
* AI-based Transportation Assistance

---

## 👩‍💻 Author

**Dhanya Shree M**
B.E Electronics and Communication Engineering

---

## 📄 License

This project is developed for educational and research purposes.

---

## ⭐ GitHub Topics

```txt
speech-recognition
nlp
text-to-speech
whisper-ai
python
transportation-system
voice-assistant
machine-learning
deep-learning
smart-city
tamil-nlp
bus-schedule-assistant
```
