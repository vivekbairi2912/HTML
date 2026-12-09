# EchoVerse 📚

**An AI-powered reading assistant exploring accessible ways to read digital content.**

EchoVerse is a Streamlit application that combines document text extraction, OCR, AI-assisted text simplification and summarization, and speech features to support more accessible reading experiences.

## Features

- Extract text from PDFs with `pdfplumber`.
- Extract text from images using Tesseract OCR and `pytesseract`.
- Simplify or summarize text with IBM Granite through Hugging Face Transformers.
- Read text aloud with browser Speech Synthesis.
- Explore speech recognition support and multilingual language options.

## Tech stack

| Tool | Role |
| --- | --- |
| Python | Application logic |
| Streamlit | Web interface |
| IBM Granite / Transformers | Text enhancement |
| pdfplumber | PDF extraction |
| Tesseract / pytesseract | OCR |
| Pillow | Image processing |
| SpeechRecognition | Speech input |
| Browser Speech Synthesis | Text-to-speech |

## Run locally

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\\Scripts\\Activate.ps1
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Install the Tesseract OCR engine separately. Update the executable path in `Main.py` if needed.
4. Start the app:

   ```bash
   streamlit run Main.py
   ```

## Notes

- The IBM Granite model may require substantial memory and is loaded on first use.
- OCR requires the Tesseract engine to be installed locally.
- Microphone permissions may be required for voice input.
- Review AI-generated summaries and rewritten text for accuracy.

## Author

**Vivek Bairi** · [GitHub](https://github.com/vivekbairi2912)
