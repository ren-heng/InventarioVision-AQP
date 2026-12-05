# InventarioVision AQP

Sistema web académico de gestión y auditoría de inventario para almacenes en **Arequipa, Perú**, combinando **visión por computadora híbrida (Gemini + respaldo OpenCV)** para conteo de unidades en estantes y **sincronización de precios de referencia** con fuentes externas (Datos Abiertos Perú / MIDAGRI / INEI, Cámara de Comercio e Industria de Arequipa - CCIA y Banco de Alimentos Perú).

## Arquitectura y tecnologías

* **Backend:** Python + Flask (`backend/app/main.py`) con carga de variables de entorno mediante `python-dotenv`.
* **Base de datos:** SQLite (`database/inventariovision_aqp.db`) y respaldo SQL (`database/inventariovision_aqp_backup.sql`) con las tablas `usuarios`, `categorias`, `productos`, `escaneos_inventario`, `alertas` y `fuentes_externas_log`.
* **Visión por computadora:** `VisionRecognitionService` (`backend/app/services/vision_service.py`) con integración a **Gemini** (redimensionado previo de imagen y etiquetado `[GEMINI]`) y respaldo automático **`[OPENCV-FALLBACK]`** ante fallos de red, cuota o disponibilidad (`429` / `503`), generando la imagen anotada en `frontend/static/uploads/`.
* **Fuentes externas:** `ExternalDataAggregatorService` (`backend/app/services/external_sources_service.py`) con respaldo local (`RESPALDO_LOCAL_ACTIVO`) cuando una fuente externa no responde.
* **Acceso a datos y modelos:** Capa DAO (`backend/app/dao/inventario_dao.py`) y modelos/DTOs (`backend/app/models/`).
* **Frontend:** HTML5, CSS3 y JavaScript (`frontend/`) conectados a la API REST de Flask.
* **Informes:** Exportación a Excel con `openpyxl` (`/api/reportes/excel`).
* **Pruebas y documentación técnica:** Pruebas en `backend/tests/` y diagramas en `docs/diagramas/Diagramas_Diseno_Arquitectura.md`.

## Funcionalidades principales

* **Dashboard y control de roles:** Vista de Administrador (`ADMIN`) y Almacenero (`ALMACENERO`) con indicadores de stock, valorización y alertas.
* **Catálogo de productos:** Registro y eliminación de productos, control de stock mínimo, precios unitarios y comparativa con precio de referencia oficial.
* **Escaneo IA de estantes:** Carga de imagen y selección del producto a auditar para contar unidades, generar imagen anotada y contrastar frente al stock registrado (`CONFORME`, `FALTANTE` o `SOBRANTE`).
* **Centro de alertas:** Generación automática y resolución de alertas por inconsistencias de conteo o stock bajo.
* **Fuentes oficiales:** Sincronización de precios referenciales con estrategia de respaldo local (`RESPALDO_LOCAL_ACTIVO`) cuando una fuente externa no responde.

## Cómo ejecutar el proyecto

1. Cree y active un entorno virtual en Python (`.venv`).
2. Instale las dependencias:

```bash
pip install -r backend/requirements.txt
