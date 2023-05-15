## ResembleJS

|PROS|CONTRAS|
|-------------------------------|-----------------------------|
|proporciona una forma sencilla de comparar imágenes y detectar diferencias visuales entre ellas.           | Se puede integrar fácilmente en proyectos existentes mediante bibliotecas JavaScript y APIs.    |  Se pueden ajustar los parámetros de comparación, como el nivel de tolerancia para las diferencias, para adaptarlo a las necesidades específicas.
El uso de Gherkin hace que la prueba y lo que se espera de la misma sea legible, lo cual facilita la colaboración con otros miembros del equipo e incluso con miembros no técnicos | Algunos elementos pueden ser dificiles de seleccionar mediante css, o también puede resultar dificil el interactuar con componentes muy complejos como los componentes de carga de archivos, calendarios entre otros.
| Dado que las pruebas de cada feature se ejecutaban de manera paralela esto puede contribuir a que se puedan ejecutar muchos escenarios de prueba en un tiempo reducido. | La herramienta puede presentar comportamientos indeseados debido al paralelismo si las pruebas de la feature se estan ejecutando sobre la misma página.
| Las pruebas con Gherkin son bastante legibles, por lo cual, pueden facilitar que miembros no tecnicos puedan contribuir en el diseño de las mismas. | La reutilizacion de pasos de prueba es bastante conveniente, sin embargo, puede generar dependencia entre escenarios de prueba, lo que implica que si un paso de prueba se elimina afectara a los escenarios de prueba que lo uilizan.
