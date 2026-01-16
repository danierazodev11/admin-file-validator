# Admin File Validator – RIPS Processor 🏥

API web desarrollada para la **validación, corrección y auditoría de archivos RIPS en formato JSON**, orientada a entornos hospitalarios y entidades del sector salud.

El sistema permite procesar RIPS de capitación, detectar inconsistencias, aplicar correcciones automáticas y almacenar trazabilidad completa en base de datos.

---

## 🚀 Funcionalidades principales

- ✅ Validación estructural de RIPS JSON
- 📅 Corrección automática de fechas por período (año / mes)
- 🧾 Validación de usuarios PyM
- 🧠 Validación básica de diagnósticos
- 📊 Cálculo de estadísticas (usuarios y servicios)
- 💾 Persistencia de auditoría en base de datos (MariaDB / MySQL)
- 📑 Documentación automática con Swagger (FastAPI)

---

## 🛠️ Tecnologías utilizadas

### Backend
- **Python 3.11**
- **FastAPI**
- **SQLAlchemy**
- **Uvicorn**
- **MariaDB / MySQL**
- **Pydantic**

### Base de datos
- MariaDB 10.4 (XAMPP)
- phpMyAdmin

---

## 📦 Estructura del proyecto
backend/
└── app/
├── main.py # API y endpoints
├── database.py # Conexión a BD
├── models.py # Modelos SQLAlchemy
├── services/
│ └── rips_fixer.py # Lógica de negocio RIPS
└── init.py


