[README.md](https://github.com/user-attachments/files/36499522/README.md)
# RetailPro · Proyecto de Data Analytics

Proyecto para entregar en CoderHouse del curso Data Analytics 2026.

## Descripción

RetailPro (en los scripts, TechStore) es una distribuidora de tecnología ficticia. En este repositorio se construye la base de datos relacional que respalda sus ventas, se consulta con SQL y se limpian los datos con un pipeline ETL en Power BI. El objetivo es contar con datos confiables para el dashboard de ventas del proyecto final.

## Herramientas

- **SQL Server** y **SQL Server Management Studio (SSMS)**: base de datos y consultas.
- **Power BI Desktop** (Power Query y lenguaje M): limpieza y modelado de datos.
- **Excel**: dataset de práctica del pipeline ETL.
- **Git y GitHub**: control de versiones.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `ventas_tech_db.sql` | Crea la base `Ventas_Tech_DB` con 4 tablas (`categorias`, `clientes`, `productos`, `ventas`), carga 25 registros y ejecuta 4 consultas analíticas. |
| `m5_consultas_joins.sql` | Consultas con `INNER JOIN`, `LEFT JOIN` y `UNION ALL` sobre la base anterior. |
| `Pipeline_ETL_Mazzolini_Federico.pbix` | Pipeline ETL en Power BI con Power Query y M. |
| `README.md` | Este documento. |

## Cómo ejecutar los scripts SQL

**Requisitos:** SQL Server 2016 o superior (los scripts usan `DROP TABLE IF EXISTS`) y SSMS.

1. Clonar el repositorio:
   ```
   git clone https://github.com/fede6591/Proyecto_DataAnalytics.git
   ```
2. Abrir SSMS y conectarse a la instancia de SQL Server.
3. Abrir `ventas_tech_db.sql` y ejecutarlo completo (F5). El script crea la base `Ventas_Tech_DB` si no existe, borra y recrea las tablas, carga los datos y corre las consultas. Se puede ejecutar varias veces sin errores.
4. **Resultado esperado:** las 4 consultas de validación devuelven 4, 5, 6 y 10 filas (`categorias`, `clientes`, `productos` y `ventas`).
5. Abrir `m5_consultas_joins.sql` y ejecutarlo (requiere haber corrido el paso 3). La consulta 1 devuelve 10 filas, las consultas 2 y 3 devuelven 0 filas (todos los clientes y productos tienen ventas) y la consulta 4 devuelve 2 filas.

## Archivo de Power BI

`Pipeline_ETL_Mazzolini_Federico.pbix` limpia y modela los datos del archivo `Pipeline_ETL_Dataset.xlsx`, que provee el curso. El `.pbix` guarda la ruta local de ese Excel: para abrirlo en otra computadora, ir a **Inicio → Transformar datos → Configuración de origen de datos** y apuntar a la nueva ubicación del archivo.

## Autor

Federico Mazzolini · Curso Data Analytics, CoderHouse 2026.
