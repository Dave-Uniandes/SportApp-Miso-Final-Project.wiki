# Documento estrategia de pruebas

### Aplicación bajo pruebas

**1.1.** **Nombre de la aplicación:** SportAPP. <br/><br/>
**1.2.** **Versión:** 1.0.0. <br/><br/>
**1.3.** **Descripción:** SportApp es una aplicación cuyo objetivo principal es liderar el mercado de aplicaciones de salud y bienestar dirigidas a usuarios latinoamericanos, brindando herramientas completas y personalizadas. SportApp, con su interfaz fácil de usar y contenido adaptado, permite a los usuarios registrar actividades físicas, establecer metas y recibir consejos para mejorar su rendimiento y bienestar general. Todo esto está diseñado para acompañarlos en su camino hacia un estilo de vida más saludable y activo. <br/><br/>
**1.4.** **Funcionalidades core:**  A continuación se listan las funcionalidades core. <br/>

* Registro de deportistas
* Registro de terceros
* Registro y uso de servicios de terceros
* Programación y logistica de eventos
* Registro de entrenamientos
* Modelo de suscripción, adquisición de planes.
* Perfilamiento de clientes.
* Recopilación de datos de ejecución de ejercicios.
* Cálculos de entrenamiento para cumplimiento de objetivos.
* Recordatorio de entranmientos.

**1.5.** **Diagrama arquitectura**: [Diagrama de arquitectura SportApp](Semana-2-‐-visión-de-arquitectura). <br/><br/>
**1.6.** **Diagrama de contexto**: [Diagrama de arquitectura SportApp](Semana-2-‐-visión-de-arquitectura#modelo-de-contexto). <br/><br/>
**1.7.** **Modelo de datos**: [Diagrama de arquitectura SportApp](Semana-2-‐-visión-de-arquitectura). <br/><br/>
**1.8.** **Modelo de GUI**: [Diagrama de arquitectura SportApp](Semana-2-‐-visión-de-arquitectura). <br/><br/>

### Contexto de la estrategia de pruebas.

**2.1.** **Objetivos:** Los objetivos a alcanzar en el periodo de pruebas se listan a continuación : <br/>

* Realizar pruebas exploratorias sobre las funcionalidades liberadas.
* Construir pruebas E2E verificando las funcionalidades de la plataforma, para diversificar las pruebas y lograr una cobertura de escenarios alta. 
* Realizar pruebas unitarias al 90% sobre los componentes garantizando la calidad de código.
* Realizar pruebas de reconocimiento usando rippers con el objetivo de encontrar bugs o fallas del sistema.
* Construir escenarios de pruebas manuales, que permitan garantizar el correcto flujo de las funcionalidades.

**2.2.** **Duración de la iteración de pruebas:** 14 Semanas <br/><br/>
**2.3.** **Presupuesto de pruebas:** <br/><br/>
A continuación se detalla el presupuesto empleado en el proyecto. 

&nbsp;2.3.1. **Recursos humanos:** <br/>
* 3 Desarrolladores Senior (12 H/S).
* 1 Automatizador de pruebas (12 H/S). <br/>

&nbsp;2.3.2. **Recursos computacionales:** <br/>
* Amazon API Gateway.
* 1 Cluster de ECS con Fargate.
* Bucket S3.
* Base de datos DynamoDB. <br/>

&nbsp;2.3.3. **Recursos económicos para la contratación de servicios/personal:** <br/>

*Recursos Humanos*

| item | unidad | Costo total |
| -- | -- | -- |
| Desarrollador Senior | 3 | 0 |
| Automatizador de pruebas | 1 | 0 |
| &nbsp; | TOTAL | 0 |


*Recursos computacionales:* según la volumetría estimado y la naturaleza del proyecto se asume el uso de la capa gratuita para los servicios de AWS, con excepción del cluster de ECS.

| item | unidades requeridas | costo unitario | Costo total |
| -- | -- | -- | -- |
| AWS API Gateway | 1M request | 0 | 0 |
| AWS S3 Bucket | 2000 HTTP GET | 0 | 0 |
| AWS Dynamo DB | 25 Unidades RW | 0 | 0 |
| AWS ECS Vcpu | 2Vcpu por 300H | 0,04048 | 12.15 |
| AWS ECS GB Memoria | 4GB por 300H | 0,004445 | 1.4 |
| -- | -- | TOTAL | 12.4 USD |

**2.4.** **TNT (Técnicas, niveles y tipos) de pruebas:** <br/><br/>

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
Sistema | Caja negra | GUI Ripping (Pruebas de reconocimiento) | Validar bajo escenarios aleatorios/ reales que el sistema se comporte de manera adecuada y así detectar defectos y que cumpla con los requerimientos.
Unidad | Caja blanca | API de automatización | Utilizar estas pruebas para la validación del código a un nivel de mayor granularidad.
Aceptación | Caja negra | Manual | Comprobar los flujos que los scripts de automatización no alcancen a cubrir.
Aceptación | Caja negra | E2E | Realizar pruebas que permitan verificar los casos de uso alineados con los objetivos de negocio de la aplicación.
Exploración | Caja negra | Manual | Conocer la aplicación que se va a estar bajo pruebas para tener un primer acercamiento, encontrar bugs y generar documentación a partir de lo encontrado.

**2.5.** **Distribución de esfuerzo:** <br/><br/>

| Recurso | Capacidad semanal | Cantidad |
| -- | -- | -- |
| Desarrollador Senior | 12 Horas | 3 |
| Automatizador de pruebas | 12 Horas | 1 |

|Pruebas | Esfuerzo | Recurso |
-- | -- | -- | 
|Pruebas Exploratorias | 2H/S | Automatizador de pruebas. |  
|Pruebas Manuales | 2H/S | Desarrollador Senior |
|Pruebas Rippers | 1H/S | Automatizador de pruebas. | 
|Pruebas Unitarias | 4H/S | Desarrollador Senior |
|Pruebas E2E | 4H/S | Automatizador de pruebas |

**COMPONENTES:** a continuación se detallan los componentes impactados por las pruebas. <br/>
<br/>&nbsp; *Interfaz WEB:* para la interfaz web aplican todos los tipos de pruebas descritos en la tabla anterior. <br/>
<br/>&nbsp; *Interfaz MOBILE:* para la interfaz web aplican todos los tipos de pruebas descritos en la tabla anterior. <br/>
<br/>&nbsp; *Servicios BACKEND:* para la servicios BACKEND, únicamente aplican pruebas unitarias y manuales. <br/>