| **Nombre de Caso de Uso** | **Comprobar Disponibilidad** |
| ------------- | ------------- |
| Objetivo  | Revisar los espacios disponibles en los parqueaderos que forman parte del sistema  |
| Descripción  | El conductor puede comprobar que parqueaderos tienen espacios disponibles  |
| Actores | Conductor, Socio |
| Extends | |
| Include | |
| Pre condiciones | El actor debe poder acceder al sistema |
| Pos Condiciones | El conductor o el socio conocen los espacios disponibles |


|** Nombre de Caso de Uso** | **Autorizar Recoleta de Datos** |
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
