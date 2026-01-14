# SeaFront Container Inspection Pipeline

Dieses Projekt nutzt Deep Learning zur automatisierten Inspektion von Containern.

## Struktur
- **Classification**: ViT filtert `container` vs `nocontainer`.
- **Detection**: YOLOv11 detektiert Textbereiche (Klasse 0) und IMDG-Sticker (Klasse 1-26).
- **OCR**: Auslesen der BIC-Codes aus detektierten Textboxen.

## Installation
1. `pip install -r requirements.txt`
2. Daten in den `/data` Ordner kopieren.
3. `main_ausarbeitung.ipynb` öffnen und ausführen.

## Repository-Struktur
seafront-inspection/
├── data/                   # (Lokal) Nicht im Git! Enthält Rohdaten
│   ├── classification/     # Bilder sortiert nach 'container' / 'nocontainer'
│   └── detection/          # YOLO-Struktur: images/ und labels/
│
├── weights/                # Speicherort für trainierte .pt Modelle
│
├── src/                    # Modularer Quellcode (Python Skripte)
│   ├── classification.py   # Training & Definition des ViT-Modells
│   ├── detection.py        # YOLO-Training & Inferenz-Logik
│   └── ocr_engine.py       # Extraktion von Text aus Bildausschnitten (Crops)
│
├── notebooks/              # Jupyter Notebooks
│   └── main_ausarbeitung.ipynb  # Das Hauptdokument (Theorie & Pipeline)
│
├── data.yaml               # YOLO-Konfiguration (28 Klassen: Text, Sticker, etc.)
├── requirements.txt        # Notwendige Bibliotheken (PyTorch, Ultralytics, etc.)
├── .gitignore              # Verhindert Upload von großen Daten (data/, weights/)
└── README.md               # Diese Anleitung

## Authors
- Abdelwadoud Mabrouk
- Mohamen Amine Grioui

## TO-DOs
- Aufgaben teilen! 14-01-2026
