Welcome to the bootloaders wiki!

# Bootloaders
Son programas sencillos cuya misión principal es cargar el kernel de un SO en memoria, para poder llevarlo acabo realizan las siguientes acciones.

* Localizar el kernel dentro del dispositivo de arranque elegido, necesita entender el sistema de particiones, la estructura que define al disco
* Preparar el entorno: depende del tipo de kernel y su complejidad. Puede necesitar cargar módulos, entender el formato de archivo del kernel u otros archivos necesarios para su carga, el modo de operación y direccionamiento de memoria, establecer direcciones para nuevas rutinas de interrupción, excepciones, paginación, niveles de seguridad
* Debe recoger el mapa de memoria y características de los dispositivos es posible que el kernel no haga uso de estos datos y los sobreescriba o cambie de dirección
