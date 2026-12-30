# PW 24 - Previsione della domanda e gestione delle scorte
Dashboard interattiva in Python e Streamlit per la previsione della domanda e la pianificazione delle scorte (EOQ, sicurezza, anticipata, pipeline). Caso studio simulato ispirato a Molino Caputo — Project Work 24, L-31 Informatica per le Aziende Digitali (Pegaso).

Progetto Python per il Project Work 24 (CdS Informatica per le Aziende Digitali, L-31).
Il caso di studio riguarda 4 prodotti ispirati a **Molino Caputo**, ciascuno con un andamento diverso della domanda tra il 2024 e il 2026:

- `ART_01_Classica_00`: domanda stazionaria
- `ART_02_Fioreglut_SG`: domanda con trend crescente
- `ART_03_Manitoba`: domanda stagionale
- `ART_04_Nuvola`: domanda irregolare con alta variabilità

## File del progetto

- `genera_dati.py`: crea `dati_domanda.csv` con 36 mesi di domanda (seed fisso).
- `dati_domanda.csv`: serie storiche già pronte.
- `modelli.py`: i 4 metodi previsionali (media mobile, smorzamento esponenziale, regressione lineare, stagionale moltiplicativo), gli errori (MAE, RMSE, MAPE), la simulazione what-if e il calcolo delle 4 scorte (ciclica, sicurezza, anticipata, pipeline).
- `app.py`: mini-dashboard con Streamlit e Matplotlib.
- `requirements.txt`: librerie necessarie.

## Come si avvia (un comando alla volta nel terminale del progetto)

```bash
pip install -r requirements.txt
python genera_dati.py
streamlit run app.py
```

Si aprirà la dashboard nel browser all'indirizzo `http://localhost:8501`.

## Novità della v2 rispetto alla v1

- **Zero sidebar sinistra**: i controlli what-if e i parametri dei modelli sono racchiusi
  nella barra compatta superiore tramite il pannello a scomparsa **`Simula scenario`** (`st.popover`).
- **Zero `st.tabs` orizzontali**: navigazione **multipagina** (`Portafoglio` come prima schermata
  con le 4 farine insieme → drill-down nel dossier verticale dedicato a ciascuna farina) con **ancora rapida**
  per saltare alle sezioni del dossier.
- **Testata v1 + 5 KPI puliti**: mantiene la struttura immediata della prima versione
  con la palette chiara editoriale (crema, blu Napoli, ambra, salvia, terracotta).
- **RMSE trasparente e spiegato**: unità di misura esplicita, `nRMSE %` (RMSE / media test 2026),
  rapporto `RMSE / MAE`, bias con segno, confronto toggle `MAPE %` vs `RMSE`, avviso automatico
  quando i due criteri premiano modelli diversi (es. Miscela Nuvola) e grafico dei **residui mensili 2026**
  con banda `±1 RMSE`.
- **Nuovi grafici e descrizioni ovunque**: Small Multiples 2×2 in apertura, fascia `±1 RMSE` sul 2027,
  simulazione operativa **a dente di sega 2027** e didascalia sintetica sotto ogni grafico e sezione.
