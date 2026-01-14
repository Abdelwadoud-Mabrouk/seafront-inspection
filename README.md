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
