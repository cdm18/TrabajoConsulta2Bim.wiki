### El patrón Observer define una dependencia de uno a muchos entre objetos, de manera que cuando un objeto (el sujeto) cambia su estado, automáticamente notifica y actualiza a todos los objetos dependientes (observadores) (GoF, 2023).

Esto encaja perfectamente con la naturaleza asíncrona y orientada a eventos de los sistemas reactivos. Los observadores actúan como consumidores de los flujos de datos o eventos emitidos por un sujeto, reaccionando a cada notificación de cambio, igual que en la programación reactiva los suscriptores reaccionan ante cada emisión desde las fuentes de datos (Bonér et al., 2014).

Así, el patrón Observer facilita desacoplar los emisores de datos de los consumidores en arquitecturas guiadas por eventos, volviéndolas resilientes, escalables y flexibles, justo como promueve el Manifiesto Reactivo.

![image](https://github.com/cdm18/TrabajoConsulta2Bim/assets/115649470/ec5928f1-1237-4ae4-9df1-8ec6c889cc44)

Una de las motivaciones clave detrás del patrón Observer en programación reactiva es desacoplar los componentes de un sistema permitiendo que emisores y consumidores de datos evolucionen independientemente (Reactive Programming, 2017).

### Al aplicar este patrón, la lógica que genera los datos se separa de aquella que reacciona a las actualizaciones de dichos datos. Por ejemplo, un servicio de precios de acciones emite valores sin conocer ni depender de las vistas de usuario que los muestran.

Esto permite cambiar los emisores o consumidores sin impactar al otro lado. También facilita reutilizar las partes por separado y en diferentes contextos. Por ejemplo, los datos de precios podrían mostrarse en sitios web, apps móviles, y programas de escritorio.

![image](https://github.com/cdm18/TrabajoConsulta2Bim/assets/115649470/bee97e57-9ec7-4f6b-a170-3da67ec22b46)

### El patrón Observer define una dependencia de uno a muchos entre objetos, de manera que cuando un objeto (el sujeto) cambia su estado, automáticamente notifica y actualiza a todos los objetos dependientes (observadores) (GoF, 2023).

Esto encaja perfectamente con la naturaleza asíncrona y orientada a eventos de los sistemas reactivos. Los observadores actúan como consumidores de los flujos de datos o eventos emitidos por un sujeto, reaccionando a cada notificación de cambio, igual que en la programación reactiva los suscriptores reaccionan ante cada emisión desde las fuentes de datos (Bonér et al., 2014).

Así, el patrón Observer facilita desacoplar los emisores de datos de los consumidores en arquitecturas guiadas por eventos, volviéndolas resilientes, escalables y flexibles, justo como promueve el Manifiesto Reactivo.

