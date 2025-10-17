
# SBDF - Sistema de Federación de Bases de Datos
------------------------------------------------
# 📋 Descripción
Implementación de un Sistema de Federación de Bases de Datos (SBDF) utilizando PostgreSQL como federador con Foreign Data Wrappers (FDW) para acceder a múltiples fuentes de datos heterogéneas.

# 🏗️ Arquitectura
Entrar a la carpeta arquitectura y ahí estará la aquitectura de esta actividad

Componentes del Sistema

1. pg_federator (PostgreSQL 16 - Puerto 5433): Servidor federador con FDW
2. pg_source (PostgreSQL 16 - Puerto 5434): Fuente de datos PostgreSQL
3. mysql_source (MySQL 8 - Puerto 3307): Fuente de datos MySQL

# 📊 Modelo de Datos
Esquema Global (GAV)

CREATE OR REPLACE VIEW global_orders AS
SELECT order_id, customer_id, channel, amount, order_date, 'pg' AS source_system
FROM orders_pg;

Fuentes de Datos
PostgreSQL Source (ventas_pg.orders_pg):
### PostgreSQL Source (`ventas_pg.orders_pg`):
| order_id | customer_id | channel | amount | order_date  |
|----------|-------------|---------|--------|-------------|
| 1        | 101         | web     | 120.50 | 2025-09-01  |
| 2        | 102         | store   | 80.00  | 2025-09-03  |
| 3        | 103         | web     | 220.00 | 2025-09-05  |
| 4        | 101         | store   | 35.90  | 2025-09-07  |

### MySQL Source (`ventas_mysql.orders_mysql`):
| order_id | customer_id | channel | amount | order_date  |
|----------|-------------|---------|--------|-------------|
| 1001     | 201         | web     | 45.00  | 2025-09-02  |
| 1002     | 202         | web     | 150.75 | 2025-09-04  |
| 1003     | 203         | store   | 60.10  | 2025-09-06  |


# 🚀 Instalación y Configuración
**Prerrequisitos**

1. Docker
2. Docker Compose
3. 8 GB RAM recomendados

# Despliegue
1. git clone <https://github.com/DENIEL1950/DockerPractica_sbdf.git>
2. cd sbdf-lab

# Iniciar todos los contenedores
**Método 1**
1. docker-compose up -d

**Método 2**
1. docker start pg_federator
2. docker start pg_source
3. docker start mysql_source

# Verificar estado
docker ps

# Verificación de Datos
**Verificar PostgreSQL source**

docker exec -it pg_source psql -U srcuser -d ventas_pg -c "SELECT * FROM orders_pg;"

**Verificar MySQL source**

docker exec -it mysql_source mysql -u root -prootpass -e "USE ventas_mysql; SELECT * FROM orders_mysql;"

# 🔧 Configuración del Federador
**Conexión al Federador**

docker exec -it pg_federator psql -U feduser -d globaldb

**Configuración FDW**

-- Habilitar FDW

CREATE EXTENSION IF NOT EXISTS postgres_fdw;


-- Configurar servidor remoto PostgreSQL

CREATE SERVER pg_remote_srv
FOREIGN DATA WRAPPER postgres_fdw
OPTIONS (host 'pg_source', dbname 'ventas_pg', port '5432');

CREATE USER MAPPING FOR feduser
SERVER pg_remote_srv
OPTIONS (user 'srcuser', password 'srcpass');

-- Importar esquema

IMPORT FOREIGN SCHEMA public
LIMIT TO (orders_pg)
FROM SERVER pg_remote_srv INTO public;

# 📊 Consultas Federadas

**Ejemplos de Consultas**

-- Top ventas por canal
SELECT channel, ROUND(SUM(amount),2) AS total_amount, COUNT(*) AS n_orders
FROM global_orders
GROUP BY channel
ORDER BY total_amount DESC;


-- Ventas por fecha con filtro

SELECT order_date, SUM(amount) AS total
FROM global_orders
WHERE order_date BETWEEN DATE '2025-09-01' AND DATE '2025-09-05'
GROUP BY order_date
ORDER BY order_date;


-- Análisis de performance

EXPLAIN (VERBOSE, ANALYZE)
SELECT * FROM global_orders WHERE order_date = '2025-09-01';

# 🔐 Seguridad y Gobierno
**Checklist Implementado**

Autenticación por servidor remoto
Mapeos de usuario por fuente
Aislamiento de red entre contenedores
Contraseñas seguras por entorno


**Credenciales**

Federador: feduser/fedpass
PG Source: srcuser/srcpass
MySQL Source: root/rootpass

# 📁 Estructura del Proyecto
```
sbdf-lab/
│
├── arquitectura/
│   └── arquitectura-sbdf.png
│
├── init/
│   ├── federator/
│   │   └── 01_enable_fdw.sql
│   │
│   ├── pg/
│   │   ├── 01_schema.sql
│   │   ├── 02_load.sql
│   │   └── orders_pg.csv
│   │
│   └── mysql/
│       ├── 01_schema.sql
│       ├── 02_load.sql
│       └── orders_mysql.csv
│
├── docker-compose.yml
└── README.md
```

# 🧪 Pruebas y Validación
**Correctitud**

-- Verificar recuentos por origen
SELECT source_system, COUNT(*) FROM global_orders GROUP BY source_system;


**Rendimiento**

Índices en columnas de filtro (order_date)
Pushdown de predicados verificados con EXPLAIN
Latencia por origen monitoreada

# 🛠️ Solución de Problemas
**Problemas Comunes**
1. MySQL no carga datos: Usar INSERT manual en lugar de LOAD DATA
2. Conexión FDW falla: Verificar nombres de contenedores en red Docker
3. Puertos en uso: Cambiar puertos en docker-compose.yml

**Comandos Útiles**

--Ver logs de contenedores

docker logs mysql_source

docker logs pg_source


--Reiniciar contenedores

docker-compose restart

--Detener y eliminar todo

docker-compose down

# 📈 Resultados y Conclusiones
**Limitaciones Identificadas**

Heterogeneidad de tipos entre PostgreSQL y MySQL
Dificultad con mysql_fdw (usamos solo postgres_fdw en esta implementación)
Complejidad en manejo de transacciones distribuidas

**Mejoras Futuras**

Implementar mysql_fdw para federación completa
Agregar tercera fuente (SQLite o MongoDB)
Implementar vistas materializadas
Configurar monitorización y métricas

# 👥 Contribución
1. Fork del proyecto
2. Crear rama feature (git checkout -b feature/AmazingFeature)
3. Commit cambios (git commit -m 'Add AmazingFeature')
3. Push a la rama (git push origin feature/AmazingFeature)
4. Abrir Pull Request

# 📄 Licencia
Distribuido bajo la Licencia MIT. Ver LICENSE para más información.

# 🆘 Soporte
Para soporte o consultas, abrir un issue en el repositorio del proyecto.
