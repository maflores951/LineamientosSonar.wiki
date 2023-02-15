# Sonar
## Introducción

**SonarQube** es una plataforma de código abierto, desarrollada para la inspección continua de la seguridad y calidad del código mediante revisiones automáticas con análisis estático del código para detectar vulnerabilidades.

Las pruebas que realiza [SonarQube](https://docs.sonarqube.org/latest/) se integran con su pipeline CI/CD dentro del ciclo de DevOps, aportando la revisión continua de seguridad y calidad del código. Esto se conoce como “[Shift to the left](https://www.encora.com/insights/shift-left-and-shift-right-in-software-testing)”, el cual se refiere a que entre más pronto se detecten las vulnerabilidades en las aplicaciones, más simples y menos costosa resulta su remediación.

### Características:

* Admite los lenguajes de programación más populares como Java, C / C ++, Objective-C, C #, PHP, Flex, Groovy, JavaScript, Python, PL / SQL, COBOL, etc.
* Realiza revisiones automáticas con análisis de código estático detectando problemas que afectan la calidad del código.
* Facilita informes ofreciendo información objetiva de la calidad actual de los proyectos utilizando métricas y gráficos de prueba de calidad avanzados. Esto incluye datos sobre código duplicado, estándares de codificación, pruebas unitarias, cobertura de código, complejidad del código, errores potenciales, comentarios, diseño y arquitectura.
* Se integra con toda la cadena de [herramientas de DevOps](https://sentrio.io/blog/herramientas-devops/) ayudando al flujo de trabajo productivo, incluidos los sistemas de compilación, los motores de CI, utilizando webhooks y su RestAPI integral.
* Es ampliable con el uso de plugins.

### Beneficios:

* Alerta de manera automática a los desarrolladores de los errores de código para corregirlos previamente a la implementación en producción.
* No solo muestra los errores, también las reglas de codificación, la cobertura de las pruebas, las duplicaciones, la complejidad y la arquitectura, plasmando todos estos datos en paneles de control detallados.
* Ayuda al equipo a mejorar en sus habilidades como programadores al facilitar un seguimiento de los problemas de calidad.
* Permite la creación de paneles y filtros personalizables para centrarse en áreas clave y entregar productos de calidad a tiempo.
* Favorece la productividad al reducir la complejidad del código, acortando tiempos y costes adicionales al evitar cambiar el código constantemente.

# SonarCloud

## ¿Qué es SonarCloud?

SonarCloud es un servicio de análisis de código basado en la nube diseñado para detectar problemas de calidad de código en 25 lenguajes de programación diferentes, asegurando continuamente la mantenibilidad, confiabilidad y seguridad de su código.

## ¿Qué hace SonarCloud?

SonarCloud utiliza técnicas de última generación en  análisis de código estático  para encontrar problemas en el código que tú y tu equipo escriben.

El análisis estático se denomina  estático  porque no se basa en la ejecución real del código (el análisis del código en ejecución se denomina  análisis dinámico ). Como resultado, SonarCloud ofrece una capa adicional de verificación, diferente de las pruebas automatizadas y la revisión de código humano.

La detección temprana de problemas garantiza que lleguen menos problemas a las etapas posteriores del proceso y, en última instancia, ayuda a aumentar la calidad general de su código de producción. 

## ¿Qué idiomas admite?
SonarCloud admite más de 20 idiomas, incluidos Java, JavaScript, TypeScript, Python, C# y C/C++.

## Sin repositorios locales
SonarCloud no funciona con repositorios de código locales.

## Ramas de larga y corta vida
En la mayoría de los procesos de desarrollo existen efectivamente dos tipos de ramas, que se utilizan para dos propósitos diferentes: ramas de vida larga y ramas de vida corta. 

## Ramas de larga duración
Una  rama de larga duración  es una rama que juega un papel continuo dentro del proceso de desarrollo de un proyecto de software. La rama principal de un repositorio siempre se considera una rama de larga duración y, por lo general, representa la próxima versión del proyecto.

Las ramas que representan versiones anteriores de un proyecto normalmente también se consideran de larga duración. Además, algunos flujos de trabajo de desarrollo utilizan una  rama develop que se ejecuta en paralelo a la rama principal. Tales ramas también se consideran de larga duración.
En general, las ramas de larga duración son aquellas que coexisten con la rama principal durante un tiempo relativamente largo.

## Ramas de corta duración
Las ramas de corta duración son aquellas que están destinadas a existir solo temporalmente. Por lo general, son una rama secundaria de una rama de larga duración y están destinados a fusionarse nuevamente en esa rama principal en un período relativamente corto. Incluyen ramas de características y ramas de corrección de errores.

## Nuevo código con ramas de larga y corta duración
La distinción entre código nuevo y código general es una parte clave de la metodología de SonarCloud. Para obtener una introducción general al concepto, consulte  [Definición de código nuevo](https://docs.sonarcloud.io/improving/new-code-definition/).

La nueva definición de código para todas las ramas de larga duración, incluida la rama principal, es la nueva definición de código a nivel de proyecto.
Para ramas de corta duración, el nuevo código consta de todos aquellos archivos que se han modificado o agregado en relación con la rama de destino. Los archivos modificados se determinan comparando las sumas de verificación entre la  sonar.branch.target rama y la rama de corta duración que se analizará.

# Implementar SonarCloud

1. Se debe de tener una cuenta de SonarCloud. Para poder crear una cuenta se debe ingresar en el siguiente enlace [nueva cuenta SonarCloud](https://www.sonarsource.com/products/sonarcloud/signup/)
2. Se debe de seleccionar la opción "GitHub".
![Picture1](https://user-images.githubusercontent.com/88684067/218904931-3faa3bc2-0640-4eae-afe0-f534453e58c1.jpg)
3. Ingresar con la cuenta institucional registrada en GitHub.
4. Con la sesión iniciada en la página de SonarCloud se debe de ingresar en el siguiente repositorio [TI del Tecnológico de Monterrey](https://sonarcloud.io/organizations/ti-tecnologico-de-monterrey-oficial/projects) para poder buscar el proyecto que se quiere analizar. (En caso de que el proyecto no esté registrado, se debe de solicitar el alta del repositorio al equipo de arquitectura)






