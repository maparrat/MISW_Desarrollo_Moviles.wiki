# APK - Sprint1 - Vinilos
[app-vinilos.zip](https://github.com/user-attachments/files/17608614/app-vinilos.zip)

## Tareas [HU01](HU01): 8 puntos
- Diseñar UI
- Crear xml
- Crear clase álbumes
- Servicio álbumes
- Programar el activity

## Tareas [HU02](HU02): 5 puntos
- Diseñar UI
- Crear xml
- Servicio álbumes
- Programar el activity

## Evidencias 
- [Semana 3](https://youtu.be/dpHAFkd36yY)
# Estrategia de pruebas
## Aplicación bajo pruebas
- Nombre de Aplicación: VINILOS
- Versión: 1.0
- Descripción: Vinilos es una aplicación destinada a personas amantes a la música, donde se puede administrar toda la información valiosa de artistas, lanzamiento, albumes, bandas musicales, etc.

## Funcionalidades CORE
- HomePage: Es el punto de partida de la app, dispone de Botones con el acceso a Albumes, Artistas, Banda Musicales, etc. También permite seleccionar el perfil del usuario de quien consulta la App y brindar opciones adicionales según la categoría.
- Consultar Álbum: Permite al usuario de consultar todos los álbumes alojados en la Base de Datos.
- Detalle Album: Permite al usuario ingresar a información detallada del álbum seleccionado.

## Diseños Arquitectónicos
### Diagrama de Clases
![no](https://github.com/user-attachments/assets/290eebc1-6f1b-4f25-aa36-23b320dfb40f)
### Diagrama de Paquetes
![image](https://github.com/user-attachments/assets/b4c795cb-0ec2-4994-ace0-ecd26d43aa8b)
### Diagrama de Componentes
![Diagrama Componentes - Vinilos vpd](https://github.com/user-attachments/assets/82d85e59-5594-4710-bd8c-1ade933bda58 )
## Contexto de la estrategia de pruebas
### Objetivos:
- Ejecutar pruebas E2E por medio de la herramienta Espresso
- Documentar los Bugs encontrados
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
| Funcional | Caja Negra | E2E |Ejecutar pruebas E2E para el listados de Albunes y del detalle de cada registro (Espresso – Api de automatización)|

### Distribución de Esfuerzo
- Sprint 1 - Semana 3 y 4

| Responsable         | Actividad     | Horas | Descripción |
|------------------------|--------------|-------| -------|
|Equipo A (2 Ing) | Documentación estrategia de pruebas | 4 |Validación y documentación de la estrategia que se llevara a cabo para la semana 3 y 4|
|Equipo B (2 Ing) | Reporte de incidencias encontradas | 2 |Se generan los reportes de los errores encontrados en las funcionalidades reconocidas (Listar, Detallar, Crear Album, etc)|
|Equipo A (2 Ing) | Ejecución de pruebas E2E con un API de automatización | 8 |Ejecución de scripts sobre las funcionalidades de Listar Album - HU1|
|Equipo B (2 Ing) | Ejecución de pruebas E2E con un API de automatización | 8 |Ejecución de scripts sobre las funcionalidades de Detallar Album - HU2|

## Resultados
### Test E2E - Componenetes de MainPage
![Resultados HU1 MainPage](https://github.com/user-attachments/assets/c9b8ef4f-4557-49e3-9b6c-96275027ef39)
### Test E2E - HU1
![Resultados HU1 ListAlbum](https://github.com/user-attachments/assets/4c167d48-7ca7-45a7-8419-c1b2ad8b80d5)
### Test E2E - HU2
![image](https://github.com/user-attachments/assets/ff9c9e71-2459-4863-961c-7e06a4d885a2)
### Test E2E - Return to MainPage
![BackButton](https://github.com/user-attachments/assets/039a6759-9da2-4084-b64a-953f9af561e1)




