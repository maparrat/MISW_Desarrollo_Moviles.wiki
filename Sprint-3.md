## APK
[app-debug.zip](https://github.com/user-attachments/files/17967774/app-debug.zip)

## Tareas [HU06](HU06): 8 puntos
- Diseñar UI
- Crear xml
- Servicio coleccionista
- Programar el activity

## Tareas [HU07](HU07): 13 puntos
- Crear lógica permisos
- Diseñar UI
- Crear xml
- Servicio POST
- Programar el activity

## Tareas [HU08](HU08): 9 puntos
- Diseñar UI
- Crear xml
- Servicio PATCH
- Programar el activity

## Evidencias 
- [Semana 7](https://youtu.be/u0s09BWdQe8)
- [Semana 8](https://youtu.be/yMNgxyH1brM)

# Reflexión Sprint 2 - Historias de Usuario 3, 4 y 5

## Resumen

En el Sprint 1, el equipo de desarrollo completó con éxito todas las tareas asignadas para las historias de usuario  3, 4 y 5, logrando los objetivos previstos. Este segundo sprint fue crucial para establecer una base sólida en cuanto a la coordinación y los flujos de trabajo internos del equipo. La colaboración, el compromiso en las entregas destancando el respeto y la resolución de problemas con el acoapañamiento de los tutores.

## Observaciones

En este sprint, se observó una mayor fluidez en el trabajo gracias a la curva de aprendizaje adquirida en el sprint anterior. Esto permitió que tanto la distribución de tareas como su ejecución se realizaran de manera más eficiente y sin contratiempos. Además, el apoyo de los tutores fue fundamental, ya que contribuyó a optimizar los tiempos y resolver dudas de forma rápida. El equipo trabajó de manera más unida y colaborativa, lo que favoreció un ambiente de cooperación y un progreso constante a lo largo de todo el sprint, evitando las prisas de última hora.

## Lecciones Aprendidas

La experiencia de este primer sprint ofrece valiosas lecciones que pueden aplicarse en los ciclos futuros:
-Distribución Eficiente del Trabajo: La fluidez observada en este sprint demuestra la importancia de una adecuada distribución de tareas desde el inicio. Mantener un ritmo de trabajo constante y planificado permite evitar acumulaciones y garantizar un avance sostenido.
-Colaboración y Apoyo Activo: El trabajo colaborativo y el soporte de los tutores fueron clave para optimizar tiempos y superar desafíos rápidamente. Fomentar esta dinámica en los próximos sprints puede potenciar la eficiencia y el trabajo en equipo.
-Identificación Temprana de Bloqueadores: Reconocer y abordar bloqueadores desde las primeras etapas asegura un flujo continuo de trabajo y minimiza interrupciones que puedan retrasar el progreso.

## Compromisos
-Asegurarse de realizar un avance significativo en el desarrollo de código durante la primera semana del siguiente sprint.
-Gestionar los pull request maximo 1 dia.
-Hacer pull antes de trabajar.

## Acciones de mejora
-Comentar lineas de codigo ayuda a los compañeros.
-Porgramar las vistas lo más parecidas a los diseños

## Conclusión

El segundo sprint representó un avance significativo en la dinámica del equipo, consolidando las bases establecidas durante el primero. Se alcanzaron los objetivos establecidos para las historias de usuario 3, 4 y 5, destacando la mejora en la coordinación, el respeto mutuo y la colaboración activa. El aprendizaje obtenido en el sprint anterior permitió optimizar la distribución y ejecución de las tareas, generando un flujo de trabajo más eficiente y fluido.

El acompañamiento de los tutores resultó esencial para superar bloqueadores rápidamente y mejorar los tiempos de entrega, reforzando el compromiso y la unidad del equipo. Estas fortalezas, combinadas con las lecciones aprendidas y los compromisos adquiridos, brindan una excelente perspectiva para mantener un progreso constante y abordar los desafíos futuros con mayor eficacia.

El equipo continúa avanzando con una visión más clara y estrategias concretas para fortalecer su desempeño, apoyándose en acciones de mejora como la documentación del código, la programación acorde a los diseños y una gestión más eficiente de los pull requests. Este enfoque garantiza un crecimiento sostenido en los siguientes sprints.

# Burndown Chart
![image](https://github.com/user-attachments/assets/351b3f84-9025-40db-bf84-08c963e96faf)

# Analisis de Desempeño
### Perfilamiento de la Aplicación
- Nombre de Aplicación: VINILOS
- Objetivo principal es identificar cualquier problema que pueda afectar la experiencia del usuario 
- Para este perfilamiento se usó el panel profiler de Android Studio 

<img width="723" alt="image" src="https://github.com/user-attachments/assets/44c43d03-d441-45b1-b3a8-391d145066e6">

#### Actividades del sistema 

CPU Usage 

- Recorded tasks: System Trace 

- Tiempo de prueba: 1”28  

- Uso minimo 0% 

- Uso maximo 40% 

<img width="720" alt="image" src="https://github.com/user-attachments/assets/5a083ce9-105f-46ce-9845-d29f186a691a">

Resultado: este perfilamiento nos muestra que la aplicación no tiene un uso constante de la CPU además el tope máximo de uso de esta no supera ni alcanza el 50 % de CPU

#### CPU Hotspots 

- Recorded tasks: Callstack Sample 

- Threads 45 

- Las pilas de llamadas( Callstack Sample) son útiles para identificar puntos críticos de la CPU o secciones de código que tardan mucho en ejecutarse. Las pilas de llamadas le ayudan a comprender qué parte del código se ha ejecutado y por qué se invocó. 

 ##### Datos resumidos 

<img width="718" alt="image" src="https://github.com/user-attachments/assets/0d30a495-bc74-4e10-88fc-6e3492489565">

#####  Tiempo del hilo 

<img width="722" alt="image" src="https://github.com/user-attachments/assets/35feeb05-9d40-4378-bb02-84b5f7bbc296">

##### Wall Clock Time (ejecución en tiempo real)

<img width="719" alt="image" src="https://github.com/user-attachments/assets/73149cbe-d2fb-43af-83d4-23bb46da5e99">

<img width="719" alt="image" src="https://github.com/user-attachments/assets/5f930f7e-2317-4ca8-9965-2c36cfeb5266">

Resultado: la métrica del Wall Clock Time nos permite ver que los hilos en ejecución no superan el 100 % esta información es relevante para crear esta aplicación más ágil rápida y responsiva, con un inicio en menos de 4 segundos.

##### Flame chart 

-  Los métodos o funciones idénticos que comparten la misma secuencia de llamantes cuando se recopilan, esto permite analizar que métodos o funciones consumen más tiempo

##### Flame Char en tiempo real  

![image](https://github.com/user-attachments/assets/92366a0e-bb30-4669-bbe7-9cc81ce94489)

##### Flame chat por hilos  

<img width="719" alt="image" src="https://github.com/user-attachments/assets/0654ea66-3eac-4e75-a0a2-9669c6f7a0b2">

Resultados: la cantidad relativa de tiempo que tarda cada método en ejecutarse es aceptable y no muestra un impedimento para el rendimiento 

##### CPU Hotspots 

- Recorded tasks: Java/kotlin method 

- Threads 45 

<img width="723" alt="image" src="https://github.com/user-attachments/assets/9ff0e4ff-5d40-4758-894f-375170ba8e58">

La ejecución del código de la aplicación permite ver la pila de llamadas y el uso de la CPU en un momento dado

<img width="722" alt="image" src="https://github.com/user-attachments/assets/83844ce8-6946-4c86-a334-89b9ce2fa705">


Resultados: Las secciones de código analizadas no requieren tiempos excesivos para su ejecución. 

# Estrategia de pruebas
## Aplicación bajo pruebas
- Nombre de Aplicación: VINILOS
- Versión: 3.0
- Descripción: Vinilos es una aplicación móvil diseñada para que los usuarios y coleccionistas puedan explorar y gestionar un extenso catálogo de álbumes de vinilo. La plataforma no solo promueve la exploración musical, sino que también facilita la colaboración entre los aficionados, proporcionando acceso a información detallada sobre álbumes y artistas. Además, permite la contribución de nuevos contenidos para enriquecer continuamente el catálogo disponible.

## Funcionalidades CORE
- HomePage: Es el punto de partida de la app, dispone de Botones con el acceso a Albumes, Artistas, Banda Musicales, etc. También permite seleccionar el perfil del usuario de quien consulta la App y brindar opciones adicionales según la categoría.
- Consultar Artistas: Esta función permite a los usuarios visualizar el listado de artistas para que puedan escoger el que más le interesan.
- Detalle de Artistas: Esta función se permite a los usuarios a visualizar información detallada del artista.
- Consultar Coleccionistas: Permite a los usuarios visualizar el listado de coleccionistas para seleccionar el que mas les interese.
- Detalle Coleccionistas: Permite a los usuarios visualizar la información detallada del coleccionista que mas le llamó la atención. 

## Diseños Arquitectónicos
### Diagrama de Clases
![no](https://github.com/user-attachments/assets/290eebc1-6f1b-4f25-aa36-23b320dfb40f)
![image](https://github.com/user-attachments/assets/b4437d17-36ed-4b95-8b9c-0644862c5781)
### Diagrama de Paquetes
![image](https://github.com/user-attachments/assets/b4c795cb-0ec2-4994-ace0-ecd26d43aa8b)
![image](https://github.com/user-attachments/assets/679d0a38-5470-497a-b454-eb13e17c32b8)
### Diagrama de Componentes
![Diagrama Componentes - Vinilos vpd](https://github.com/user-attachments/assets/82d85e59-5594-4710-bd8c-1ade933bda58 )
## Contexto de la estrategia de pruebas
### Objetivos:
- Ejecutar pruebas E2E por medio de la herramienta Espresso
- Identificar fallos o defectos inesperados mediante pruebas de exploración  aleatorias (Monkeys), se busca detectar fallos o defectos inesperados en la aplicación y reportarlos.
-Evaluar la usabilidad y navegabilidad de la aplicación para asegurar que los usuarios puedan consultar álbumes, artistas y coleccionistas de manera intuitiva y eficiente. Esto incluye identificar posibles mejoras en la interfaz de usuario de esta manera optimizar el diseño y la funcionalidad general de la aplicación.
- Ejecutar pruebas de rendimiento sobre la aplicacion, con el objetivo de identificar fallos de uso de memoria o CPU, durante la ejecución de la misma.
- Realizar analisis de desempeño para evaluar el tiempo de respuesta, la capacidad de procesamiento de la aplicacion.
- Realizar pruebas de accesibilidad, con el fin de garantizar que la aplicacion sea incluyente para cualquier tipo de usuario.
### Duración de la iteración de las pruebas:
- Cada iteración es de 2 semanas.
### Presupuesto de pruebas
#### Recurso Humano
- 4 Estudiantes MISO de Maestria de Ing. de Sw, los cuales están capacitados para implementar diversas herramietas pruebas automatizadas.
#### Recursos Físicos

Laptops: 4 portátiles Lenovo Thinkpad X13 Ryzen 5 Pro
Características:
| Hardware        | Descripción     |
|------------------------|--------------|
| Procesador | Ryzen 5 PRO 5650U (Reloj de impulso máximo de hasta 4,2GHz, 6 núcleos lógicos y 12 subprocesos) |
| Tipo de memoria | LPDDR4X 4266 |
| Memoria RAM | 20 GB | 
| Pantalla | 13,3" 60Hz | 
| Resolución | 1920 x 1080 |
| Almacenamiento SSD | 1 TB | 
|Sistema Operativo | WIN 11 HOME | 

### TNT (Técnicas, Niveles y Tipos) de pruebas
| Tipo         | Nivel     | Técnica | Objetivo |
|------------------------|--------------|-------| -------| 
| Funcional | Caja Negra | E2E |Ejecutar pruebas E2E para el listados de Albunes, Artistas y coleccionistas asi como su correspondiente detalle (Espresso – Api de automatización)|
| Funcional | Caja Negra | Monkey testing | Programar y ejecutar pruebas de exploracion aleatorio de cada uno de los listados de la aplicacion para detectar fallos o defectos inesperados |
| Funcional | Caja Negra | Manuales | Programar y ejecutar pruebas manuales de cada uno de las funcionalidades de la aplicacion para detectar fallos o defectos inesperados |
| Funcional | Caja Negra | Accesibilidad | Ejecutar pruebas manuales enfocadas a la accesibilidad de las funcionalidades de la aplicacion para detectar fallos o defectos para usuarios con limitaciones.|
| Funcional | Caja Negra | Rendimiento| Ejecutar pruebas rendimiento enfocadas de las funcionalidades de la aplicacion para detectar fallos o defectos.|

### Distribución de Esfuerzo
- Sprint 3 - Semana 7 y 8

| Responsable         | Actividad     | Horas | Descripción |
|------------------------|--------------|-------| -------|
|Equipo A (2 Ing) | Reporte de incidencias encontradas | 2 | Se generan los reportes de los errores encontrados en las funcionalidades reconocidas (Listar, Detallar, etc)|
|Equipo B (2 Ing) | Documentación estrategia de pruebas | 4 | Validación y documentación de la estrategia que se llevara a cabo para la semana 7 y 8|
|Equipo A (2 Ing) | Ejecución de pruebas E2E con un API de automatización, y Monkey. | 8 |Ejecución de scripts sobre las funcionalidades de la palicacion.|
|Equipo B (2 Ing) | Ejecución de pruebas de accesibilidad y análisis de desempeño. | 8 |Ejecución de preubas de accesibiliadad con la aplicacion de google, activacion del talkback, android lint, asi como una análisis detallado del desempeño de la aplicacion.|

## Resultados
### E2E
- Se valida el funcionamiento del comportamiento de un coleccionanista en la App
![image](https://github.com/user-attachments/assets/777a9e3d-8ea3-4385-87c2-474772e78126)

- Se crean y ejecutan las pruebas de H7
![image](https://github.com/user-attachments/assets/40973b19-0edb-40cb-8ba7-c59354c21a0b)

- Se crean y ejecutan las pruebas de H8
![image](https://github.com/user-attachments/assets/05f570a0-ef5a-4252-b27a-7d0d41e031cd)

### Monkeys
![image](https://github.com/user-attachments/assets/a7c88a47-8060-4d95-b585-07dcf26396ad)
![image](https://github.com/user-attachments/assets/004b3fbc-ca31-4ea8-a0d6-235c3682c550)
### Accesibilidad
Para llevar acabo las pruebas de accesibilidad, se realizaron por medio de la aplicacion de google "Accesibility", asi como la activacion del talkback del dispositivo movil y se usó "lint" proveniente del android studio.
- Accesibility: 
  A continuacion se muestra el resultado de algunas pruebas, para ver mas de ellas, se adjuntaron en el reporte de bugs: [Menu Principal](https://github.com/maparrat/MISW_Desarrollo_Moviles/issues/80), [Album](https://github.com/maparrat/MISW_Desarrollo_Moviles/issues/81), [Artistas](https://github.com/maparrat/MISW_Desarrollo_Moviles/issues/82) y [Coleccionistas](https://github.com/maparrat/MISW_Desarrollo_Moviles/issues/83).

     ![MenuPrincipal1](https://github.com/user-attachments/assets/a1305913-7784-4529-8ab8-6aad7c10b561)
     ![MenuPrincipal2](https://github.com/user-attachments/assets/e3eb48ad-6169-4a07-a02a-bd0505af096e)

- Talkback: [Accesibilidad talkback](https://youtu.be/S8nKLnRCnmM)
- Android Studio:
  ![Warnings de Accesibilidad con Lint](https://github.com/user-attachments/assets/dff60b25-18ab-40ba-bef6-58e64b344e10)
