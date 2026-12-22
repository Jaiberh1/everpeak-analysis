# Telecom_analysis
# 📊 Análisis de Comportamiento de Clientes — ConnectaTel

Análisis exploratorio y de segmentación de clientes de **ConnectaTel**, una empresa de telecomunicaciones de Latinoamérica, con datos registrados **hasta 2024**. El proyecto integra tres fuentes de información (planes, usuarios y uso real de servicios), aplica un pipeline de limpieza y construye un perfil estadístico por cliente para identificar patrones de consumo, comportamientos atípicos y oportunidades de retención.

---

## 🎯 Objetivos

- Explorar y validar la calidad de los tres datasets.
- Limpiar valores nulos, sentinels y fechas fuera de rango.
- Construir un **perfil de uso por usuario** (mensajes, llamadas, minutos).
- Analizar distribuciones y outliers segmentados por tipo de plan (`smart` / `ultra`).
- Generar **insights accionables** para estrategias de retención y mejora de planes.

---

## 📁 Datasets

| Archivo | Descripción | Filas | Columnas |
|---|---|---|---|
| `plans.csv` | Catálogo de planes: precio mensual, mensajes/minutos/GB incluidos y costos por extra | 2 | 8 |
| `users.csv` | Clientes: edad, ciudad, fecha de registro, plan contratado y fecha de churn | 500 | 8 |
| `usage.csv` | Detalle de uso real: llamadas y mensajes con duración/longitud y fecha | 40,000 | 6 |

### Esquema principal

**`plans`**: `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute`

**`users`**: `user_id`, `age`, `churn_date`, `city`, `first_name`, `last_name`, `reg_date`, `tariff`

**`usage`**: `id`, `user_id`, `type` (`call` | `text`), `date`, `duration` (min, solo `call`), `length` (caracteres, solo `text`)

---

## 🧹 Pipeline de limpieza

| Problema detectado | Acción aplicada |
|---|---|
| `churn_date` con ~92.4% de nulos | Se descarta para el análisis (se conserva solo como referencia) |
| `age` con sentinel `-999` | Reemplazado por la **mediana** de `age` (46) |
| `city` con sentinel `"?"` | Reemplazado por `pd.NA` |
| `reg_date` (2018) y `date` (2024) como `object` | Convertidas a `datetime64[ns]` con `pd.to_datetime` |
| Fechas `reg_date` posteriores a 2024 | Marcadas como `NaT` |
| `duration` ~55% nulos / `length` ~44.7% nulos | Se verifica que son **MAR** (dependen de `type`): `duration` es nula cuando `type == "text"` y `length` es nula cuando `type == "call"`. Se dejan como nulos y se justifica. |
| Inconsistencia de IDs entre `usage` y `users` | Los `user_id` de `usage` (10000–13999) no coinciden con `users` (1000–1499). Se deriva `user_id_real = (user_id - 10000) % 500 + 1000` para poder hacer el merge. |
| `date` con 50 nulos (~1.25%) | Se documenta; se recomienda imputar o dejar como nulos (impacto bajo) |

---

## ⚙️ Funciones y transformaciones principales

El notebook está estructurado en **5 pasos secuenciales**:

1. **Carga y exploración** — `pd.read_csv`, `head()`, `shape`, `info()`.
2. **Identificación de problemas** — nulos, sentinels, tipos, rango de fechas.
3. **Limpieza básica** — sentinels, fechas imposibles, verificación MAR.
4. **Summary statistics por usuario** — agregación de `usage` por `user_id_real`:
   - `cant_mensajes` → suma de `is_text`
   - `cant_llamadas` → suma de `is_call`
   - `cant_minutos_llamada` → suma de `duration`
   - `length` → suma de caracteres de mensajes
   - Merge con `users` → `user_profile` (500 filas × 13 columnas)
5. **Visualizaciones y outliers** — histogramas por variable con `hue='tariff'`.

### Métricas agregadas en `user_profile`

| Columna | Media | Mediana | Mín | Máx |
|---|---|---|---|---|
| `age` | 46.6 | 46 | 18 | 75 |
| `cant_mensajes` | 44.2 | 44 | 21 | 71 |
| `cant_llamadas` | 35.8 | 35 | 19 | 56 |
| `cant_minutos_llamada` | 186.5 | 180.3 | 79.4 | 453.5 |
| `length` (total chars) | 2304.4 | 2257.5 | 1258 | 5704 |

### Distribución de planes

| Plan | % clientes |
|---|---|
| `smart` | 70.2% |
| `ultra` | 29.8% |

---

## 📈 Visualizaciones

> ⚠️ La sección de visualizaciones está incompleta en el notebook (los gráficos no se renderizaron completos). Placeholder para completar:

- Histograma de `age` segmentado por `tariff`
- Histograma de `cant_mensajes` por `tariff`
- Histograma de `cant_llamadas` por `tariff`
- Histograma de `cant_minutos_llamada` por `tariff`

**Insights esperados** (a completar tras revisar los gráficos):
- Forma de cada distribución (simétrica / sesgada).
- Diferencias entre `smart` y `ultra`.
- Posibles outliers (ej. `cant_minutos_llamada` máx 453.5 vs mediana 180.3 → cola derecha).


```bash
pip install pandas numpy seaborn matplotlib jupyter
