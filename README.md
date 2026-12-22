# Bus Ticketing

Bus ticket sales app: buses, destinations, PDF tickets and payments.

## Features

- Buses and destinations
- Ticket purchase, generated as PDF
- Payments
- Login with an account or with Facebook (django-allauth)

## Tech stack

Django 5.0.6, django-allauth, ReportLab, qrcode, SQLite

## Run it locally

```bash
git clone https://github.com/YannickMagayane/bus-ticketing.git
cd bus-ticketing/billeterie
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Code layout

- `billeterie/`

## Author

**Yannick Magayane**, software engineer and data scientist in Lubumbashi, DR Congo

- Email: [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn: [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub: [YannickMagayane](https://github.com/YannickMagayane)
