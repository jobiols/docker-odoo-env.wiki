Introdución
============
Cuando empece con Odoo, hace ya muchos años fui a ver a un desarrollador para que me ayudara con algunos consejos, 
recuerdo que le pregunte: Que IDE (Integrated Development Environment) me recomendas para esto? y él me dijo: 
El IDE la verdad no importa mucho **lo que necesitas es un ambiente...** 

Ah claro ... dije yo, (y que cuerno sera un ambiente...) y no le pregunte porque no queria quedar como el 
reverendo newbie que era.

Luego de unos años ya tenia mi propio ambiente, y de eso se trata este artículo.

Porque necesitamos un ambiente?
-------------------------------

Cuando desarrollamos codigo y encima pretendemos que funcione bien, tenemos que lidiar con muchas cosas
por ejemplo: Como estamos seguros que la funcionalidad que estamos probando funciona con la ultima data
que tiene el cliente?, como sabemos que la instancia en la que probamos tiene los ultimos fuentes? los
cuales son provistos por varios desarrolladores, estaremos seguros que al pasar a produccion no se aplicarán
modificaciones que no tenemos todavia en desarrollo generando resultados impredecibles?

Empezamos entonces definiendo el problema:

Como minimo tenemos tres lugares en donde debera correr el software, y el ambiente debe proporcionar
servicios en esos tres lugares. **Desarrollo Test y Produccion**.

Ademas contamos con tres elementos a manejar **Codigo Datos y Configuraciones**

Ambiente de desarrollo
----------------------
Este ambiente es un lugar intrinsecamente caótico, donde se requiere velocidad de cambio
poder subir o bajar codigo de repositorios en forma manual etc. etc.
Concretamente deberia cumplir los siguietes requisitos

1. bajar automaticamente todos los repositorios de un proyecto y crear una instancia funcional de cualquier cliente
con un solo comando, en forma automatizada.
2. Bajar un backup de produccion y restaurarlo previa desactivacion en la base de datos local
3. bajar codigo del branch principal
4. crear branch de trabajo con el nombre del issue en el que se va a trabajar y solo por ese trabajo.
5. desarrollar y testear el software
6. bajar un backup de produccion desactivarlo y restaurarlo en la base local
7. correr test unitarios

