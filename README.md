# lab3-IO_performance-JuanJeronimoEcheverryChica

## Caracterización del equipo

| Parámetro              | Valor de Referencia            |
|------------------------|--------------------------------|
| Sistema Operativo      | Windows 7 Professional         |
| CPU (Modelo y Núcleos) | Intel Core i3-6100 / 4 núcleos |
| Memoria RAM Total      | 8 GB DDR3                      |
| Tipo de Disco          | SSD interno SATA III Patriot Burst |
| Carga de CPU en Reposo | 2%                             |

---

## Resultados del experimento

| Bloque (KiB) | Tiempo Secuencial (s) | Tiempo Aleatorio (s) | Throughput Sec. (MiB/s) | Throughput Ale. (MiB/s) | Speedup |
|---|---|---|---|---|---|
| 4   | 0.6392 | 0.0334 | 800.95  | 467.63  | 1.71x |
| 16  | 0.2590 | 0.0467 | 1976.53 | 1337.00 | 1.48x |
| 64  | 0.1638 | 0.1105 | 3125.18 | 2262.21 | 1.38x |
| 256 | 0.1497 | 0.3388 | 3420.63 | 2951.19 | 1.16x |

---

## Gráficas

### Throughput empírico por tamaño de bloque
![Throughput empírico](images/fig_throughput.png)

### Tiempo empírico por tamaño de bloque
![Tiempo empírico](images/fig_tiempo_empirico.png)

### Comparación tiempo empírico vs teórico — Secuencial
![Teoría vs práctica secuencial](images/fig_tiempo_teoria_vs_practica_secuencial.png)

### Comparación tiempo empírico vs teórico — Aleatorio
![Teoría vs práctica aleatorio](images/fig_tiempo_teoria_vs_practica_aleatorio.png)

### Ventaja del acceso secuencial sobre el aleatorio
![Speedup](images/fig_speedup.png)

---

## Conclusión

La información en disco se almacena en bloques, y eso importa porque el sistema nunca lee un byte suelto (siempre trae un bloque completo). Dependiendo de cómo estén organizados esos bloques, el rendimiento puede variar drásticamente. En este experimento se comprobó que el acceso secuencial superó al aleatorio en todos los casos, con una ventaja máxima de 1.71x en bloques de 4 KB. Aunque el equipo usa un SSD, que no tiene partes móviles, la diferencia persiste porque el acceso aleatorio igual acumula la latencia del controlador en cada una de las 4000 operaciones independientes, mientras que el secuencial solo la paga una vez. El modelo teórico subestimó los tiempos reales, especialmente en acceso secuencial con bloques pequeños, donde el disco tardó 0.639 s frente a los 0.10 s predichos (una diferencia de más de 6x). Esto ocurrió porque el modelo estaba configurado para un NVMe de gama alta y no para el SSD SATA del equipo. Con base en lo medido, en un sistema real se priorizaría siempre el acceso secuencial y el uso de bloques grandes, ya que con 256 KB el throughput secuencial alcanzó 3420 MiB/s, más del doble que con bloques de 4 KB.

## Análisis y Conclusiones

**Diferencial de Desempeño**
El acceso secuencial fue más eficiente en todos los casos, con una ventaja máxima de 1.71x sobre el aleatorio en bloques de 4 KB. A medida que el bloque crece, esa ventaja se reduce hasta 1.16x en 256 KB, porque bloques más grandes benefician proporcionalmente más al acceso aleatorio.

**Efecto del Tamaño de Bloque**
El tamaño de bloque mitiga significativamente el costo del acceso aleatorio. El throughput aleatorio pasó de 467 MiB/s con 4 KB hasta 2951 MiB/s con 256 KB, porque con bloques más grandes se amortiza la latencia de cada acceso trayendo más datos en cada operación.

**Correlación con la Teoría**
El punto más alejado del modelo teórico fue el acceso secuencial con bloques de 4 KB, donde el disco tardó 0.639 s frente a los 0.10 s predichos. La principal causa es que el modelo usaba parámetros de un SSD NVMe, no de un SATA. Factores adicionales como la caché del sistema operativo y la carga general del equipo también pudieron influir en las mediciones.

**Costo de Acceso en SSD**
Aunque un SSD no tiene partes móviles, cada acceso aleatorio igual genera una latencia en el controlador que tiene que procesar una dirección de memoria distinta en cada operación. Con 4000 lecturas aleatorias ese costo se acumula 4000 veces, mientras que en acceso secuencial el controlador solo se posiciona una vez y luego transfiere de corrido.

**Implicaciones en Sistemas**
En un motor de base de datos se organizarían los datos en páginas grandes (64 KB o más) para aprovechar el throughput sostenido del disco. Las lecturas de tablas completas se harían siempre de forma secuencial, y los índices se diseñarían para minimizar los saltos aleatorios. Con base en lo medido, leer 1 millón de registros secuencialmente a 3420 MiB/s es incomparablemente más eficiente que accederlos uno por uno a 467 MiB/s.

---

## Preguntas de cierre

**1. Comparación de patrones**
El acceso secuencial fue hasta 1.71 veces más rápido que el aleatorio, en bloques de 4 KB. Era un resultado esperado según la teoría, ya que el modelo predice que M grande penaliza el acceso aleatorio. Sin embargo, la magnitud de la diferencia fue menor a la esperada, probablemente porque el SSD maneja mejor los accesos aleatorios que un HDD tradicional.

**2. Efecto del tamaño de bloque**
El throughput del acceso aleatorio creció considerablemente con el tamaño de bloque, pasando de 467 MiB/s con 4 KB hasta 2951 MiB/s con 256 KB. Esto ocurre porque con bloques más grandes se transfieren más datos por cada operación, amortizando mejor el costo de latencia de cada acceso.

**3. Teoría vs práctica**
El caso más alejado fue el acceso secuencial con bloques de 4 KB, donde el modelo predijo 0.10 s pero el disco tardó 0.639 s, más de 6 veces más lento. La diferencia se atribuye a que el modelo usaba parámetros de un NVMe y no de un SSD SATA, que es el disco real del equipo.

**4. Tipo de disco**
El equipo se comportó como un SSD SATA. El throughput secuencial máximo fue de 3420 MiB/s, por encima del rango típico de un SATA pero muy por debajo de un NVMe. La latencia y los tiempos medidos son consistentes con ese tipo de dispositivo.

**5. Aplicación práctica**
Se preferiría leer la tabla completa de forma secuencial. Con un millón de registros, hacer accesos aleatorios uno por uno acumularía la latencia en cada operación, lo que dispararía el tiempo total. Leerla de corrido aprovecharía el throughput sostenido del disco, que en este equipo llegó a 3420 MiB/s en secuencial frente a 467 MiB/s en aleatorio con bloques pequeños.
