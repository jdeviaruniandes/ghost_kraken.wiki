## Kraken

* Pros
> 1. Es multiplataforma
> 2. Puede correr casos en paralelo.
> 3. Permite la simulación de varios usuarios y la comunicación entre ellos
> 4. Permite definir las pruebas en un lenguaje que es entendible por los stakeholders
> 5. Funciona por medio de un protocolo de señalización y estas operaciones permiten personalizar la ejecución y la sincronía de la prueba al hacer que un usuario espere por una indicación brindada por otro usuario. 
> 6. Permite abstraer mensajes y eventos que no podrían ser percibidos con la aproximación de caja negra.
> 7. Tiene funcionalidades que inducen aleatoriedad, es decir que permite generar eventos aleatorios sobre la pantalla de un dispositivo. Estos permiten una exploración no sesgada del comportamiento de las aplicaciones a probar.
> 8. Cuenta con la posibilidad de especificar un conjunto de datos relevantes para la prueba. Esto incluye la especificación de credenciales para inicio de sesión, valores para completar campos de entrada, entre otros.

* Contras
> 1. La documentación no es tan detallada.
> 2. Al correr en selenium necesita de java en la máquina
> 3. Al utilizar las signals de Android, necesita los sdk de android.
> 4. El contexto de las pruebas es independiente a los cambios realizados anteriormente.
> 5. No permite seleccionar el escenario que se desea ejecutar ya que se ejecutan todos los que estén en la carpeta
> 6. Velocidad de ejecución menor a la Cypress
> 7. Opera en una modalidad de caja negra, por ende, las funcionalidades se limitan a lo que podría hacer un usuario común sobre el browser y la aplicación por medio de la interfaz gráfica.

## Cypress

* Pros
> 1. Documentación mucho más completa
> 2. Más sencillo de implementar
> 3. Permite manejar la sincronía de los eventos al detectar cuando un evento se completa
> 4. Permite seleccionar el escenario a probar para evitar tener que probar todo nuevamente
> 5. Velocidad de ejecución rápida
> 6. Tiene la capacidad de capturar el estado de la aplicación web en la prueba por medio de videos, capturas de pantalla y registros
> 7. Permite controlar eventos especiales como eventos de red, eventos de consola, información de memoria local del navegador como cookies y permite la opción de depurar la prueba en tiempo real
> 8. Permite automatizar versiones ligeras de los navegadores que se instalen localmente junto con la librería. La interacción con estos navegadores se maneja de forma asíncrona, y se quita esta responsabilidad al usuario que crea las pruebas, ya que sus comandos esperan automáticamente una respuesta antes de continuar.
> 9. Se pueden crear plugins, donde el manejo asíncrono ya pasa a ser responsabilidad del usuario.

* Contras
> 1. Corre en su propio framework lo que lo hace molesto
> 2. Hacer que las pruebas estén en un lenguaje entendible por los stakeholders es complejo


















