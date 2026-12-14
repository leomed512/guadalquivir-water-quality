# Registro de decisiones

Registro cronológico de decisiones metodológicas y de organización. Cada entrada indica **estado**, **justificación** y **qué podría hacer que se revise**.

Estados: ✅ Tomada · 🟡 Provisional (depende de datos aún no consultados) · ⏳ Pendiente

---

## Decisiones tomadas

### D-001 · Serie principal Sentinel-2: L2A de 2017/2019 a 2026
- **Estado:** ✅ Tomada (año de inicio exacto 🟡, se fija en la auditoría de observaciones).
- **Fecha:** 2026-12-14
- **Decisión:** usar `COPERNICUS/S2_SR_HARMONIZED` (Level-2A, reflectancia de superficie) como serie principal, desde 2017 o 2019 hasta 2026.
- **Justificación:** producto con corrección atmosférica homogénea (Sen2Cor) disponible directamente en Earth Engine; la versión *harmonized* corrige el desplazamiento de +1000 del baseline 04.00 (2022), lo que hace comparables las fechas de toda la serie.
- **Pendiente dentro de la decisión:** confirmar en la auditoría desde cuándo hay cobertura L2A continua y homogénea sobre los teselas que cubren el Guadalquivir (2017 frente a 2019).
- **Revisar si:** la auditoría muestra huecos o heterogeneidad de procesamiento en los primeros años.

### D-002 · Extensión opcional Sentinel-2 2015–2017 (L1C)
- **Estado:** 🟡 Provisional — se evalúa en la auditoría.
- **Decisión:** el periodo 2015–2017 solo existe de forma consistente como L1C (TOA). Se considera una **extensión opcional**, no parte de la serie principal.
- **Justificación:** mezclar TOA (L1C) con superficie (L2A) en una misma serie introduce un sesgo atmosférico no despreciable sobre agua. Solo se incorporaría con corrección atmosférica propia y documentando la diferencia.

### D-003 · Serie térmica Landsat 8 (desde 2013) y Landsat 9 (desde finales de 2021)
- **Estado:** ✅ Tomada.
- **Decisión:** usar Collection 2 Level-2, banda `ST_B10`, de `LANDSAT/LC08/C02/T1_L2` (desde 2013) y `LANDSAT/LC09/C02/T1_L2` (desde finales de 2021).
- **Conversión:** `T(K) = ST_B10 × 0.00341802 + 149.0`; `T(°C) = T(K) − 273.15` — **verificar contra la documentación oficial USGS** antes del procesamiento definitivo.
- **Consideraciones:** máscaras `QA_PIXEL` y `QA_RADSAT`; resolución térmica nativa 100 m (remuestreada a 30 m); combinación L8+L9 aumenta la frecuencia de revisita a ~8 días desde 2022.

### D-004 · Repositorio: creado primero en GitHub y clonado en Ubuntu
- **Estado:** ✅ Tomada.
- **Decisión:** el repositorio `leomed512/guadalquivir-water-quality` se creó en GitHub y se clona en la carpeta local de Ubuntu. GitHub es la referencia principal de versiones.
- **Flujo:** local (Ubuntu) → GitHub → Colab (+ Earth Engine) → GitHub → `git pull` local. Exportaciones a Google Drive para QGIS.

### D-005 · Área de estudio ampliada a todo el recorrido (4 sectores preliminares)
- **Estado:** 🟡 Provisional.
- **Decisión:** evaluar curso alto (Jaén), curso medio (Córdoba), curso bajo (Sevilla) y estuario/desembocadura (Sanlúcar / Doñana). Límites definitivos pendientes de la Fase 0.
- **Justificación:** no limitar el estudio al estuario solo por su anchura, pero tampoco forzar sectores donde la resolución no permita resultados fiables.

### D-006 · Sin aprendizaje automático en la v1
- **Estado:** ✅ Tomada.
- **Decisión:** no usar Random Forest ni otros modelos de ML en la primera versión. Posible ampliación si hay suficientes datos de campo.

### D-007 · CRS de análisis EPSG:25830
- **Estado:** ✅ Tomada.
- **Decisión:** ETRS89 / UTM zona 30N para análisis métrico y cartografía; EPSG:4326 solo para intercambio.

---

## Decisiones pendientes

### P-001 · Corrección atmosférica: Sen2Cor (L2A de GEE) frente a ACOLITE
- **Estado:** ⏳ Pendiente.
- **Contexto:** Sen2Cor está diseñado principalmente para superficies terrestres; ACOLITE (algoritmo *dark spectrum fitting*) está orientado a aguas costeras y continentales y es el que usan varios estudios estuarinos.
- **Cómo resolverla:** revisar la metodología de la referencia de 2023; comparar en unas pocas fechas los espectros de agua de L2A (Sen2Cor) frente a ACOLITE en el estuario; evaluar el coste operativo (ACOLITE no está en GEE y requiere procesamiento local).

### P-002 · Ventana de coincidencia temporal (satélite–campo y Sentinel-2–Landsat)
- **Estado:** ⏳ Pendiente.
- **Contexto:** en el estuario, la marea modifica turbidez y temperatura en horas; una ventana de ±1 día puede no ser comparable.
- **Cómo resolverla:** definir la ventana según la disponibilidad real de mediciones (CHG/SAICA, Puertos del Estado) y documentar el desfase y el estado de marea de cada par.

### P-003 · Viabilidad térmica en tramos estrechos
- **Estado:** ⏳ Pendiente.
- **Contexto:** con 100 m de resolución térmica nativa, tramos de pocas decenas a ~150 m de anchura tendrán pocos o ningún píxel térmico puro.
- **Cómo resolverla:** medir anchura del cauce por sector; aplicar un *buffer* interior ≥ 100–150 m desde la orilla y contar píxeles térmicos "puros"; declarar no viable la temperatura en los sectores sin un mínimo de píxeles puros.

### P-004 · Verificación de la referencia de 2023 sobre el estuario
- **Estado:** ⏳ Pendiente.
- **Contexto:** *"Monitoring turbidity in a highly variable estuary using Sentinel 2-A/B for ecosystem management applications"* (Frontiers in Marine Science, 2023). Hay que confirmar autores, DOI, si el estudio corresponde efectivamente al Guadalquivir y qué algoritmo y datos de validación usa.
- **Cómo resolverla:** localizar el artículo en la web de la revista, registrar la cita completa en `references/` y resumir su metodología en `docs/literature_review.md`.

### P-005 · Alternativas al NDTI en aguas muy turbias
- **Estado:** ⏳ Pendiente.
- **Contexto:** en aguas con alta carga de sedimento, la reflectancia en el rojo tiende a saturarse y el NDTI pierde sensibilidad; los algoritmos estuarinos suelen pasar a bandas red edge o NIR (p. ej., B5, B6, B8/B8A) o a algoritmos de conmutación (*switching*) rojo/NIR.
- **Cómo resolverla:** revisar la literatura (incluida la referencia de 2023), documentar candidatos **sin incorporarlos automáticamente** y evaluar su comportamiento sobre el rango de reflectancias observado en la auditoría.

### P-006 · Año de inicio efectivo de la serie Sentinel-2 (2017 frente a 2019)
- **Estado:** ⏳ Pendiente (ver D-001). Se resuelve con la auditoría de observaciones.
