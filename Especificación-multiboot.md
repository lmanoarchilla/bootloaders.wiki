Esto es una traducción propia de la especificación multiboot, no es una traducción oficial. 
*** 
"Basically, it specifies an interface between a boot 
loader and a operating system, such that any complying boot loader should be able to 
load any complying operating system. This specification does not specify how boot loaders 
should work — only how they must interface with the operating system being loaded" 
  
Básicamente, especifica una interfaz entre un gestor de arranque y un sistema operativo, de modo que cualquier gestor de arranque que cumpla con los requisitos debe poder cargar cualquier sistema operativo que cumpla los requisitos. Esta especificación no especifica cómo deberían funcionar los cargadores de arranque, solo cómo deben interactuar con el sistema operativo que se está cargando. 
  
## Arquitectura objetivo 
  
Está orientada principalmente a ordenadores, son más comunes y tienen una mayor variedad de de SO y cargadores. Sin embargo, puede extenderse a otras arquitecturas que necesiten una especificación de arranque y no tengan, una variación de esta especificación. Obviando los detalles específicos x86, puede ser adoptada para estas también. 
  
## Sistemas operativos abordados 
  
Esta especificación está dirigida a sistemas operativos gratuitos de 32 bits aunque puede adaptarse fácilmente sin cambiar la esencia de la misma. Linux es el primer SO para el que esta especificación fue diseñada, y los kernels y FreeBSD and NetBSD, Mach, and VSTa. Esperan que otros SO nuevos y propietarios la adopten y aprovechar los cargadores existentes. 
  
## Dispositivos de arranque 
  
Debería ser posible escribir cargadores capaces de cargar imágenes del SO de una gran variedad de dispositivos como disquetes, discos duros y a través de una red 
Los cargadores basados en disco pueden usar una variedad de técnicas para encontrar una imagen relevante o datos del módulo de arranque en un disco, igual que interpretar sistemas de ficheros específicos, usar listas de bloques precalculadas, cargar de una partición especial o incluso cargar desde otro SO. Igualmente, cargadores basados en red pueden usar distintos dispositivos y protocolos. 
  
Se espera que los cargadores de SO puedan ser creados para soportar múltiples mecanismos de carga, incrementando portabilidad, robustez, y facilidad de uso. 
  
## Configurar un sistema operativo durante la carga 
  
A veces es necesario aportar dinámicamente información de configuración durante la carga del sistema. La especificación no dicta como debe ser obtenida esta información, debería proporcionar un medio estándar para que el gestor de arranque pase dicha información al sistema operativo. 
  
## Facilitar el desarrollo de SO 
  
Las imágenes de SO deberían ser fáciles de generar. idealmente la imagen debería ser un archivo ejecutable de 32-bit en cualquier tipo de formato de archivo que el SO normalmente use. debería ser posible listar "símbolos" de ficheros objeto o desensamblar las imágenes como ejecutables normales. No deberían necesitarse herramientas especializadas para crear imágenes en un formato especial de ficheros. Esto puede significar intercambiar alguna información entre el sistema operativo y el cargador, esto es apropiado ya que la memoria usada por el cargador volverá a estar disponible para el SO una vez que termine la ejecución del cargador mientras que él código de la imagen debe permanecer en la memoria durante la ejecución del SO. El SO no debe preocuparse de cambiar al modo 32-bit inicialmente, ya que este código debe estar en el cargador para poder almacenar información del SO más allá del 1MB del direccionamiento real, forzar al SO a hacer esto dificulta mucho el desarrollo del mismo. 
  
Desafortunadamente existe una gran variedad de formatos de ficheros ejecutables en los SO libres tipo UNIX para PC, generalmente uno distinto por cada uno de ellos. la mayoría de los más relevantes usan una variedad del formato "out", pero algunos los han cambiado por "Elf". Es deseable que los cargadores no necesiten interpretar todos los tipos de formatos ejecutables que existen para poder cargar una imagen del SO, de esta manera volverían a ser cargadores específicos del SO. 
  
La especificación adopta el compromiso de solución a este problema, las imágenes de SO's compatibles con Multiboot deben contener una cabecera Multiboot "magic", esto permite cargar la imagen del SO sin tener que entender todos los posibles formatos de archivos ejecutables. Esta cabecera mágica no necesita estar al principio del archivo ejecutable, por lo cual las imágenes de los kernel pueden cumplir con el estándar del formato de su archivo ejecutable y además compatibles con la especificación Multiboot 
  
## Módulos de arranque 
  
Existen muchos tipos de kernel, muchos de ellos no tienen en sí mismos todos los mecanismos necesarios para llevar al SO a un estado completamente operativo, necesitan la presencia de módulos adicionales durante el proceso de arranque para acceder a dispositivos, montar sistemas de ficheros, etc. Estos módulos pueden ser integrados dentro de la imagen del SO a través del kernel, y la imagen resultante puede ser dividida aparate manualmente mientras el SO recibe el control, es siempre mucho más flexible, ahorra espacio y más conveniente para el SO y el usuario que el cargador se encargue de esto módulos independientes en primer lugar. 
  
la especificación provee un método estándar para que el cargador pueda indicar al SO que módulos han sido cargados y donde puede encontrarlos. los cargadores no tienen por qué soportar múltiples módulos de arranque, pero son alentados a ello, ya que algunos SO no podrían arrancar sin ellos. 
  
## Definiciones exactas de la especificación Multiboot 
  
Hay tres aspectos principales de una interfaz de carga de un cargador de imágenes de sistema operativos: 
  
1. El formato de una imagen del SO visto por un cargador 
2. El estado de la maquina cuando un cargador da paso al SO  
3. El formato de la información que el bootloader pasa al SO 
  
### Formato de la imagen del SO 

Una imagen del SO puede ser un archivo ejecutable de 32-bit en el formato estándar de un SO en particular, excepto que puede estar vinculado en una dirección de carga no predeterminada evitando cargarse en la parte más alta de la región I/O u otras áreas reservadas, además no debe usar bibliotecas compartidas y otras características similares. 
  
La imagen del sistema debe contener una cabecera adicional llamada cabecera Multiboot, además de las cabeceras usadas por la imagen del sistema. La cabecera Multiboot debe estar contenida en los primeros 8192 bytes de la imagen del sistema, debe tener alineamiento DWORD (32-bit). En general, debería estar lo más cercana al principio posible, puede incluirse en el principio del segmento de texto después de la cabecera real ejecutable. 
  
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
  
los campos 'magic','flags', 'checksum', están definidos en la sección "campos de la cabecera mágica", los campos ‘header_addr’, ‘load_addr’, ‘load_end_addr’, ‘bss_end_addr’ y ‘entry_addr’ en la sección campos de Dirección de la cabecera y ‘mode_type’, ‘width’, ‘height’ y ‘depth’ en campos gráficos de la cabecera. 
  
#### Campos mágicos de la cabecera 
**'magic'** es el número que identifica la cabecera, 0x1BADB002.

**'flags'** este campo identifica que características necesita del bootloader. 
  * Bits 0-15 Indica requerimientos, si el cargador no puede entender o cumplir los requerimientos debe ser indicado. Debe notificarlos al usuario y generar un error de carga de la imagen del SO. 

  * Bits 16-31 Indica características opcionales. si algunos campos de estos bits de este rango están activos pero el bootloader no los entiende, pueden ser ignorados y continuar con la ejecución. 
     
    * Bit 0 Si está activo, todos los módulos cargados a través del sistema operativo deben estar alineados en los límites de la pagina (4KB). Algunos sistemas operativos esperan poder asignar las páginas que contienen módulos de arranque directamente en un espacio de direcciones paginado durante el inicio, y por lo tanto necesitan que los módulos de arranque estén alineados con la página. 

    * Bit 1 Si está activo, la información sobre la tabla de modos de video debe estar disponible para el kernel. 

    * Bit 16 Si está activo, los campos en los offsets 12-28 en la cabecera Multiboot son válidos, y el cargador debe usarlos en vez de los campos de la actual cabecera ejecutable para calcular cuando cargar la imagen del SO. Esta información no necesita ser proporcionada si la imagen es en formato ELF o contiene la información de la dirección de carga dentro de la cabecera Multiboot; también pueden admitir directamente otros formatos ejecutables, como las variantes a.out particulares, pero no están obligados a hacerlo. 

**'checksum'** este campo es un valor de 32 bit sin signo, cuando se suma a los otros campos mágicos (es decir, "magic" y "flags"), debe tener un resultado de 32 bits sin signo de cero. 
  
#### Campos de direcciones de la cabecera Multiboot 
  
Todos los campos de direcciones habilitados por el flag del bit 16 son direcciones físicas. El significado de cada uno de ellos es el que sigue: 
  
**header_addr** 

Contiene la dirección que corresponde al principio de la cabecera Multiboot , la dirección física de memoria en la cual el valor mágico debería haberse cargado. Este campo sirve para sincronizar el mapeo entre los offset de la imagen del SO y las direcciones de memoria físicas. 

**load_addr** 

Contiene la dirección física del principio del segmento de texto. El offset en el archivo de imagen del SO en el cual comienza a cargarse es definido por el offset en el que fue encontrada la cabecera, menos (header addr - load addr). Load_addr debe ser menor o igual que la header_addr. 

**load_end_addr** 

Contiene la dirección física del final del segmento de datos. (load end addr - load addr) especifica cuanta información pueden ser cargados. esto implica que el segmento de txto y de datos debe ser consecutivo en la imagen del SO; esto es así para los formatos ejecutables a.out. Si este campo es cero, el cargador asume que los segmentos de datos y texto ocupan todo el archivo de imagen 

**bss_end_addr** 

Contiene la dirección física del final del segmento bss. El cargador inicializa esta área a cero, y reserva memoria que él ocupa para evitar cargar aquí módulos del cargador y otra información importante para el sistema operativo. Si el campo es cero el bootloader asume que el segmento bss no está presente. 

**entry_addr** 

La dirección física en la cual el bootloader debe hacer jump para comenzar a ejecutar el sistema operativo 

#### Campos de gráficos de la cabecera Multiboot 
  
Todos los campos de gráficos son habilitados por el bit 2 del flag. Ellos especifican el modo grafico preferido. Esto es solo un modo recomendado por la imagen del SO. Si el modo existe, el cargador debería  
establecerlo, cuando el usuario no especifica explícitamente un modo. De lo contrario, el gestor de arranque debería volver a un modo similar, si está disponible. 
  
El significado de cada uno es como sigue: 

**width** 

Contiene el número de columnas. Esto es especificado en pixeles en el modo gráfico, y en caracteres en el modo texto. El valor cero indica que la imagen del SO no tiene preferencias. 

**height** 

Contiene el número de líneas.  Esto es especificado en pixeles en el modo gráfico, y en caracteres en el modo texto. El valor cero indica que la imagen del SO no tiene preferencias. 

**depth** 

Contienen el número de bits por pixel en el modo gráfico, y cero en el modo texto. El valor cero indica que la imagen del SO no tiene preferencia.

### Estado de la maquina

Cuando el cargador invoca el SO de 32-bit, la maquina debe estar en el siguiente estado:

**EAX** Debe contener el valor mágico ‘0x2BADB002’; la presencia de este valor indica al SO que fue cargado en un cargador compatible Multiboot (ej. en oposición a cualquier otro cargador con el que pueda ser cargado el sistema operativo) 

**EBX** Debe contener la dirección física de 32-bit de la estructura de información Multiboot provista por el bootloader (mirar sección 3.3 [formato de la información de arranque). 

**CS** Debe un segmento de código lectura\ejecución de 32-bit con un offset de '0' y un límite ‘0xFFFFFFFF’. El valor exacto no está definido .

**DS ,ES, FS, GS, SS** Debe un segmento de datos lectura\ejecución de 32-bit con un offset de '0' y un limite ‘0xFFFFFFFF’. El valor exacto no está definido .

**A20 gate** debe estar habilitada.

**CR0**
 el bit 31 (PG) debe estar deshabilitado. El bit 0 (PE) debe estar habilitado. El resto de bits no están definidos. 

**EFLAGS** El bit 17 (VM) debe estar deshabilitado. el bit 9 (IF) debe estar deshabilitado. El resto de bits no están definidos.  

   El resto de bits de los registros del procesador y flags no están definidos esto incluye en particular: 

**ESP** La imagen del S= debe crear su propia pila tan pronto como la necesite. 

**GDTR** Incluso si los registros de segmento están definidos como se ha descrito anteriormente, la 'GDTR' debe ser invalida, así la imagen del SO no debe cargar ningún registro de segmento (incluso recargando los mismo valores) hasta que habilite su propia 'GDT'. 

**IDTR** La imagen del SO debe deshabilitar las interrupciones y habilitar su propia 'IDT' .

Sin embargo, el gestor de arranque debe dejar otro estado de la máquina en funcionamiento habitual, por ejemplo, como ha sido inicializado por la BIOS (o DOS, si es desde donde se carga el bootloader). En otras palabras, el sistema operativo debe permitir llamadas a la BIOS incluso después de ser cargado, siempre que no sobrescriba las estructuras de datos de la BIOS antes de hacerlo. Igualmente, el cargador debe dejar el PIC programado con los valores habituales BIOS/DOS, incluso si los cambios durante el cambio al modo 32-bit. 
  
### Formato de la información de arranque 

FIXME: divide este capítulo como en el capítulo "Formato de imagen del sistema operativo". 

Una vez que le damos paso al sistema operativo, el registro EBX contiene la dirección física de la estructura de datos de información de Multiboot, a través de ella el bootloader traspasa información vital al SO. El sistema operativo puede usar o ignorar cualquier parte de la estructura que escoja; toda la información que se pasa a través del cargador el solo de consulta. 

La estructura de información Multiboot y sus subestructuras relacionadas pueden ser emplazadas en cualquier lugar de la memoria por el cargador (con la exepcion de la memoria reservada para el kernel y módulos de arranque, por supuesto). Es responsabilidad del SO evitar sobrescribir la memoria de que la haya usado. 

El formato de la estructura de información Multiboot (como se definió hasta ahora) es la que sigue: 
  
```  
+-------------------+ 
| flags             | (required) 
+-------------------+ 
| mem_lower         | (present if flags[0] is set) 
| mem_upper         | (present if flags[0] is set) 
+-------------------+ 
| boot_device       | (present if flags[1] is set) 
+-------------------+ 
| cmdline           | (present if flags[2] is set) 
+-------------------+ 
| mods_count        | (present if flags[3] is set) 
| mods_addr         | (present if flags[3] is set) 
+-------------------+ 
| syms              | (present if flags[4] or  
|                   |             flags[5] is set) 
+-------------------+ 
| mmap_length       | (present if flags[6] is set) 
| mmap_addr         | (present if flags[6] is set) 
+-------------------+ 
| drives_length     | (present if flags[7] is set) 
| drives_addr       | (present if flags[7] is set) 
+-------------------+ 
| config_table      | (present if flags[8] is set) 
+-------------------+ 
| boot_loader_name  | (present if flags[9] is set) 
+-------------------+ 
| apm_table         | (present if flags[10] is set) 
+-------------------+ 
| vbe_control_info  | (present if flags[11] is set) 
| vbe_mode_info     |   
| vbe_mode          | 
| vbe_interface_seg | 
| vbe_interface_off | 
| vbe_interface_len | 
+-------------------+  
```

El primer longword indica la presencia y la validez de otros campos en la estructura de información Multiboot. Todos los bits no definidos deben establecerse a cero por el cargador. Cualquier conjunto de bits que el SO no entienda deberían ser ignorados. Así, los campos de 'flags' tienen la función de indicador de versión, permitiendo a la estructura de información Multiboot sera expandida en un futuro sin desestructurar nada. 

Si el bit 0 en los 'flags' está habilitado, entonces los campos 'men_* son validos.'mem_lower' y 'mem_upper' indican la cantidad de memoria baja y alta, respectivamente, en KB. 
La memoria baja inicia en la dirección 0, y la memoria alta empieza en la dirección 1 MB. El valor máximo posible para la memoria baja es 640 KB. El valor devuelto para la memoria alta es como máximo la dirección del primer espacio de memoria menos 1 MB. No se garantiza que sea este valor.

Si el bit 1 en la palabra ' flags' está habilitado, entonces el campo 'boot_device' es válido, e indica que desde que dispositivo BIOS de disco el bootloader a cargado la imagen del SO. Si la imagen no ha sido cargada desde un dispositivo de disco, entonces este campo no debe estar presente (el bit 3 debe estar deshabilitado). El SO puede usar este campo como pista para determinar su propio dispositivo de arranque, pero no es requerido. El campo 'boot_device' se presenta en cuatro subcampos de un byte de la siguiente manera: 

```
    +-------+-------+-------+-------+ 
    | part3 | part2 | part1 | drive | 
    +-------+-------+-------+-------+ 
```
El primer byte contiene el número de dispositivo de BIOS como lo entiende la interfaz de disco de bajo nivel INT 0x13: por ejemplo, 0x00 para el primer disco floppy o 0x80 para el primer disco duro. 
Los tres bytes restantes especifican la partición de arranque.'part1' especifica el nivel de partición más alto, 'part2' especifica una subpartición dentro del nivel más alto, etc. los números de las particiones siempre empiezan desde cero. Los bytes sin usar de las particiones deben establecerse a 0xFF. Como ejemplo, si un disco es particionado usando un esquema simple de partición DOS de un nivel, entonces 'part1' simple contienen el número de partición de tipos DOS, y 'part2' y 'part3' son ambas 0xFF. Otro ejemplo, si un disco se particiona primero en particiones de tipo DOS, y luego una de ellas es subdividida en varias particiones de tipo BSD, usando la estrategia de etiquetado de disco, entonces 'part1' contendría el número de partición DOS, 'part2' contendría la sub-partición a través de la partición DOS, y 'part3'es 0xFF. 

Si el bit 2 del Longword 'flas' está habilitado, el campo 'cmdline' es válido y contiene la dirección física de la línea de comandos para ser pasada al kernel. La línea de comandos es un string al estilo de C terminado en cero. 

Si el bit 3 de lo 'flags' está habilitado, entonces los campos 'mods' indican al kernel que módulos de arranque fueron cargados junto con la imagen del kernel , y donde pueden encontrarse. 'mods_count' contiene el número de módulos cargados; ' 'mods_count' puede ser cero, indicando que no fue cargado ningún módulo de arranque, incluso si el bit 1 de 'flags' está habilitado. cada estructura de modulo si fue el siguiente formato: 

```
+-------------------+ 
| mod_start         | 
| mod_end           | 
+-------------------+ 
| string            | 
+-------------------+ 
| reserved (0)      | 
+-------------------+ 
```

Los primeros dos campos contienen la dirección de comienzo y final del propio modulo, el campo 'strings' provee un string arbitrario para ser asociado con un módulo particular de arranque; es un string ascii terminado en cero, igual que la línea de comandos del kernel. El campo 'string' puede ser 0 si no hay ningún string asociado al módulo. habitualmente el string suele ser una línea de comandos (por ejemplo si el SO trata los módulos de arranque como programas ejecutables), o un pathname (por ejemplo si el SO trata los módulos de arranque como si fueran ficheros en un sistema de ficheros), pero su uso exacto es específico para el SO. El campo 'reserved' debe ser establecido a 0 por el cargador e ignorado por el SO. 

Atención: los bits 4 y 5 son mutuamente excluyentes.

Si el bit 4 en la palabra 'flags' es habilitado, entonces los siguientes campos en la estructura de información Multiboot que empiezan en el byte 28 son válidos: 

```
+-------------------+ 
| tabsize           | 
| strsize           | 
| addr              | 
| reserved (0)      | 
+-------------------+ 
```

Estos indican cuando la tabla de símbolos de una imagen del kernel a.out puede ser encontrada.' addr' es la dirección física del tamaño (4-byte Long sin signo) de un conjunto de strings ASCII terminados en cero (más sizeof(long sin signo) en este caso), y finalmente el conjunto de strings.'tabsize' es igual a su parámetro de tamaño (encontrado al principio de la sección de símbolos), y 'strsize' es igual al su parámetro tamaño (encontrado en el principio de la sección strings) de la siguiente tabla de strings a la cual la tabla de símbolos hace referencia. 'tabsize' puede ser 0, indica que no hay símbolos, incluso si el bit 4 en el word 'flags' esta habilitado. 

Si el bit 5 en el Word 'flags' está habilitado, entonces los siguientes campos de la estructura de información Multiboot que empiezan en el byte 28 son válidos: 

```
+-------------------+ 
| num               | 
| size              | 
| addr              | 
| shndx             | 
+-------------------+ 
```

Esto indica donde se encuentra la sección de la tabla de la cabecera de un kernel ELF, el tamaño de cada entrada, el número de entradas, y la tabla de strings usada como índice de nombres. Ellos corresponden a entradas 'shdr_*' (‘shdr_num’, etc.) en la especificación de la cabecera del programa del formato ejecutable y linkable (ELF)- todas las secciones son cargadas, y las direcciones fisicas de los campos de la sección de cabecera ELF hacen referencia donde están las secciones en memoria (referidas en la documentación i386 ELF para detalles sobre como leer las secciones de cabecera(s)). 'shdr_num' puede ser 0, indica que no hay símbolos incluso si el bit 5 en el word 'flags' está habilitado. 

Si el bit 6 en el word 'flags' está habilitado, entonces el campo 'mmap_*' es válido, e indica la dirección y el tamaño del buffer que contiene un mapa de memoria de la maquina proporcionado por la BIOS. 'mmap_addr' es la dirección, y 'nmap_length' es el tamaño total del buffer. el buffer consiste en uno o más pares tamaño/estructura ('size' es usado para saltar al siguiente par): 

```
+-------------------+ 
| size              | 
+-------------------+ 
| base_addr         | 
| length            | 
| type              | 
+-------------------+ 
```

Donde 'sizxe' es el tamaño de la estructura asociada en bytes, el cual puede ser mayor que el mínimo de 20 bytes.'base_addr' es la dirección de comienzo.'lenght' es el tamaño de la región de memoria en bytes. 'type' es la variedad del rango de direcciones representado, donde un valor de 1 indica ram disponible, y todos los otros valores indican actualmente un área reservada. 

El mapa provisto garantiza la lista de todas las RAM estándar que deberían estar disponibles para uso normal. 

si el bit 7 en 'flags' está activo, entonces el campo 'drivers_*' es válido, e indica la dirección física del de la primera estructura del primer disco y el tamaño de las estructuras del disco.'drives_addr' es la dirección, y 'drives_lenght' es el tamaño total de las estructuras del disco. 'drives_length' puede ser cero. Cada estructura de disco tiene el siguiente formato: 

```
+-------------------+ 
| size              | 
+-------------------+ 
| drive_number      | 
+-------------------+ 
| drive_mode        | 
+-------------------+ 
| drive_cylinders   | 
| drive_heads       | 
| drive_sectors     | 
+-------------------+ 
| drive_ports       | 
+-------------------+ 
```

El campo 'size' especifica el tamaño de esta estructura. El tamaño varía, dependiendo del número de puertos. El tamaño puede no ser igual a (10 + 2 * número de puertos), debido al alineamiento. 

El campo 'drive_number' contienen el número de disco dado por la BIOS. El campo 'drive_mode' representa el modo de acceso usado por el bootloader. Actualmente, los siguientes modos se definen: 

**0** Modo CHS(modo de direccionamiento tradicional cilindro/cabecera/sector). 
**1** Modo LBA(Modo de direccionamiento de bloque lógico). 

Los tres campos,'drive_cylindres','drive_heads' y 'drive_sectors', indica la geometría del disco detectado por la BIOS.'drive_cylinders' contiene el número de cilindros. 'drive_heads' contienen el número de cabezales. 'drive_sectors' contiene el número de sectores por track. 

El campo 'drive_ports' contiene el array de los puertos i/o usados por el disco en el código de la BIOS. El array consiste en cero o más enteros sin signo de dos bytes, y es terminado en en cero. El array puede contener cualquier número de puertos i/o que no pertenezcan al disco (tales como puertos de la controladora DMA).  

Si el bit 8 en 'flags' está activo, entonces el campo 'config_table' es válido, e indica la dirección de la tabla de configuración ROM devuelta por la llamada a la funcion GET CONFIGURATION DE LA bios. Si la llamada a la función falla, entonces el tamaño de la tabla debe ser cero.

Si el bit 9 en 'flags' está habilitado, el campo 'boot_loader_name' es valido contiene la dirección física del nombre de un gestor de arranque que arrancara el kernel. El nombre es un string terminado en cero de estilo-C normal. 

Si el bit 10 en 'flags'está activo, el campo 'apm_table' es válido y contiene la dirección física de la tabla APM definida a continuación: 

```
+----------------------+ 
| version              | 
| cseg                 | 
| offset               | 
| cseg_16              | 
| dseg                 | 
| flags                | 
| cseg_len             | 
| cseg_16_len          | 
| dseg_len             | 
+----------------------+ 
```

Los campos ‘version’, ‘cseg’, ‘offset’, ‘cseg_16’, ‘dseg’, ‘flags’, ‘cseg_len’, ‘cseg_16_len’, ‘dseg_len’ indica el número de versión, el segmento de código de modo protegido 32-bit, el  offset del entry-point, el segmento de código modo protegido 16-bits, el segmento de datos en modo protegido 16-bits, los flags, el tamaño del segmento de código en modo protegido 32-bits, el tamaño del segmento de código en modo protegido 16-bits, y el tamaño del segmento de datos modo protegido 16-bits, respectivamente. Solo el campo 'offset' son 4 bytes, y el resto 2 bytes. Mirar Especificación de la interfaz BIOS de Advanced Power Management (APM), para más información. 

Sí el bit 11 en 'flags' está activo, la tabla de gráficos está disponible. Esto solo debe hacerse si el núcleo ha indicado en el 'Multiboot Header' que acepta un modo gráfico. 
Los campos 'vbe_control_info' y 'vbe_mode_info' contienen la dirección física de la información de control VBE devuelta por la función 00h y la información de modo VBE devuelta por la funcion 01h, respectivamente. 

El campo 'vbe_mode' indica el modo de video actual en el formato especificado en VBE 3.0.

El resto de campos 'vbe_interface_seg', 'vbe_interface_off', y 'vbe_interface_len'  contiene la tabla del interfaz de modo protegido definido en 2.0+. Si esta información no está disponible, estos campos contienen zero. VBE 3.0 define otra interfaz de modo protegido que es incompatible con la anterior. Si desea utilizar la nueva interfaz de modo protegido, deberá encontrar la tabla usted mismo. 

Los campos para la tabla de gráficos son diseñados por VBE, pero los cargadores Multiboot pueden simular modos VBE y no-VBE, como si fueran modos VBE. 