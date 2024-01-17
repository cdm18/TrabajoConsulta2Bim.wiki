## Patrón Observer

### Que es
El patrón Observer es un patrón de comportamiento que establece una relación de dependencia uno a muchos entre objetos. Cuando un objeto (sujeto) cambia de estado, notifica y actualiza automáticamente a todos sus observadores registrados.

### Participantes Principales
- **Sujeto (Observable):** Objeto que mantiene una lista de observadores y notifica sobre cambios en su estado.
- **Observador:** Objeto que se registra para recibir notificaciones y reacciona a los cambios en el sujeto.

### Cláusulas Importantes
- **Registro:** Los observadores se registran en el sujeto.
- **Desregistro:** Los observadores pueden darse de baja para dejar de recibir notificaciones.

### Desacoplamiento
Proporciona un desacoplamiento eficiente entre el sujeto y los observadores, permitiendo que evolucionen independientemente.

### Granularidad de Notificación
Puede implementarse con granularidad fina (notificación específica) o gruesa (notificación de cualquier cambio).

### Contexto de Uso Común
- **Interfaces Gráficas:** Actualización de la interfaz de usuario basada en cambios en los datos.
- **Manejo de Eventos:** Gestión de eventos y acciones en sistemas interactivos.
- **Programación Reactiva:** Manejo de flujos de eventos asíncronos.

### Cuándo es Recomendable
- Cuando un cambio en el estado de un objeto debe afectar a otros objetos de manera eficiente.
- En sistemas donde la separación y desacoplamiento entre componentes es esencial.

### Ejemplos de Implementación
- Programación reactiva con bibliotecas como RxJava, RxJS.
- Manejo de eventos en GUIs usando patrones como MVC.

### Ventajas
- Desacoplamiento flexible.
- Escalabilidad al agregar nuevos observadores sin modificar el sujeto.

### Desafíos
- Posibilidad de generar notificaciones innecesarias si no se gestiona adecuadamente la granularidad de la notificación.





