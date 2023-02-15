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

## Crear una cuenta en SonarCloud

1. Se debe de tener una cuenta de SonarCloud. Para poder crear una cuenta se debe ingresar en el siguiente enlace [nueva cuenta SonarCloud](https://www.sonarsource.com/products/sonarcloud/signup/)
2. Se debe de seleccionar la opción "GitHub".

![Picture1](https://user-images.githubusercontent.com/88684067/218904931-3faa3bc2-0640-4eae-afe0-f534453e58c1.jpg)

3. Ingresar con la cuenta institucional registrada en GitHub.
4. Con la sesión iniciada en la página de SonarCloud se debe de ingresar en el siguiente repositorio [TI del Tecnológico de Monterrey](https://sonarcloud.io/organizations/ti-tecnologico-de-monterrey-oficial/projects) para poder buscar el proyecto que se quiere analizar. (En caso de que el proyecto no esté registrado, se debe de solicitar el alta del repositorio al equipo de arquitectura)
5. Solicitar el Token del repositorio en SonarCloud para poder agregarlo en el flujo de trabajo de GitHub que se trabaja más adelante.

## Configurar GitHub

Una vez creada la cuenta y con el repositorio registrado en SonarCloud, se debe configurar GitHub y el repositorio que se requiere analizar.

### Crear nueva rama

1. Crear una rama llamada “Feature/Sonar” en el repositorio que se planea analizar en SonarCloud.

### Crear Personal Access Token en GitHub.

1. En las opciones de perfil seleccionar la opción "Settings".

![Picture2](https://user-images.githubusercontent.com/88684067/218905960-ccd2dd52-2578-4aa0-b965-fed03375410b.png)

2. Dirigirse a la opción "Developer settings".

![Picture4](https://user-images.githubusercontent.com/88684067/218906049-518c72e3-c894-4eca-bc24-3272d27cead4.jpg)

3. Seleccionar el menú "Personal access tokens" -> "Fine-grained tokens".
4. Seleccionar la opción "Generar new token".

![image](https://user-images.githubusercontent.com/88684067/218906272-be576642-5a4d-4d1d-ac53-d03ed30e05ba.png)

5. Se agrega un nombre, una fecha de expiración y una descripción. 

![image](https://user-images.githubusercontent.com/88684067/218906461-f3eb585d-756f-4664-bd9c-a21cff73ff47.png)

6. En la sección "Repository access" se debe de seleccionar la opción "All repositories"

![image](https://user-images.githubusercontent.com/88684067/218906581-74fb20ec-b8ef-44d0-a4e5-2f506d2da1dc.png)

7. En la sección "Permissions" seleccionar el módulo "Repository permissions" -> "Actions" y seleccionar el valor "Access: Read and write".

![image](https://user-images.githubusercontent.com/88684067/218906697-227862bb-fc26-4662-bdef-2383c30f4e25.png)

8. Se genera el token,** debe de guardarse de forma segura ya que no se puede volver a consultar**.

![image](https://user-images.githubusercontent.com/88684067/218906777-2b3390bb-846b-4411-b163-1e9acd60b13a.png)

_**(Esta sección de pasos solamente se realiza una vez, para analizar otros repositorios se utilizan los mismos datos)**_

### Crear Secrets.

1. Se deben de generar dos "Secrets" para la configuración de SonarCloud.
2. Dentro del repositorio que se va a conectar con "SonarCloud" ir a la sección "Settings".

![image](https://user-images.githubusercontent.com/88684067/218907164-3654951b-6b7d-4c58-ada0-70b84dc365ba.png)

3. Ir a la sección "Security" en el menú "Secrets" -> "Actions".

![image](https://user-images.githubusercontent.com/88684067/218907233-3466c780-fa4e-4225-9e7e-399cc5b71c00.png)

4. Seleccionar la opción "New repository secret".

![image](https://user-images.githubusercontent.com/88684067/218907293-9e2d2bbd-6807-468a-a2ee-c3f6c0219a38.png)

5. Crear los siguientes secrets:
* Name* =  "TOKEN_GITHUB"

  Secret*= [Se le asigna el valor creado en el paso 8 de la sección "Crear Personal Access Token en GitHub"]
* Name* = "SONAR_TOKEN" 
  
  Secret* = [Se le asigna el valor creado en el paso 5 de la sección "Crear una cuenta en SonarCloud"]

![image](https://user-images.githubusercontent.com/88684067/218908013-69da66e0-1d46-4c48-8056-8a278956d2f7.png)

### Crear flujo de trabajo
Una vez concluida la configuración del repositorio de GitHub se debe de crear un flujo de trabajo en GitHub (https://docs.github.com/es/actions/quickstart)

1. Crear un directorio .github/workflows en el repositorio de GitHub.
2. En el directorio .github/workflows, crear un archivo con el nombre "SonarCloud.yml".
3. Se debe de agregar el código correspondiente al tipo de proyecto. 

* [Ejemplo de .Net Core](https://github.com/ti-tecnologico-de-monterrey-oficial/demo-devops/blob/develop/.github/workflows/PR%26Push.yml)
* [Ejemplo de .Net Framework](https://github.com/ti-tecnologico-de-monterrey-oficial/demo-devops-net/blob/develop/.github/workflows/PR-QA.yml)

4. Se debe modificar el nombre de los archivos .sln y considerar la versión de la máquina virtual, la versión de .Net, la rama que se requiere analizar y las excepciones requeridas para el proyecto.

5. Cuando se termine de modificar el archivo "SonarCloud.yml" se debe de realizar un commit para que el flujo de trabajo se ejecute.

![image](https://user-images.githubusercontent.com/88684067/218910009-ad4c4d2d-d5be-45d7-ada4-e6b9feadf46e.png)

6. Con la configuración finalizada cada que se realice un push o un pull request en las ramas configuradas se ejecutará el flujo de trabajo. 

![image](https://user-images.githubusercontent.com/88684067/218910065-7493f407-a018-49d6-8a3a-145af0d41b10.png)

7. Con el flujo de trabajo finalizado y con éxito se mostrará la siguiente pantalla.

![image](https://user-images.githubusercontent.com/88684067/218910109-4c712897-6416-41a7-b219-d7aaddcb64f8.png)

# Primer análisis

Si ha seguido con éxito el tutorial, SonarCloud ejecutará su primer análisis en su proyecto.

El primer análisis es siempre un_ análisis de la rama principal_ (un análisis de la rama predeterminada de su repositorio, normalmente llamada develop).

Para poder visualizar el análisis realizado se debe de ingresar al proyecto dentro de SonarCloud (Como se indica en el paso 4 de la sección "Crear una cuenta en SonarCloud").

## Descripción general

1. Lo primero que aparece es el "Overview" de su proyecto.

![image](https://user-images.githubusercontent.com/88684067/218910552-ff0f859e-521b-4af4-9aae-62f4f895081f.png)

2. Main Branch muestra un resumen de los resultados de calidad del código del análisis de la rama principal.

![image](https://user-images.githubusercontent.com/88684067/218910665-c7b39021-9430-4a8e-a796-dc824faa583f.png)

3. En "Pull Requests" se muestra el análisis de los Pull Request realizados.

![image](https://user-images.githubusercontent.com/88684067/218910724-efe29cd5-bcc2-4ffa-b9f6-851122b213d9.png)

4. En "Branches" se muestra el análisis realizado de las ramas de larga y corta vida.

![image](https://user-images.githubusercontent.com/88684067/218910772-0d77ae10-d377-4e0e-909b-a1e683b995fa.png)






