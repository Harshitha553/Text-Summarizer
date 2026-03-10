# 📄 AI Text Summarizer with Dual Summary, Translation, Keywords & Text-to-Speech

An **AI-powered Text Summarization System** designed to help users quickly understand long textual content by generating **concise and meaningful summaries**.

The system produces **two types of summaries**:

1️⃣ **Professional Summary** – A formal summary generated using a transformer-based NLP model.
2️⃣ **Simplified Summary** – A readability-enhanced version where **complex words are replaced with common synonyms**.

In addition to summarization, the system also provides:

- **Keyword Extraction**
- **Advanced Phrase Identification**
- **Multilingual Translation**
- **Text-to-Speech (Audio Output)**

This project demonstrates the practical use of Natural Language Processing (NLP), Transformer models, and modular AI pipelines.

# 🚀 Features
### 1️⃣ Text Summarization

- Accepts long textual input such as:
  - Articles
  - Reports
  - Notes
  - Essays
  - Paragraphs
- Generates a **short and meaningful summary** while preserving the core meaning.


### 2️⃣ Dual Summary Output
#### Professional Summary

Generated using a transformer model

Maintains formal tone and advanced vocabulary

Suitable for academic and professional contexts

#### Simplified Summary

Replaces difficult words with common synonyms

Improves readability

Useful for students, beginners, and non-technical users

Example:

Professional Summary

Artificial Intelligence is transforming industries through automation and advanced data analysis.

Simplified Summary

Artificial Intelligence is changing industries using automation and better data study.

### 3️⃣ Keyword Extraction

The system identifies important keywords from the input text to highlight the core topics.

Example:

Input Text

Artificial Intelligence improves healthcare through advanced diagnostic systems.

Extracted Keywords

Artificial Intelligence
healthcare
diagnostic systems

This helps users quickly grasp the main concepts of the text.

### 4️⃣ Phrase Identification & Vocabulary Enhancement

The system detects advanced English phrases and provides their meanings.

Example:

Phrase

Cutting-edge technology

Meaning

The most advanced stage of development

This feature helps users improve vocabulary and comprehension.

### 5️⃣ Multilingual Translation

The generated summary can be translated into multiple languages.

Examples:

English → Hindi

English → Spanish

English → French

This makes the system useful for multilingual users.

### 6️⃣ Text-to-Speech (TTS)

The summarized text can be converted into speech output.

Benefits:

Improves accessibility for visually impaired users

Allows users to listen instead of reading

Output format:

MP3 audio file

# 🧠 Technologies Used
## Programming Language

Python

## Backend Framework

Flask

## NLP Libraries

Transformers

KeyBERT

spaCy

NLTK

gTTS

## Frontend

HTML

CSS

JavaScript

# 🤖 AI Models & Libraries Used
## 1️⃣ Text Summarization Model

Model:

facebook/bart-large-cnn

This transformer-based model generates high-quality abstractive summaries by understanding the context of the entire text.

### Advantages

Handles long documents effectively

Maintains semantic meaning

Produces fluent human-like summaries

## 2️⃣ Keyword Extraction

Library:

KeyBERT

KeyBERT extracts keywords using **BERT embeddings** and semantic similarity.

### Working Process

Convert input text into embeddings.

Generate candidate keywords.

Compute similarity between keywords and document.

Select the most relevant keywords.

## 3️⃣ Complex Word Detection

Complex words are identified using:

spaCy linguistic analysis

word frequency analysis

vocabulary filtering

Example:
| Complex Word | Simplified Word |
| ------------ | --------------- |
| Transforming | Changing        |
| Advanced     | Better          |
| Analysis     | Study           |

## 4️⃣ Synonym Replacement

Synonyms are generated using WordNet from NLTK.

Example:
| Complex Word | Simple Word |
| ------------ | ----------- |
| optimization | improvement |
| analysis     | study       |
| utilize      | use         |
This step generates the Simplified Summary.

## 5️⃣ Text-to-Speech

Library:

gTTS (Google Text-to-Speech)

This converts the generated summary into natural sounding speech audio.

# 🏗 Project Architecture
User Input Text
       │
       ▼
Text Summarization (BART)
       │
       ▼
Keyword Extraction (KeyBERT)
       │
       ▼
Complex Word Detection
(spaCy + NLTK)
       │
       ▼
Synonym Replacement
(WordNet)
       │
       ▼
Simplified Summary
       │
       ▼
Translation
       │
       ▼
Text-to-Speech
       │
       ▼
Final Output

# 📂 Project Structure

Text-Summarizer-AI
│
├── src
│   ├── summarizer
│   │   └── summarizer.py
│   │
│   ├── simplifier
│   │   └── simplify_summary.py
│   │
│   ├── keywords
│   │   └── keyword_extractor.py
│   │
│   ├── translator
│   │   └── translator.py
│   │
│   ├── tts
│   │   └── speech.py
│   │
│   └── utils
│       ├── logger.py
│       ├── exception.py
│       └── config.py
│
├── templates
│   └── index.html
│
├── static
│   └── style.css
│
├── app.py
├── requirements.txt
├── README.md
└── .env

# ⚙️ Installation
## 1️⃣ Clone the Repository
git clone https://github.com/yourusername/text-summarizer-ai.git
cd text-summarizer-ai
## 2️⃣ Create Virtual Environment
python -m venv venv

Activate it.

### Windows

venv\Scripts\activate

### Linux / Mac

source venv/bin/activate
## 3️⃣ Install Dependencies
pip install -r requirements.txt
## 4️⃣ Download spaCy Model
python -m spacy download en_core_web_sm

# 🔑 Environment Variables

Create a .env file in the root directory.

Example:

TRANSLATION_API_KEY=your_api_key
TTS_API_KEY=your_api_key

# ▶️ Running the Application

Start the Flask server:

python app.py

Open in browser:

http://127.0.0.1:5000

Enter any text and click Summarize to see the results.

# 📊 Example Output
### Input

Artificial Intelligence is transforming industries by enabling automation and improving data analysis.

### Professional Summary

Artificial Intelligence is transforming industries through automation and advanced data analysis.

### Simplified Summary

Artificial Intelligence is changing industries using automation and better data study.

### Extracted Keywords

Artificial Intelligence
automation
data analysis
industries

# 🔮 Future Enhancements

Possible improvements:

PDF document summarization

URL article summarization

Voice input support

AI-based readability scoring

User authentication system

Summary history storage

Mobile application

# 🎯 Applications

This system can be applied in various domains:

Education

Academic research

Journalism

Content creation

Corporate documentation

Knowledge management

# 👨‍💻 Author

Developed as an **AI/NLP academic project** demonstrating the use of transformer models for intelligent text processing.
