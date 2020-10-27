pero por que JARILD.NeuralNetwork, bueno esto se debe a las propiedades de las librerias y como estas son hechas por ello es que lo usamos,se tiene entendido que solo se trabajara con doubles desde ahora, por que doubles y no float o long bueno en respuesta a esa pregunta tengo que los doubles son mucho mas faciles de manipular ademas de una buena mejora con las operaciones de numeros decimales 
por ello la clase de JARILD NeuralNetwork tiene que ser instaciada antes `NeuralNetwork red=new NeuralNetwork();` con ello lo siguiente que se debe hacer es usar el objeto red y sus propiedades que en este caso se trato de hacer mas simple.
una de estas propiedades biene dada una vez instaciada NeuralNetwork es poder usar en lo que corre la consola en un sentido se usa `red.iteracion=true ` para poder mostrar la iteracion en el progreso de la operacion tambien se tiene `red.MostrarEr=true;` que muestra mediante consola el error de la red neuronal ya entrenada, tambien si se busca ver en el proceso los errores que dan los diferentes intentos y entrenamiento se usa `red.MostrarErPro=true`.
En un sentido se usa `red.UPentre` para obtener los pesos y umbrales despues de haber entrenado a la red.
Para poder entrenar la red se usa `red.Neurona(activacion,x,y, topologia, lr,itera);`
* activacion parametro en el que se agrupa las diferentes activaciones que tendra cada capa definida
* x entradas de la nerona que tiene que ser sio si una matris de doubles
* y salida con la que se entrena la red.
* topologia parametro que se usa para definir la red siendo que cada columna es el numero de neruonas que biene por capa y el numero de columnas el numero de capas que hay en la red por ello activacion esta definido por topologia ya que por capa se evalua la activacion, una advertencia que quiero dar es que la ultima capa esta dada por el numero de columnas de y siendo que no dara el train si es lo contrio a lo ya definido.
 *lr o learning rate es el numero constante que define el espacio de saltos que tendra la neurona
 *itera un parametro que nos permite definir los ciclos de entrenamiento de la neurona
`red.run(entrada para evaluar con lo entrenado) `esta parte de codigo se usa para evaluar las difrentes entradas con los pesos ya entrenados 
 
