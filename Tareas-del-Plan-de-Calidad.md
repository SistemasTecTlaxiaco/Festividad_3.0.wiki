REQUISITOS: 

Entradas 
<html>
<body>
<!--StartFragment-->

Nombre | Fuente
-- | --
Plan de desarrollo:  <br>• Descripción del Producto <br>• Entrevistas <br>• Equipo de trabajo <br>• Definición de requerimientos <br>• Validación con el cliente | Administración de proyectos específicos
<!--EndFragment-->
</body>
</html>

Tabla 31 Entradas de la fase de requisitos


Salidas 
<html>
<body>
<!--StartFragment-->

Nombre | Descripción | Destino
-- | -- | --
Documento de especificación de requerimientos (DRS) | Introducción:  El siguiente sistema consiste en una plataforma online enfocada a la web 3.0 para ofrecer servicios y productos referente a eventos festivos donde las personas que se dediquen a organizar este tipo de eventos puedan encontrar todo lo que lleguen a requerir para los mismos, de igual manera personas que se dediquen a brindar cualquier tipo de producto o servicio podrán tener la oportunidad de anunciarse y de ser contactados por algún cliente que requiera de alguno de ellos.  <br><br>Descripción de requerimientos: <br>* Funcionales:  <br>Ingresar Datos del usuario <br>Baja del usuario <br>Actualizar datos del usuario <br>Buscar usuario <br>Verificar cuenta del usuario <br>Identificación del usuario  <br><br>Interfaz con usuario:  El diseño de la web está cuidadosamente diseñado para hacer que la navegación y el uso de su producto sean más intuitivos y atractivos para los usuarios, lo que a su vez puede mejorar su satisfacción y la probabilidad de que lo utilicen con frecuencia.  <br>Eficiencia:  <br>Alta de usuario  <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Baja de usuarios <br>Frecuencia esperada: 1 veces/ mes <br>Rendimiento: 1 segundos <br><br>Actualizar datos del usuario <br>Frecuencia esperada: 2 veces/ mes <br>Rendimiento: 5 segundos <br><br>Buscar Usuarios <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Verificar cuenta de usuario: <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Identificación de usuario <br>Frecuencia esperada: 50 veces/ día <br>Rendimiento: 5 segundos <br><br>Registro de datos del evento <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Eliminar datos del evento: <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Actualizar datos del evento: <br>Frecuencia esperada: 3 veces/ mes <br>Rendimiento: 5 segundos <br><br>Buscar Evento: <br>Frecuencia esperada: 1 veces/ día <br>Rendimiento: 1 segundos <br><br>Autorizar evento: <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Dar de baja el evento: <br>Frecuencia esperada: 10 veces/ día <br>Rendimiento: 5 segundos <br><br>Buscar eventos(clientes): <br>Frecuencia esperada: 20 veces/ día <br>Rendimiento: 1 segundos <br><br>Identificación de eventos (proveedor): <br>Frecuencia esperada: 1 veces/ día <br>Rendimiento: 1 segundos <br><br>Calendarización del evento (cliente): <br>Frecuencia esperada: 1 veces/ día <br>Rendimiento: 1 segundos <br><br>Pago del evento(cliente) <br>Frecuencia esperada: 1 veces/ día <br>Rendimiento: 1 segundos | Administración del proyecto Festividad3.0

<!--EndFragment-->
</body>
</html>

Tabla 32 Salidas de la fase de requisitos

ANÁLISIS Y DISEÑO 

Salidas: 
<html>
<body>
<!--StartFragment-->

Nombre | Descripción | Destino
-- | -- | --
Análisis y Diseño | Arquitectónica: <br>El sistema está dividido en diversos componentes que ayuda al mejor funcionamiento del mismo.  <br><br>Pantalla de inicio de la dapp. <br>En la pantalla principal se muestra la primera parte para que el usuario cree o vincule su cuenta Internet identity.  <br><br>Ver perfil. <br>Se muestra el menú desplegable de usuario en cada ventana, este componente es útil para mostrar el perfil de cada usuario registrado en la plataforma.  <br><br>Soporte. <br>La parte del soporte se trata de una ventana que brinde ayuda al usuario respecto al uso de la plataforma.  <br><br>Servicios. <br>Este componente se refiere a una pestaña dentro de la plataforma la cual muestra los servicios de fiestas y eventos que se ofrecen.  <br><br>Perfil de usuario. <br>Esta ventana también es un componente de la plataforma el cual se encarga de mostrar el perfil del usuario de esta misma.  <br><br>Configuración. <br>En la pestaña de la configuración se muestran las opciones del menú de configuración del usuario, la cual nos ofrece las opciones de borrar cuenta, cambiar nombre, el correo y la opción de cambiar tema, es decir, personalizar dicha cuenta. <br><br>Billetera. <br>Este apartado muestra los tokens que tanto proveedor como cliente han acumulado con sus servicios, de igual manera se ofrecen las opciones de canjear los tokens y así mismo comprar tokens, para el mismo beneficio del usuario.  <br><br>Proveedores. <br>Este componente muestra las opciones que los proveedores ofrecen y más información acerca de ellos.  <br><br>Proveedor. <br>Al elegir algún servicio del apartado de servicios se muestra una ventana con los diversos proveedores encargados de brindar el servicio seleccionado, estos perfiles se ordenan de acuerdo a la mejor calificación y a las mejores reseñas.  <br><br>Perfil del proveedor. <br>Se muestra la pantalla del perfil del proveedor donde se muestra información respecto a los datos personales y los servicios o productos que este ofrece.  <br><br>Configuración de perfil de usuario. <br>En este apartado se muestra el nombre de usuario, el email y algunas opciones para hacerle ajustes a la cuenta también se muestran dos apartados para ofertar servicios si se trata de algún proveedor y otro apartado de acerca de.  <br><br>Reservaciones. <br>También se encuentra un componente para el paso final de una compra y es la parte de las reservaciones donde se muestra el servicio que se contrató la fecha y hora para finalmente mostrar el total a pagar. | Administración de Proyectos Específicos

<!--EndFragment-->
</body>
</html>

Tabla 33 Salidas de la fase de análisis y diseño

Construcción
<html>
<body>
<!--StartFragment-->

Nombre | Descripción | Destino
-- | -- | --
Componente | Canister:  <br>Se trata de un contrato inteligente dentro del protocolo Internet Computer este contrato tambien es conocido como canister. <br>Un canister contiene tanto el código fuente como el estado del software. El código fuente de un recipiente se compila en un módulo WebAssembly y se asocia con un módulo de memoria estable. | Administración de Proyectos Específicos
Software | •Motoko <br>•WSL <br>•Visual Code
Configuración de software | El canister se está trabajando en Visual Studio ocupando un lenguaje de proramación mejor conocido como Motoko este canister se despliega ocupando WSL.

<!--EndFragment-->
</body>
</html>

Tabla 34 Salidas de la fase de construcción