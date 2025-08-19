<div align="center">

<img src="assets/fig1.png" alt="LinguaFlow Logo" width="400">

# 🚀 LinguaFlow: Streamlined Multilingual Text Processing

</div>

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Persian NLP](https://img.shields.io/badge/Persian-NLP-red.svg)](https://github.com/roshan-research/hazm)
[![English NLP](https://img.shields.io/badge/English-NLP-blue.svg)](https://www.nltk.org/)

**Streamlined multilingual text processing pipeline supporting Persian and English. Complete preprocessing toolkit with tokenization, lemmatization, spell checking, and beautiful word cloud visualizations.**

</div>

A comprehensive Natural Language Processing (NLP) toolkit featuring text preprocessing, analysis, and spell checking capabilities for both **Persian** and **English** languages. This project demonstrates advanced text processing techniques using state-of-the-art NLP libraries and includes practical examples with Harry Potter text data.

## 📋 Table of Contents

- [🎯 Overview](#-overview)
- [✨ Features](#-features)
- [📁 Dataset](#-dataset)
- [🛠️ Technologies Used](#️-technologies-used)
- [🚀 Getting Started](#-getting-started)
- [📖 Usage](#-usage)
- [🔍 Project Structure](#-project-structure)
- [🧪 Examples](#-examples)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

## 🎯 Overview

<div>

**LinguaFlow** is a modern, comprehensive NLP toolkit designed to demonstrate advanced text preprocessing techniques and multilingual support. Built for both beginners and professionals, it showcases practical implementation of NLP concepts using real-world data from the Harry Potter series in both English and Persian languages.

</div>

## ✨ Features

### 🔤 Persian Text Processing (Part 1)
- **📝 Sentence Tokenization** - Split text into individual sentences
- **🔧 Text Normalization** - Standardize spacing, punctuation, and formatting
- **🚫 Punctuation Removal** - Clean text from special characters
- **😀 Emoji Removal** - Remove Unicode emojis and emoticons
- **🔄 Word Tokenization** - Break sentences into individual words
- **⛔ Stopword Removal** - Filter out common Persian stopwords
- **📚 Lemmatization** - Reduce words to their root forms

### 🔤 English Text Processing (Part 2)
- **📝 Sentence Tokenization** - Advanced sentence boundary detection
- **📏 Text Normalization** - Remove extra spaces and normalize formatting
- **🔡 Case Normalization** - Convert text to lowercase
- **🔢 Number Removal** - Filter out digits and numerical data
- **🌐 URL Removal** - Clean web links and URLs
- **🚫 Punctuation Removal** - Remove ASCII punctuation marks
- **🔄 Word Tokenization** - Intelligent word boundary detection
- **⛔ Stopword Removal** - Filter English stopwords
- **☁️ Word Cloud Generation** - Visual representation of text frequency

### 🔍 Advanced Features
- **✏️ Spell Checker** - Intelligent spell checking and correction
- **📊 Text Analytics** - Comprehensive text analysis and statistics
- **🎨 Visualization** - Word clouds and text frequency visualization
- **🌍 Multilingual Support** - Persian and English language processing

## 📁 Dataset

The project uses Harry Potter text data in two languages:

- **`hp_en.txt`** - English version of Harry Potter text (6,000+ lines)
- **`hp_fa.txt`** - Persian translation of Harry Potter text (4,600+ lines)
- **`Vocabulary.txt`** - English vocabulary reference (61,000+ words)

## 🛠️ Technologies Used

### Persian NLP Stack
- **[Hazm](https://github.com/roshan-research/hazm)** - Persian NLP Toolkit
  - Sentence & Word Tokenization
  - Text Normalization
  - Lemmatization
  - Stopword Handling

### English NLP Stack
- **[NLTK](https://www.nltk.org/)** - Natural Language Toolkit
  - Tokenization
  - Stopword Removal
  - Corpus Management
- **[WordCloud](https://github.com/amueller/word_cloud)** - Word Cloud Generation
- **[NumPy](https://numpy.org/)** - Numerical Computing
- **[Matplotlib](https://matplotlib.org/)** - Data Visualization

### Development Environment
- **[Jupyter Notebook](https://jupyter.org/)** - Interactive Development
- **[Python 3.7+](https://www.python.org/)** - Core Programming Language
- **[Google Colab](https://colab.research.google.com/)** - Cloud Computing Platform

## 🚀 Getting Started

### Prerequisites

```bash
# Python 3.7 or higher
python --version

# Jupyter Notebook
pip install jupyter
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/erfan-nourbakhsh/LinguaFlow.git
cd LinguaFlow
```

2. **Install required packages**
```bash
# For Persian NLP
pip install hazm

# For English NLP
pip install nltk numpy matplotlib wordcloud

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook main.ipynb
```

## 📖 Usage

### Quick Start

1. **Open the main notebook**: `main.ipynb`
2. **Run all cells** to see the complete pipeline
3. **Modify parameters** as needed for your specific use case

### Persian Text Processing Example

```python
from hazm import SentenceTokenizer, Normalizer, WordTokenizer, Lemmatizer
from hazm.utils import stopwords_list

# Initialize components
normalizer = Normalizer()
sent_tokenizer = SentenceTokenizer()
word_tokenizer = WordTokenizer()
lemmatizer = Lemmatizer()

# Process Persian text
text = "متن فارسی شما"
sentences = sent_tokenizer.tokenize(text)
normalized = [normalizer.normalize(s) for s in sentences]
# ... continue with pipeline
```

### English Text Processing Example

```python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords
from wordcloud import WordCloud

# Process English text
text = "Your English text here"
sentences = sent_tokenize(text)
words = word_tokenize(text.lower())
filtered_words = [w for w in words if w not in stopwords.words('english')]

# Generate word cloud
wordcloud = WordCloud().generate(' '.join(filtered_words))
```

## 🔍 Project Structure

```
LinguaFlow/
│
├── 📓 main.ipynb              # Main Jupyter notebook with all exercises
├── 📄 hp_en.txt               # English Harry Potter text data
├── 📄 hp_fa.txt               # Persian Harry Potter text data  
├── 📄 Vocabulary.txt          # English vocabulary reference
├── 📖 README.md               # This file
└── 📄 requirements.txt        # Python dependencies (if needed)
```

## 🧪 Examples

### 🔄 Text Preprocessing Pipeline Results

**Before Processing:**
```
آقا و خانم دورسلي ، ساکن خانه شماره چهار خيابان پريوت درايو ، بودند. 😊
```

**After Processing:**
```
['آقا', 'خانم', 'دورسلي', 'ساکن', 'خانه', 'شماره', 'چهار', 'خیابان', 'پریوت', 'درایو', 'بود']
```

### ☁️ Word Cloud Generation

The project generates beautiful word clouds showing the most frequent terms in the processed text, providing visual insights into the content themes and topics.

### ✏️ Spell Correction Examples

- `genrate` → `generate`
- `summaries` → `summaries` 
- `sigle` → `sidle`

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🍴 **Fork the repository**
2. 🌿 **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. 💾 **Commit your changes** (`git commit -m 'Add amazing feature'`)
4. 📤 **Push to the branch** (`git push origin feature/amazing-feature`)
5. 🔄 **Open a Pull Request**

### Areas for Contribution
- 🌍 Additional language support
- 🔧 Performance optimizations
- 📊 Advanced text analytics
- 🎨 Enhanced visualizations
- 📚 Better documentation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **[Roshan Research](https://github.com/roshan-research/hazm)** for the excellent Hazm Persian NLP toolkit
- **[NLTK Team](https://www.nltk.org/)** for comprehensive English NLP capabilities
- **Harry Potter Series** for providing engaging multilingual text data
- **Open Source Community** for the amazing tools and libraries

---

<div align="center">

**⭐ If you found this project helpful, please consider giving it a star! ⭐**

[![GitHub stars](https://img.shields.io/github/stars/erfan-nourbakhsh/LinguaFlow.svg?style=social&label=Star)](https://github.com/erfan-nourbakhsh/LinguaFlow)

*Made with ❤️ for the NLP community*

</div>
