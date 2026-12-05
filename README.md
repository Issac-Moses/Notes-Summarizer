# 🎓 AI Lecture Summarizer Pro

Turn a lecture recording — audio file, microphone, or YouTube link — into a
structured, exportable summary.

![AI Lecture Summarizer](screenshots/6.jpg)

## What it does

Recordings are long and unstructured. This app turns them into something you can
actually revise from:

1. **Transcribe** — OpenAI Whisper converts speech to text.
2. **Summarize** — `google/flan-t5-large` condenses it chunk by chunk.
3. **Extract** — a separate pass pulls out the key points, not just prose.
4. **Export** — download as **PDF**, **Word**, or **JSON**.

## Screenshots

| | |
| --- | --- |
| ![Upload](screenshots/5.jpg) | ![Processing](screenshots/2.jpg) |
| ![Summary](screenshots/3.jpg) | ![Export](screenshots/4.jpg) |

## Features

| Feature | Detail |
| --- | --- |
| **Three input modes** | Upload a file, record from the mic, or paste a YouTube URL |
| **Whisper transcription** | `medium` model, multilingual |
| **Chunked summarization** | Long lectures are split so nothing is dropped |
| **Key-point extraction** | A second model pass for bullet takeaways |
| **Export** | PDF (`fpdf`), DOCX (`python-docx`), JSON |
| **Custom UI** | Hand-written CSS injected into Streamlit |

## Tech Stack

| Layer | Choice |
| --- | --- |
| UI | Streamlit |
| Transcription | OpenAI Whisper |
| Summarization | HuggingFace Transformers (`flan-t5-large`) |
| Audio capture | `sounddevice`, `scipy` |
| YouTube | `yt-dlp` |
| Export | `fpdf`, `python-docx` |

## Getting Started

> **First run is heavy.** `torch` is a large download, and the Whisper `medium`
> model (~1.5 GB) plus `flan-t5-large` (~3 GB) download on first use. Allow
> several minutes and a few GB of disk.

```bash
git clone https://github.com/Issac-Moses/Notes-Summarizer.git
cd Notes-Summarizer

python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate    # macOS / Linux

pip install -r requirements.txt
streamlit run main.py
```

The app opens at <http://localhost:8501>.

### CPU-only install

`requirements.txt` pulls the default torch build. On a machine without a GPU you
can save a lot of download size with the CPU wheel:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

### ffmpeg

Whisper needs `ffmpeg` on your PATH:

```bash
winget install Gyan.FFmpeg        # Windows
brew install ffmpeg               # macOS
sudo apt install ffmpeg           # Debian / Ubuntu
```

## Project Structure

```
Notes-Summarizer/
├── main.py          # Streamlit UI and export logic
├── lecture4.py      # Whisper transcription + summarization pipeline
├── style.css        # Custom theme
├── screenshots/     # Demo captures
└── requirements.txt
```

## Notes

- Models are fetched from HuggingFace on first run and cached in
  `~/.cache/huggingface` — subsequent runs start instantly.
- `lecture4.py` initialises the pipeline at import time, so the model loads before
  the UI appears. That is why the first launch looks like it is hanging.

## Contributors

Issac Moses & Thirumalai Nambi

## License

MIT — see [LICENSE](LICENSE).
