
MAPA DE LA INCIDENCIA COVID

* En spreadsheets donde están hechos los cálculos

https://docs.google.com/spreadsheets/d/1OIby-xRLLhcna34LzDTKUxiCMnklhSycJlJMtDa8t7Y/edit?usp=sharing


1. Para obtener los datos de Casos, Hospitalizados, UCI y Muertos, en la hoja! datos se importan los datos de Datadista con esta fórmula:

=IMPORTDATA("https://raw.githubusercontent.com/datadista/datasets/master/COVID%2019/ccaa_covid19_datos_sanidad_nueva_serie.csv")

2. Se hace una Tabla dinámica para resumir los datos totales por CCAA. (Los datos que hay en esta hoja! datos son una copia sin uso entre las columnas J y O)

(En la tabla dinámica hay que hacer un filtro de CCAA que sea nada para evitar que aparezcan datos sin CCAA asociada)

3. Esta tabla dinámica se pone en la primera hoja! datos_def_resumen!. Entre las columnas C y G.

4. En las primeras columnas se ponen las coordenadas de las CCAA. Se pueden consultar en la pestaña correspondiente.(Dado que las Canarias están desplazadas de su posición real, su posición se ha estimado.)

5. Para obtener la IA14D: 

- Se importan los datos de incidencia recogidos por datadista en la hoja! calculos_incidencia

=IMPORTDATA("https://raw.githubusercontent.com/datadista/datasets/master/COVID%2019/ccaa_ia14d.csv"; ",";"en_us")

*Muy importante poner en_us para que no se estropee las fechas/datos. Esto hace que entienda el formato



a) Se cambia el formato de la primera columna a fecha. 

b) Se calcula la última fecha disponible con datos en la hoja! ultima_fecha para conocer el último dato de incidencia, con la fórmula

=max(calculos_incidencia!A:A)

(la columna A es donde está la fecha de los datos disponibles)

e) Se genera un código único para cada FECHA / CCAA con la fórmula 

=CONCATENAR(A2;B2) 

Que une la fecha y el código INE de cada día para cada CCAA

d) En la columna codigo_dia_CCAA (columna H) se consigue un código único para la combinación ultima_fecha/CCAA con la fórmula 

=CONCATENAR((ultima_fecha!$A$1);I2)

De esta manera podremos buscar la cifra del último día dentro de la serie de todas las fechas. Esto se hace en la columna k (Ia14d). 

=BUSCARV(H2; E:F; 2; FALSO())

e) Estos datos se transportan (copian) a la columna H de la primera hoja!, que recogerá el spreadsheets. Se ha de hacer manualmente, ya que el orden de las CCAA es diferente. 


HACER EL MAPA

1. Para llevarlo al datawrapper hay que hacer el truco del Live data cambiando la url para subir los datos del spreadsheet

Hay que cambiar la parte de la URL de describe a upload y donde pone map poner chart: algo parecido a esto 

app.datawrapper.de/chart/YOUR-ID/ upload

Se explica mejor aquí:
https://academy.datawrapper.de/article/236-how-to-create-a-live-updating-symbol-map-or-choropleth-map


2. Poner bonito el mapa y los tooltips






*Existe un backup del spreadsheets llamado covid_para_mapa_backup por si pasa algo













