[CU-01 - Crear un proyecto.](https://github.com/Pablo-Avalos/ScrumTask/wiki/Casos-de-uso#caso-de-uso-cu-01-creaci%C3%B3n-de-un-proyecto-nuevo)

[CU-02 - Actualizar una tarea](https://github.com/Pablo-Avalos/ScrumTask/wiki/Casos-de-uso#caso-de-uso-cu-02-actualizar-una-tarea)


### Caso de uso: CU-01 Creación de un proyecto nuevo

**Descripción del escenario**

Un usuario del sistema con una sesión abierta en el mismo desea crear un proyecto nuevo.

**Actores**

Usuario autenticado (ACT-02).

**Secuencia de interacciones entre los actores y el sistema**

1. El usuario solicita crear un proyecto nuevo.
2. El sistema pide que ingrese algunos datos: nombre del proyecto, descripción del proyecto.
3. El usuario usuario ingresa los datos y confirma.
4. El sistema valida los datos.
5. El sistema crea el proeyeto.
6. El sistema redirige al area de trabajo del nuevo proyecto.
7. El sistema esta listo para trabajar con el nuevo proyecto.

**Extensiones / Flujos secundarios**

1. El usuario puede cerrar el proyecto en cualquier momento.
2. El usuario puede cancelar la acción en cualquier momento. El sistema no realiza ninguna acción salvo volver al estado inicial.
3. Cualquier usuario puede crear un proyecto nuevo. 
4. No se puede crear un proyecto con nombre ya existente.

**Tabla resumen**

|                               |                   | 
| ------------------------------|-----------------|
| **Id**                        | CU-01          |
| **Nombre**                    | Crear un proyecto.          |
| **Objetivo**                 | Crear un proyecto nuevo.          |
| **Condidiciones iniciales**   | El usuario debe estar autenticado y con una sesión abierta en el sistema.|
| **Condiciones finales**       | El usuario consigue crear un proyecto nuevo para poder gestionarlo.      |




### Caso de uso: CU-02 Actualizar una tarea

**Descripción del escenario**

Un usuario del sistema con una sesión abierta en el mismo desea crear un proyecto nuevo.

**Actores**

Usuario autenticado (ACT-02).

**Secuencia de interacciones entre los actores y el sistema**

1. El usuario solicita crear un proyecto nuevo.
2. El sistema pide que ingrese algunos datos: nombre del proyecto, descripción del proyecto.
3. El usuario usuario ingresa los datos y confirma.
4. El sistema valida los datos.
5. El sistema crea el proeyeto.
6. El sistema redirige al area de trabajo del nuevo proyecto.
7. El sistema esta listo para trabajar con el nuevo proyecto.

**Extensiones / Flujos secundarios**

1. El usuario puede cerrar el proyecto en cualquier momento.
2. El usuario puede cancelar la acción en cualquier momento. El sistema no realiza ninguna acción salvo volver al estado inicial.
3. Cualquier usuario puede crear un proyecto nuevo. 
4. No se puede crear un proyecto con nombre ya existente.

**Tabla resumen**

|                               |                   | 
| ------------------------------|-----------------|
| **Id**                        | CU-01          |
| **Nombre**                    | Crear un proyecto.          |
| **Objetivo**                 | Crear un proyecto nuevo.          |
| **Condidiciones iniciales**   | El usuario debe estar autenticado y con una sesión abierta en el sistema.|
| **Condiciones finales**       | El usuario consigue crear un proyecto nuevo para poder gestionarlo.      |