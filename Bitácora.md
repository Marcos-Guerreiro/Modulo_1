01/04/2026:
Monitoreo de radiofrecuencia: Parte del grupo estuvo escaneando las frecuencias de la repetidora del cerro. Aprendimos a usar el software de sintonización y logramos recibir y grabar distintas transmisiones correctamente.
Infraestructura y redes: Otro equipo configuró un servidor VPN para acceder por SSH a la computadora del proyecto. Como no teníamos IP pública, se utilizó un servicio externo de ruteo como alternativa. El resto del grupo revisó la presentación del profesor.

08/04/2026:
El profesor nos mostró dos modelos de antenas: dipolo y radial. Medimos un dipolo de 92 cm (λ/2) y calculamos una frecuencia de trabajo cercana a 163 MHz. También medimos la distancia al plano de tierra, que era de 13 cm.
Vimos que 1090 MHz es la frecuencia utilizada para ADS-B en monitoreo de tráfico aéreo. Además, aprendimos a usar MMANA-GAL y el concepto de ROE, destacando la importancia de mantener una impedancia de 50 ohms. Finalmente, el profesor explicó el uso correcto del NanoVNA y los cuidados necesarios para no dañarlo.

15/04/2026:
Realizamos pruebas de recepción de señales de Chile y China utilizando el mástil de la bandera para mejorar la altura y la recepción. También modelamos una antena triangular en MMANA-GAL, aprendiendo a configurar su geometría y analizar diagramas de radiación.
Además, utilizamos un frecuentímetro/batidor para encontrar con precisión las frecuencias deseadas, logrando captar señales de larga distancia.

22/04/2026:
Trabajamos en el modelado de una antena Moxon en MMANA-GAL. El profesor nos dio distintas configuraciones para simular y comparar, entre ellas dipolo, Yagi, Moxon y random wire.
El objetivo fue analizar ganancias y relación frente/back para elegir una topología para el proyecto final. Ajustamos parámetros geométricos de la Moxon y analizamos sus patrones de radiación y ROE. Los resultados mostraron una buena relación entre tamaño reducido y ganancia.

29/04/2026:
Revisamos el modelo físico de la antena Moxon y decidimos usarla para el prototipo final. Aunque la Yagi tenía algo más de ganancia en simulación, priorizamos un diseño más compacto y robusto para el soporte motorizado.
También calculamos las dimensiones para sintonizarla a 145 MHz, utilizando las fórmulas típicas de diseño Moxon. Los valores obtenidos se verificarán más adelante con el NanoVNA antes de construir la antena.
