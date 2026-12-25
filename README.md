# Prototipo ReportWeb / Calculator (Django)

Prototipo Django del 2024 per la gestione di valori medici e la generazione di report: modelli per anagrafica e parametri ematici (globuli bianchi, percentuali, ecc.), pagine per l'inserimento e la visualizzazione dei dati, generazione PDF con WeasyPrint/ReportLab.

## Tecnologie

Python, Django (progetto `ReportWeb`, app `calculator`), SQLite (`db.sqlite3`), WeasyPrint, ReportLab.

## Struttura

```
ReportWeb/    # settings, urls, wsgi/asgi del progetto Django
calculator/   # models (valori medici), views, templates, static
manage.py
```

## Avvio

```bash
pip install django weasyprint reportlab
python manage.py runserver
```

Non è presente un `requirements.txt`: le dipendenze sono quelle importate nel codice.

## Stato

Prototipo personale del 2024, non più sviluppato; conservato come traccia dei primi esperimenti con Django. La versione più recente dell'idea è nel repository [VITALAGE](https://github.com/vicente490x/VITALAGE).
