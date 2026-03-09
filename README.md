# CodeAlpha Task 2 – Event Registration System

## Overview

This project is a backend system for an **Event Registration System** built using **Django** and **Django REST Framework**.

The system allows users to view events, register for events, and manage registrations through REST APIs.

---

## Features

### Event Management

* Create and manage events
* View event list
* View event details

### Registration System

* Users can register for events
* View registrations
* Cancel registrations

### Admin Panel

The Django admin panel allows administrators to manage:

* Events
* Registrations

---

## Tech Stack

* Python
* Django
* Django REST Framework
* SQLite
* Git & GitHub

---

## Project Structure

```
event-registration-system
│
└── eventsystem
    ├── manage.py
    ├── db.sqlite3
    │
    ├── api
    │   ├── models.py
    │   ├── serializers.py
    │   ├── views.py
    │   ├── urls.py
    │   └── admin.py
    │
    └── eventsystem
        ├── settings.py
        ├── urls.py
        ├── asgi.py
        └── wsgi.py
```

---

## Installation

Clone the repository:

```
git clone https://github.com/SoumyaGawande/CodeAlpha_Task2_Event-Registration-System.git
```

Navigate to the project:

```
cd eventsystem
```

Install dependencies:

```
pip install -r requirements.txt
```

Run migrations:

```
python manage.py migrate
```

Start the server:

```
python manage.py runserver
```

---

## API Endpoints

| Endpoint              | Description                             |
| --------------------- | --------------------------------------- |
| `/api/events/`        | View and manage events                  |
| `/api/registrations/` | Register and manage event registrations |

---

## Admin Panel

Access the admin dashboard:

```
http://127.0.0.1:8000/admin/
```

---
