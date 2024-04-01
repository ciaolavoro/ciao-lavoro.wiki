## SPRINT 2

**Theory Pill 1: Theory Pill - Replanning, Story Boards, and Expenses_Revenues Estimation**

- Hay que hacer un story board para la siguiente clase de feedback, orientado en uno de nuestros tipos de clientes.

**SPRINT REPLANNING**

- Herramienta GQM: hay que definer objetivos que queremos medir a la hora de replanificar. Una vez definidos los objetivos a nivel operacional (NO en alto nivel), desarrollar preguntas asociadas a los objetivos, debemos de poder medir con métricas a nivel cuantitativo dichos objetivos/preguntas, para luego analizar las métricas y ver si se han cumplido las expectativas.
  Preguntas que nos podemos plantear: ¿Dónde estamos invirtiendo el tiempo en actividades que no tienen valor?
- Process Cycle efficiency (PCE): realiza un balance entre valor y tiempo invertido.
- Gráficas Lead time y Cycle time: sirve para identificar cuanto tiempo tardamos entre que nos asignábamos una tarea, se comienza a trabajar en ella y se termina de trabajar en ella.
- Es importante ver la productividad de las tareas y cuales aportan mas a la productividad.
- Monte Carlo Análisis: Herramienta muy potente que permite predecir como va a funcionar el rendimiento de los miembros del equipo. Permite definir un histórico de datos del rendimiento del equipo a lo largo del tiempo teniendo en cuenta un montón de aspectos (muchos que metemos en la herramienta o que se cogen automáticamente). Permite predecir cuanto vamos a ser capaces de producir en un tiempo futuro, usando los datos históricos.
- Se pueden generar gráficas burnup y burndown a través de github proyect.
- Con estas gráficas debemos de darnos cuenta de las diferencias entre las tareas que se entreguen antes y después. También nos permite identificar si las tareas se están atascando si vemos que se pasa un período largo de tiempo sin entregar tareas (la solución aquí suele ser dividir la tarea en tareas más pequeñas), lo mismo se aplica si tareas posteriores han tardado más que las previas.

**¿Por qué replanificar?**
- Cambio de requisitos: hay que replanificar para en base a los requisitos cambiar las tareas.
- Cuando cambia la priorización de las tareas.
- Tras analizar el burndown y ver que hay que replanificar porque algunas tareas tienen problemas.
- Las gráficas de control muestran problemas en el proyecto.
![image](https://github.com/ciaolavoro/ciao-lavoro/assets/72520174/46f45931-bb0e-4b68-93bc-54fa9d648b64)


Hay que asignar a la mayoría del equipo a las tareas obligatorias del sprint (un 60% de capacidad y rendimiento del equipo) y reservar un 40% para replanificar si es necesario.

**STORY BOARDS**
- Ilustración de los elementos a incluir en un video promocional. Suelen ser paneles tipo cómics y muestra escena a escena la historia. Debajo se puede poner diálogo. 
  
Ejemplo:

![image](https://github.com/ciaolavoro/ciao-lavoro/assets/72520174/21782fed-fa64-42a9-8ad6-3087e54afd24)


3 consejos/recursos para los storyboards:
- Ser los más simples posibles.
- Enfocarse en la gran idea a transmitir.
- Ser lo más visual posible, evitar texto si es posible.

Pasos que seguir para un Storyboard:

1. Hacer una historia: escenas claves, narrativa (abre, muestra el problema, solución y llamada a la acción), nivel de detalle de las escenas (ni muy esquemático ni muy detallado), describir bien las viñetas del storyboard.
2. Diseñarla: pensar en hacerlo manual o digital, definir cosas del dibujo, usar rejillas para las perspectivas, recurso del color (para hacer énfasis en las cosas a destacar).
3. Meter la info adicional: numerar las viñetas, añadir movimiento de cámara, detallar diálogos.
4. Revisar: dejarlo por un tiempo y dárselo a otros miembros para que den feedback.

**ESTIMACIONES DE BENEFICIOS Y GASTOS**
- No hay que ser ni demasiado optimista ni demasiado conservador: hay que quedarse en un punto intermedio.
  Si somos demasiado optimistas: podemos asumir ciertos beneficios en un tiempo determinado para invertirlos en otras cosas y no se llegaría a esos beneficios, lo que nos obligaría a replanificar e incluso usar reservas de presupuesto.
  Si somos demasiado pesimistas: Se estaría haciendo algo mal.
- Formas de representar gráficas:
  Grafica de costes vs beneficios teniendo en cuenta las estimaciones hechas:
![image](https://github.com/ciaolavoro/ciao-lavoro/assets/72520174/002380c3-7d42-4e51-8aba-1bf1d240fbb1)

  
  Grafica del estado actual del proyecto (en presupuesto):
![image](https://github.com/ciaolavoro/ciao-lavoro/assets/72520174/2af7ee2f-ecf9-40c6-8a08-a6badae85226)


**Theory Pill – Testing**

**TESTING**
Según DIJKSTRA: El testing se usa para la presencia de bugs, pero NUNCA para demostrar su ausencia. Diferentes tipos de test con diferentes tipos de granularidad (nivel de abstracción):
![image](https://github.com/ciaolavoro/ciao-lavoro/assets/72520174/e6ba3a24-237a-4297-b493-af093234fc49)


- Test unitario: 
  - Se prueba la unidad para ver si actúan como deben.
  - La mayor parte de los tests deben ser tests unitarios.
  - Tienen que tener un menor alcance.
  - Se deben ejecutar rápido.
  - Si se necesita colaboraciones externas, se reemplazan por dobles en el test.

- Test de integración:
  - Se comprueba si todos los módulos en el proceso de integración funcionan bien entre sí.
  - Comprueba que la información compartida entre módulos es correcta.
  - Son fundamentales cuando se conectan diferentes módulos, se usan servicios externos y hay diferentes equipos de desarrollo.

- Tests end to end:
  - Prueba la integración completa del sistema en la interfaz del usuario.
  - Son pruebas muy lentas y pueden no merecer la pena si usamos las pruebas de aceptación.

- Test de aceptación:
  - Su objetivo es responder a varias preguntas. ¿El producto final corresponde al diseño que pedía el analista? ¿Realmente lo que se ha construido corresponde a lo que el cliente quería? (validar lo que pedía el cliente con el producto).
  - ¿Cómo se definen los tests de aceptación?
    Se definen escenarios de la siguiente forma: given, when, then (dado x, cuando Y, entonces Z). Estos escenarios se definen antes de empezar a desarrollar código. Se recomienda aportar ejemplos para los escenarios.
  - Tests que usan interfaces de usuario: usar herramientas como Katalon Recorder, Selenium.
  - Los tests se pueden automatizar.

- Tests exploratorios:
  - Es un acercamiento manual al testing, intentando provocar errores en la aplicación e intentar ir documentando todos los errores que encontremos.

**Theory Pill acuerdos de cliente – Customer Agreement**

- ¿Qué es un acuerdo de cliente? Es un conjunto de acuerdos legales que regula el uso del cliente en los servicios. 
- Todos estos documentos se escriben en lenguaje natural y define los derechos y responsabilidades de las personas involucradas. 
- Suele presentarse en la fase de registro y es esencial que el usuario lo firme (o sea que marque la casilla). 
- Esto debe ser obligatorio. Obligatorio la descripción del servicio, términos legales y pricing. 
- Hay que tener cuidado con las cláusulas abusivas. CLAUDETTE es capaz de analizar textos en inglés y detectar cláusulas abusivas.
