#### 1. Identificar Stakeholders

#### 2.  Requisitos funcionales:
* Parsear preguntas en distintos formatos
* Almacenar las preguntas en un servidor en formato JSON
* Permitir que un administrador controle la ejecución de la app
* Permitir observar los resultados intermedios del ciclo para facilitar la documentación 
* Debe poderse automatizar la conversión para que sea lleva a cabo en cualquier momento. 

#### 3. Requisitos no funcionales

#### 4. Identificar atributos de calidad a través de los RNF

#### 5. Identificar escenarios de calidad

#### 6. Relacionar los escenarios de calidad con los Stakeholders


#### 7. Vistas del sistema y documentación generada por la herramienta CASE

#### 8. Empezar la implementación (Importante hacer pruebas)

Módulo 1: Parser
* Lee el fichero de entrada y generar el JSON, que se almacenará
* Se divide en tres partes:
* Submódulo 1: Pasa las preguntas a la estructura intermedia de objetos (Lista)
* Submódulo 2: Pasa la lista de Preguntas a un JSON
* Submódulo 3: Guarda el JSON localmente

Módulo 2: Saver
* Lee el JSON y lo almacena en la base de datos

