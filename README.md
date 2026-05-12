# RegresionLinealMultiple

1. Considera la base de datos del archivo “Advertising.csv” donde el objetivo es el de pronosticar las ventas de una empresa a partir de las cantidades que invierte en anuncios de TV, Radio y Periódicos.


2. Construye un modelo de regresión lineal múltiple adecuado para pronosticar las ventas de la empresa bajo análisis, de manera que sólo queden variables significativas en su ecuación final. Contempla para este caso 70% de los datos como grupo de aprendizaje (entrenamiento) y el resto para el grupo de prueba con una semilla de 1 ¿Qué tan bueno es el ajuste?

Obtuvimos un coeficiente de determinación de 0.9643 por lo que podemos concluir que el ajuste es bastante bueno. 

3. Determina con la ecuación obtenida de los datos de aprendizaje, un intervalo de confianza del 90%, para las ventas cuando las cantidades invertidas en TV, Radio y Periódicos son de 100, 50 y 70 respectivamente.

4. Valida el cumplimiento de todos los supuestos que sean aplicables a su modelo final. Considera un nivel de confianza del 90% para los casos que sea posible, interpretando verbalmente cada uno de sus resultados.

skew < 0 significa asimetría negativa (cola a la izquierda)  Hay valores extremos pequeños. La mayoría de los datos están en valores altos, pero hay algunos valores muy bajos que alargan la cola hacia la izquierda. Kurtosis > 0 significa más concentración en el centro y más outliers. Los datos están muy concentrados alrededor de la media, pero hay valores extremos más frecuentes de lo normal. 

DW > 2 significa que existe autocorrelación negativa 

p-value < 0.05. Se rechaza la hipótesis nula, lo que indica evidencia de heterocedasticidad en los residuos. La varianza de los errores no es constante. 

Las tres variables independientes presentan un VIF cercano a uno, por lo que podemos concluir que las variables no presentan correlación con las demás; no hay multicolinealidad. 

5. Verifica que los resultados obtenidos por las librerías de Python para el cálculo del Sesgo, la Curtosis, el estadístico de Durbin-Watson y la prueba de Heterocedasticidad de White corresponden a aquellos que obtendría si las calculara mediante las fórmulas descritas en esta lección (a través de funciones creadas por usted).

Los resultados de sesgo y curtosis calculados manualmente corresponden con aquellos que fueron obtenidos mediante librerías de Python ( skew = -0.2069 y kurtosis = 3.1085) La prueba de Dubin- Watson también arroja un resultado similar ( 2.4811 manualmente vs 2.0407 con la librería statsmodels).

El estadístico de la prueba de White obtenido manualmente fue de 15.0031 en comparación con 18.1791 obtenido con la librería statsmodels. 
