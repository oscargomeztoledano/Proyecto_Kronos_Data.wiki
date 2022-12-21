# Memoria del proyecto de Ingeniería del Software II - Kronos Data

## Miembros de la empresa:

	* Óscar Gómez Toledano
	* Daniel Martín Gómez
	* Victor Centellas Castañares
	* David Muñoz Pecci

---

## Introducción

En esta memoria describimos las diferentes actividades llevadas acabo en el desarrollo de un software para la gestión de títulos propios. En este proyecto seguimos los métodos y técnicas vistas en clase así como las herramientas presentadas en los laboratorios.

Construimos un sistema informático para la gestión de enseñanzas propias de la Universidad de Castilla-La Mancha. El proyecto tendrá una duración aproximada de 3 meses y el modelo de proceso que vamos a seguir es basado en un desarrollo incremental, ya que estará formado por diferentes iteraciones. 
 
---
 
## Maven

---

Maven es la herramienta que hemos utilizado para desarrollar y automatizar el proyecto. Esta herramienta nos permite manejar las pruebas, el empaquetado, gestionar las dependencias del proyecto y el despliegue de la salida final. En resumen, Maven es una herramienta que nos permite la creación de la infraestructura de nuestro proyecto.

Usar Maven nos ha permitido:

	* Generar documentación
	* Generar informes
	* Realizar la configuración del software
	* Realizar publicaciones
	* Generar builds
	* Gestionar dependencias

---

## Metodología de desarrollo

---

En este proyecto la metodología de desarrollo que seguimos es una metodología llamada Scrum. Esta metodología nos permite trabajar de manera adaptativa mediante un ciclo iterativo incremental, para ello debemos dividir las tareas del proyecto en incrementos con una planificación mínima y una corta duración.

Las diferentes funcionalidades del software las describimos en historias de usuario. Estas historias de usuario pasaran a formar parte del product backlog, una pila de producto donde tendremos todo el trabajo que hay que realizar. Al comienzo del desarrollo del proyecto decidimos realizar las iteraciones por parejas, ya que tenemos una empresa formada por 4 integrantes, tras una recomendación del cliente optamos por realizar las iteraciones individualmente.

El progreso de un proyecto scrum se realiza en series de iteraciones o sprints, en nuestro caso los sprints tienen una duración aproximada de una semana. En la reunión de planificación del sprint conformamos el sprint backlog, un subconjunto del product backlog con las historias de usuario objetivo del sprint. Los sprints tiene como objetivo crear un prototipo operativo.

Git hub nos permite organizar nuestro proyecto en el apartado projects. En este apartado nos creamos nuestras historias de usuario junto con el product backlog y el sprint backlog. A continuación mostramos una imágen de la planificación de un sprint, como podemos observar disponemos de diferentes columnas que nos van a servir para saber el estado de cada historia de uso (in progress, in review, ready y done).


![projecto 1](https://user-images.githubusercontent.com/99763441/208980385-3bab0769-fcb4-4def-a786-3b5b5e5487f4.PNG)

---

## Calidad

---

Para realizar los analisis de calidad utilizamos SonarCloud y lo configuramos siguiendo el pdf de la práctica 3. Tras la configuración del proyecto con SonarCloud ejecutamos un análisis con maven utilizando "mvn verify sonar:sonar". Sonar nos muestra el resultado del analisis en función de 6 variables de calidad, las cuales son:

	* Reliability
	* Maintainability
	* Security
	* Security review
	* Coverage
	* Duplications

Esta es una imagen de lo mencionado anteriormente:

![sonar_informe](https://user-images.githubusercontent.com/99763441/208980839-9c6123b6-657e-46e0-9e4f-40d6441023b1.PNG)


Sonar nos genera un QualityGate por defecto, que es un minimo de calidad que el software tiene que pasar para poder decir que el software es de calidad. Este QualityGate lo hemos cambiado creando uno propio para nuestro proyecto y lo hemos llamado "Krono_Data" y es el siguiente:

![qualitygate](https://user-images.githubusercontent.com/99763441/208980939-76353f24-052c-4e29-ac8d-04978c6295be.PNG)


Como podemos observar en la imagen hemos reducido el valor de cobertura (Coverage) de un 80% por defecto a un 30%, hemos seleccionado un límite de Bugs en 20, el porcentaje de líneas duplicadas lo hemos subido a un 25% y hemos seleccionado en B los ratios de Maintainability, Reliability y Security.

---

## Testing

---

---

## Mantenimiento

---

El concepto de mantenibilidad de un producto software se mide en la capacidad de un producto software a ser modificado. Hay varios tipos de mantenimiento, el mantenimiento correctivo, el mantenimiento preventivo, el mantenimiento perfectivo y el mantenimiento adaptativo.

Hemos llevado a cabo un plan de mantenimiento correctivo con el objetivo de minimizar los bugs producidos en el software y cumplir el Qualitygate mencionado en el apartado de calidad.

Nos hemos apoyado en la herramienta SonarCloud para conocer el origen de los bugs y saber como corregirlos. A continuación mostramos una lista de los bugs generados junto con un pequeño resumen sobre como los hemos corregido:


### Resolución de bugs


#### Bug "Use try-with-resources or close this "Statement" in a "finally" clause".

Este bug lo encontramos en la clase GestorBD.java, tiene una severidad "Blocker" y se produce 3 veces. Se produce debido a que cerramos la declaración "Statement st = mBD.createStatement();", con "st.close();", dentro del mismo try. Sonar nos sugiere solucionarlo utilizando un "try-with-resource". Hemos cambiado los 3 trys por "try(Statement st = mBD.createStatement())".


#### Bug "Strings and Boxed types should be compared using "equals()"".

Este bug lo encontramos en las clases CursoPropioDAO.java y PantallaMatriculacion.java, tiene una severidad "Major" y se produce 4 veces en estas clases. Se produce debido a que comparamos dos string con "==" y debemos hacerlo con equals(). 


#### Bug "NullPointerException" will be thrown when invoking method "recogerCursos()".

Este bug lo encontramos en las clases GestorBD.java y CursoPropioDAO.java, tiene una severidad "Major" y se produce una vez en cada clase. En GestorBD.java se produce debido a que en la llamada "mBD.setautoCommit(true)" de la linea 50, mBD puede ser igual a null, lo hemos solucionado introduciendo un condicional para que si mBD es igual a null no se realize la llamada. En CursoPropioDAO.java sucede algo parecido en la llamada "listaCursos = recogerCursos(cursos, listaCursos)", en esta llamada cursos puede ser igual a null, actuamos de la misma manera que en GestorBD.java para que si cursos es igual a null no se realize la llamada. Estos bugs nos los notifica sonar ya que inicializamos variables a null para poder utilizarlas.

#### Bug Cast one of the operands of this subtraction operation to a "double".

Este bug lo encontramos en la clase GestotPropuesta.java, tiene una severidad "Minor" y se produce 3 veces en esta clase. Este bug se produce ya que queremos guardar una operación de enteros en una variable double, simplemente cambiamos el "double" por "int".


