# CondoSys API
## ✅ PASOS para levantar la API (backend Django)

### 📁 Estructura esperada del proyecto:

```
condo_sys/
├── apps/
│   └── users/
│       ├── models.py
│       ├── views.py       ✅ Incluye MeView
│       ├── serializers.py ✅ UserSerializer
│       └── urls.py        ✅ Login, Refresh, Me y ViewSet
├── condo_sys/
│   └── settings.py        ✅ Configurado con AUTH_USER_MODEL y JWT
│   └── urls.py            ✅ Incluye path('api/', include('apps.users.urls'))
├── manage.py
├── .env
└── requirements.txt
```

---

## 🔥 Comando para levantar el servidor

Desde la raíz del proyecto:

```bash
source venv/bin/activate  # o venv\Scripts\activate en Windows
python manage.py migrate
python manage.py runserver
```

---

## ✅ Verificación de Endpoints (usando `curl` o Postman)

### 1. Login
```bash
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "tu_contraseña"}'
```

🔁 Respuesta esperada:
```json
{
  "refresh": "token_refresh",
  "access": "token_access"
}
```

---

### 2. Perfil actual (`/users/me/`)
```bash
curl http://localhost:8000/api/users/me/ \
  -H "Authorization: Bearer TU_TOKEN_ACCESS"
```

🔁 Devuelve los datos del usuario autenticado.

---

## ⚠️ ¿Error: `no such table`?

Si no has migrado aún:

```bash
python manage.py makemigrations users
python manage.py migrate
```

Y si aún no tienes un superusuario:

```bash
python manage.py createsuperuser
```

---