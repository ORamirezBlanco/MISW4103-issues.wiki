# Descripción de como los escenarios son generados

## Kraken

Para las estrategias de creación de pool de datos a priori y pseudo aleatoria, se utilizó la plataforma de Mokaroo. Para implementar los escenarios aleatorios, se utilizó la librería faker.js.

La elección de la ejecución de las distintas estrategias se realiza a través de la edición del archivo properties.json. En la clave *strategy* se define el tipo de estrategia y los datos requeridos. Los valores de los distintos tipos de estrategia pueden ser *a-priori*, *pseudo* y *aleatorio*

Hay 20 escenarios implementados que con la combinación de los 3 tipos de estrategia dan un total de 60 combinaciones posibles.

## Playwright

Para las estrategias de creación de pool de datos a priori y pseudo aleatoria, se utilizó la plataforma de Mokaroo. Para implementar los escenarios aleatorios, se utilizó la librería faker.js.

La elección de la ejecución de las distintas estrategias se realiza a través de la edición del archivo .env. En la clave *DATA_STRATEGY* se define el tipo de estrategia y los datos requeridos. Los valores de los distintos tipos de estrategia pueden ser *a-priori*, *pseudo* y *aleatorio*

Hay 30 escenarios implementados que con la combinación de los 3 tipos de estrategia dan un total de 90 combinaciones posibles.