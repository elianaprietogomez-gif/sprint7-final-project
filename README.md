# sprint7-final-project
## Ejercicio práctico de análisis del comportamiento de los clientes de una empresa de telecomunicaciones en Latinoamérica, ConnectaTel
El objetivo de la empresa es identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

## Para ello, se trabajaron tres fuentes de datos:
- plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
- users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
- usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).

## El análisis se realizó en las siguientes etapas:
1. Integrar y limpiar bases de datos provenientes de tres fuentes distintas.
2. Aplicar técnicas de validación, estandarización de tipos de datos y detección de valores inconsistentes.
3. Construir un perfil estadístico del uso (llamadas y mensajes) por cliente y por segmentos demográficos.
4. Detectar outliers y comportamientos atípicos mediante métodos estadísticos y visuales.
5. Crear segmentaciones de clientes basadas en edad, país y comportamiento de uso.
6. Visualizar diferencias entre segmentos y extraer insights comerciales relevantes.
7. Documentación de todo el proceso.

## Contenido del repositorio
-Notebook principal con limpieza, perfil estadístico, outliers, distribuciones y conclusiones.: S7_Version_Estudiante_Project_ConnectaTel.jpynb
-Datasets: plans.csv, users_latam.csv y usage.csv

##  Cómo abrir el notebook en Google Colab
Haz clic en el siguiente botón:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/elianaprietogomez-gif/sprint7-final-project/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb)

## Cómo reproducir el análisis
1. Abre S7 Version-Estudiante-Project-ConnectaTel.jpynb
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente los datasets
