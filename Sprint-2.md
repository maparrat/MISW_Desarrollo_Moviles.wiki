## Tareas [HU03](HU03): 8 puntos
- Diseñar UI
- Crear xml
- Crear clase artista
- Servicio álbumes
- Programar el activity

## Tareas [HU04](HU04): 9 puntos
- Diseñar UI
- Crear xml
- Servicio artista
- Programar el activity

## Tareas [HU05](HU05): 5 puntos
- Diseñar UI
- Crear xml
- Crear clase coleccionista
- Servicio álbumes
- Programar el activity
## Evidencias 
- [Semana 4](https://youtu.be/RIPE5WOi648)
- [Semana 5](https://youtu.be/FQeGsN4_YVA)
- [Semana 6](https://youtu.be/sxEp6-3Od1g)

# Reflexión Sprint 1 - Historias de Usuario 1 y 2

## Resumen

En el Sprint 1, el equipo de desarrollo completó con éxito todas las tareas asignadas para las historias de usuario 1 y 2, logrando los objetivos previstos. Este primer sprint fue crucial para establecer una base sólida en cuanto a la coordinación y los flujos de trabajo internos del equipo. La colaboración y la comunicación efectiva desempeñaron un papel importante para llegar a la meta, aunque se evidenció un ritmo de avance desigual a lo largo del sprint.

## Observaciones

A medida que el sprint avanzaba, el equipo mantuvo un progreso estable en las tareas asignadas, pero se observó una aceleración considerable durante los últimos dos días. Este fenómeno es común en las primeras etapas de un proyecto, donde el equipo aún se encuentra ajustándose a los procesos y adaptándose a las herramientas y metodología establecida para el desarrollo. En este caso, la presión de los días finales impulsó el cierre de tareas pendientes, permitiendo el cumplimiento de los objetivos, pero generando una carga de trabajo intensiva en ese período.

## Lecciones Aprendidas

La experiencia de este primer sprint ofrece valiosas lecciones que pueden aplicarse en los ciclos futuros:
- **Distribución Uniforme del Trabajo**: Es recomendable buscar un ritmo de trabajo más uniforme a lo largo del sprint, de modo que las tareas no se acumulen en los últimos días. Esto se puede lograr al revisar y ajustar el flujo de trabajo y los puntos de control internos.
- **Evaluación de Bloqueadores**: Identificar cualquier impedimento o bloqueador desde el principio permite resolver problemas que, de otro modo, podrían acumularse y afectar el avance.
- **Refinamiento de la Planificación**: Ajustar la planificación de tareas y asignación de recursos podría ayudar a balancear la carga de trabajo, brindando al equipo una mejor capacidad para enfrentar las tareas complejas o de mayor esfuerzo con anticipación.

## Conclusión

El Sprint 1 fue un primer paso exitoso en la trayectoria de este proyecto. A pesar de la presión hacia el final, el equipo cumplió con todas las metas y demostró capacidad de adaptación. Con un enfoque en la distribución de tareas y la anticipación de posibles bloqueos, el equipo está en camino de mejorar su rendimiento en los próximos sprints. La colaboración y las prácticas de retroalimentación continua serán clave para mantener el éxito en los ciclos siguientes.

# Burndown Chart 
![image](https://github.com/user-attachments/assets/5f3660ac-2264-4403-b956-7007b202bacb)

# Estrategia de pruebas
## Aplicación bajo pruebas
- Nombre de Aplicación: VINILOS
- Versión: 2.0
- Descripción: Vinilos es una aplicación móvil diseñada para que los usuarios y coleccionistas puedan explorar y gestionar un extenso catálogo de álbumes de vinilo. La plataforma no solo promueve la exploración musical, sino que también facilita la colaboración entre los aficionados, proporcionando acceso a información detallada sobre álbumes y artistas. Además, permite la contribución de nuevos contenidos para enriquecer continuamente el catálogo disponible.

## Funcionalidades CORE
- HomePage: Es el punto de partida de la app, dispone de Botones con el acceso a Albumes, Artistas, Banda Musicales, etc. También permite seleccionar el perfil del usuario de quien consulta la App y brindar opciones adicionales según la categoría.
- Consultar Artistas: Esta función permite a los usuarios visualizar el listado de artistas para que puedan escoger el que más le interesan.
- Detalle de Artistas: Esta función se permite a los usuarios a visualizar información detallada del artista.
- Consultar Coleccionistas: Permite a los usuarios visualizar el listado de coleccionistas para seleccionar el que mas les interese.
- Detalle Coleccionistas: Permite a los usuarios visualizar la información detallada del coleccionista que mas le llamó la atención. 

## Diseños Arquitectónicos
### Diagrama de Clases
![image](https://github.com/user-attachments/assets/b4437d17-36ed-4b95-8b9c-0644862c5781)
### Diagrama de Paquetes
![image](https://github.com/user-attachments/assets/679d0a38-5470-497a-b454-eb13e17c32b8)
### Diagrama de Componentes
![Diagrama Componentes - Vinilos vpd](https://github.com/user-attachments/assets/82d85e59-5594-4710-bd8c-1ade933bda58 )
## Contexto de la estrategia de pruebas
### Objetivos:
- Ejecutar pruebas E2E por medio de la herramienta Espresso
- Identificar fallos o defectos inesperados mediante pruebas de exploración  aleatorias (Monkeys), se busca detectar fallos o defectos inesperados en la aplicación y reportarlos.
-Evaluar la usabilidad y navegabilidad de la aplicación para asegurar que los usuarios puedan consultar álbumes, artistas y coleccionistas de manera intuitiva y eficiente. Esto incluye identificar posibles mejoras en la interfaz de usuario de esta manera optimizar el diseño y la funcionalidad general de la aplicación.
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

### Distribución de Esfuerzo
- Sprint 2 - Semana 5 y 6

| Responsable         | Actividad     | Horas | Descripción |
|------------------------|--------------|-------| -------|
|Equipo A (2 Ing) | Reporte de incidencias encontradas | 2 | Se generan los reportes de los errores encontrados en las funcionalidades reconocidas (Listar, Detallar, etc)|
|Equipo B (2 Ing) | Documentación estrategia de pruebas | 4 | Validación y documentación de la estrategia que se llevara a cabo para la semana 5 y 6|
|Equipo A (2 Ing) | Ejecución de pruebas E2E con un API de automatización y Monkey| 8 |Ejecución de scripts sobre las funcionalidades HU3 y HU5|
|Equipo B (2 Ing) | Ejecución de pruebas E2E con un API de automatización | 8 |Ejecución de scripts sobre las funcionalidades de Detallar HU4|

## Resultados
### Test E2E - HU3
![image](https://github.com/user-attachments/assets/86a35210-dbd3-4a82-9025-0d51b373758b)
### Test E2E - HU4
![image](https://github.com/user-attachments/assets/fb0e9bdf-8672-4cfb-925a-ced62686027f)
### Test E2E - HU5
![image](https://github.com/user-attachments/assets/1d9aad1c-b95e-4f14-8fd1-98d67d077e6d)
### Monkey
![image](https://github.com/user-attachments/assets/a7c88a47-8060-4d95-b585-07dcf26396ad)
![image](https://github.com/user-attachments/assets/004b3fbc-ca31-4ea8-a0d6-235c3682c550)


## Micro Optimizaciones
Se ejcuta el análisis del código del proyecto y se enuentra los siguientes warnings en el Android Lint: Performance
![lint performance2](https://github.com/user-attachments/assets/3d9921a0-f5ec-420d-9d64-d238c7d1b321)
Después de validar cada caso se aborda cada caso y se da solución.

![lint performance3](https://github.com/user-attachments/assets/18173243-a316-457d-b496-d60f7a7dc03c)

## Perfilamientos
### Moto G20 - 4Gb Ram
![Moto G20](https://github.com/user-attachments/assets/639e6d91-c5a8-459a-89be-0911b9cb2220)

Se evidencia un uso de 31.7 Mb por parte de la App en memoría RAM, con un consumo menor del 50% de las App en ejecución, se ven las interacciones de la pantalla y el consumo que cada uno de ellos produce al consultar el listados de albunes de la API

![RAM performance Moto G20](https://github.com/user-attachments/assets/959ab6b2-1312-420c-bf5d-b08ca7521932)

### Neffos X1 Lite - 2Gb Ram
![Neffos x1](https://github.com/user-attachments/assets/910b1aec-b6a7-4c83-b540-3cfdc84382ef)

La Aplicación no se ejecuta como se esperaba, unicamente muestra el titulo de la aplicación. A pesar de eso se le hace el perfilamiento a la memoría, donde se evidencia el hilo de ejecución de "vinilos" con registro de uso de bytes de 14.1 Mb

![RAM performance Neffos x1](https://github.com/user-attachments/assets/8fab4e58-c992-406e-8fcd-073d8b6bf275)

Se hace una validación del MinSDK que soporta, siendo "24" y claramente al renderizar la App no está cargando todos los componentes de "Vinlos"
![image](https://github.com/user-attachments/assets/cde9c0d1-d18e-4ff4-9f17-38870e6ba0fd)






