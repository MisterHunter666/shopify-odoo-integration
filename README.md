# Shopify–Odoo Integration

Proyecto de integración backend para sincronizar información entre Shopify y Odoo, orientado a escenarios de migración e interoperabilidad entre plataformas de comercio electrónico y ERP.

## Objetivos

- Integrar Shopify mediante su GraphQL Admin API.
- Integrar Odoo 19 mediante su API externa JSON-2.
- Gestionar credenciales mediante variables de entorno.
- Implementar validaciones, pruebas automatizadas y controles de calidad.
- Preparar una base extensible para sincronización de productos, variantes, clientes, pedidos y stock.

## Tecnologías

- Python 3.13
- HTTPX
- Pydantic y Pydantic Settings
- Odoo 19
- PostgreSQL 15
- Docker Compose
- Pytest, Respx y Ruff

## Arquitectura

El proyecto utiliza una arquitectura modular basada en Python:

- **Shopify:** plataforma de comercio electrónico, cuya integración se realizará mediante GraphQL Admin API.
- **Backend Python:** responsable de gestionar la configuración, las credenciales y la lógica de integración.
- **Odoo 19:** sistema ERP al que nos conectamos mediante su API externa JSON-2.
- **PostgreSQL 15:** base de datos utilizada por Odoo.
- **Docker Compose:** permite levantar los servicios de Odoo y PostgreSQL en el entorno local.

### Estructura principal

```text
shopify-odoo-integration/
├── .github/
│   └── workflows/
│       └── ci.yml
├── scripts/
│   └── test_odoo_connection.py
├── src/
│   └── shopify_odoo_integration/
│       ├── __init__.py
│       ├── config.py
│       └── odoo_client.py
├── tests/
│   ├── test_config.py
│   └── test_odoo_client.py
├── .env.example
├── .gitignore
├── .python-version
├── compose.yaml
├── pyproject.toml
├── README.md
└── uv.lock
```

## Estado actual

- [x] Entorno Python y dependencias configurados.
- [x] Configuración tipada mediante variables de entorno.
- [x] Cliente inicial para Odoo JSON-2.
- [x] Consulta de contactos de Odoo.
- [x] Pruebas automatizadas del cliente y la configuración.
- [ ] Cliente Shopify GraphQL Admin API.
- [ ] Integración de productos y variantes.
- [ ] Sincronización de pedidos y stock.
- [x] Automatización CI con GitHub Actions.

## Requisitos previos

- Python 3.13
- `uv`
- Docker Desktop con Docker Compose
- Una instancia local de Odoo 19

## Configuración local

1. Cloná el repositorio:

   ```bash
   git clone https://github.com/MisterHunter666/shopify-odoo-integration.git
   ```

2. Ingresá a la carpeta del proyecto:

   ```bash
   cd shopify-odoo-integration
   ```

3. Instalá las dependencias:

   ```bash
   uv sync --dev
   ```

4. Copiá la plantilla de variables de entorno.

   **En Git Bash:**

   ```bash
   cp .env.example .env
   ```

   **En PowerShell:**

   ```powershell
   Copy-Item .env.example .env
   ```

5. Completá `.env` con las credenciales de tu entorno local. No compartas ni publiques este archivo.

6. Iniciá Odoo y PostgreSQL:

   ```bash
   docker compose up -d
   ```

## Ejecutar las pruebas

```bash
uv run ruff check .
uv run pytest
```

## Probar la conexión con Odoo

Con Odoo en funcionamiento y las variables correspondientes configuradas en `.env`:

```bash
uv run python scripts/test_odoo_connection.py
```

El script consulta la versión del servidor y lee una cantidad limitada de contactos. No está diseñado para modificar datos.

## Seguridad

- `.env` contiene credenciales locales y no debe subirse a Git.
- `.env.example` debe incluir únicamente nombres de variables y valores de ejemplo no sensibles.
- Las claves API deben tener los permisos y la duración adecuados para el entorno.
- Las credenciales incluidas en pruebas deben ser ficticias.

## Licencia

Proyecto educativo y de portfolio. La licencia se definirá antes de su publicación.
