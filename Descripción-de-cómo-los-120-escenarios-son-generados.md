* 
* 



# Playwright
En el sistema Playwright se implementaron las tres estrategias de generación de datos, a-priori, pseudo y aleatorio.

Desde el módulo de utilidades se realizó la programación para que se generaran los datos dependiendo de la estrategia seleccionada en el archivo de configuración.

Para los datos a-priori, se creo un archivo de configuración en formato json con los datos estáticos.

Para los datos pseudo, se creó una entidad de prueba en el sistema mokakoo y por medio de una llamada al api de mokakoo se optienen los datos.

Para los datos aleatorio, se utiliza el sistema fakerjs para la generación aleatoria de la data.

Se construyeron 10 escenarios adicionales para la validación de tamaños y tipos de datos.

En total se están ejecutando 30 escenarios con tres estrategias de datos resultando 90 escenarios solo para Playwright.
