# DocuVoice – AI-Powered Document-to-Audio Conversion

## Overview

DocuVoice is an AI-powered application designed to transform digital documents into natural-sounding audio.

The application converts PDF, DOCX, and TXT files into spoken audio using a Text-to-Speech (TTS) model based on Qwen3-TTS.

The main objective is to make written content more accessible by allowing users to listen to their documents instead of reading them.

Rather than sending an entire document directly to the speech synthesis model, DocuVoice implements a modular processing pipeline that extracts, cleans, segments, synthesizes, and assembles the text into a final audio file.

The application provides an interactive interface through Streamlit, allowing users to upload documents, select a language and voice, generate audio, listen to the result, and download the generated WAV file.

## Objectives

- Build an end-to-end document-to-audio processing pipeline.
- Extract textual content from PDF, DOCX, and TXT documents.
- Clean and normalize extracted text before speech synthesis.
- Segment long documents into manageable text chunks.
- Integrate a neural Text-to-Speech model.
- Generate audio segment by segment.
- Assemble individual audio segments into a single output file.
- Provide an interactive application for audio generation and playback.
- Manage GPU resources for local model inference within a Colab environment.

## System Architecture

DocuVoice follows a modular document-processing and speech-generation architecture.

### 1. Document Ingestion and Extraction

The application accepts three digital document formats:

- PDF
- DOCX
- TXT

Each format is processed using an appropriate extraction method to retrieve its textual content.

The extracted text is then passed to the preprocessing stage.

**Note:** Scanned PDFs requiring OCR are not supported by the current implementation.

### 2. Text Preprocessing

Extracted text may contain formatting artifacts, unnecessary whitespace, line breaks, and other elements that can negatively affect speech synthesis.

The preprocessing module prepares the content by:
- Cleaning unnecessary whitespace.
- Normalizing text.
- Removing irrelevant extraction artifacts.
- Preparing readable text for segmentation.

The objective is to provide the TTS model with clean and coherent input.

### 3. Text Segmentation

Long documents cannot always be processed efficiently as a single input.

DocuVoice therefore divides the processed text into smaller segments before sending them to the speech synthesis model.

The current pipeline uses a configurable maximum segment length, with a default of approximately 800 characters.

Segmentation helps:
- Control the size of model inputs.
- Process long documents progressively.
- Reduce memory pressure during inference.
- Generate audio in manageable units.
- Track generation progress.

Each segment is processed independently by the TTS engine.

### 4. Text-to-Speech Generation – Qwen3-TTS

The speech synthesis component uses **Qwen3-TTS 0.6B CustomVoice**.

The model converts each text segment into an audio waveform.

The implementation supports:
- French and English.
- Serena and Ryan voice options.
- Neural speech generation using the selected language and voice.

The model is loaded once and reused during the application lifecycle through Streamlit resource caching.

This avoids unnecessarily reloading the model for every generation request.

### 5. GPU Inference and Resource Management

Speech synthesis is computationally intensive, particularly when using neural TTS models.

The prototype runs in Google Colab using an NVIDIA Tesla T4 GPU.

Current inference configuration:
- Model: Qwen3-TTS 0.6B CustomVoice.
- Framework: PyTorch.
- Device: CUDA (`cuda:0`).
- Precision: FP32 (`torch.float32`).
- Model loading: Streamlit `st.cache_resource`.

The model is loaded from Google Drive and reused throughout the active application session.

### 6. Audio Assembly

Since each text segment is synthesized independently, the generated audio files must be combined into a single continuous output.

The audio assembly module:
- Collects the generated audio segments.
- Preserves their original sequence.
- Concatenates the individual segments.
- Inserts a configurable pause between segments.

The current pipeline uses a default pause of 0.1 seconds between segments.

The final result is exported as a WAV audio file.

### 7. User Interface – Streamlit

The application provides a user-friendly interface built with Streamlit.

The main workflow is:

1. Upload a PDF, DOCX, or TXT document.
2. Select the output language.
3. Choose the desired voice.
4. Start audio generation.
5. Follow the processing progress.
6. Listen to the generated audio.
7. Download the final WAV file.

The interface also displays useful generation information, including the number of processed segments and audio duration.

## Processing Pipeline

```text
             DOCUMENT UPLOAD
                    |
                    v
          PDF / DOCX / TXT
                    |
                    v
           TEXT EXTRACTION
                    |
                    v
          TEXT PREPROCESSING
                    |
                    v
           TEXT SEGMENTATION
             (800 chars)
                    |
                    v
             QWEN3-TTS
             0.6B CustomVoice
                    |
                    v
          GPU-BASED INFERENCE
             NVIDIA T4
                    |
                    v
          AUDIO GENERATION
          Segment by Segment
                    |
                    v
            AUDIO ASSEMBLY
          Concatenation + Pauses
                    |
                    v
             FINAL WAV FILE
                    |
                    v
             STREAMLIT UI
           Playback / Download
```

## Project Structure

The application is organized into modular components to separate document processing, text preparation, speech generation, and user interaction.

```text
DocuVoice/
│
├── app.py
├── pipeline.py
│
├── document_processor.py
├── text_preprocessor.py
├── text_segmenter.py
├── audio_generator.py
├── audio_assembler.py
│
├── requirements.txt
├── README.md
│
└── videos/
    └── docuvoice-demo.mp4
```

## Technologies

| Technology | Purpose |
|---|---|
| Python | Application development |
| Qwen3-TTS 0.6B | Neural speech synthesis |
| PyTorch | Model inference |
| CUDA | GPU acceleration |
| NVIDIA Tesla T4 | Inference hardware |
| Streamlit | Interactive user interface |
| Google Colab | Development and execution environment |
| Google Drive | Model storage |

## Current Implementation

The current prototype demonstrates the complete document-to-audio workflow.

Implemented capabilities include:
- PDF, DOCX, and TXT document import.
- Text extraction and preprocessing.
- Configurable text segmentation.
- Qwen3-TTS speech synthesis.
- French and English language selection.
- Serena and Ryan voice selection.
- GPU-based inference.
- Audio segment concatenation.
- Progress reporting.
- Audio playback and WAV download.

The prototype runs in Google Colab, with the Streamlit application exposed through a Cloudflare Quick Tunnel.

The current deployment therefore depends on the availability of the active Colab session.

## Future Improvements

Several improvements could extend the current implementation:

- Improve text extraction and document structure preservation.
- Add more advanced handling of headings, tables, and page boundaries.
- Optimize inference memory consumption.
- Introduce batch processing and more efficient audio generation.
- Improve audio normalization and transitions between segments.
- Support additional TTS voices and languages.
- Introduce persistent job management for long documents.
- Develop a dedicated FastAPI backend to separate processing logic from the user interface.
- Containerize the application for more independent deployment.
- Add automated tests and performance monitoring.
