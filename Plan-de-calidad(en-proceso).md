REQUISITOS: 
<html>
<body>
<!--StartFragment-->

OBJ-01 | Gestionar los productos y servicios para eventos festivos
-- | --
Descripción | El sistema deberá gestionar la información de los productos o servicios que ofrecen para eventos festivos, así como su disponibilidad, productos o servicios adquiridos, cancelaciones etc.
Estabilidad | alta
Comentarios | Se le asignarán una cierta cantidad de puntos por cada adquisición de algún producto o servicio

<!--EndFragment-->
</body>
</html>
Entradas 
<html>
<body>
<!--StartFragment-->
|**Nombre** | **Fuente**|
|-- | --|
|Plan de Desarrollo: 
|Descripción del Producto 
|Entrevistas 
|Equipo de trabajo 
|Definición de requerimientos 
|Validación con el cliente  | Administración de Proyectos Específicos
<!--EndFragment-->
</body>
</html>



Salidas 
<html>
<body>
<!--StartFragment-->
Nombre | Descripción | Destino
-- | -- | --
Documento de especificación de requerimientos (DRS) | Introducción:  El siguiente sistema consiste en una plataforma online enfocada a la web 3.0 para ofrecer servicios y productos referente a eventos festivos donde las personas que se dediquen a organizar este tipo de eventos puedan encontrar todo lo que lleguen a requerir para los mismos, de igual manera personas que se dediquen a brindar cualquier tipo de producto o servicio podrán tener la oportunidad de anunciarse y de ser contactados por algún cliente que requiera de alguno de ellos.  Descripción de requerimientos: * Funcionales:  Ingresar Datos del usuario Baja del usuario Actualizar datos del usuario Buscar usuario Verificar cuenta del usuario Identificación del usuario  Interfaz con usuario:  El diseño de la web está cuidadosamente diseñado para hacer que la navegación y el uso de su producto sean más intuitivos y atractivos para los usuarios, lo que a su vez puede mejorar su satisfacción y la probabilidad de que lo utilicen con frecuencia.  Eficiencia:  Alta de usuario  Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Baja de usuarios Frecuencia esperada: 1 veces/ mes Rendimiento: 1 segundos Actualizar datos del usuario Frecuencia esperada: 2 veces/ mes Rendimiento: 5 segundos Buscar Usuarios Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Verificar cuenta de usuario: Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Identificación de usuario Frecuencia esperada: 50 veces/ día Rendimiento: 5 segundos Registro de datos del evento Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Eliminar datos del evento: Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Actualizar datos del evento: Frecuencia esperada: 3 veces/ mes Rendimiento: 5 segundos Buscar Evento: Frecuencia esperada: 1 veces/ día Rendimiento: 1 segundos Autorizar evento: Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Dar de baja el evento: Frecuencia esperada: 10 veces/ día Rendimiento: 5 segundos Buscar eventos(clientes): Frecuencia esperada: 20 veces/ día Rendimiento: 1 segundos Identificación de eventos (proveedor): Frecuencia esperada: 1 veces/ día Rendimiento: 1 segundos Calendarización del evento (cliente): Frecuencia esperada: 1 veces/ día Rendimiento: 1 segundos Pago del evento(cliente) Frecuencia esperada: 1 veces/ día Rendimiento: 1 segundos | Administración del proyecto Festividad3.0

<!--EndFragment-->
</body>
</html>

ANÁLISIS Y DISEÑO 

Salidas: 
<html>
<body>
<!--StartFragment-->
Nombre | Descripción | Destino
-- | -- | --
Análisis y Diseño | Arquitectónica: El sistema está dividido en diversos componentes que ayuda al mejor funcionamiento del mismo.  Pantalla de inicio de la dapp. En la pantalla principal se muestra la primera parte para que el usuario cree o vincule su cuenta Internet identity.  Ver perfil. Se muestra el menú desplegable de usuario en cada ventana, este componente es útil para mostrar el perfil de cada usuario registrado en la plataforma.  Soporte. La parte del soporte se trata de una ventana que brinde ayuda al usuario respecto al uso de la plataforma.  Servicios. Este componente se refiere a una pestaña dentro de la plataforma la cual muestra los servicios de fiestas y eventos que se ofrecen.  Perfil de usuario. Esta ventana también es un componente de la plataforma el cual se encarga de mostrar el perfil del usuario de esta misma.  Configuración. En la pestaña de la configuración se muestran las opciones del menú de configuración del usuario, la cual nos ofrece las opciones de borrar cuenta, cambiar nombre, el correo y la opción de cambiar tema, es decir, personalizar dicha cuenta.  Billetera. Este apartado muestra los tokens que tanto proveedor como cliente han acumulado con sus servicios, de igual manera se ofrecen las opciones de canjear los tokens y así mismo comprar tokens, para el mismo beneficio del usuario.  Proveedores. Este componente muestra las opciones que los proveedores ofrecen y más información acerca de ellos.  Proveedor. Al elegir algún servicio del apartado de servicios se muestra una ventana con los diversos proveedores encargados de brindar el servicio seleccionado, estos perfiles se ordenan de acuerdo a la mejor calificación y a las mejores reseñas.  Perfil del proveedor. Se muestra la pantalla del perfil del proveedor donde se muestra información respecto a los datos personales y los servicios o productos que este ofrece.  Configuración de perfil de usuario. En este apartado se muestra el nombre de usuario, el email y algunas opciones para hacerle ajustes a la cuenta también se muestran dos apartados para ofertar servicios si se trata de algún proveedor y otro apartado de acerca de.  Reservaciones. También se encuentra un componente para el paso final de una compra y es la parte de las reservaciones donde se muestra el servicio que se contrató la fecha y hora para finalmente mostrar el total a pagar. | Administración de Proyectos Específicos
  |   |  

<!--EndFragment-->
</body>
</html>

Construcción
<html>
<body>
<!--StartFragment-->
Nombre | Descripción | Destino
-- | -- | --
Componente | Canister:  Se trata de un contrato inteligente dentro del protocolo Internet Computer este contrato tambien es conocido como canister. Un canister contiene tanto el código fuente como el estado del software. El código fuente de un recipiente se compila en un módulo WebAssembly y se asocia con un módulo de memoria estable. | Administración de Proyectos Específicos
Software | Motoko WSL Visual Code
Configuración de software | El canister se está trabajando en Visual Studio ocupando un lenguaje de proramación mejor conocido como Motoko este canister se despliega ocupando WSL.

<!--EndFragment-->
</body>
</html>


Diagrama de flujo
![image](https://github.com/SistemasTecTlaxiaco/Festividad_3.0/assets/71903972/0cd5dbec-6eec-4731-bacb-bfd285c865bf)
Ilustración  Diagrama de flujo 
