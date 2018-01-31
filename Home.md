Welcome to the bootloaders wiki!

# Bootloaders

Son programas sencillos cuya misión principal es cargar el kernel de un SO en memoria, para poder llevarlo acabo realizan las siguientes acciones.

* Localizar el kernel dentro del dispositivo de arranque elegido, necesita entender el sistema de particiones, la estructura que define al disco
* Preparar el entorno: depende del tipo de kernel y su complejidad. Puede necesitar cargar módulos, entender el formato de archivo del kernel u otros archivos necesarios para su carga, el modo de operación y direccionamiento de memoria, establecer direcciones para nuevas rutinas de interrupción, excepciones, paginación, niveles de seguridad
* Debe rechttps://github.com/lmanoarchilla/bootloaders/wiki/Home/_edit#dise%C3%B1o-del-cargadoroger el mapa de memoria y características de los dispositivos es posible que el kernel no haga uso de estos datos y los sobreescriba o cambie de dirección
* Necesita establecer una pila que no sobreescriba otros datos y que pueda ser localizada una vez termina la ejecución del bootloader

## Diseño del cargador

**Una etapa**: es cargado entero por la bios , un único archivo lleva a cabo todos los pasos gran parte se dedica a cargar estructuras en memoria y cabeceras del kernel, lo que deja poco espacio para el resto de funciones

**Varias etapas**: está formado por varios archivos, el primer código busca y da paso a los siguientes

**Mezclado**: divide el código en dos partes, la primera parte da paso a la siguiente mediante programación que se encuentra en el siguiente sector que se va a leer