Campo | Información
-- | --
Autor | Diego/ Juan
Nombre | Enviar alertas del sistema al jugador
Descripción | Mostrar mensajes de alerta en la aplicación Informar al jugador mediante alertas según las acciones realizadas: Categoría no válida: Si el jugador intenta inscribirse en un entrenamiento o partido que no corresponde a su categoría de edad, mostrar una alerta indicando que no cumple con la edad necesaria, aunque tenga una suscripción activa. Partido/Entrenamiento programado con éxito: Si el jugador tiene una suscripción activa y está en la categoría correcta, confirmar el registro exitoso con un mensaje de éxito. Partido/Entrenamiento no agendado - Renovar suscripción: Si el jugador no tiene una suscripción activa, mostrar un mensaje indicando que debe renovar su suscripción para poder agendar entrenamientos o partidos.
Datos salida | Se muestra una alerta correspondiente al la salida de la solicitud programar Entreno/Partido según las condiciones del jugador como edad y estado de la membresía.
Actor | Jugador
Requerimiento base | RQ-04, RQ-05
Precondiciones | Estas pueden variar dependiendo de el estado del jugador teniendo en cuenta condiciones como la edad y el estado de su membresia.
Postcondiciones | N/A
Mockup |  ![image](https://github.com/user-attachments/assets/62b8c9c2-52a8-4a91-9702-715c025cb296)