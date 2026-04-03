# VLM OCR Experiment
[![License](https://img.shields.io/github/license/tomdewildt/vlm-ocr-experiment)](https://github.com/tomdewildt/vlm-ocr-experiment/blob/master/LICENSE)

Experiment with using vision language models to extract structured data from PDFs via [Ollama](https://ollama.com/).

# How To Run

Prerequisites:
* mise version ```2025.1.0``` or later
* uv version ```0.6.0``` or later
* python version ```3.12.0``` or later
* ollama version ```0.6.0``` or later

### Development

1. Run ```mise run init``` to initialize the environment.
2. Copy ```.env.example``` to ```.env``` and configure the hosts.
2. Run ```mise run start -- <file.pdf> <schema.json>``` to start the CLI.

# References

[Ollama Docs](https://github.com/ollama/ollama)

[PyMuPDF Docs](https://pymupdf.readthedocs.io/)

[Jinja2 Docs](https://jinja.palletsprojects.com/)

[JSON Schema Docs](https://json-schema.org/)

[Loguru Docs](https://loguru.readthedocs.io/)
