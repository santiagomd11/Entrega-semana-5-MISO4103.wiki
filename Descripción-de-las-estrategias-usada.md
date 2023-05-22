# Kraken

## pool de datos a-priori

Está estrategia de datos se usa para definir un conjunto predefinido de datos que se utilizan antes de ejecutar las pruebas. Estos datos se eligen o diseñan anticipadamente para cubrir casos de uso específicos, escenarios relevantes o situaciones límite, en el caso de Kraken para implementarlo se creo un archivo llamado pool.json, con varios objetos con información.
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/2fa7cd18-aae9-4a89-abd2-c039504cd70f).

Para posteriormente implementarla en Gherkin de la siguiente forma: 
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/f0103834-5af7-4e4e-b65e-a2a475f2955b)
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/9ecb5dca-3e7d-4ec4-920b-8e01476433a9)
Donde se puede observar que se busca dentro del archivo del data pool el dato especificado en Gherkin y luego simplmente se setea donde es requerido, esta estrategia es útil sin embargo, es un poco complejo encontrar casos de límite o atípicos pues la información ya está definida.

## pool de datos (pseudo) aleatorio dinámico

Esta estrategia se basa en generar datos de manera dinámica durante la ejecución de las pruebas, con el fin de diversificar los inputs y explorar diferentes combinaciones y valores. Para implementar esta estrategia, se sigue un enfoque que implica definir un objeto que contenga todos los "pools" de datos a utilizar. Luego, se utiliza una herramienta como Faker para generar los distintos tipos de datos necesarios en cada caso de prueba.

La generación de datos se adapta a las necesidades específicas de cada "pool", ya que cada prueba requiere datos particulares, como direcciones de correo electrónico, contraseñas o texto. Al utilizar Faker u otras herramientas similares, se pueden generar datos realistas y válidos de forma automatizada, ahorrando tiempo y esfuerzo en la creación manual de datos de prueba.![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/d617d0cb-97bd-48c6-a09e-5d4b62e87de1)
Luego simplemente se llama a la información del pool generado y se incluye en los inputs de la prueba
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/b3804ae1-4da7-4e59-baea-ed821cab5dd1)

## escenario aleatorio.
Esta estrategia se basa en generar los datos directamente de una forma dinámica sin pools, ni nada al igual que la estrategia anterior permite dinamizar y diversificar los inputs para explorar distintas combinaciones, en este caso también se implemento Faker para de esta forma generar los datos pues est{a librería genera datos de forma realista y que ya de por sí son válidos. Para implementarlo en Kraken se implemento directamente en cada instrucción faker y se guardo en un objeto con escenarios para cada feature y caso de prueba,
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/d8eee47f-d6a2-436d-8021-436615d26a9f)
![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/124107899/110f2e85-5e4e-4fa5-b61b-b4732e87dda8)


# Playwright

## pool de datos a-priori
Para esta estrategia de pruebas se usan datos generados que fueron diseñados con ayuda de mockarro, para ello se usaron para unos escenarios el archivo pool.json y para el otro MockData.json. Estos datos son fijos en cada ejecución de las pruebas puesto que la información de estos JSON no cambian.

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/89ae98fb-56d0-4a02-85cd-c21cfd4adcd6)

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/1764b729-4aaa-4ba4-b856-15cedcec3a09)


## pool de datos (pseudo) aleatorio dinámico
En esta estrategia de pruebas se usó faker para llenar el pool.json en cada ejecución de la prueba y así hacer que el pool de datos fuera dinámico, además se usó una función para que la obtención de este dato en el pool fuera aleatorio. Es por ello que el pool inicia vacío en cada ejecución de la prueba, se llena con los datos faker y al finalizar la prueba se deja el pool vacío.

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/c0f12a47-cdf2-4c20-bd6c-247b88615a4a)

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/6ccd5169-b759-48cb-bd6a-88ae4c232f84)

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/e1997e20-4378-49e9-9f22-c323ec1b2e72)


## escenario aleatorio.
En esta estrategia se utilizó faker para generar los datos aleatorios pero sin el uso de pool, ya que al simularse un escenario con datos aleatorios, el faker se pasó directo sobre los inputs.

![image](https://github.com/santiagomd11/Entrega-semana-5-MISO4103/assets/123957494/f67a7943-02ba-43f6-80bb-c1d9fc86a832)

