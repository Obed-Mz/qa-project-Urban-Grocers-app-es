# Proyecto Urban Grocers

Pruebas automatizadas de la API de Urban Grocers: validación del campo `name` en la solicitud de creación de un kit de productos (`POST /api/v1/kits`), según la lista de comprobación del Sprint 8.

## Estructura del proyecto
- `configuration.py`: URL del servidor y rutas de la API.
- `data.py`: encabezados y cuerpos de las solicitudes.
- `sender_stand_request.py`: funciones que envían las solicitudes.
- `create_kit_name_kit_test.py`: las 9 pruebas de la lista de comprobación.

## Cómo ejecutar las pruebas
1. Instalar las dependencias: `pip install pytest requests`
2. Iniciar el servidor y copiar su URL en `URL_SERVICE`, dentro de `configuration.py` (sin `/` al final).
3. Ejecutar en la terminal: `pytest`