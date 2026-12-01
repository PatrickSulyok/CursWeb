# Student Directory

Exercițiu de aprofundare pentru cursurile 7 și 8 de Tehnologii Web.

Proiectul reprezintă un serviciu REST implementat cu Python și Django, care permite obținerea informațiilor despre o colecție de studenți și verificarea stării serviciului.

## Instalare și pornire

Este necesar Python 3.10 sau o versiune ulterioară compatibilă cu Django 5.2.

Verificați versiunea instalată folosind comanda `python3 --version` pe macOS/Linux sau `py --version` pe Windows.

Descărcați repository-ul și deschideți un terminal în directorul proiectului, acolo unde se află fișierul `manage.py`.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Dacă activarea mediului virtual este blocată în PowerShell, comenzile Python pot fi executate folosind `.\.venv\Scripts\python.exe`.

După pornirea serverului, accesați:

http://127.0.0.1:8000/api/students/

Aplicația va returna lista studenților în format JSON.

Serverul poate fi oprit folosind `Ctrl + C`.

Ruta principală `/` nu este definită, astfel că accesarea acesteia returnează HTTP 404.

Datele despre studenți sunt fictive și sunt păstrate în lista Python `STUDENTS`. Comanda `migrate` creează tabelele standard Django în baza de date SQLite, dar datele din `STUDENTS` nu sunt salvate în această bază.

Configurația proiectului este destinată exclusiv rulării locale.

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
    ├── migrations/
    │   └── __init__.py
    ├── urls.py
    ├── views.py
    └── tests.py
```

## E1 – Analiza structurii proiectului

| Fișier | Rol |
|---|---|
| `config/settings.py` | Conține configurarea proiectului Django, aplicațiile instalate, middleware-ul și baza de date. |
| `config/urls.py` | Definește rutele principale și redirecționează cererile cu prefixul `api/` către `students.urls`. |
| `students/urls.py` | Asociază fiecare endpoint cu funcția corespunzătoare din `views.py`. |
| `students/views.py` | Conține lista studenților și funcțiile care prelucrează cererile și generează răspunsurile HTTP în format JSON. |
| `students/tests.py` | Conține testele automate care verifică funcționalitatea serviciului. |

### Prelucrarea unei cereri HTTP în Django

Atunci când un client trimite o cerere HTTP, Django o primește prin serverul web și o prelucrează prin middleware.

Sistemul de rutare verifică URL-ul cererii, începând cu `config/urls.py`. Pentru cererile care încep cu `api/`, căutarea continuă în `students/urls.py`.

După identificarea rutei, Django apelează funcția corespunzătoare din `views.py`, transmițând obiectul `request` și eventualii parametri din URL.

Funcția prelucrează cererea și generează un răspuns HTTP. Acesta trece prin middleware în sens invers și este trimis clientului.

## E2 – Completarea serviciului REST

### E2.a – Obținerea unui student după identificator

Endpoint: `GET /api/students/<id>/`

Funcția `student_detail()` caută studentul în lista `STUDENTS`, folosind identificatorul primit prin URL.

Dacă studentul există, serverul returnează codul HTTP 200 și informațiile acestuia în format JSON.

Dacă studentul nu există, serverul returnează codul HTTP 404.

### E2.b – Verificarea stării serviciului

Endpoint: `GET /api/health/`

Funcția `health()` verifică disponibilitatea serviciului prin returnarea codului HTTP 200 și a următorului răspuns JSON:

```json
{
  "status": "ok"
}
```

### E2.c – Restricționarea metodelor HTTP

Endpoint: `GET /api/students/`

Funcția `student_list()` utilizează decoratorul `@require_GET`, care permite numai cererile HTTP de tip GET.

O cerere POST către același endpoint returnează codul HTTP 405 – Method Not Allowed.

### E2.d – Configurarea rutelor

Fișierul `students/urls.py` asociază fiecare endpoint cu funcția corespunzătoare din `students/views.py`.

Endpoint-urile implementate sunt:

| Metodă | Endpoint | Funcționalitate |
|---|---|---|
| GET | `/api/students/` | Returnează lista studenților. |
| GET | `/api/students/2/` | Returnează informațiile studentului cu ID 2. |
| GET | `/api/students/999/` | Returnează HTTP 404 pentru un student inexistent. |
| GET | `/api/health/` | Returnează starea serviciului. |
| POST | `/api/students/` | Returnează HTTP 405. |

## E3 – Testarea serviciului REST

În fișierul `students/tests.py` au fost implementate două teste automate.

Testul existent verifică endpoint-ul care returnează lista studenților.

Testul adăugat verifică endpoint-ul `/api/health/`, atât pentru codul HTTP 200, cât și pentru conținutul JSON returnat.

### Rularea testelor automate

Comanda executată:

```bash
python manage.py test students
```

Rezultatul obținut:

```text
Ran 2 tests in 0.002s

OK
Destroying test database for alias 'default'...
```

Ambele teste automate au fost executate cu succes.

### Verificarea endpoint-urilor

Endpoint-urile GET au fost verificate prin browser, iar metoda POST a fost verificată folosind Django Test Client.

Pentru verificarea metodei POST a fost executată comanda:

```bash
python manage.py shell -c "from django.conf import settings; from django.test import Client; settings.ALLOWED_HOSTS = ['testserver']; r = Client().post('/api/students/'); print('HTTP status:', r.status_code)"
```

Rezultatul obținut:

```text
HTTP status: 405
```

### Rezultatele verificărilor

| Cerere HTTP | Rezultat obținut |
|---|---|
| GET `/api/students/` | HTTP 200 – Lista studenților |
| GET `/api/students/2/` | HTTP 200 – Radu Ionescu |
| GET `/api/students/999/` | HTTP 404 – Student inexistent |
| GET `/api/health/` | HTTP 200 – `{"status": "ok"}` |
| POST `/api/students/` | HTTP 405 – Method Not Allowed |

Toate cele cinci comportamente au fost verificate și au returnat rezultatele așteptate.

## E4 – Explicarea soluției

### a. De ce este utilizată metoda HTTP GET pentru obținerea informațiilor despre studenți?

Metoda GET este utilizată deoarece permite obținerea informațiilor de pe server fără modificarea datelor existente. Este potrivită pentru operațiile de citire, cum ar fi afișarea listei studenților sau obținerea informațiilor despre un anumit student.

### b. Care este diferența dintre HttpResponse și JsonResponse în Django?

`HttpResponse` este utilizat pentru returnarea unui răspuns HTTP general, care poate conține text, HTML sau alte tipuri de conținut.

`JsonResponse` este specializat pentru transmiterea datelor în format JSON. Acesta serializează automat datele Python și setează tipul de conținut `application/json`.

### c. Cum identifică Django funcția care trebuie executată pentru un anumit URL?

Django utilizează lista de rute `urlpatterns` din fișierele `urls.py`.

Atunci când primește o cerere, compară URL-ul cu rutele definite și execută funcția asociată primei rute care corespunde.

Dacă ruta include parametri, precum identificatorul unui student, aceștia sunt transmiși funcției respective.

### d. De ce este potrivit codul HTTP 404 atunci când studentul solicitat nu există?

Codul HTTP 404 indică faptul că resursa solicitată nu a fost găsită pe server.

Atunci când identificatorul primit nu corespunde niciunui student din lista `STUDENTS`, returnarea acestui cod informează clientul că studentul respectiv nu există.

