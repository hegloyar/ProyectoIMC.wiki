Propósito General de la Aplicación
Calcular el índice de masa corporal de los usuarios, permitiendo llevar un registro histórico de los cálculos.
Arquitectura de la Aplicación
Tecnologías Utilizadas
•	Lenguaje de Programación: Java Enterprise Edition
•	Entorno de Desarrollo Integrado (IDE): NetBeans
•	Sistema de Gestión de Base de Datos (DBMS): SQL Server Express
•	Herramienta de Administración de la Base de Datos: SQL Management Studio
•	Lenguaje de Marcado para las Vistas: HTML

Patrón de Diseño
•	Patrón de Arquitectura: Modelo-Vista-Controlador (MVC)
Descripción del Patrón MVC (Modelo-Vista-Controlador)
•	Modelo: Representa la lógica de negocio y los datos de la aplicación. En este caso, las clases de entidad como Usuario y CalculoIMC, así como las clases DAO como UsuarioDAO y CalculoIMCDao.
•	Vista: Responsable de presentar la información al usuario y de recoger la entrada del usuario. Las vistas se implementan principalmente con archivos HTML y JSP.
•	Controlador: Actúa como intermediario entre la vista y el modelo. En esta aplicación, los controladores son implementados como servlets, como RegistroServlet, LoginServlet, CerrarSesionServlet, y CalcularIMCServlet.




Clases de la Aplicación
La aplicación encuentra organizada de modo que respete el patrón Modelo-Vista-Controlador
Controlador
El Controlador actúa como intermediario entre la vista y el modelo. Procesa las entradas del usuario por ejemplo, datos de un formulario, realiza las operaciones correspondientes en el modelo o en la lógica de negocio, y luego dirige al usuario a la vista adecuada.
•	RegistroServlet: Maneja el registro de nuevos usuarios y el cálculo inicial del IMC.
•	LoginServlet: Maneja el inicio de sesión de usuarios existentes.
•	CerrarSesionServlet: Maneja el cierre de sesión de usuarios.
•	CalcularIMCServlet: Maneja el cálculo del IMC para usuarios logueados.
Vista
La Vista se encarga de presentar los datos al usuario de manera comprensible. En aplicaciones web MVC basadas en Java, la vista suele estar compuesta por archivos JSP o HTML que generan el contenido enviado al navegador del usuario.
•	index.html: Página de inicio con enlaces para registrarse o iniciar sesión.
•	registro.jsp: Formulario para el registro de nuevos usuarios.
•	login.jsp: Formulario para el inicio de sesión de usuarios existentes.
•	bienvenida.jsp: Página de bienvenida que muestra información del usuario, su historial de IMC y permite calcular un nuevo IMC.


Modelo
El Modelo representa la estructura de datos de la aplicación, así como la lógica de negocio que maneja la manipulación de estos datos.
•	Usuario: Representa a un usuario de la aplicación, incluyendo atributos como nombre, edad, sexo, etc.
•	CalculoIMC: Es una clase de modelo. Representa la estructura y los datos relacionados con un cálculo del IMC (Índice de Masa Corporal), como el valor del IMC, la fecha en que se realizó el cálculo y el estado nutricional del usuario




Clases DAO (Data Access Object)
La responsabilidad principal de una clase DAO es abstraer y encapsular el acceso a los datos, proporcionando una interfaz clara para la manipulación de los datos en la base de datos sin exponer los detalles de implementación subyacentes
•	UsuarioDAO: Maneja la interacción con la base de datos para las operaciones relacionadas con los usuarios.
•	CalculoIMCDao: Maneja la interacción con la base de datos para las operaciones relacionadas con los cálculos del IMC.
Base de Datos
Razonamiento Detrás del Diseño de la base de datos.
•	Separación de Entidades: Se crearon dos tablas principales, Usuarios y CalculosIMC, para separar claramente los datos de los usuarios de los cálculos del IMC. Esto sigue el principio de normalización de mantener la atomicidad de los datos y evitar la redundancia.
•	Relación Uno a Muchos: Cada usuario puede tener múltiples cálculos de IMC a lo largo del tiempo. La relación uno a muchos entre las tablas Usuarios y CalculosIMC permite registrar un historial de cálculos de IMC para cada usuario.
•	Clave Extranjera: La columna UsuarioID en la tabla CalculosIMC actúa como una clave extranjera que enlaza cada cálculo de IMC a un usuario específico en la tabla Usuarios. Esto asegura la integridad referencial entre las tablas.



Flujo de la Aplicación
1.	Inicio de la Aplicación:
•	El usuario accede a la página principal index.html donde se le presentan dos opciones: Registrarse e Iniciar Sesión.
2.	Registro:
•	Si el usuario es nuevo, selecciona Registrarse y es dirigido al formulario de registro registro.jsp.
•	El usuario completa el formulario con su nombre completo, nombre de usuario, edad, sexo, estatura, peso y contraseña.
•	Al enviar el formulario, se crea una nueva cuenta de usuario en la base de datos y se calcula el IMC inicial del usuario. Este cálculo se guarda en la base de datos junto con la fecha actual.
•	Después del registro, el usuario es redirigido automáticamente a la página de bienvenida bienvenida.jsp, donde se le muestra su IMC inicial y su estado nutricional.
3.	Inicio de Sesión:
•	Si el usuario ya tiene una cuenta, selecciona Iniciar Sesión y es dirigido al formulario de inicio de sesión login.jsp.
•	El usuario ingresa su nombre de usuario y contraseña.
•	Si las credenciales son correctas, el usuario es redirigido a la página de bienvenida bienvenida.jsp.
4.	Página de Bienvenida:
•	En la página de bienvenida, se muestra el nombre del usuario, la fecha actual y el historial de cálculos de IMC.
•	El usuario tiene la opción de calcular su IMC nuevamente ingresando su peso y estatura actuales en el formulario proporcionado.
•	Al enviar el formulario, se calcula el nuevo IMC y se actualiza el historial de IMC en la base de datos. La página se actualiza para mostrar el nuevo cálculo.
5.	Cerrar Sesión:
•	En cualquier momento, el usuario puede cerrar sesión utilizando el botón o enlace Cerrar Sesión disponible en la página de bienvenida.
•	Al cerrar sesión, la sesión del usuario se invalida y se le redirige a la página principal index.html.

