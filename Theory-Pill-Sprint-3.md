# Theoy Pill on GDPR and UX

Factores importantes para llevar la aplicación a producción o lanzamiento de mercado:

## Normativa de regulación de privacidad (GDPR)
- Regula la forma de gestionar la información y los derechos de privacidad de los usuarios.
-	Es de obligatorio cumplimiento
-	Existen penas si no se cumple (se podría sancionar hasta con una multa del 4% de lo que gana la empresa, con un tope de 20 millones)
-	La GDPR es muy detallada y según la aplicación y sensibilidad de los datos se aplica una medida u otra.

En la asignatura se pide tener en cuenta 5 aspectos:
-	**Claridad en la descripción de los términos de uso de la información y de la privacidad**. De como gestionamos la privacidad del usuario. Debe de ser un texto claro con los términos de uso de la aplicación indicando que datos necesitamos de los usuarios y por qué necesitamos esos datos para que el usuario vea que le va a pedir la aplicación y acepte dichos términos de forma explícita.
-	Proporcionar algún **sistema de garantía de la privacidad**. En clase se va a pedir que el sistema en producción use protocolos seguros (hay que desplegar la aplicación en HTTPS)
-	**Plan de contingencia relacionado con los riesgos de filtraciones**, brechas de seguridad, etc. Debería haber alguna forma en la que los administradores de la aplicación deberían de tener una forma de contactar con los usuarios para indicar si ha habido problemas de seguridad, si se han filtrado datos, etc. Ya sea en la propia aplicación, un correo, etc.
-	**Derecho al olvido**: El sistema debe de tener la capacidad de que si un usuario lo desea se pueda borrar o anonimizar toda la información relacionada con el. Se debe de ofrecer a través de la aplicación o a través de un correo electrónico al que dirigirse para que borren o anonimicen los datos.
-	**Derecho a obtener tus datos**. Se puede hacer por un sistema automatizado en la aplicación o por solicitud a través de un correo. No siempre es posible descargar los datos que involucran a mas de un usuario.


Implementación de la GPRD en el contexto de la asignatura

- Recomendable intentar: Gestión manual (a través de un correo por ejemplo, con un mecanismo y redacción en la propia página que nos indique como acceder al correo y como proceder en el mensaje para solicitar tus datos o el olvido)
- Recomendable evitar: Sistemas automatizados (no da tiempo en esta asignatura)

- Realizar: uso legítimo, pedir datos que usemos en la aplicación de forma legítima.
- No realizar: recopilar datos porque sí.

- Recomendable realizar: anonimizar.
- No recomendable: Borrar.

En el equipo debe de haber un **gestor officer GPRD**, se debe de tener en cuenta en la gestión de presupuestos.

## Experiencia de usuario (UX)

Pequeños consejos para mejorar la interfaz de usuario:
-	Basar las decisiones de la interfaz de usuario sea en cosas que se puede validar rápido que funcionan.
-	No asumir que los usuarios van a actuar como nosotros creemos que lo harán.
-	Siempre pensar en el contexto de la aplicación. ¿Qué aporta valor? ¿Qué persigue la aplicación? En el feedback indagar que cosas le ha gustado y cuales no de la aplicación y la interfaz de usuario.
-	Interfaz y decisiones consistentes.
-	No reinventar la rueda. Si algo funciona bien, no cambiarlo. Intentar usar bibliotecas de estilo o referencias de diseño.
Menos es más: Quitar cosas innecesarias y dejar lo que aporta valor al usuario, reducir la carga cognitiva de muchos impactos visuales con mas datos de lo necesario, “No hacerme pensar” debe de facilitar la vida al usuario.
