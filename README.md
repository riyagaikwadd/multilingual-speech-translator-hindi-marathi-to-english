# Multilingual Speech Translator (Hindi / Marathi to English)

A multilingual speech translation system that converts spoken Hindi and Marathi into English text and audio.

The project combines Automatic Speech Recognition (ASR), Language Identification (LID), Machine Translation (MT), and Text-to-Speech (TTS) to provide simple and fluent English translations of input speech.

## Project Overview

The system follows a four-stage pipeline:

**ASR → LID → MT → TTS**

1. **Automatic Speech Recognition (ASR):** Converts Hindi or Marathi speech into text using a fine-tuned Wav2Vec2 model.
2. **Language Identification (LID):** Identifies whether the recognized text is Hindi or Marathi using a trained machine learning classifier.
3. **Machine Translation (MT):** Translates the recognized text into English using GPT-4o-mini through OpenRouter, generating simple and fluent translations.
4. **Text-to-Speech (TTS):** Converts both English translations into speech using Google Text-to-Speech (gTTS).

## Features

- Hindi and Marathi speech recognition.
- Automatic language identification.
- Simple English translation.
- Fluent English translation.
- Audio generation for both translations.
- Audio upload and recording through a Gradio interface.
- Saves recognized text, translations, and generated audio files.

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Wav2Vec2
- Scikit-learn
- OpenRouter API
- GPT-4o-mini
- Google Text-to-Speech (gTTS)
- Gradio
- Pickle

## Models Used

| Component | Model / Method |
|---|---|
| Speech Recognition | `tanmaylaud/wav2vec2-large-xlsr-hindi-marathi` |
| Language Identification | Trained ML classifier |
| Feature Extraction | Saved TF-IDF Vectorizer |
| Machine Translation | GPT-4o-mini via OpenRouter |
| Text-to-Speech | Google Text-to-Speech |

## Project Structure

```text
ML_Speech_Translator/
│
├── ML_Speech_Translator.ipynb
├── README.md
│
└── Required Model Files/
    ├── lid_model.pkl
    └── vectorizer.pkl
```

The `lid_model.pkl` and `vectorizer.pkl` files are required to run the language identification component.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

### 2. Install Dependencies

Run the following command in Google Colab:

```python
!pip install gradio transformers gTTS openai
```

### 3. Configure Google Drive

The notebook uses Google Drive to access the trained language identification model and save translation results.

Place the following files in the model directory:

- `lid_model.pkl`
- `vectorizer.pkl`

Update the `MODEL_PATH` in the notebook according to your Google Drive folder location.

### 4. Configure OpenRouter API Key

The project uses OpenRouter to access GPT-4o-mini for machine translation.

Enter your own valid OpenRouter API key in the following section before running the notebook:

```python
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="ENTER_YOUR_OPENROUTER_API_KEY_HERE"
)
```

Replace the placeholder with your own API key. Do not upload your actual API key publicly.

### 5. Run the Notebook

- Open `ML_Speech_Translator.ipynb` in Google Colab.
- Configure the Google Drive path.
- Enter your OpenRouter API key.
- Run all cells.
- Upload or record Hindi/Marathi speech.
- Click **Translate Speech** to view the results.

## Output

The application provides:

- Recognized speech text.
- Detected language.
- Simple English translation.
- Fluent English translation.
- Simple English audio.
- Fluent English audio.

The generated text and audio files are saved in the `Translator_Results` folder.

## Future Enhancements

- Support for additional Indian languages.
- Improved translation accuracy.
- Offline translation capabilities.
- Support for more speech recognition models.
- Improved user interface and deployment.

## Author

**Riya Gaikwad**
B.E. Electronics and Communication Engineering
KLE Technological University, Hubballi.
