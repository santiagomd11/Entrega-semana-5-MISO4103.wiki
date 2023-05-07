## KRAKEN

|PROS|CONTRAS|
|-------------------------------|-----------------------------|
|Es posible detectar bugs complejos relacionados con la lógica de negocio o con flujos de la aplicación           |Dado que se ejecutan varias pruebas en paralelo abriendo el navegador varias veces es necesario tener una máquina con buenos recursos especialmente si las pruebas son muy extensas      
Es posible reutilizar los pasos creados previamente en otras pruebas sin necesidad de escribir más código    |  La ejecución de las pruebas puede tomar más tiempo debido a la necesidad de ejecutar el navegador y todos los recursos de la aplicación 
El uso de Gherkin hace que la prueba y lo que se espera de la misma sea legible, lo cual facilita la colaboración con otros miembros del equipo e incluso con miembros no técnicos | Algunos elementos pueden ser dificiles de seleccionar mediante css, o también puede resultar dificil el interactuar con componentes muy complejos como los componentes de carga de archivos, calendarios entre otros.

## PLAYWRIGHT

|PROS|CONTRAS|
|-------------------------------|-----------------------------|
|Es posible usar las propiedades de cada elemento para ubicarlo, gracias a esto el resultado de las pruebas es el mismo sin importar el tamaño de la ventana que se está ejecutando| La función de screenshot solo captura una parte de la pantalla, en caso de que se necesite capturar una pantalla grande habría que tomar varios screenshots|
|La herramienta cuenta con una amplia documentación y cantidad de usuarios, lo cual facilita la resolución de errores y dudas | En algunos casos, los ids de un elemento pueden cambiar si éste es editado y causar que las pruebas fallen|
|Permite seguir pasos en los escenarios de pruebas de acuerdo con el funcionamiento del sitio web | Es susceptible a la codificación de las pruebas, dado que si no se tuvo en cuenta alguna funcionalidad al codificarse, no va a realizar ningún escenario de prueba si no se le indica mediante código |