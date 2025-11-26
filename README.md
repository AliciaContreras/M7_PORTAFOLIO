    
# 🧪 Instituto de ciencia cuestionable (I.C.C.)

> **Sistema de Gestión Integral para Laboratorios de Dudosa Ética.**
> *Proyecto de Portafolio - Desarrollo Backend con Django.*

![Django](https://img.shields.io/badge/Django-5.0-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

## 📋 Descripción del Proyecto

Este proyecto es una aplicación web robusta desarrollada en **Django** bajo la arquitectura **MVT (Modelo-Vista-Template)**. Su propósito es administrar los recursos críticos de un laboratorio científico, permitiendo el control de inventarios peligrosos, personal cuestionable y experimentos de alto riesgo.

El sistema destaca por una interfaz moderna (**Dark Mode**), gestión de imágenes, y una estructura de base de datos relacional compleja.

---

## 🚀 Características Técnicas

Este proyecto cumple con todos los requerimientos de la evaluación de portafolio:

### 1. Modelado de Datos Avanzado
*   **Entidades Independientes:** Gestión de `Materiales Sospechosos` (Bodega).
*   **Relaciones 1:N (Uno a Muchos):** Sistema jerárquico `Científico` -> `Esbirros`.
*   **Relaciones N:N (Muchos a Muchos):** Gestión de `Inventos` y sus `Componentes` mediante una tabla intermedia (`Receta`) para controlar cantidades exactas.
*   **Relaciones 1:1 (Uno a Uno):** Protocolos de seguridad y autodestrucción únicos por invento.

### 2. Funcionalidades (CRUD & Vistas)
*   **Gestión Completa:** Creación, Lectura, Actualización y Eliminado de todos los modelos.
*   **Formularios Avanzados:** Uso de `ModelForms` y `InlineFormsets` para editar inventos y componentes en una sola vista.
*   **Consultas Optimizadas:** Uso del ORM para filtrado (`filter`, `exclude`), agregaciones (`annotate`) y SQL Crudo (`raw`) para reportes de auditoría.

### 3. Seguridad y UX
*   **Autenticación:** Protección de vistas con `@login_required`.
*   **Feedback:** Sistema de mensajes (Toast notifications) para acciones exitosas o errores.
*   **Interfaz:** Diseño responsivo con Bootstrap 5, temas oscuros y estética "Hacker/Sci-Fi".

---

## ⚙️ Instalación y Despliegue

Sigue estos pasos para ejecutar el laboratorio en tu entorno local.

### 1. Clonar y Configurar Entorno
```bash
git clone <URL_DE_TU_REPOSITORIO>
cd iqs_project

# Crear entorno virtual
python -m venv venv

# Activar entorno (Windows)
.\venv\Scripts\activate
# Activar entorno (Mac/Linux)
source venv/bin/activate

  

### 2. Instalar Dependencias
code Bash

    
pip install -r requirements.txt

  

### 3. Base de Datos

El proyecto utiliza PostgreSQL. Asegúrate de tenerlo instalado y crea una base de datos vacía:
code SQL

    
CREATE DATABASE iqs_db;

  

Nota: Verifica las credenciales en mad_science/settings.py.
### 4. Migraciones
code Bash

    
python manage.py migrate

  

💾 Restauración de Datos (Backup)

El proyecto incluye un archivo JSON con todos los datos precargados (Científicos, Esbirros, Inventos, Materiales y Usuarios). Para ver el proyecto funcionando con datos reales inmediatamente, ejecuta:
code Bash

    
python manage.py loaddata iqs_datos.json

  

(Si generaste el archivo con otro nombre desde la consola, reemplaza iqs_datos.json por tu nombre de archivo).
▶️ Uso del Sistema

    Iniciar Servidor:
    code Bash

        
    python manage.py runserver

      

    Acceso:

        Navegador: http://127.0.0.1:8000/

        Usuario Admin: (El que viene en el JSON o crea uno nuevo con python manage.py createsuperuser).

📂 Estructura del Proyecto
code Text

    
iqs_project/
├── mad_science/            # Configuración del proyecto (settings, urls)
├── laboratorio/            # Aplicación principal
│   ├── migrations/         # Historial de base de datos
│   ├── templates/          # Archivos HTML (MVT)
│   ├── static/             # CSS, JS e imágenes estáticas
│   ├── admin.py            # Configuración del Admin de Django
│   ├── forms.py            # Formularios y Formsets
│   ├── models.py           # Modelos de datos
│   ├── urls.py             # Rutas de la aplicación
│   └── views.py            # Controladores y lógica
├── media/                  # Archivos subidos por el usuario (Fotos)
├── iqs_datos.json          # Respaldo completo de la base de datos
├── poblar_masivo.py        # Script alternativo para generar datos
└── manage.py               # Gestor de comandos

  