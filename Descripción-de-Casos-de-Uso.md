| **Nombre de Caso de Uso** | **Comprobar Disponibilidad** |
| ------------- | ------------- |
| Objetivo  | Revisar los espacios disponibles en los parqueaderos que forman parte del sistema  |
| Descripción  | El conductor puede comprobar que parqueaderos tienen espacios disponibles  |
| Actores | Conductor, Socio |
| Extends | |
| Include | |
| Pre condiciones | El actor debe poder acceder al sistema |
| Pos Condiciones | El conductor o el socio conocen los espacios disponibles |


| ** Nombre de Caso de Uso** | **Autorizar Recoleta de Datos** |
| ------------- | ------------- |
| Objetivo  | Recolectar todos los datos que se puedan obtener según el canal de información  |
| Descripción  | El conductor autoriza compartir la información que se pueda obtener por el canal de comunicación con el sistema  |
| Actores | Conductor |
| Extends | |
| Include | |
| Pre condiciones | El actor debe poder acceder al sistema |
| Pos Condiciones | El sistema es capaz de recolectar todos los datos sin comprometer la información personal |

		
| **Nombre de Caso de Uso** | **Activar Tarjeta** |
| ------------- | ------------- |
| Objetivo  | Activar una nueva tarjeta que obtiene un nuevo conductor  |
| Descripción | El conductor compra una nueva tarjeta que es activada en el sistema para que pueda acceder a los servicios de socio  |
| Actores | Socio |
| Extends | |
| Include | Activar servicios |
| Pre condiciones | El actor debe poder acceder al sistema |
| Pos Condiciones | El conductor cuenta con una tarjeta activa y tiene acceso a los servicios de socio |


| **Nombre de Caso de Uso** | **Recargar Tarjeta** |
| ------------- | ------------- |
| Objetivo  | Aumentar el saldo en la tarjeta  |
| Descripción  | El socio realizar una recarga en su tarjeta para incrementar el saldo disponible y poder parquear por más tiempo o usar un servicio  |
| Actores | Socio |
| Extends | |
| Include | |
| Pre condiciones | El socio debe contar con una tarjeta con saldo suficiente |
| Pos Condiciones | El sistema aumenta el monto recargado en la tarjeta|


| **Nombre de Caso de Uso** | **Reportar Pérdida** |
| ------------- | ------------- |
| Objetivo  | Desactivar tarjetas que han sido reportadas como pérdida o robo  |
| Descripción  | El socio reporta la pérdida de su tarjeta a través del sistema para que esta sea desactivada  |
| Actores | Socio |
| Extends | |
| Include | |
| Pre condiciones | El socio debe reportar la pérdida de su tarjeta |
| Pos Condiciones | La tarjeta reportada como perdida se encuentra desactivada |		



| **Nombre de Caso de Uso** | **Solicitar Servicio** |
| ------------- | ------------- |
| Objetivo  | Comprar los diferentes servicios ofrecidos por los parqueaderos  |
| Descripción  | El socio puede comprar los servicios que han agregado los parqueaderos utilizando la tarjeta  |
| Actores | Socio |
| Extends | |
| Include | Seleccionar Opciones, Informar Saldo |
| Pre condiciones | El socio debe tener una tarjeta con saldo suficiente |
| Pos Condiciones | Se disminuye el monto del valor del servicio en la tarjeta |		



| **Nombre de Caso de Uso** | **Reservar Parqueadero** |
| ------------- | ------------- |
| Objetivo  | Reservar un espacio disponible en un parqueadero	  |
| Descripción  | El socio tendrá la posibilidad de reservar durante 10 minutos un espacio en un parqueadero, sin embargo, esto no se cobra  |
| Actores | Socio |
| Extends | |
| Include | |
| Pre condiciones | El cliente debe tener activas las opciones de socio |
| Pos Condiciones | Existen una reserva en el sistema que durará 10 minutos |

