# Welcome to the leo_control_auto wiki!

## Guia de uso:
- correr el nodo pointLocator.py para obtener el punto donde esta el rover en nuestro eje de coordenadas (que es desde el centro)
- correr planeacion sever
- correr el nodo map converter (o algo asi) 
- correr el nodo poses_publish_alt 
- correr move_leo

ingresar en map converter I seguido de la posicion dada por point locator
ingresar en poses publish alt la posicion de destino
planeacion publica la ruta y con move_leo realiza el control para llegar a las posiciones


## Cosas que quedaron por hacer:
- agregar obstaculos en vivo (ya que usando el mapa pgm no se tienen en cuenta rocas pequeñas)
- Hacer que se mueva en diagonal 
- Hacer que con una tecla se pueda pasar y reanudar porque que pereza hacer rostopic pub cada vez
- talvez hacer un archivo launch?


