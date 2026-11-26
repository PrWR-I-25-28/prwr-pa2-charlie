# prwr-pa2-charlie

Projektauftrag Nr. 2 (PrWR): Altersvorsorge. Gruppe CHARLIE.

**Hypothese:** Kantone mit höheren durchschnittlichen Mietpreisen weisen eine
höhere EL-Quote bei AHV-Altersrentnerinnen und -rentnern auf, und dieser
Zusammenhang ist stärker als derjenige mit der durchschnittlichen
AHV-Altersrente im Kanton.

## Inhalt

- `disposition.md`: Disposition
- `altersvorsorge_charlie.ipynb`: Notebook mit Import, Aufbereitung und Analyse
- `data/raw/`: unveränderte Rohdaten (BFS / BSV, abgerufen am 26.11.2026)

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook altersvorsorge_charlie.ipynb
```
