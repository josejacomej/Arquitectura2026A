### Actúa como un desarrollador experto en Python y Pandas.

Escribe un bloque de código de Python para mi archivo index.org que haga lo siguiente:
1. Lea el archivo CSV en "/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv".
2. Seleccione de forma aleatoria (con random_state=42) una muestra de 10 filas.
3. Filtre únicamente las columnas: 'dt', 'main_temp', 'main_humidity', 'wind_speed', 'weather_0_description' (asociando correctamente la columna de descripción de clima).
4. Imprima el resultado formateado como una tabla limpia de Org-mode usando un bucle que pinte los caracteres "|" y la línea de separación "|-+--...--+". El encabezado para 'weather_0_description' debe mostrarse como 'weather_description'.
5. Asegura que el bloque empiece con: #+begin_src python :results output table :exports both :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"

Devuélveme únicamente el bloque de código listo para copiar.


```org
#+begin_src python :results output table :exports both :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"
import pandas as pd

# Leer el archivo CSV
df = pd.read_csv("/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv")

# Seleccionar muestra aleatoria
df_sample = df.sample(n=10, random_state=42)

# Filtrar columnas y renombrar encabezado de descripción
cols = ['dt', 'main_temp', 'main_humidity', 'wind_speed', 'weather_0_description']
df_sample = df_sample[cols].copy()
df_sample = df_sample.rename(columns={'weather_0_description': 'weather_description'})

# Crear encabezado de tabla Org-mode
headers = list(df_sample.columns)
header_line = "| " + " | ".join(headers) + " |"
sep_line = "|-" + "-+-".join(["-" * len(h) for h in headers]) + "-|"

print(header_line)
print(sep_line)

# Imprimir filas formato Org-mode
for _, row in df_sample.iterrows():
    row_values = [str(row[h]) for h in headers]
    print("| " + " | ".join(row_values) + " |")
#+end_src
```

### Actúa como un desarrollador experto en Python y Matplotlib.

Escribe un bloque de código de Python para mi index.org que haga lo siguiente:
1. Lea el CSV en "/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv".
2. Convierta la columna 'dt' a formato datetime usando pandas.
3. Genere una gráfica de línea de "Temperatura vs Tiempo" usando matplotlib. Usa color rojo, añade marcadores circulares 'o' en los puntos, título, etiquetas en los ejes y cuadrícula (grid).
4. Guarde de forma segura la imagen generada en la ruta "./images/temperature.png", creando la carpeta "./images" si no existe.
5. Asegura que el bloque empiece con: #+begin_src python :results none :exports code :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"

Devuélveme únicamente el bloque de código listo para copiar.


```org
#+begin_src python :results none :exports code :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"
import pandas as pd
import matplotlib.pyplot as plt
import os

# Leer el archivo CSV
df = pd.read_csv("/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv")

# Convertir la columna 'dt' a datetime
df['dt'] = pd.to_datetime(df['dt'])

# Crear carpeta images si no existe
os.makedirs('./images', exist_ok=True)

# Graficar temperatura vs tiempo
plt.figure(figsize=(10,5))
plt.plot(df['dt'], df['main_temp'], color='red', marker='o')
plt.title('Temperatura vs Tiempo')
plt.xlabel('Tiempo')
plt.ylabel('Temperatura (°C)')
plt.grid(True)
plt.tight_layout()

# Guardar la imagen
plt.savefig('./images/temperature.png')
plt.close()
#+end_src
```

### Actúa como un desarrollador experto en Python y Matplotlib.

Escribe un bloque de código de Python para mi index.org que haga lo siguiente:
1. Lea el CSV en "/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv".
2. Convierta la columna 'dt' a formato datetime.
3. Genere una gráfica de línea de "Humedad vs Tiempo" usando matplotlib con color azul, marcadores cuadrados 's', título, etiquetas en los ejes y cuadrícula.
4. Guarde la imagen de forma segura en "./images/humidity.png".
5. Asegura que el bloque empiece con: #+begin_src python :results none :exports code :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"

Devuélveme únicamente el bloque de código listo para copiar.


```org
#+begin_src python :results none :exports code :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"
import pandas as pd
import matplotlib.pyplot as plt
import os

# Leer el archivo CSV
df = pd.read_csv("/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv")

# Convertir la columna 'dt' a formato datetime
df['dt'] = pd.to_datetime(df['dt'])

# Crear carpeta images si no existe
os.makedirs('./images', exist_ok=True)

# Graficar humedad vs tiempo
plt.figure(figsize=(10,5))
plt.plot(df['dt'], df['main_humidity'], color='blue', marker='s')
plt.title('Humedad vs Tiempo')
plt.xlabel('Tiempo')
plt.ylabel('Humedad (%)')
plt.grid(True)
plt.tight_layout()

# Guardar la imagen
plt.savefig('./images/humidity.png')
plt.close()
#+end_src
```

### Actúa como un analista de datos experto en Python y Pandas.

Escribe un bloque de código de Python para mi index.org que haga lo siguiente:
1. Lea el CSV en "/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv".
2. Calcule con pandas: la temperatura promedio, máxima y mínima de la columna 'main_temp', y el promedio de la columna 'main_humidity'.
3. Redondee los resultados a 2 decimales.
4. Imprima el resultado formateado directamente como una tabla de Org-mode con las columnas "Métrica" y "Valor" alineadas.
5. Asegura que el bloque empiece con: #+begin_src python :results output table :exports both :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"

Devuélveme únicamente el bloque de código listo para copiar.


```org
#+begin_src python :results output table :exports both :python "/home/josueal-epn/miniforge3/envs/iccd332/bin/python"
import pandas as pd

# Leer el archivo CSV
df = pd.read_csv("/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/clima-madrid-hoy.csv")

# Calcular métricas
temp_mean = round(df['main_temp'].mean(), 2)
temp_max = round(df['main_temp'].max(), 2)
temp_min = round(df['main_temp'].min(), 2)
humidity_mean = round(df['main_humidity'].mean(), 2)

# Crear datos para la tabla Org-mode
result = [
    ['Temperatura Promedio', temp_mean],
    ['Temperatura Máxima', temp_max],
    ['Temperatura Mínima', temp_min],
    ['Humedad Promedio', humidity_mean]
]

# Imprimir tabla Org-mode
print("| Métrica              | Valor |")
print("|----------------------+------+")
for row in result:
    print(f"| {row[0]:<20} | {row[1]:<5} |")
#+end_src
```

### Actúa como un administrador de sistemas Linux y experto en Bash/WSL.

Escribe un bloque de código de shell (sh) para mi index.org que haga lo siguiente:
1. Copie de forma recursiva, forzada y mostrando detalles (-rfv) todos los archivos que estén dentro de la carpeta local "./images/" hacia la carpeta pública de mi servidor en "/home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/weather-site/public/images/".
2. Asegura que el bloque empiece con: #+begin_src sh :results verbatim :exports code

Devuélveme únicamente el bloque de código listo para copiar.


```org
#+begin_src sh :results verbatim :exports code
cp -rfv ./images/* /home/josueal-epn/Arquitectura2026A/ProyectoFinal-G8-Madrid/weather-site/public/images/
#+end_src
```

### 

<!-- Local Variables: -->
<!-- gptel-model: gpt-4.1 -->
<!-- gptel--backend-name: "Copilot" -->
<!-- gptel-system-prompt: "You are a large language model living in Emacs and a helpful assistant. Respond concisely." -->
<!-- gptel--tool-names: nil -->
<!-- gptel--bounds: ((response (969 1984) (2825 3609) (4339 5120) (5888 6757) (7332 7506))) -->
<!-- End: -->
