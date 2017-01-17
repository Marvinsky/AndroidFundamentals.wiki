AsynTask: Se mueren con las actividades/fragmentos, son tareas cortas.

Service: 
* Un servicio es un componente de la aplicacion sin interfaz.
* Como componente de la aplicacion, se ejecuta en el HILO PRINCIPAL de la aplicacion
* Para usarlo en segundo plano, hay que crear un nuevo hilo dentro del servicio.
* Puede vincularse ("bind") a un activity.
* Se inician y se paran mediante intents, ya sean explicitos o de accion.
Es apto para aplicaciones como VOIP u otras que tengan que quedar permanentemente en segundo plano.

Apps: 
VOIP: Whatsapp, facebook. Ya que reciben llamadas en cualquier momento y tienen un servicio que siempre esta conectado y haciendo disponible su broadcast de servicio VOIP.