
# Contexto de ListUp

Documento vivo para acordar la idea, el alcance, la estructura y las herramientas del proyecto. Las decisiones marcadas como pendientes aún no están implementadas.

## Idea principal

ListUp será una aplicación Android nativa para crear y gestionar listas de la compra, haciendo más ágil prepararlas y completarlas.

## Usuarios y problema

La aplicación está dirigida a personas que actualmente preparan la lista de la compra en papel antes de ir al supermercado. Escribirla desde cero puede llevar entre 5 y 10 minutos, aunque una gran parte de los productos —como huevos, agua o leche— se repite en cada compra.

Además, en el supermercado es fácil olvidar algún producto si no se lleva bolígrafo para tachar lo que ya se ha comprado. ListUp busca reducir el tiempo de preparación y facilitar el seguimiento de la compra desde el móvil.

## Funciones principales

- Preparar listas de la compra más rápido reutilizando productos guardados.
- Marcar los productos comprados con un toque y organizar las listas por supermercado.

## Primera beta funcional

El alcance mínimo planteado para la primera beta es:

### Mercados y listas

- Organizar las listas por mercado: cada mercado puede tener varias listas y cada lista pertenece a un solo mercado. Los mercados sirven únicamente para clasificar y ordenar las listas.
- Crear, ver, actualizar y borrar listas.
- Las listas pueden estar sin completar o completadas. Al completar una lista, se conserva para poder reutilizarla: se puede volver a poner sin completar y modificar sus productos antes de completarla de nuevo.
- Añadir productos a las listas y marcarlos como comprados con un toque.

### Productos reutilizables

- Mantener un catálogo general de productos, compartido por todos los mercados y sin asociación a uno en particular. Cada producto del catálogo contiene texto (nombre o descripción).
- Buscar un producto guardado y añadirlo a una lista con un botón.
- Añadir productos nuevos a la colección y eliminar los que ya no se necesiten.
- Gestionar una lista de productos comunes o una lista predeterminada que se incorpora al crear listas. El nombre está por decidir.
- En una lista, cada producto tiene texto (nombre o descripción), una cantidad de tipo texto para admitir números, pesos u otras cantidades, y un indicador de comprado/no comprado.

### Ajustes

- Cambiar entre tema claro y oscuro.
- Ajustar el tamaño del texto y de los botones.
- Elegir preferencias para ordenar las listas.
- Activar o desactivar la confirmación al eliminar productos de una lista.
- Borrar todos los datos mediante una confirmación explícita que requiera escribir un texto.

## Pendiente de concretar

- El nombre y el flujo de la lista de productos comunes, y cómo se combina con la búsqueda manual en el catálogo al crear una lista.
- Las opciones concretas de ordenación de listas; se contemplan orden alfabético, alfabético inverso y orden de creación.
- Los detalles de los ajustes se definirán al diseñar esa pantalla. Para el tamaño de la interfaz se plantean las opciones pequeño, normal y grande.
- La estructura técnica y las pantallas concretas de la aplicación.
- Si habrá funciones adicionales fuera de este alcance inicial.

## Estructura de la aplicación

La estructura de pantallas está pendiente de concretar. Para la beta se usarán Navigation Compose para navegar, ViewModel para gestionar el estado de la interfaz, Room sobre SQLite local para los datos y DataStore para las preferencias.

## Herramientas por fase

| Fase | Herramientas / estado |
| --- | --- |
| Definición y seguimiento | Este `CONTEXT.md`; GitHub para el repositorio e Issues opcionalmente para organizar tareas |
| Desarrollo Android | Android Studio, Kotlin y Jetpack Compose; Material 3 ya está incluido |
| Navegación y estado de interfaz | Navigation Compose y ViewModel, elegidos para la beta; aún no integrados |
| Diseño y prototipado | Figma para consultar los diseños; no forma parte del desarrollo de la app. Las previews de Compose pueden ayudar a contrastar la implementación |
| Persistencia de datos | Room sobre SQLite local, elegido para la beta; aún no integrado |
| Preferencias | DataStore para guardar ajustes como tema, tamaño y ordenación; elegido para la beta, aún no integrado |
| Pruebas | JUnit y pruebas Android/Compose; el proyecto ya incluye dependencias básicas |
| Build y ejecución | Gradle con Kotlin DSL; emulador o dispositivo Android desde Android Studio |
| Control de versiones | Git y GitHub |
