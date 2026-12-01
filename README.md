# Student Directory

Exercițiu de aprofundare pentru cursurile 7 și 8 de Tehnologii Web.

## Instalare și pornire

Utilizați Python 3.10 sau o versiune ulterioară compatibilă cu Django 5.2. Verificați versiunea instalată prin comanda `python3 --version` pe macOS/Linux sau `py --version` pe Windows.

Dezarhivați fișierul `Student-Directory.zip` și deschideți un terminal în directorul care conține folderul extras. Executați comenzile corespunzătoare sistemului de operare. Dacă terminalul este deja deschis în folderul `Student-Directory`, omiteți comanda `cd Student-Directory`.

macOS / Linux:

```sh
cd Student-Directory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Windows PowerShell:

```powershell
cd Student-Directory
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Dacă activarea mediului virtual este blocată în PowerShell, omiteți comanda de activare și utilizați `.\.venv\Scripts\python.exe` în loc de `python` în comenzile ulterioare.

După pornirea serverului, deschideți <http://127.0.0.1:8000/api/students/>. Răspunsul trebuie să conțină lista celor doi studenți, în format JSON. Opriți serverul cu Ctrl+C.

Ruta `/` nu este definită în proiect; accesarea adresei <http://127.0.0.1:8000/> returnează codul HTTP 404.

Datele despre studenți sunt fictive și sunt păstrate în lista Python `STUDENTS`. Comanda `migrate` creează tabelele standard Django în baza SQLite. Datele din `STUDENTS` nu sunt salvate în această bază.

Configurația proiectului și valoarea demonstrativă a parametrului `SECRET_KEY` sunt destinate exclusiv rulării locale.

## Structura proiectului

```text
Student-Directory/
├── manage.py
├── requirements.txt
├── README.md
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── students/
    ├── __init__.py
    ├── apps.py
    ├── admin.py
    ├── models.py
    ├── migrations/__init__.py
    ├── urls.py
    ├── views.py
    └── tests.py
```

## E1 — Analiza structurii proiectului

| Fișier | Rol |
| --- | --- |
| `config/settings.py` | Conține configurarea aplicațiilor, middleware-ului, bazei de date și a proiectului Django. |
| `config/urls.py` | Definește rutele principale și transmite cererile cu prefixul `api/` către `students.urls`. |
| `students/urls.py` | Asociază URL-urile serviciului cu funcțiile din `views.py`. |
| `students/views.py` | Conține lista studenților și funcțiile care generează răspunsurile HTTP în format JSON. |
| `students/tests.py` | Conține testele automate ale serviciului. |

Django primește cererea HTTP prin serverul web și o prelucrează prin middleware. Sistemul de rutare caută URL-ul în `config/urls.py`, apoi în `students/urls.py` pentru prefixul `api/`. Funcția asociată primește obiectul request și eventualii parametri din URL. Aceasta prelucrează cererea și returnează un răspuns HTTP, care trece prin middleware în sens invers și este trimis clientului.

## E2 — Completarea serviciului REST

Funcția `student_detail` caută identificatorul în lista `STUDENTS` și returnează studentul sau un răspuns 404. Funcția `health` returnează `{"status": "ok"}`. Decoratorul `@require_GET` limitează `student_list` la metoda GET. Rutele sunt definite în `students/urls.py`.

## E3 — Testarea serviciului REST

Testul automat existent pentru listă a fost păstrat și a fost adăugat testul pentru health, care verifică statusul și conținutul JSON.

```sh
python manage.py test students
```

Pentru verificarea celor cinci cereri, din directorul proiectului, cu mediul virtual activat:

```sh
python manage.py shell -c 'from django.test import Client, override_settings; c = Client(); ctx = override_settings(ALLOWED_HOSTS=["testserver"]); ctx.enable(); print([(url, r.status_code, r.content.decode()) for url in ["/api/students/", "/api/students/2/", "/api/students/999/", "/api/health/"] for r in [c.get(url)]]); print("POST /api/students/", c.post("/api/students/").status_code); ctx.disable()'
```

| Cerere | Rezultat așteptat |
| --- | --- |
| GET `/api/students/` | 200, lista studenților |
| GET `/api/students/2/` | 200, Radu Ionescu |
| GET `/api/students/999/` | 404 |
| GET `/api/health/` | 200, `{"status": "ok"}` |
| POST `/api/students/` | 405 |

### Rezultatele verificărilor

Rezultatele testelor

Comanda executată:
python manage.py test students

Rezultat:
Ran 2 tests in 0.002s
OK

Verificarea endpoint-urilor:
GET /api/students/      -> HTTP 200
GET /api/students/2/    -> HTTP 200
GET /api/students/999/  -> HTTP 404
GET /api/health/        -> HTTP 200
POST /api/students/     -> HTTP 405

## E4 — Explicarea soluției

1. GET este folosit pentru citirea informațiilor fără a modifica datele de pe server.
2. `HttpResponse` returnează conținut HTTP general, în timp ce `JsonResponse` serializează datele Python în JSON și setează tipul de conținut `application/json`.
3. Django compară calea cererii cu rutele din `urlpatterns` și apelează funcția asociată primei rute potrivite, transmițând parametrii capturați.
4. Codul 404 indică faptul că resursa cerută nu a fost găsită, ceea ce corespunde unui identificator de student inexistent.
