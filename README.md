# PIB por Regiones de Chile 2026 · Análisis Económico Territorial

Proyecto de portafolio de **Análisis de Datos y Visualización Editorial** que examina el desempeño económico de las **16 regiones de Chile** y los **10 principales sectores productivos** durante 2026, utilizando fuentes oficiales abiertas del **Banco Central de Chile (SI3)**, **INE** y **Datos.gob.cl**.

---

## El por qué y el cómo de esta investigación

### 1. ¿Por qué hice este proyecto?
El dato del PIB nacional suele presentarse como un solo número (`-1,1%` en el 3T 2026), lo que oculta realidades territoriales completamente opuestas. Aunque muchas grandes empresas tienen su domicilio fiscal en Santiago, **el PIB regional mide dónde se genera realmente el valor económico**. Este proyecto busca visibilizar esa brecha para apoyar mejores decisiones de inversión, descentralización y políticas públicas.

### 2. ¿Qué pregunta central responde?
> **¿Por qué cayó el PIB nacional de Chile (-1,1%) en el 3T 2026 si 9 de sus 16 regiones siguieron creciendo?**

### 3. ¿Cómo pasó? (El hallazgo principal)
- **Efecto peso económico:** Solo 4 regiones (RM `42,3%`, Antofagasta `11,4%`, Valparaíso `8,1%` y Biobío `6,8%`) concentran el **68,6% del PIB de Chile**.
- **Contracción minera en el Norte:** La caída en la producción de cobre arrastró a **Antofagasta (-12,0%)** y **Atacama (-10,0%)**, compensando con creces la expansión de 9 regiones.
- **Amortiguadores no mineros:** **Maule (+7,6%)** y **Biobío (+5,0%)** lideraron el crecimiento gracias a la generación hidroeléctrica, la agroindustria y la celulosa, mientras que **Servicios Personales** sostuvo a la Región Metropolitana (**+0,7%**).

### 4. ¿Cómo lo hice? (Proceso y registro de cambios)
1. **Recopilación de datos oficiales:** Extracción de las series de *Cuentas Nacionales Regionales 3T 2026* (publicadas el 23 de diciembre de 2026) desde [si3.bcentral.cl](https://si3.bcentral.cl), complementadas con referencias territoriales de [ine.cl](https://www.ine.cl) y [datos.gob.cl](https://www.datos.gob.cl).
2. **Limpieza y normalización (`data/pib_regional_chile_3T2026.csv`):**
   - Estandarización de nombres de las 16 regiones y asignación de códigos territoriales (`AP` a `MG`) y Macrozonas.
   - Conversión de formatos numéricos y verificación de **0 valores nulos**.
   - Etiquetado de **6 Regiones Clave** combinando dos criterios: *Volumen PIB* (RM, Antofagasta, Valparaíso, Biobío) y *PIB per cápita / Desarrollo Regional IDERE* (Atacama, Magallanes).
3. **Diseño centrado en el usuario (*Design Thinking*):**
   - Estructura narrativa paso a paso (de la pregunta a las recomendaciones) para que perfiles técnicos y no técnicos comprendan los datos sin fricción.
   - Mapa coroplético dividido en 2 columnas (*Norte–Centro* y *Sur–Austral*) adaptado a la geografía alargada de Chile, con selector de capa (*Variación 3T 26* vs. *Peso PIB*).

---

## Habilidades demostradas (Alineado a roles de Data Analytics)

| Área | Aplicación en este proyecto |
| :--- | :--- |
| **Limpieza y Preparación** | Normalización de nombres, códigos regionales, tipos de datos y validación sin nulos (`data/pib_regional_chile_3T2026.csv`). |
| **Visualización de Datos** | Mapa coroplético interactivo (escala divergente y secuencial), gráfico de trayectoria temporal y barras sincronizadas. |
| **Cuadros de Mando Web** | Diseño editorial aplicando *design thinking*, jerarquía visual clara y componentes interactivos en tiempo real. |
| **Informes y Documentación** | Registro metodológico reproducible, fuentes verificables y conclusiones accionables orientadas a negocio. |
| **Desarrollo Web** | Implementación interactiva en **React 18 + HTML5 + CSS3** lista para despliegue inmediato en GitHub Pages. |

---

## Fuentes oficiales

| Fuente | Contenido | Enlace |
| :--- | :--- | :--- |
| **Banco Central de Chile** | PIB Regional 3T 2026, actividades económicas, IPC y tasas | https://si3.bcentral.cl |
| **INE Chile** | Desempleo, población e ingresos regionales | https://www.ine.cl |
| **Datos.gob.cl** | Catálogos públicos y códigos territoriales | https://www.datos.gob.cl |

---

## Cómo publicar en GitHub Pages
1. Sube esta carpeta (`index.html`, `styles.css`, `README.md` y `data/`) a tu repositorio en GitHub.
2. Ve a **Settings → Pages → Branch: `main` / `(root)` → Save**.
3. En menos de 1 minuto tendrás el dashboard publicado en vivo para compartir en tu CV y LinkedIn.
