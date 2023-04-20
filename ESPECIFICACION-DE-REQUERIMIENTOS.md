**1. REQUERIMIENTOS FUNCIONALES**
> * Registro de usuarios nuevos
> * Autenticación de usuarios registrados
> * Modificar sus datos personales
> * Publicar un producto, lo que provocaría un alta en el stock de productos ofrecidos
> * Ajuste de productos a ofrecer por el usuario: Alta, Baja, Modificación de productos, aquí puede publicar un producto para vender, trocar o ambas, le asigna categoría: hogar/automóvil, etc
> * Los usuarios pueden listar productos por categorías, por condición de oferta: vender/trocar
> * Trocar un producto a través de un Botón TROCAR
> * Comprar un producto a través de un Botón COMPRAR
> * Podrán ingresar al sistema sin registrarse, en condición de visitantes pudiendo solo ver los productos publicados sin ver los contactos de los oferentes
> * Cualquier usuario podrá denunciar un producto, exponiendo la causa por la que considera que no puede estar publicado en la pagina, a través de un botón DENUNCIAR, poniendo al producto en cuestión en estado Bloqueado.
> * El sistema bloqueara un usuario de forma automática, cuando tenga mas de dos denuncias
> * Debe permitir el ingreso de un usuario Administrador
> * El sistema debe permitir a un usuario Administrador desbloquear productos, usuarios, así como también bloquearlos
> * Debe dar la opción de ingresar sin registrarse, en condición de visitante
> * Realizar una operación de Venta con medios de pagos online


**2. REQUERIMIENTOS NO FUNCIONALES**
> * El sistema debe ofrecer una interfaz de uso intuitiva y sencilla.
> * La interfaz del usuario deberá de presentar un sistema de ayuda, facilitando el trabajo en cuanto al manejo del mismo.
> * El sistema garantizará a los usuarios un desempeño en cuanto a los datos almacenados en el sistema ofreciéndole una confiabilidad a esta misma.
> * El sistema tendrá que estar en funcionamiento las 24 horas los 7 días de la semana. Ya que es una página web diseñada para la carga de datos y comunicación con el stock en tiempo real.

**3. REQUERIMIENTOS EN SCRUM (HISTORIAS DE USUARIOS)**

#US01: Como Admninistrador quiero
> * Validarme como Administrador
> * Ver productos denunciados
> * Desbloquear productos denunciados que considere permitidos
> * Bloquear usuarios
> * Desbloquear usuarios

#US02: Como Usuario No Registrado quiero
> * Recorrer el sitio y ver todos los productos 
> * Registrarme en el sistema ReTrueque para poder operar
> * Denunciar un producto que considero no permitido
> * Recibir novedades y ofertas por EMail

#US03: Como Usuario Registrado quiero
> * Autenticarme en el sistema ReTrueque
> * Editar mis datos personales
> * Cambiar mi contraseña
> * Editar mis productos publicados
> * Trocar un producto de otro usuario por uno mio
> * Denunciar un producto que considero no permitido
> * Comprar un producto de otro usuario que esté a la venta
> * Ver datos de contacto de otro usuario
> * Listar productos por categorías,
> * Listar productos por condición de intercambio

#US04: Como Usuario Visitante quiero
> * Registrarme en el sistema ReTrueque
> * Ajustar stock
> * Trocar un producto de otro usuario por uno mio
> * Denunciar un producto que considero no permitido
> * Comprar un producto de otro usuario 