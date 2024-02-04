# Documento de objetivos, restricciones, requisitos de calidad e historias de usuario de arquitectura.

Este documento establece los objetivos, restricciones y requisitos de calidad para el desarrollo de la arquitectura del sistema SportApp. Además, presenta las historias de usuario que guiarán el diseño y la implementación de la arquitectura, asegurando que cumpla con las necesidades y expectativas de los usuarios finales. El enfoque en la calidad y la funcionalidad del sistema será fundamental para garantizar su eficacia y satisfacción del cliente.

## Objetivos de negocio.

| Ítem | Descripción |
|-- | --|
| Descripción del objetivo | Alimentación sana y en línea con el deporte, enfocada en los alimentos disponibles en la región que habita cada participante.|
| Tiempo de cumplimiento | 16 Semanas|
| Mejora esperada al negocio | Mejorar la experiencia de usuario, brindando una mejor asesoría teniendo en cuenta la ubicación geográfica y los recursos alimenticios.|
| Cómo considera que pueda afectar la arquitectura del sistema este objetivo | Múltiples tipos de parametrización según la ubicación geográfica.<br/><br/> Permisos de acceso a geolocalización en los dispositivos. |
 
***

| Ítem | Descripción |
|-- | --|
| Descripción del objetivo | Los usuarios reciben recomendaciones sobre planes deportivos y alimenticios de acuerdo a país de residencia, condiciones fisiológicas y deporte de preferencia |
| Tiempo de cumplimiento | 16 Semanas |
| Mejora esperada al negocio | Captura rápida del mercado por la adaptación de la aplicación a sus necesidades y rutinas de deporte.|
| Cómo considera que pueda afectar la arquitectura del sistema este objetivo | Escalabilidad <br/><br/> Alta disponibilidad <br/><br/>	 		 Concurrencia de usuarios |

## Restricciones de negocio.

| Ítem | Descripción |
|-- | -- |
| Descripción de la restricción | Límite del equipo de desarrollo a 4 personas. |
| Usuario que expresa esta restricción | Directivos SportApp |
| Justificación para esta restricción | Presupuesto limitado para un equipo de 4 personas por 16 semanas. |
| Cómo considera que pueda afectar la arquitectura del sistema esta restricción | Desacoplamiento <br/><br/> Reutilización de componentes <br/><br/> Pocos requerimientos no funcionales |

***

| Ítem | Descripción |
|-- | --|
| Descripción de la restricción | Tiempo de ejecución del proyecto 16 semanas |
| Usuario que expresa esta restricción | Directivos Sport App.|
| Justificación para esta restricción | El recaudo de dinero proveniente de inversión de riesgo <br/><br/> Presupuesto asignado al proyecto |  
| Cómo considera que pueda afectar la arquitectura del sistema esta restricción | Producto mínimo viable<br/><br/>Reutilización de funcionalidades<br/><br/>Bajo acoplamiento<br/><br/>Uso de componentes externos |

## Restricciones de tecnología.

| Ítem | Descripción |
|-- | --|
|Descripción de la restricción | La disponibilidad del sistema de monitoreo debe ser 7x24x365 |
|Usuario que expresa esta restricción | Directivos Sport App. |
|Justificación para esta restricción | Se quiere impulsar la plataforma a través de eventos deportivos, por lo cual debe estar disponible en todo momento. |
| Cómo considera que pueda afectar la arquitectura del sistema esta restricción | Escalabilidad <br/><br/> Concurrencia <br/><br/> Monitoreo |

***

| Ítem | Descripción |
|-- | --|
|Descripción de la restricción | La recomendación de eventos y lugares donde ocurren debe realizarse en menos de 2 segundos |
|Usuario que expresa esta restricción | Directivos Sport App. |
|Justificación para esta restricción | Se quiere impulsar la plataforma a través de eventos deportivos, por lo cual la consulta a estos eventos debe ser de forma ágil. |
|Cómo considera que pueda afectar la arquitectura del sistema esta restricción | Disponibilidad <br/><br/> Latencia |


## Requisitos de calidad.

* **Latencia:**
Para SportApp, la latencia es importante ya que para las funcionalidades asociadas al registro y al monitoreo se espera una respuesta rápida por parte de la aplicación.

* ** Escalabilidad: **
Para SportApp, la escalabilidad es un punto clave en la aplicación ya que debe ajustar la infraestructura dependiendo el tipo de evento y permitir la concurrencia de usuarios necesaria para cada situación.