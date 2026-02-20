# Language Translator

A Python-based language translation project with text and speech recognition capabilities.

## Overview

This project provides two tools for translating content:
- **tri.py**: Text-based translation with language detection
- **speech_re.py**: Speech-to-text translation with audio output

## Features

- Automatic language detection for input text
- Translation between multiple languages
- Speech recognition (speech_re.py)
- Text-to-speech output (speech_re.py)
- Support for all languages in Google Translate

## Scripts

### tri.py
A simple text-based translator that:
1. Takes user input (a sentence or text)
2. Detects the language of the input
3. Requests a target language code for translation
4. Translates the text using Google Translate
5. Displays the translation and its detected language

**Usage:**
```bash
python tri.py
```

**Example:**
```
enter the sentence: Hola, ¿cómo estás?
es
Type the translation language code: en
Translation: Hello, how are you?
```

### speech_re.py
A voice translator that:
1. Captures audio from the microphone
2. Converts speech to text using Google Speech Recognition
3. Allows the user to select a target language
4. Translates the recognized speech
5. Plays back the translation using text-to-speech

**Usage:**
```bash
python speech_re.py
```

**What it does:**
- Listens for ambient noise calibration (1 second)
- Records your voice
- Recognizes your speech and displays the text
- Prompts for translation language code
- Translates and speaks the result

## Requirements

Install the required packages using pip:

```bash
pip install langdetect googletrans==3.1.0a0 speech_recognition pyttsx3
```

### Dependencies
- **langdetect**: Detects language from text
- **googletrans**: Provides translation functionality
- **speech_recognition**: Converts audio to text
- **pyttsx3**: Text-to-speech engine

## Language Codes

Common language codes for translation:
- `en`: English
- `es`: Spanish
- `fr`: French
- `de`: German
- `ja`: Japanese
- `zh-cn`: Chinese (Simplified)
- `hi`: Hindi
- `pt`: Portuguese

For a complete list of available language codes, the scripts can display all supported languages.

## Notes

- `speech_re.py` requires a working microphone
- Internet connection is required for Google Translate API
- Google Speech Recognition needs internet connectivity
- The text-to-speech output uses system audio

## Troubleshooting

**"Could not understand audio" error**: Speak clearly and ensure microphone is working properly.

**Speech Recognition errors**: Check your internet connection and try speaking closer to the microphone.

**Language detection issues**: Ensure the input text is long enough (more than a few words) for accurate detection.

**AUTHOR**: krishna kumar s
