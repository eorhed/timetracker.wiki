[**Índice**](Home) > [**Diseño e implementación**](Diseño-e-implementación)
  **> Implementación**

##

En esta sección, explicaremos brevemente en lenguaje **pseudocódigo**, uno de los algoritmos claves en la aplicación Timetracker. 

<br>Al cargar la página _trackear.php_ desencadena en las siguiente secuencia de acciones:


1. Cargar las actividades del usuario que tienen tareas asignadas a las actividades

2. Cargar lista de tareas de la actividad marcada como seleccionada por defecto

3. > repetir

> *  Si usuario selecciona otra actividad
> *  Cargar lista de tareas de la actividad

4. > fin repetir

3. Usuario selecciona la tarea de la actividad seleccionada

5. Usuario pulsa Comenzar y el proceso seguimiento comienza a contar el tiempo

6. Si el usuario pulsa pausa se para el cronómetro
7. Si no, el tiempo sigue contando

8. Si usuario pulsa botón finalizar y guardar:
    > Se guarda el registro de seguimiento (idactividad, idtarea, fecha_inicio, fecha_fin, duracion) en BD

9. Si usuario pulsa Nuevo seguimiento
   > repetir desde 5

# <br><p align="right">[[Volver atrás|Diseño-e-implementación]]</p>