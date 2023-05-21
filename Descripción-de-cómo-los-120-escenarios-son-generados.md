# Kraken
En la herramienta kraken se implementaron las tres estrategias de generación de generación de dato: pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio.

Desde el archivo de configuración `properties.json`, se selecciona el nombre de la estrategia a ejecutar y la configuración requerida. Dejamos los ejemplos de los tres en variables renombradas, pero la que se considera es que tiene la clave `strategy`.

Para la estrategia a-priori, los datos se toman del archivo `aPrioriData.json` que fue generado con la herramienta Mockaroo.

Para los datos pseudo, se creó una entidad de prueba en el sistema mockaroo y por medio de una llamada al api de mokaroo se obtienen los datos.

Para la estrategia aleatorio, los datos se generan en forma individual cuando son requeridos con la biblioteca fakerjs.

Se construyeron 20 escenarios para kraken que se combinan con 3 estrategias, lo que da como resultado 60 posibles escenarios de pruebas.

# Playwright
En el sistema Playwright se implementaron las tres estrategias de generación de datos, a-priori, pseudo y aleatorio.

Desde el módulo de utilidades se realizó la programación para que se generaran los datos dependiendo de la estrategia seleccionada en el archivo de configuración.

Para los datos a-priori, se creo un archivo de configuración en formato json con los datos estáticos.

Para los datos pseudo, se creó una entidad de prueba en el sistema mockaroo y por medio de una llamada al api de mockaroo se obtienen los datos.

Para los datos aleatorio, se utiliza el sistema fakerjs para la generación aleatoria de la data.

Se construyeron 10 escenarios adicionales para la validación de tamaños y tipos de datos.

En total se están ejecutando 30 escenarios con tres estrategias de datos resultando 90 escenarios.

# Escenarios
Entre las estrategias realizadas con Kraken 20 y playwright 30 se tienen 50 escenarios por 3 estrategias de generación de datos, en total 150 escenarios de pruebas.
