# Índice Compuesto para Optimización de Eventos Corporativos

## 📌Descripción del Proyecto

Este proyecto implementa un índice compuesto optimizado sobre la tabla eventos_corporativos, diseñado para acelerar consultas analíticas y de investigación cuantitativa que cruzan eventos relevantes (ganancias, dividendos, adquisiciones, problemas regulatorios, etc.) con precios e indicadores técnicos.

El foco no está solo en performance, sino en habilitar análisis avanzados basados en eventos (event-driven analysis) sin cuellos de botella en bases de datos de gran volumen.

## 🎯Objetivo

Optimizar consultas que:
- Analizan reacciones de mercado antes y después de eventos
- Filtran por ticker + fecha + tipo de evento

Se utilizan en estudios de:
- Impacto fundamental
- Volatilidad post-evento
- Front-running y eficiencia de mercado
- Riesgo de cola asociado a eventos

## 🧠Insight Técnico

La mayoría de los análisis event-driven repiten el mismo patrón:

WHERE ticker_id = ?
  AND fecha BETWEEN ? AND ?
  AND tipo_evento = ?


Sin un índice adecuado, estas consultas fuerzan table scans costosos, especialmente cuando la tabla de eventos crece históricamente.

Este índice está diseñado exactamente para ese patrón de acceso.

## 🧱Implementación

CREATE INDEX idx_eventos_tiempo
ON eventos_corporativos (ticker_id, fecha, tipo_evento);

## 📐Diseño del índice

Columna	Rol en el índice	Justificación
ticker_id	Clave primaria lógica	Alta selectividad, primer filtro
fecha	Orden temporal	Rangos de fechas y joins con precios
tipo_evento	Clasificación	Filtro semántico del evento

## 🚀Beneficios Clave

⚡ Reducción drástica del tiempo de consulta

📈 Escalabilidad para análisis históricos largos

## 🧩Ideal para:

- Estudios pre / post evento
- Backtesting basado en noticias
- Dashboards de riesgo y alertas

🧠 Facilita insights que dependen del timing exacto del evento

## 🔍Casos de Uso

Este índice es crítico para consultas como:
- Impacto de Ganancias vs Problemas Regulatorios
- Volatilidad post-evento por país o industria
- Detección de front-running institucional
- Análisis de eficiencia del mercado ante noticias

## 🛠️Requisitos

- Base de datos relacional compatible con índices compuestos (PostgreSQL, SQL Server, MySQL)
- Tabla eventos_corporativos con volumen medio/alto
- Uso frecuente de joins con precios_diarios e indicadores_tecnicos

## ⚠️Consideraciones

- Incrementa levemente el costo de escritura (INSERT/UPDATE), aceptable en sistemas analíticos
- Recomendado especialmente para entornos OLAP o híbridos
- Puede combinarse con índices adicionales si el volumen de eventos crece exponencialmente

## 📊Filosofía del Proyecto

“Los insights no fallan por falta de modelos, fallan por bases de datos lentas.”

Este proyecto trata la infraestructura como parte del alpha.

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.
