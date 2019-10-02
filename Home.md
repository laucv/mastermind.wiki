# Iteración 1

En la primera versión del código se puede ver que no es para nada mantenible ya que todo se encuentra en dos clases totalmente dependientes la una de la otra. No tenemos posibilidad de reutilización, las clases tienen más de un motivo de cambio y cambiar una pequeña parte del código hace que todo deje de funcionar.
[Aquí primera versión](https://github.com/laucv/mastermind/tree/iteration1)
![](https://raw.githubusercontent.com/laucv/mastermind/master/images/diagramaClasesIteracion1.png)

***
# Iteración 2

En la segunda iteración se separa en más clases, pero seguimos sin tener un código mantenible ya que clases como Mastermind o CombinacionPropuesta son demasiado grandes y complejas. Sigue siendo un software viscoso en el que cuesta entender que se está haciendo (la clase Mastermind contiene toda la lógica del programa), no se puede cambiar con facilidad ya que todo es bastante dependiente en este punto, tampoco se puede probar ni se puede reutilizar.
[Aquí segunda versión del código](https://github.com/laucv/mastermind/tree/iteration2)
![](https://github.com/laucv/mastermind/blob/master/images/diagramaClasesIteracion2.png)

***
# Iteración 3

En la tercera iteración se empiezan a separar las distintas clases del juego Mastermind, pero sigue sin ser una aplicación mantenible. Lo más destacable en esta iteración es que se empiezan a ver con claridad los modelos que posteriormente se van a implementar y el uso de una única lengua para programar (el inglés).
[Aquí tercera versión del código](https://github.com/laucv/mastermind/tree/iteration3)
![](https://github.com/laucv/mastermind/blob/master/images/diagramaClasesIteracion3.png)

***
# Iteración 4

En la cuarta iteración se empieza a implementar una arquitectura Modelo-Vista-Controlador, realizando primero una separación Modelo-Vista y consiguiendo que el usuario no trabaje directamente con el usuario. Esta iteración todavía tiene problemas ya que si cambiamos de interfaz gráfica seguiríamos teniendo que realizar bastantes cambios.
[Aquí cuarta versión del código](https://github.com/laucv/mastermind/tree/Model-View)
![](https://github.com/laucv/mastermind/blob/master/images/diagramaClasesModel-View.png)

***
# Iteración 5

En la quinta iteración se separa definitivamente en una arquitectura Modelo-Vista-Controlador, consiguiendo independencia del modelo de los datos, con las vistas y los controladores que llevan la aplicación. 
[Aquí quinta versión del código](https://github.com/laucv/mastermind/tree/MVC)
![](https://github.com/laucv/mastermind/blob/master/images/diagramaClasesMVC.png)

***
# Iteración 6

Habiendo logrado en la versión anterior un MVC, en esta iteración se avanza hasta lograr la técnica de doble despacho. Con esto hemos conseguido no violar el Principio de Sustitución de Liskov, no incurrimos en cambios divergentes al tener una nueva rama (en el caso de que tuvieramos un nuevo controlador no tendríamos problemas al añadirlo y no duplicaríamos código de forma innecesaria) y no rompe el principio Open/Close.
[Aquí sexta versión del código](https://github.com/laucv/mastermind/tree/MVC-doubleDispatching)
![](https://github.com/laucv/mastermind/blob/master/images/diagramaClasesMVC-DoubleDispatching.png)