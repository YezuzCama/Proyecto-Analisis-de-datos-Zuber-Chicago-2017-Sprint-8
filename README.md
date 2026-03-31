### **Descripción del proyecto**

Estás trabajando como analista para Zuber, una nueva empresa de viajes compartidos que se está lanzando en Chicago. Tu tarea es encontrar patrones en la información disponible. Quieres comprender las preferencias de los pasajeros y el impacto de los factores externos en los viajes.

Al trabajar con una base de datos, analizarás los datos de los competidores y probarás una hipótesis sobre el impacto del clima en la frecuencia de los viajes.

### **Descripción de los datos**

Una base de datos con información sobre viajes en taxi en Chicago:

tabla `neighborhoods`: datos sobre los barrios de la ciudad

- `name`: nombre del barrio
- `neighborhood_id`: código del barrio

tabla `cabs`: datos sobre los taxis

- `cab_id`: código del vehículo
- `vehicle_id`: ID técnico del vehículo
- `company_name`: la empresa propietaria del vehículo

tabla `trips`: datos sobre los viajes

- `trip_id`: código del viaje
- `cab_id`: código del vehículo que opera el viaje
- `start_ts`: fecha y hora del inicio del viaje (tiempo redondeado a la hora)
- `end_ts`: fecha y hora de finalización del viaje (tiempo redondeado a la hora)
- `duration_seconds`: duración del viaje en segundos
- `distance_miles`: distancia del viaje en millas
- `pickup_location_id`: código del barrio de recogida
- `dropoff_location_id`: código del barrio de finalización

tabla `weather_records`: datos sobre el clima

- `record_id`: código del registro meteorológico
- `ts`: fecha y hora del registro (tiempo redondeado a la hora)
- `temperature`: temperatura cuando se tomó el registro
- `description`: breve descripción de las condiciones meteorológicas, por ejemplo, "lluvia ligera" o "nubes dispersas"

### **Esquema de la tabla**

![image](https://practicum-content.s3.us-west-1.amazonaws.com/resources/moved_Untitled_1_1585510727.png)

Nota: no existe una conexión directa entre las tablas `trips` y `weather_records` en la base de datos. Pero aún puedes usar JOIN y vincularlas usando la hora en la que comenzó el viaje (`trips.start_ts`) y la hora en la que se tomó el registro meteorológico (`weather_records.ts`).

### **Instrucciones para completar el proyecto**

**Paso 1. Escribe un código para analizar los datos sobre el clima en Chicago en noviembre de 2017 desde el sitio web:**

[**https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html**](https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html)

**Paso 2. Análisis exploratorio de datos**

1. Encuentra el número de viajes en taxi para cada empresa de taxis del 15 al 16 de noviembre de 2017. Nombra el campo resultante `trips_amount` y muéstralo junto con el campo `company_name`*.* Ordena los resultados por el campo `trips_amount` en orden descendente.
2. Encuentra la cantidad de viajes para cada empresa de taxis cuyo nombre contenga las palabras "Yellow" o "Blue" del 1 al 7 de noviembre de 2017. Nombra la variable resultante `trips_amount`*.* Agrupa los resultados por el campo **`company_name`**.
3. En noviembre de 2017 las empresas de taxis más populares fueron Flash Cab y Taxi Affiliation Services. Encuentra el número de viajes de estas dos empresas y asigna a la variable resultante el nombre `trips_amount`. Junta los viajes de todas las demás empresas en el grupo "Other". Agrupa los datos por nombres de empresas de taxis. Nombra el campo con nombres de empresas de taxis `company`. Ordena el resultado en orden descendente por `trips_amount`.

**Paso 3. Prueba la hipótesis de que la duración de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia los sábados lluviosos.**

1. Recupera los identificadores de los barrios de O'Hare y Loop de la tabla `neighborhoods`.
2. Para cada hora recupera los registros de condiciones meteorológicas de la tabla `weather_records`. Usando el operador CASE, divide todas las horas en dos grupos: "Bad" si el campo `description` contiene las palabras "rain" o "storm" y "Good" para los demás. Nombra el campo resultante `weather_conditions`. La tabla final debe incluir dos campos: fecha y hora (*ts*) y `weather_conditions`.
3. Recupera de la tabla `trips` todos los viajes que comenzaron en el Loop (`neighborhood_id`: 50) y finalizaron en O'Hare (`neighborhood_id`: 63) un sábado. Obtén las condiciones climáticas para cada viaje. Utiliza el método que aplicaste en la tarea anterior. Recupera también la duración de cada viaje.
Ignora los viajes para los que no hay datos disponibles sobre las condiciones climáticas.

**Paso 4. Análisis exploratorio de datos (Python)**

Además de los datos que recuperaste en las tareas anteriores te han dado un segundo archivo. Ahora tienes estos dos CSV:

`project_sql_result_01.csv`. Contiene los siguientes datos:

- `company_name`: nombre de la empresa de taxis
- `trips_amount`: el número de viajes de cada compañía de taxis el 15 y 16 de noviembre de 2017.

`project_sql_result_04.csv`. Contiene los siguientes datos:

- `dropoff_location_name`: barrios de Chicago donde finalizaron los viajes
- `average_trips`: el promedio de viajes que terminaron en cada barrio en noviembre de 2017.

Para estos dos datasets ahora necesitas:

- importar los archivos
- estudiar los datos que contienen
- asegurarte de que los tipos de datos sean correctos
- identificar los 10 principales barrios en términos de finalización
- hacer gráficos: empresas de taxis y número de viajes, los 10 barrios principales por número de finalizaciones
- sacar conclusiones basadas en cada gráfico y explicar los resultados

**Paso 5. Prueba de hipótesis (Python)**

`project_sql_result_07.csv`: el resultado de la última consulta. Contiene datos sobre viajes desde el Loop hasta el Aeropuerto Internacional O'Hare. Recuerda, estos son los valores de campo de la tabla:

- `start_ts`: fecha y hora de recogida
- `weather_conditions`: condiciones climáticas en el momento en el que comenzó el viaje
- `duration_seconds`: duración del viaje en segundos

Prueba la hipótesis:
"La duración promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia los sábados lluviosos".

Establece el valor del nivel de significación (alfa) por tu cuenta.

Explica:

- cómo planteaste las hipótesis nula y alternativa
- qué criterio usaste para probar las hipótesis y por qué

# **¿Cómo será evaluado mi proyecto?**

Estos son los criterios de evaluación del proyecto. Léelos atentamente antes de empezar a trabajar.

Esto es lo que buscará el revisor del proyecto al evaluar tu proyecto:

- cómo recuperas los datos del sitio web
- cómo creas slices de datos
- cómo agrupas los datos
- si utilizas los métodos correctos para unir tablas
- cómo formulas las hipótesis
- qué criterios utilizas para probar las hipótesis y por qué
- a qué conclusiones llegas
- si dejas comentarios en cada paso

Las hojas informativas y resúmenes de las lecciones anteriores tienen todo lo que necesitas para completar el proyecto.

¡Buena suerte!

# Parte 1

Escribe un código para analizar los datos sobre el clima en Chicago en noviembre de 2017 desde el sitio web:

[[**https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html**](https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html))

El nombre del DataFrame debe ser `weather_records` y tienes que especificarlo cuando buscas: `attrs={"id": "weather_records"}` . Imprime el DataFrame completo.

```sql
import requests
from bs4 import BeautifulSoup
import pandas as pd
URL='https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html'
req = requests.get(URL)
soup = BeautifulSoup(req.text, 'lxml')
table = soup.find('table', attrs={"id": "weather_records"})
heading_table=[]
for row in table.find_all('th'):
    heading_table.append(row.text)   
content=[]
for row in table.find_all('tr'):
    if not row.find_all('th'):
        content.append([element.text for element in row.find_all('td')])
weather_records = pd.DataFrame(content, columns = heading_table)
print(weather_records)
```

```
 Date and time Temperature       Description
0    2017-11-01 00:00:00     276.150     broken clouds
1    2017-11-01 01:00:00     275.700  scattered clouds
2    2017-11-01 02:00:00     275.610   overcast clouds
3    2017-11-01 03:00:00     275.350     broken clouds
4    2017-11-01 04:00:00     275.240     broken clouds
5    2017-11-01 05:00:00     275.050   overcast clouds
6    2017-11-01 06:00:00     275.140   overcast clouds
7    2017-11-01 07:00:00     275.230   overcast clouds
8    2017-11-01 08:00:00     275.230   overcast clouds
9    2017-11-01 09:00:00     275.320   overcast clouds
10   2017-11-01 10:00:00     275.230   overcast clouds
11   2017-11-01 11:00:00     275.510   overcast clouds
12   2017-11-01 12:00:00     275.690   overcast clouds
13   2017-11-01 13:00:00     275.790   overcast clouds
14   2017-11-01 14:00:00     275.850     broken clouds
15   2017-11-01 15:00:00     276.600     broken clouds
16   2017-11-01 16:00:00     277.540      sky is clear
17   2017-11-01 17:00:00     278.320   overcast clouds
18   2017-11-01 18:00:00     279.350   overcast clouds
19   2017-11-01 19:00:00     279.520   overcast clouds
20   2017-11-01 20:00:00     279.700   overcast clouds
21   2017-11-01 21:00:00     279.340              mist
22   2017-11-01 22:00:00     278.930              mist
23   2017-11-01 23:00:00     278.510              mist
24   2017-11-02 00:00:00     278.320              mist
25   2017-11-02 01:00:00     278.420              mist
26   2017-11-02 02:00:00     278.850           drizzle
27   2017-11-02 03:00:00     279.060        light rain
28   2017-11-02 04:00:00     279.550        light rain
29   2017-11-02 05:00:00     279.750        light rain
..                   ...         ...               ...
667  2017-11-28 19:00:00     289.050   overcast clouds
668  2017-11-28 20:00:00     289.320   overcast clouds
669  2017-11-28 21:00:00     289.540     broken clouds
670  2017-11-28 22:00:00     288.950   overcast clouds
671  2017-11-28 23:00:00     289.390   overcast clouds
672  2017-11-29 00:00:00     287.040   overcast clouds
673  2017-11-29 01:00:00     285.950        light rain
674  2017-11-29 02:00:00     284.510     broken clouds
675  2017-11-29 03:00:00     282.960      sky is clear
676  2017-11-29 04:00:00     282.040  scattered clouds
677  2017-11-29 05:00:00     281.260      sky is clear
678  2017-11-29 06:00:00     280.060      sky is clear
679  2017-11-29 07:00:00     279.440      sky is clear
680  2017-11-29 08:00:00     277.690      sky is clear
681  2017-11-29 09:00:00     277.160      sky is clear
682  2017-11-29 10:00:00     275.970      sky is clear
683  2017-11-29 11:00:00     273.970      sky is clear
684  2017-11-29 12:00:00     274.080      sky is clear
685  2017-11-29 13:00:00     273.780      sky is clear
686  2017-11-29 14:00:00     273.260      sky is clear
687  2017-11-29 15:00:00     275.210      sky is clear
688  2017-11-29 16:00:00     278.030      sky is clear
689  2017-11-29 17:00:00     279.580      sky is clear
690  2017-11-29 18:00:00     280.310        few clouds
691  2017-11-29 19:00:00     281.050        few clouds
692  2017-11-29 20:00:00     281.340        few clouds
693  2017-11-29 21:00:00     281.690      sky is clear
694  2017-11-29 22:00:00     281.070        few clouds
695  2017-11-29 23:00:00     280.060      sky is clear
696  2017-11-30 00:00:00     278.460      sky is clear

[697 rows x 3 columns]
```

1.

Imprime el campo *company_name*. Encuentra la cantidad de viajes en taxi para cada compañía de taxis para el 15 y 16 de noviembre de 2017, asigna al campo resultante el nombre *trips_amount* e imprímelo también. Ordena los resultados por el campo *trips_amount* en orden descendente.

```sql
SELECT 
    cabs.company_name AS company_name,
    COUNT(trips.trip_id) AS trips_amount
FROM 
    trips 
    INNER JOIN cabs ON cabs.cab_id = trips.cab_id
WHERE
    CAST(trips.start_ts AS date) BETWEEN '2017-11-15' AND '2017-11-16' 
GROUP BY
    cabs.company_name
ORDER BY 
    COUNT(trips.trip_id) DESC;
```

2.

Encuentra la cantidad de viajes para cada empresa de taxis cuyo nombre contenga las palabras "Yellow" o "Blue" del 1 al 7 de noviembre de 2017. Nombra la variable resultante *trips_amount.* Agrupa los resultados por el campo *company_name*.

```sql
SELECT 
    cabs.company_name AS company_name,
    COUNT(trips.trip_id) AS trips_amount
FROM 
    trips 
    INNER JOIN cabs ON cabs.cab_id = trips.cab_id
WHERE
    cabs.company_name LIKE '%Yellow%'
    AND CAST(trips.start_ts AS date) BETWEEN '2017-11-01' AND '2017-11-07' 
GROUP BY
    cabs.company_name
UNION 
   SELECT 
    cabs.company_name AS company_name,
    COUNT(trips.trip_id) AS trips_amount
FROM 
    trips 
    INNER JOIN cabs ON cabs.cab_id = trips.cab_id
WHERE
    cabs.company_name LIKE '%Blue%'
    AND CAST(trips.start_ts AS date) BETWEEN '2017-11-01' AND '2017-11-07' 
GROUP BY
    cabs.company_name 
    ;
```

3.

Del 1 al 7 de noviembre de 2017, las empresas de taxis más populares fueron Flash Cab y Taxi Affiliation Services. Encuentra el número de viajes de estas dos empresas y asigna a la variable resultante el nombre *trips_amount.* Junta los viajes de todas las demás empresas en el grupo "Other". Agrupa los datos por nombres de empresas de taxis. Asigna el nombre *company* al campo con nombres de empresas de taxis. Ordena el resultado en orden descendente por *trips_amount*.

```sql
SELECT  
    CASE
        WHEN cabs.company_name LIKE '%Flash Cab%' THEN 'Flash Cab'
        WHEN cabs.company_name LIKE '%Taxi Affiliation Services%' THEN 'Taxi Affiliation Services'
        ELSE 'Other'
    END AS company,
    COUNT(trips.trip_id) AS trips_amount
FROM 
    trips 
    INNER JOIN cabs ON cabs.cab_id = trips.cab_id
WHERE
    CAST(trips.start_ts AS date) BETWEEN '2017-11-01' AND '2017-11-07' 
GROUP BY 
     CASE
        WHEN cabs.company_name LIKE '%Flash Cab%' THEN 'Flash Cab'
        WHEN cabs.company_name LIKE '%Taxi Affiliation Services%' THEN 'Taxi Affiliation Services'
        ELSE 'Other'
    END
ORDER BY
trips_amount DESC;
```

```sql
SELECT
    cabs.company_name AS company,
    COUNT(trips.trip_id) AS trips_amount
FROM
    trips
INNER JOIN
    cabs ON cabs.cab_id = trips.cab_id
WHERE
    (cabs.company_name LIKE '%Taxi Affiliation Services%' OR cabs.company_name LIKE '%Flash Cab%')
    AND CAST(trips.start_ts AS date) BETWEEN '2017-11-01' AND '2017-11-07'
GROUP BY
    cabs.company_name
ORDER BY
    trips_amount DESC;
    
    """
	    ETSE CODIGO PUEDE SER USADO PARA LA BUSQUEDA EN ESPECIFICO DE DATOS DENTRO DE COLUMNA 
	    
			    """
```

Estás trabajando como analista para Zuber, una nueva empresa de viajes compartidos que se está lanzando en Chicago. Tu tarea es encontrar patrones en la información disponible. Quieres comprender las preferencias de los pasajeros y el impacto de los factores externos en los viajes.

Estudiarás una base de datos, analizarás los datos de los competidores y probarás una hipótesis sobre el impacto del clima en la frecuencia de los viajes.

### **Descripción de los datos**

Una base de datos con información sobre viajes en taxi en Chicago:

tabla `neighborhoods`: datos sobre los barrios de la ciudad

- *name:* nombre del barrio
- *neighborhood_id*: código del barrio

tabla `cabs`: datos sobre los taxis

- *cab_id:* código del vehículo
- *vehicle_id:* ID técnico del vehículo
- *company_name*: la empresa propietaria del vehículo

tabla `trips`: datos sobre los viajes

- *trip_id:* código del viaje
- *cab_id:* código del vehículo que opera el viaje
- *start_ts:* fecha y hora del inicio del viaje (tiempo redondeado a la hora)
- *end_ts:* fecha y hora de finalización del viaje (tiempo redondeado a la hora)
- *duration_seconds:* duración del viaje en segundos
- *distance_miles:* distancia del viaje en millas
- *pickup_location_id:* código del barrio de recogida
- *dropoff_location_id:* código del barrio de finalización

tabla `weather_records`: datos sobre el clima

- *record_id:* código del registro meteorológico
- *ts:* fecha y hora del registro (tiempo redondeado a la hora)
- *temperature:* temperatura cuando se tomó el registro
- *description:* breve descripción de las condiciones meteorológicas, por ejemplo, "lluvia ligera" o "nubes dispersas"

### **Esquema de la tabla**

![image](https://practicum-content.s3.us-west-1.amazonaws.com/resources/moved_Untitled_1_1585510727.png)

Nota: no existe una conexión directa entre las tablas *trips* y *weather_records* en la base de datos. Pero aún puedes usar JOIN y vincularlos usando la hora en la que comenzó el viaje (*trips.start_ts*) y la hora en la que se tomó el registro meteorológico (*weather_records.ts*).

Ya has completado la primera parte del proyecto: escribiste un código para analizar los datos meteorológicos de un sitio web. Ahora vas a hacer la segunda y tercera parte:

Ejercicios de 1 a 3: **Análisis exploratorio de datos**

Ejercicios de 4 a 6: **Prueba la hipótesis de que la duración de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia los sábados lluviosos**

4.

Recupera los identificadores de los barrios de O'Hare y Loop de la tabla *neighborhoods*.

```sql
SELECT 
    neighborhoods.neighborhood_id AS neighborhood_id,
    neighborhoods.name AS name
FROM 
    neighborhoods
WHERE 
    neighborhoods.name LIKE 'Loop' 
    OR neighborhoods.name LIKE '%Hare';
```

**Resultado**

| **neighborhood_id** | **name** |
| --- | --- |
| 50 | Loop |
| 63 | O'Hare |

5.

Para cada hora recupera los registros de condiciones meteorológicas de la tabla *weather_records*. Usando el operador CASE, divide todas las horas en dos grupos: `Bad` si el campo *description* contiene las palabras `rain` o `storm`, y `Good` para los demás. Nombra el campo resultante *weather_conditions*. La tabla final debe incluir dos campos: fecha y hora (*ts*) y *weather_conditions*.

```sql
SELECT 
    ts AS ts,
    CASE 
        WHEN description LIKE '%rain%' THEN 'Bad'
        WHEN description LIKE '%storm%' THEN 'Bad'
    ELSE 'Good' 
    END AS weather_conditions
FROM 
    weather_records
;
```

**Resultado**

| **ts** | **weather_conditions** |
| --- | --- |
| 2017-11-01 00:00:00 | Good |
| 2017-11-01 01:00:00 | Good |

6.

Recupera de la tabla de *trips* todos los viajes que comenzaron en el Loop (*pickup_location_id:* 50) el sábado y terminaron en O'Hare (*dropoff_location_id*: 63). Obtén las condiciones climáticas para cada viaje. Utiliza el método que aplicaste en la tarea anterior. Recupera también la duración de cada viaje. Ignora los viajes para los que no hay datos disponibles sobre las condiciones climáticas.

Las columnas de la tabla deben estar en el siguiente orden:

- *start_ts*
- *weather_conditions*
- *duration_seconds*

Ordena por *trip_id.*

```sql
SELECT 
    trips.start_ts AS start_ts,
    CASE 
        WHEN weather_records.description LIKE '%rain%' THEN 'Bad'
        WHEN weather_records.description LIKE '%storm%' THEN 'Bad'
    ELSE 'Good' 
    END AS weather_conditions,
    trips.duration_seconds AS duration_seconds
FROM 
    trips
    INNER JOIN 
    weather_records ON trips.start_ts = weather_records.ts
WHERE 
    EXTRACT (DOW from trips.start_ts) = 6
    AND trips.pickup_location_id = 50
    AND trips.dropoff_location_id = 63
    AND weather_records.description IS NOT NULL
ORDER BY 
    trip_id;
```

**Resultado**

| **start_ts** | **weather_conditions** | **duration_seconds** |
| --- | --- | --- |
| 2017-11-25 12:00:00 | Good | 1380 |
| 2017-11-25 16:00:00 | Good | 2410 |

# **Sprint 8 - Proyecto**

**Análisis exploratorio de datos (Python)**

Además de los datos que recuperaste en las tareas anteriores te han dado un segundo archivo. Ahora tienes estos dos CSV:

[**/datasets/project_sql_result_01.csv**](https://practicum-content.s3.us-west-1.amazonaws.com/learning-materials/data-analyst-eng/moved_project_sql_result_01.csv). contiene los siguientes datos:

*company_name*: nombre de la empresa de taxis

*trips_amount*: el número de viajes de cada compañía de taxis el 15 y 16 de noviembre de 2017.

[**/datasets/project_sql_result_04.csv**](https://practicum-content.s3.us-west-1.amazonaws.com/learning-materials/data-analyst-eng/moved_project_sql_result_04.csv). contiene los siguientes datos:

*dropoff_location_name*: barrios de Chicago donde finalizaron los viajes

*average_trips*: el promedio de viajes que terminaron en cada barrio en noviembre de 2017.

Para estos dos datasets ahora necesitas

- importar los archivos
- estudiar los datos que contienen
- asegurarte de que los tipos de datos sean correctos
- identificar los 10 principales barrios en términos de finalización del recorrido
- hacer gráficos: empresas de taxis y número de viajes, los 10 barrios principales por número de finalizaciones
- sacar conclusiones basadas en cada gráfico y explicar los resultados

**Prueba de hipótesis (Python)**

[**/datasets/project_sql_result_07.csv**](https://practicum-content.s3.us-west-1.amazonaws.com/learning-materials/data-analyst-eng/moved_project_sql_result_07.csv) — el resultado de la última consulta. Contiene datos sobre viajes desde el Loop hasta el Aeropuerto Internacional O'Hare. Recuerda, estos son los valores de campo de la tabla:

- *start_ts*: fecha y hora de la recogida
- *weather_conditions*: condiciones climáticas en el momento en el que comenzó el viaje
- *duration_seconds*: duración del viaje en segundos

Prueba la hipótesis:

"La duración promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia los sábados lluviosos".
