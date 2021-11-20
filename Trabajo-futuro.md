[**Índice**](Home) > [**Conclusiones**](Resumen-de-las-conclusiones)
  **> Trabajo futuro**
>* [[Resumen de las conclusiones|Resumen-de-las-conclusiones]]
>* [[Conclusiones y aprendizaje|Conclusiones-y-aprendizaje]]
>* [[Recursos y licencias de uso|Recursos-y-licencias]]

##

<br>El sistema que hemos desarrollado invita a pensar en futuras expansiones. Mejorarlo haciéndolo más potente, con mayores funcionalidades, más seguro, que pueda ser ejecutado en más sistemas...

Alguna de las mejoras que podríamos desarrollar, es por ejemplo la creación de una sección de **calendario**, que permita hacer planificación de tareas y seguimiento del tiempo de las mismas de forma visual. 

<br>Adicionalmente, sería una práctica aconsejable llegar al máximo número de sistemas. Es decir, realizar una **portabilidad** de nuestra aplicación para que pueda usarse por ejemplo en un smartphone junto con el smartwatch, que simplemente pulsando el reloj empiece a registrar el tiempo de una salida de footing por el parque. Nuestra aplicación ya funciona correctamente en estos sistemas, pero sería recomendable crear nuevas funcionalidades únicas para estos nuevos sistemas. En el caso de usar el smartwatch mientras corres, que pueda registrar el trayecto en un mapa.

<br>Una de las acciones casi obligatorias, podría ser **mejorar la seguridad** del sistema e implementar nuevos métodos de protección de los datos(sólo ciframos la clave, más la seguridad básica que aporta un Sistema de Gestión de Bases de Datos o SGBD), así como mejorar el sistema contra hackers o acciones malintencionadas. 
En nuestro sistema estamos blindados por ejemplo contra la inyección SQL, que consiste en introducir caracteres especiales que puedan escapar las instrucciones como “/”, “;”, seguido la inyección de cadenas como  “Where true” dentro de los campos de los formularios que cambien la programación del sistema. Para protegernos de ello, usamos una fuerte validación en Javascript en el lado del cliente o con PHP en el lado del servidor. Pero no sabemos qué tipo de prácticas maliciosas se utilizarán en el futuro. 

<br>Otras funcionalidades que se podrían agregar, podrían ser la gestión de equipos de desarrollo o empresas, seguimiento de los ingresos de las tareas, balances, etc…
Para evitar futuros problemas legales, se podría estudiar a fondo la ley _[Regulación General de Protección de Datos](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjk_uP00qf0AhVGM-wKHf0eBFIQFnoECAkQAQ&url=https%3A%2F%2Fwww.boe.es%2Fdoue%2F2016%2F119%2FL00001-00088.pdf&usg=AOvVaw1UcBdJy5GWFlQ1LwaaW4Vy)_(RGPD) y la _[Ley de Servicios de la Sociedad de la Información](https://lssi.mineco.gob.es/Paginas/index.aspx)_(LSSI), y blindar nuestra aplicación aún más frente a esta **legislación**. Ejercer un mayor control sobre la protección de la privacidad del usuario, comercialización(o no) de sus datos, seguimiento de sus actividades dentro del sistema, etc...

<br>A veces se piensa que todas las personas somos iguales y somos capaces de hacer las mismas acciones. Pero en realidad, esto no es así. También hay personas que tienen necesidades especiales, y podríamos adaptar nuestro sistema para garantizar su inclusión. Garantizar cierto grado de **accesibilidad**. Desarrollar la aplicación para que modifique sus colores para una persona con daltonismo, agregar sistema de reconocimiento y lectura mediante audio para personas invidentes, capacidad de usar ciertos tipos o tamaños de fuentes, cambiar el tema de la aplicación, etc… Serían prácticas altamente recomendables. A fin de cuentas, garantizar algo de **personalización** hacia el usuario de la aplicación. 



# <br><p align="right">[[Volver al índice|Home]]</p>