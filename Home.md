# MÓDULO NFC (I2C)
### Universidad Nacional de Colombia

Cristhian Ferney Pulido Garcia

**Resumen: El presente documento describe el diseño del módulo NFC (I2C), uno de los cuatro módulos que componen el proyecto Candado inteligente; este diseño se realizó a partir de la implementación del protocolo de comunicación serial I2C, el cual se caracteriza por establecer dos vı́as de comunicación entre el maestro y uno o más esclavos, para este caso utilizamos una FPGA NEXYS4 como maestro y el controlador de comunicación de campo cercano (NFC) PN532/C1.**

### I. PROTOCOLO I2C
**¿Qué es I2C?**

El circuito Interintegrado I2C, es un protocolo de comunicación serial desarrollado por Phillips Semiconductors
en la década de los 80s, creado para poder comunicar varios chips al mismo tiempo dentro de los televisores.
Con el protocolo I2C podemos tener a varios maestros controlando uno o múltiples esclavos. Esto puede ser de
gran ayuda cuando se van a utilizar varios microcontroladores para almacenar un registro de datos hacia una sola
memoria o cuando se va a mostrar información en una sola pantalla.
El protocolo I2C utiliza sólo dos vı́as o cables de comunicación bidireccionales, SDA y SCL.
![1](https://user-images.githubusercontent.com/53351036/61974486-45b16480-afac-11e9-91dc-02668eb48938.jpg)

### ESPECIFICACIÓN DEL MODULO
el protocolo I2C envı́a información a través de una sola vı́a de comunicación. La información es enviada bit por
bit de forma coordinada en forma de mensajes. Los mensajes van divididos en tramas de datos. Cada mensaje
lleva un trama con una dirección la cuál transporta la dirección binaria del esclavo al que va dirigido el
mensaje, y una o más tramas que llevan la información del mensaje. El mensaje contiene condiciones de inicio
y paro, lectura y escritura de bits, y el bit ACK.

![2](https://user-images.githubusercontent.com/53351036/61974822-12bba080-afad-11e9-9bf4-4212ad493c6c.jpg)

### DIAGRAMA DE FLUJO

![5](https://user-images.githubusercontent.com/53351036/61977570-67aee500-afb4-11e9-8ab1-16e8493135fd.jpg)

### DESCRIPCIÓN DE ESTADOS 

* INIL: La vı́a SDA y SCL se mantienen en un nivel de voltaje Alto, por lo que bussy es cero. si inil pasa a un nivel alto, entonces cambio a estado START, sino se mantiene en el mismo estado.  
* START: la vía SDA cambia de un nivel de voltaje Alto a nivel Bajo, se carga el dato, contador es igual  7 y cambio a estado ADDRESS.
* ADDRESS: se sincroniza SCL con la señal de reloj y bussy pasa un nivel alto. Mientras contador sea diferente de 0, La vı́a SDA es el bit mas significativo del dato de entrada y se hace un corrimiento a la derecha del dato; cuando sea igual a 0 cambia a estado READ_ACK.
* READ_ACK:  Después de cada sección de información enviada en un mensaje, es decir, cuando contador sea cero, SDA pasa a alta impedancia. Si SDA esta en alto nivel, cambio a estado STOP, en caso contrario si el bit menos significativos del dato es 0 entonces cambio a estado WRITE_DATA, sino cambio a READ_DATA. contador vuelve a ser 7.
* WRITE_DATA: Mientras contador sea diferente de 0, La vı́a SDA envía el bit mas significativo del dato en registro y se hace un corrimiento a la derecha para este; cuando contador sea igual a 0 cambia a estado READ_ACK.
* READ_DATA: Mientras contador sea diferente de 0, La vı́a SDA recibe el bit mas significativo del dato en registro del periferico, cuyo dato corresponde a la salida data_out. cuanto contador sea 0 entonces cambio a estado STOP
* STOP: La salida SDA cambia a alto nivel y paso a estado INIL.

![3](https://user-images.githubusercontent.com/53351036/61975834-d0479300-afaf-11e9-987f-2acf92d03103.png)

### CAJA NEGRA

Es un elemento que se estudia desde el punto de vista de las entradas que recibe y las salidas o respuestas que produce, sin tener en cuenta su funcionamiento interno. De una caja negra nos interesará su forma de interactuar con el medio que le rodea entendiendo qué es lo que hace, pero sin dar importancia a cómo lo hace.
**ENTRADAS:**
* Clk.
* Rst.
* Enable.
* Addr. 

**SALIDAS**
* Ready.
* Sda.
* Scl.

![4](https://user-images.githubusercontent.com/53351036/61977461-23bbe000-afb4-11e9-8f14-8d4c2ddef119.jpg)

### PERIFERICOS

El J1 es una central de procesamiento dedicada para ser implementada en FPGAs. Su funcionamiento se fundamental
en una arquitectura de 16 bits, permite conectar los diferentes periféricos y manipularlos a través del software.
![6](https://user-images.githubusercontent.com/53351036/61977904-55817680-afb5-11e9-88ff-b78af6955e7e.jpg)

