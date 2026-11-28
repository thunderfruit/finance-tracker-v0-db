# Finance Tracker DB

[English](README.md)

Base de datos para un registro de finanzas personales en PostgreSQL 16, pensada para reemplazar el control manual en Excel por una base relacional consultable.

**Estado:** primera versión terminada (solo base de datos). La aplicación posterior es [finance-tracker](https://github.com/thunderfruit/finance-tracker).

## Funciones

- Ingresos, gastos y transferencias entre cuentas.
- Clasificación por categoría y tipo de cuenta, y etiqueta de propietario.
- Marca de movimientos recurrentes.
- Integridad con restricciones CHECK y triggers.
- Resúmenes mensuales y anuales con consultas de agregación.

## Esquema

```sql
CATEGORY(category_id PK, name, description, type)
ACCOUNT(account_id PK, name, description, type)
MOVEMENT(movement_id PK, category_id FK, account_id FK,
         description, date, amount, owner,
         is_recurring, transfer_group_id)
```

El proceso de diseño completo está en `docs/`.

## Estructura

```
sql/        01_schema, 02_trigger, 03_test_data (datos ficticios)
queries/    saldos, movimientos, resúmenes y plantillas de inserción
docs/       planificación, requisitos, modelos lógico y físico, decisiones
diagrams/   modelo conceptual (.jpg y .mdj de StarUML)
```

## Instalación

```bash
git clone https://github.com/thunderfruit/finance-tracker-v0-db.git
cd finance-tracker-v0-db
createdb finance_tracker
psql -d finance_tracker -f sql/01_schema.sql
psql -d finance_tracker -f sql/02_trigger.sql
psql -d finance_tracker -f sql/03_test_data.sql   # opcional: datos ficticios
```

## Decisiones de diseño

En [`docs/06_design_decisions.md`](docs/06_design_decisions.md): por qué `DECIMAL` y no `FLOAT`, montos con signo, dos filas por transferencia y un trigger para validar el signo.

## Licencia

[MIT](LICENSE).
