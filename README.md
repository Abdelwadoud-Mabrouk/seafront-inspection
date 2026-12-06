# SeaFront — Finding Hazard Placards in Port Photos

Mohamed Amine Grioui and I designed a way to inspect shipping containers in port photos. My part was to plan how YOLO would find hazard placards and crop detected text regions for OCR.

[Explore our project notebook](main_ausarbeitung.ipynb)

## Struktur
- **Classification**: ViT filtert `container` vs `nocontainer`.
- **Detection**: YOLOv11 detektiert Textbereiche (Klasse 0) und IMDG-Sticker (Klasse 1-26).
- **OCR**: Auslesen der BIC-Codes aus detektierten Textboxen.

## Installation
1. `pip install -r requirements.txt`
2. Daten in den `/data` Ordner kopieren.
3. `main_ausarbeitung.ipynb` öffnen und ausführen.

## Authors
- Abdelwadoud Mabrouk
- Mohamed Amine Grioui

## TO-DOs
- Aufgaben teilen (Gemacht: 16-01-2026)
- Aufgabe besprechen (18-01-2026)
- etc 


## 📂 Repository-Struktur
```text
seafront-inspection/
├── data/                       # [LOKAL] Rohdaten (via .gitignore ausgeschlossen)
│   ├── classification/         # Daten für den Binär-Filter (ViT)
│   │   ├── container/          # Bilder MIT Container
│   │   └── nocontainer/        # Bilder OHNE Container
│   └── detection/              # Daten für die Objekterkennung (YOLO)
│       ├── images/             # Trainings- & Validierungsbilder
│       └── labels/             # YOLO .txt Label-Dateien
│
├── weights/                    # Trainierte Modell-Gewichte (.pt Dateien)
│   ├── vit_filter.pt           # Finales Klassifikations-Modell
│   └── yolo_detector.pt        # Finales Detektions-Modell
│
├── src/                        # Modulare Python-Skripte (Logik)
│   ├── __init__.py             # Ermöglicht Modul-Imports
│   ├── classification.py       # ViT-Training & Logik (Amine)
│   ├── detection.py            # YOLO-Training & Logik (Abdelwadoud)
│   ├── ocr_engine.py           # OCR-Texterkennung (Amine)
│   └── pipeline.py             # OCR-Texterkennung (Abdelwadoud)
│
├── notebooks/                  # Dokumentation & Ausarbeitung
│   └── main_ausarbeitung.ipynb # Hauptdokument (Theorie & Ergebnisse (Gemeinsame))
│
├── data.yaml                   # YOLO-Konfiguration (28 Klassen)
├── requirements.txt            # Python-Abhängigkeiten
├── .gitignore                  # Filter für große Dateien
└── README.md                   # Projektdokumentation


