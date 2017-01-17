START_STICKY: Crea de nuevo el servicio despues de haber sido destruido por el sistema. En este caso llamara a onStartCommand() referenciando un intent nulo.

START_REDELIVER_INTENT: Crea de nuevo el servicio si el sistema lo destruyo. A diferencia de START_STICKY, esta vez si se retoma el ultimo intent que recibio el servicio.