# MoodCanvas 🎨🎵

### See the Image. Feel the Sound.

MoodCanvas is an interactive application that transforms an image into a short musical composition. It explores the relationship between visual characteristics and sound by analyzing image features and mapping them to musical decisions.

This version introduces a redesigned, calming interface and the MoodCanvas identity while retaining the existing image-analysis and music-generation functionality of the original Photo Sonification project.

## Features

- Upload an image or use the available default image.
- Explore visual characteristics such as brightness, contrast, shadows, highlights, contours, texture and symmetry.
- Generate music using image-derived musical parameters.
- Adjust available music-generation settings, including tempo and instruments.
- Listen to the generated composition in the application.
- Export generated audio and MIDI files.
- Explore image-analysis maps and audio-analysis visualizations.
- Use a redesigned interface with a soft visual theme and clearer layout.

## Technologies

- **Python** — application logic and processing.
- **Streamlit** — interactive user interface.
- **Image processing and signal processing** — extraction and analysis of visual descriptors.
- **Procedural audio synthesis** — generation and rendering of musical compositions.
- **Git and GitHub** — version control and project hosting.

## Project structure

```text
MoodCanvas/
├── app_sl.py                 # Streamlit application entry point
├── app.py                    # Legacy Gradio entry point
├── ui.py                     # Streamlit interface
├── image_analysis.py         # Image feature analysis
├── composition.py            # Musical mapping and event generation
├── audio.py                  # Audio rendering and export
├── config.py                 # Application configuration
├── utils.py                  # Shared utility functions
├── soundfonts/               # SoundFont resources
├── .streamlit/               # Streamlit configuration
├── requirements.txt          # Python dependencies
├── packages.txt              # System packages
├── LICENSE.txt               # Original MIT licence
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/bhavya-vanka18/MoodCanvas.git
cd MoodCanvas
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run MoodCanvas

```bash
streamlit run app_sl.py
```

Open the local address shown in the terminal (usually `http://localhost:8501`) to use the application.

## Project contribution

This repository presents a UI redesign and rebranding of the original Photo Sonification application. The MoodCanvas contribution focuses on:

- Introducing the MoodCanvas name and visual identity.
- Redesigning the Streamlit interface and page layout.
- Improving visual hierarchy and the presentation of controls and results.
- Retaining the existing application workflow and functionality.

The underlying image-analysis and music-generation implementation is based on the original open-source project and is not claimed as newly developed in this redesign.

## Acknowledgement

MoodCanvas is based on [Photo Sonification](https://github.com/trungtin-dinh/photo_sonification) by **Trung-Tin Dinh**. The original project provides the foundation for the image-analysis and procedural music-generation functionality. This repository retains the original MIT licence and copyright notice.

## License

This project is distributed under the MIT License. See [LICENSE.txt](LICENSE.txt) for the original licence text and copyright notice.
