# Data Visualization Project

Progetto universitario di Data Visualization dedicato all'analisi delle abitudini di sonno, del tempo trascorso davanti agli schermi e delle performance accademiche degli studenti.

## Dataset

[Student Sleep, Screen Time and Academic Performance — Kaggle](https://www.kaggle.com/datasets/aamir28/student-sleep-screen-time-and-academic-performance)

Il dataset viene scaricato automaticamente tramite `kagglehub` durante l'esecuzione del notebook.

## Environment Setup

**1. Prerequisiti**

- Python 3.15.2
- Git
- Visual Studio Code
- Estensioni VS Code: Python e Jupyter

**2. Clonare la repository**

```bash
git clone <repository-url>
cd Data-Visualization-Project
```

**3. Creare l'ambiente virtuale**

```bash
python3.15 -m venv .venv
```

**4. Attivare l'ambiente virtuale**

Su macOS/Linux:

```bash
source .venv/bin/activate
```

Su Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

**5. Installare le dipendenze**

```bash
python -m pip install -r requirements.txt
```

**6. Configurare Jupyter Notebook**

- Aprire la cartella del progetto in VS Code.
- Aprire `notebooks/01_exploratory_analysis.ipynb`.
- Cliccare su **Select Kernel**.
- Selezionare l'interprete Python dell'ambiente `.venv`.
- Eseguire le celle del notebook.

## Project Workflow

1. Dataset Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning & Preprocessing
4. Clustering (K-Means / DBSCAN)
5. Data Visualization
6. Results & Conclusions

## Dependencies

Le dipendenze Python sono elencate in `requirements.txt`.

Per aggiornare il file dopo aver installato nuove librerie:

```bash
python -m pip freeze > requirements.txt
```
