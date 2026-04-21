# consultas2_sql
Ejemplos de consultas SQL

## Modelo Relacional de la BD
![Modelo relacional](img/bd_Empresa.png "Modelo relacional")

## Modelo físico de la BD
**Debe implementarlo en phpMyAdmin**

![Modelo fisico](img/modelo_fisico.png "Modelo fisico")

## tabla departamento

![consulta1](img/consulta1png.png "consulta1")

## tabla empleado
![consulta2](img/consulta2.png "consulta2")

## consulta 1
`SELECT apellidos_empleado FROM Empleado;`^
![consulta3](img/consulta3.png "consulta3")

## consulta 2
`SELECT DISTINCT apellidos_empleado FROM Empleado;`
![consulta3](img/consulta3.png "consulta3")

## consulta 3
`SELECT apellidos_empleado FROM Empleado WHERE apellidos_empleado = "Gomez Chaparro";`
![consulta4](img/consulta4jpg.png "consulta4")

## consulta 4
`SELECT * FROM Empleado WHERE apellidos_empleado IN ("Dias Fontecha", "Rodriguez");`
![consulta5](img/consulta5.png "consulta5")

## consulta 5
`SELECT nombre_empleado FROM Empleado WHERE id_departamento = 11;`
![consulta6](img/consulta6.png "consulta6")

## consulta 6
`SELECT * FROM Empleado WHERE apellidos_empleado LIKE 'P%';`
![consulta7](img/consulta7.png "consulta7")

## consulta 7
``
![consulta8](img/consulta8.png "consulta8")



















## consulta INNER JOIN
Imagina que tienes dos listas de amigos. La lista A tiene los nombres de tus amigos y sus equipos de fútbol favoritos. La lista B tiene los nombres de los equipos de fútbol y sus estadios. El INNER JOIN es como encontrar qué amigos y equipos coinciden en ambas listas. Solo te mostrará los amigos que tienen un equipo en la lista B y los equipos que tienen amigos en la lista A. ¡Así de simple!

Visualización de la Imagen:

La imagen estará dividida en tres secciones principales para facilitar la comprensión:

Sección 1: Las Dos Tablas Originales

Tabla "Departamento": Se mostrará como una tarjeta o recuadro con el título "Tabla Departamento". Tendrá tres columnas: "id_departamento (PK)", "nombre_departamento" y "presupuesto_departamento". Se incluirán algunos ejemplos de datos como:

(1, "Ventas", 100000)

(2, "Marketing", 150000)

(3, "Recursos Humanos", 80000)

(4, "Tecnología", 200000)

Tabla "Empleado": Se mostrará como otra tarjeta o recuadro con el título "Tabla Empleado". Tendrá cuatro columnas: "id_empleado (PK)", "nombre_empleado", "apellidos_empleado" y "id_departamento (FK)". Se incluirán ejemplos de datos como:

(101, "Juan", "Pérez", 1)

(102, "María", "García", 2)

(103, "Pedro", "López", 1)

(104, "Ana", "Martínez", 3)

(105, "Luis", "Rodríguez", 2)

Sección 2: La Conexión (El "Join")

El "Eslabón Perdido": Se representará visualmente la conexión entre las dos tablas. Una flecha o una línea punteada unirá la columna "id_departamento (FK)" de la tabla "Empleado" con la columna "id_departamento (PK)" de la tabla "Departamento". Esta línea simboliza la relación entre las dos tablas.

El Filtro Mágico: Se incluirá un pequeño icono de un filtro o un embudo para ilustrar que el INNER JOIN actúa como un filtro. Solo dejará pasar las filas donde los valores de "id_departamento" coincidan en ambas tablas.

Sección 3: El Resultado del INNER JOIN

La Nueva Tabla Combinada: Se mostrará una nueva tarjeta o recuadro con el título "Resultado del INNER JOIN". Esta tabla tendrá las columnas combinadas de ambas tablas: "id_empleado", "nombre_empleado", "apellidos_empleado", "nombre_departamento" y "presupuesto_departamento".

Los Datos Coincidentes: Se llenará esta tabla con los datos que cumplen con la condición del filtro. Por ejemplo:

(101, "Juan", "Pérez", "Ventas", 100000)

(102, "María", "García", "Marketing", 150000)

(103, "Pedro", "López", "Ventas", 100000)

(104, "Ana", "Martínez", "Recursos Humanos", 80000)

(105, "Luis", "Rodríguez", "Marketing", 150000)

Los Datos No Coincidentes (Opcional): Para mayor claridad, se podría incluir una pequeña nota al lado de la tabla de resultados mencionando que los empleados que no tienen un departamento asignado (o viceversa, departamentos sin empleados) no aparecerán en el resultado.

Elementos Adicionales para Hacerla Atractiva:

Colores Llamativos: Se utilizarán colores brillantes y contrastantes para diferenciar las tablas y resaltar los elementos clave.

Iconos Amigables: Se incluirán iconos divertidos y fáciles de entender, como una base de datos, un candado (para la llave primaria) y un eslabón de cadena (para la llave foránea).

Tipografía Legible: Se utilizará una fuente clara y fácil de leer para los títulos y los datos de las tablas.

Explicación Breve: Se incluirá un breve párrafo explicativo en la parte inferior de la imagen, utilizando un lenguaje sencillo y accesible para niños de 15 años.

Ejemplo de Párrafo Explicativo:

"¡El INNER JOIN es como un detector de coincidencias! Imagina que tienes una lista de empleados y sus departamentos favoritos. El INNER JOIN busca en ambas listas y solo te muestra los empleados que tienen un departamento que también está en la lista de departamentos. Es una forma súper útil de combinar información de diferentes tablas en una base de datos."

Composición General:

La imagen tendrá una composición horizontal, con las dos tablas originales en el lado izquierdo y el resultado del INNER JOIN en el lado derecho. La sección central mostrará la conexión y el filtro. El párroco explicativo estará en la parte inferior.

Herramientas para Crear la Imagen:

Canva: Una herramienta de diseño gráfico en línea muy popular y fácil de usar.

Piktochart: Especializada en la creación de infografías.

Adobe Illustrator: Un software de diseño vectorial profesional para un resultado más pulido.

Miro: Una pizarra digital colaborativa que permite crear diagramas y visualizaciones.

Público Objetivo: Niños de 15 años.

Estilo Visual: Divertido, colorido, claro y fácil de entender.

Mensaje Principal: El INNER JOIN combina filas de dos o más tablas basándose en una columna relacionada entre ellas. Solo devuelve las filas donde hay una coincidencia.

![INNERJOIN](img/INNERJOIN.png "INNERJOIN")

## subconsultas

![subconsultas](img/subconsultas.png "INNERJOIN")