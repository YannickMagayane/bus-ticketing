# Billetterie de bus

Application de vente de billets de bus : bus, destinations, billets PDF et paiements.

## Fonctionnalités

- Bus et destinations
- Achat de billets, générés en PDF
- Paiements
- Connexion par compte ou par Facebook (django-allauth)

## Technologies

Django 5.0.6, django-allauth, ReportLab, qrcode, SQLite

## Lancer le projet en local

```bash
git clone https://github.com/YannickMagayane/jemima.git
cd jemima/billeterie
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Organisation du code

- `billeterie/`

## Auteur

**Yannick Magayane**, ingénieur logiciel et data scientist à Lubumbashi (RD Congo)

- E-mail : [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn : [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub : [YannickMagayane](https://github.com/YannickMagayane)
