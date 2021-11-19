[**Índice**](Home) **> Plan de riesgos**


## 

<br>Pensar que cuando se inicia una actividad de cualquier índole, todo el proceso va a ser eficiente, correcto y que va a cumplir con una planificación que prevea todas las posibles variantes, es una _utopía_.

En la realización de cualquier proyecto, siempre van a existir contratiempos, aspectos no previstos por la planificación, fallos originados por la mano del hombre, errores fortuitos originados por los propios procesos tecnológicos, catástrofes imprevistas que puedan dañar los equipos o el software, y para ello, es buena práctica tener **planes de previsión y contingencia** que minimicen el impacto negativo que pueden ocasionar.

Para que los riesgos sean fácilmente registrados, hemos confeccionado una tabla que sirva de guía para poder describir de forma clara y concisa, algunos de los mayores riesgos que puedan dar al traste con el proceso creativo de este trabajo colaborativo.  

<p><br></p>

| Ámbito | Valor |
|---| ---|
| Entidad afectada | Quién o qué ha sido afectado por el problema |
| Descripción | Explicación concisa del posible riesgo |
|Prevención | Qué medidas se pueden usar de forma preventiva para minimizar o evitar el riesgo |
| Plan de contingencia | Qué se debe hacer si el riesgo se produce |
| Probabilidad | Porcentaje estimado de que ocurra el riesgo.<br><br>El rango de valoraciones de la probabilidad será:<br><br> <p align="center">Improbable: [0%-24%]; Infrecuente: [25%-49%];  Probable[50%-74%]; Frecuente: [75%-99%]; Seguro: [100%]</p> |
| Impacto | Cuantificación del perjuicio que produce el riesgo o retraso que llevaría solventarlo.<br><br>Se utilizará la siguiente fórmula:<br><br>Impacto = Probabilidad * Magnitud,<br>siendo la magnitud el tiempo de retraso que puede producir el riesgo.<br><br> Usaremos **días** como unidad de tiempo.<br><br>El rango de valoraciones será:<br><br><p align="center">Muy leve: (< 1]; Leve: (1-2] días; Moderado: (2-4] días; Grave: (4-5 días]; Crítico: (>5) días.</p>|


<br><br>A continuación, se expondrán algunos de los riesgos(no todos) que más preocupan al equipo de desarrollo de este proyecto en los diferentes ámbitos.


## <br>Planificación

| Ámbito | Valor |
|---| ---|
|Entidad afectada | **Diseño**|
| Descripción | Fallos en el diseño o el cliente(de existir, en nuestro caso podría ser el profesor) introduce nuevos requisitos al sistema. |
| Prevención | Realizar un profundo análisis sobre qué funcionalidades se van a desarrollar y adecuarlas a los requisitos del cliente(si existiese). <br>Además, revisión cada 4 semanas de la evolución del proyecto. |
| Plan de contingencia | Se realizará una reunión con el cliente(de existir), después se concretará otra entre los integrantes para evaluar la casuística del nuevo problema o exigencias. Finalmente, se diseñarán y se implementarán los nuevos cambios. |
| Probabilidad | **Infrecuente**. 40%<br>Generalmente, sucederá en una fase temprana del proyecto. |
| Impacto | **Grave**. <br>4,4 días de retraso. |

```
Cálculos:

Impacto = 40%* Magnitud
Magnitud = 1 día (reunión cliente)+1 día (reunión equipo)+2 días (diseño)+7 días (implementación y pruebas)]
Impacto = 40%*11 días<br>Impacto = 4,4 días

````



## <br>Técnicos

| Ámbito | Valor |
|---| ---|
| Entidad afectada | **Sistema de Gestión de Base de Datos(SGBD)** |
| Descripción | Corrupción o fallos en la base de datos |
| Prevención | Se realizarán copias de seguridad(backup) de la base de datos actual una vez a la semana los domingos. |
| Plan de contingencia | Se realizará un importado del backup de la base de datos realizada el domingo anterior al suceso. Se trabajará en introducir los cambios que se hubiesen perdido. |
| Probabilidad | **Improbable**. 20% |
| Impacto | **Moderado**. 2,8 días de retraso<br><br>Todos aquellos cambios en los datos o estructura de la base de datos hechos en el período comprendido entre el anterior backup(1 por semana) se han perdido. |

```
Cálculos:

Impacto = 20%*[7 días(caso pesimista)+7 días trabajo retrasado]
Impacto = 2,8 días

```


## <br>Gestión de Recursos Humanos

| Ámbito | Valor |
|---| ---|
| Entidad afectada | **Personal**|
| Descripción | Ausencias por enfermedad, exámenes, trabajo, etc... |
| Prevención | Entender que no todos los procesos creativos son perfectos, por lo tanto, en la fase de Planificación, establecer un porcentaje adicional de tiempo a cada tarea. |
| Plan de contingencia | Se redoblarán esfuerzos y se repartirá la tarea del compañero ausente, si se puede. |
| Probabilidad | **Probable**. 50% |
| Impacto | **Leve**. 2 días de retraso |

```
Cálculos:

Impacto = 50%*4 días de recuperación
Impacto = 2 días

```


<br><br>Cómo vivimos en una época marcada por una pandemia mundial como consecuencia de la propagación del coronavirus [COVID-19](https://es.wikipedia.org/wiki/COVID-19), sería razonable tenerlo previsto en el plan de riesgos.

| Ámbito | Valor |
|---| ---|
|Entidad afectada | **Personal**|
| Descripción | Cuarentena por enfermedad COVID-19 o por contacto con infectado. |
| Prevención | Entender que no todos los procesos creativos son perfectos, por lo tanto, en la fase de Planificación, establecer un porcentaje adicional de tiempo a cada tarea. |
| Plan de contingencia | Se redoblarán esfuerzos y se repartirá la tarea del compañero ausente obligatoriamente. |
| Probabilidad | **Probable**. 50% |
| Impacto | **Grave**. 6 días de retraso |
```
Cálculos:

Impacto = 50%*[1 día (diagnóstico) + 10 días (cuarentena) + 1 día (pruebas y confirmación de negativo)
Impacto = 6 días

```

# <br><p align="right">[[Volver al índice|Home]]</p>
