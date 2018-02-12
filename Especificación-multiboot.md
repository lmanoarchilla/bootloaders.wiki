Esto es una traducción propia de la especificación multiboot, no es una traducción oficial.
***
"Basically, it specifies an interface between a boot
loader and a operating system, such that any complying boot loader should be able to
load any complying operating system. This specification does not specify how boot loaders
should work — only how they must interface with the operating system being loaded"

Básicamente, especifica una interfaz entre un gestor de arranque y un sistema operativo, de modo que cualquier gestor de arranque que cumpla con los requisitos debe poder cargar cualquier sistema operativo que cumpla los requisitos. Esta especificación no especifica cómo deberían funcionar los cargadores de arranque, solo cómo deben interactuar con el sistema operativo que se está cargando.

## Arquitectura objetivo

Está orientada principalmente a ordenadores, son más comunes y tienen una mayor variedad de de SO y cargadores. Sin embargo, puede extenderse a otras arquitecturas que necesiten una especificación de arranque y no tengan, una variación de esta especificación. Obviando los detalles especificos x86, puede ser adoptada para estas tambien.

## Sistemas operativos abordados

Esta especificación está dirigida a sistemas operativos gratuitos de 32 bits aunque puede adaptarse facilmente sin cambiar la esencia de la misma. Linux es el primer SO para el que esta especificación fue diseñada, y los kernels y FreeBSD and NetBSD, Mach, and VSTa. Esperan que otros SO nuevos y propietarios la adopten y aprovechar los cargadores existentes.

## Dispositivos de arranque

Deberia ser posible escribir cargadores capaces de cargar imágenes del SO de una gran variedad de dispositivos como disquetes, discos duros y a través de una red
Los cargadores basados en disco pueden usar una variedad de tecnicas para enconmtrar una imagen relevcante o datos del modulo de arranque en un disco, igual que interpretar sistemas de ficheros especificos, usar listas de bloques precalculadas, caragar de una partición especialo incluso cargar desde otro SO. Igualmente , cargadores basados en red pueden usar distintos dispositivos y protocolos.

Se espera que los cargadores de SO puedan ser creados para soportar multiples mecanismos de carga , incrementando portabilidad, robusted, y facilidad de uso.

## Configurar un sistema operativo durante la carga

A veces es necesario aportar dinámicamente información de configuración durante la carga del sistema. La especificación no dicta como debe ser obtenida esta información,debería proporcionar un medio estándar para que el gestor de arranque pase dicha información al sistema operativo.

## facilitar el desarrollo de SO

Las imágenes de SO deberían ser fáciles de generar. idealmente la imagen debería ser un archivo ejecutable de 32-bit en cualquier tipo de formato de archivo que el SO normalmente use. debería ser posible listar "simbolos" de de ficheros objeto o desemsamblar las imágenes como ejecutables normales. No deberían necesitarse herramientas especializadas para crear imágenes en un formato especial de ficheros. Esto puede significar intercambiar alguna información entre el sistema operativo y el cargador, esto es apropiado ya que la memoria usada por el cargador volverá a estar disponible para el SO una vez que termine la ejecución del cargador mientras que ekl código de la imagen debe permanecer en la memoria durante la ejecución del SO. El SO no debe preocuparse de cambiar al modo 32-bit inicialmente, ya que este código debe estar en el cargador para poder almacenar información del SO más allá del 1MB del direccionamiento real, forzar al SO a hacer esto dificulta mucho el desarrollo del mismo.

Desafortunadamente existe una gran variedad de formatos de ficheros ejecutables en los SO libres tipo UNIX para PC, generalmente uno distinto por cada uno de ellos. la mayoria de los más relevantes usan una variedad del formato "out", pero algunos los han cambiado por "Elf". Es deseable que los cargadores no necesiten interpretar todos los tipos de formatos ejecutables que existen para poder cargar una imagen del SO, de esta manera volverian a ser cargadores específicos del SO.

La especificación adopta el compromiso de solucíon a este problema, las imagenes de SO's compatibles con multiboot deben contener una cabecera Multiboot "magica", esto permite cargar la imagen del SO sin tener que entender todos los posibles formatos de archivos ejecutables. Esta cabecera magica no necesita estar al principio del del archivo ejecutabñe, por lo cual las imagenes de los kernel pueden cumplir con el estantar del formato de  su archivo ejecutable y además compatibles con la especificación Multiboot

## Modulos de arranque

Existen muchos tipos de kernel, muchos de ellos no tienen en si mismos todos los mecanismos necesarios para llevar al SO a un estado completamente operativo, necesitan la presencia de modulos adicionales durante el proceso de arranque para acceder a dispositivos, montar sistemas de ficheros, etc. ÇEstos módulos pueden ser integrados dentro de la imagen del SO a traves del kernel, y la imagen resultante puede ser dividida aparate manualmente mientras el SO recibe el control, es siempre mucho más flexible, ahorra espacioy más conveniente para el SO y el usuario que el cargador se encargue de esto módulos independientes en primer lugar.

la especificación provee un método estandar para que el cargador pueda indicar al SO que módulos han sido cargados y donde puede encontrarlos. los cargadores no tienen por que soportar multiples módulos de arranque pero son alentados a ello, ya que algunos SO no podrían arrancar sin ellos.

## Definiciones exactas de la especificacion multiboot

Hay tres aspectos principales de una interfaz de carga de un cargador de imágenes de sistema operativos:

1. El formato de una imagen del SO visto por un cargador
2. El estado de la maquina cuando un cargador da paso al SO 
3. El formato de la información que el bootloader pasa al SO

### Formato de la imagen del SO

Una imagen del SO puede ser un archivo ejecutable de 32-bit en el formato estandar de un SO en particular, excepto que puede estar vinculado en una dirección de carga no predeterminada evitando cargarse en la parte más alta de la región I/O u otras areas reservadas, además no debe usar bibliotecas compartidas y otras características similares.

La imagen del sistema debe contener una cabecera adicional llamada cabecera multiboot, además de las cabeceras usadas por la imagen del sistema. La cabecera multiboot debe estar contenida en los primeros 8192 bytes de la imagen del sistema, debe tener alineamiento DWORD (32-bit). En general, debería estar lo mas cercana al principio posible, puede incluirse en el principio del segmento de texto después de la cabecera real ejecutable.

#### Diseño de la cabecera Multiboot

| Desplazamiento | Tipo | Campo | Observaciones |
|------  | ---- |----------- | -----|
| 0 | u32 | magic | requerido |
| 4 | u32 | flags| requerido |
| 8 | u32 | checksum | requerido|
| 12 | u32 | header_addr | si flags[16]está activo|
| 16 | u32 | load_addr | si flags[16]está activo|
| 20 | u32 | load_end_addr | si flags[16]está activo|
| 24 | u32 | bss_end_addr | si flags[16]está activo|
| 28 | u32 | entry_addr | si flags[16]está activo|
| 32 | u32 | mode_type | si flags[2]está activo|
| 36 | u32 | width | si flags[2]está activo|
| 40 | u32 | height | si flags[2]está activo|
| 44 | u32 | depth | si flags[2]está activo|

los campos 'magic','flags', 'checksum', están definidos en la seccion "campos  de la cabecera mágica" , los campos ‘header_addr’, ‘load_addr’, ‘load_end_addr’, ‘bss_end_addr’ y ‘entry_addr’ en la sección campos de Dirección de la cabecera y ‘mode_type’, ‘width’, ‘height’ y ‘depth’ en campos gráficos de la cabecera.

#### Campos mágicos de la cabecera
**'magic'**  es el número que identoifica la cabecera, 0x1BADB002.

**'flags'** este campo identifica que caracteristicas necesita del bootloader.

      _Bits 0-15_ Indica requerimientos, si el cargador no puede entender o cumplir los requerimientos debe ser indicado. Debe notificarlos al usuario y generar un error de carga de la imagen del SO.
      _Bits 16-31_ Indica características opcionales. si algunos campos de estos bits de este rango estan activos pero el bootloader no los entiende, pueden ser ignorados y continuar con la ejecución.
    

