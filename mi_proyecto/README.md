# mi_proyecto (Mi Primer Proyecto en Django)

Este es un proyecto básico de Django creado como parte de un ejercicio. El proyecto incluye una aplicación principal llamada `principal` que muestra una página de bienvenida.

## Descripción del proyecto

El proyecto está configurado para:
* Mostrar una página de inicio (`inicio.html`).
* Usar un template de Django para renderizar la vista.
* Incluir una vista simple (`inicio`) en la app `principal`.
* Tener las URLs configuradas para conectar el proyecto principal con la app `principal`.

## Pasos de instalación y ejecución

Sigue estos pasos para ejecutar el proyecto en un entorno local.

1.  **Clonar el repositorio (si aplica)**
    ```bash
    git clone [URL-DEL-REPOSITORIO]
    cd mi_proyecto
    ```

2.  **Crear y activar un entorno virtual**
    ```bash
    # Crear el entorno
    python -m venv venv
    
    # Activar en Windows
    .\venv\Scripts\activate
    
    # Activar en macOS/Linux
    source venv/bin/activate
    ```

3.  **Instalar las dependencias**
    Este proyecto solo requiere Django (basado en las capturas).
    ```bash
    pip install django
    ```
    *(Si tuvieras un archivo `requirements.txt`, usarías: `pip install -r requirements.txt`)*

4.  **Aplicar las migraciones**
    La captura de `runserver` muestra que hay migraciones pendientes.
    ```bash
    python manage.py migrate
    ```

5.  **Ejecutar el servidor de desarrollo**
    ```bash
    python manage.py runserver
    ```

6.  **Ver el proyecto en el navegador**
    Abre tu navegador y ve a: `http://127.0.0.1:8000/`