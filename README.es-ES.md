

[![Stand With Palestine](https://raw.githubusercontent.com/TheBSD/StandWithPalestine/main/banner-no-action.svg)](https://thebsd.github.io/StandWithPalestine)

#  <img src="https://github.com/takitajwar17/Simple-Todo-List-Refactored/assets/111155827/4b1c2e01-f24b-4f39-899e-c356d468e386" width="300">

## Documentación de la Aplicación Lista de Tareas Simple

## Tabla de Contenidos

1. [Introducción](#1-introduction)
2. [Visión General del Proyecto](#2-project-overview)
3. [Primeros Pasos](#3-getting-started)
4. [Estructura del Código](#4-code-structure)
5. [Dependencias](#5-dependencies)
6. [Refactorización del Código](#6-code-refactoring)
7. [Implementación](#7-deployment)
8. [Uso](#8-usage)
9. [Licencia](#9-license)

## 1. Introducción

Bienvenido a la documentación de la aplicación TO-DOIT, un proyecto simple y refactorizado diseñado para gestionar tus tareas de manera eficiente. Este documento proporciona una visión general del proyecto, su estructura de código, detalles de refactorización, prácticas de código limpio, patrones de diseño, información de implementación e instrucciones de uso.

## 2. Visión General del Proyecto

La aplicación TO-DOIT es una aplicación web desarrollada para ayudar a los usuarios a gestionar sus tareas, proporcionando una interfaz amigable para agregar, editar y eliminar tareas. La aplicación también admite el filtrado de tareas según su estado (Todos, Pendientes, Completadas) e incorpora un conmutador de temas para una experiencia de usuario personalizada.

## 3. Primeros Pasos

Para comenzar con la aplicación TO-DOIT, sigue estos pasos:

### Requisitos previos

Asegúrate de tener lo siguiente instalado:

- Un navegador web moderno (por ejemplo, Chrome, Firefox, Safari)
- Una conexión a internet (para obtener dependencias externas)

### Instalación

1. **Clonar el Repositorio:**

   ```bash
   git clone git@github.com:abdellatif-laghjaj/todo-list.git
   ```

2. **Navegar al directorio del proyecto:**

   ```bash
   cd todo-list
   ```

3. **Abrir `index.html` en un navegador:**

   Abre el archivo `index.html` en tu navegador web preferido.


## 4. Estructura del Código

El proyecto sigue una estructura modular y organizada para mejorar la legibilidad, el mantenimiento y la escalabilidad. Los componentes clave incluyen:

- **HTML (`index.html`):** La estructura principal de la página web.
- **CSS (`style.css`):** Estilos para definir la apariencia de la página web.
- **JavaScript (`main.js`):** Lógica para manejar las interacciones del usuario, gestionar las tareas e implementar el cambio de tema.
- **Fuentes (`Poppins`):** Importadas desde Google Fonts para una tipografía consistente.

## 5. Dependencias

- **Tailwind CSS:** Utilizado para estilizar los componentes. Se vincula a través de CDN en el archivo `index.html`.
- **Daisy UI:** Una biblioteca CSS para componentes de UI, vinculada a través de CDN.
- **Boxicons:** Biblioteca de iconos, vinculada a través de CDN.
- **Google Fonts (Poppins):** Fuente utilizada para la aplicación, vinculada en el archivo `style.css`.

## 6. Refactorización del Código

### Olores de código abordados:

1. **Estructura monolítica:**
   - **Olor de código:** El código original tenía una estructura monolítica, lo que dificultaba su mantenimiento.
   - **Refactorización:** Se introdujo la modularización a través de clases separadas (`TodoItemFormatter`, `TodoManager`, `UIManager` y `ThemeSwitcher`), cada una con una responsabilidad distinta.

2. **Funciones globales:**
   - **Olor de código:** El código original utilizaba funciones globales para el manejo de eventos, reduciendo la modularidad.
   - **Refactorización:** El manejo de eventos se encapsuló dentro de la clase `UIManager`, promoviendo una mejor organización y separación de responsabilidades.

3. **Manipulación de HTML en múltiples lugares:**
   - **Olor de código:** El código original manipulaba directamente el HTML en ubicaciones dispersas.
   - **Refactorización:** Se centralizó la manipulación del HTML dentro de la clase `UIManager` para garantizar la consistencia.

4. **Falta de manejo de errores:**
   - **Olor de código:** El código original carecía de un manejo de errores adecuado.
   - **Refactorización:** Se introdujo el manejo de errores en la clase `UIManager` para mejorar la experiencia del usuario y la robustez.

### Violaciones de SOLID abordadas:

1. **Principio de Responsabilidad Única (SRP):**
   - **Violación:** El código original violaba el SRP al combinar UI, lógica de negocio y manejo de temas.
   - **Refactorización:** Las responsabilidades se separaron en diferentes clases (`TodoManager`, `UIManager`, `ThemeSwitcher`), cumpliendo con el SRP.

2. **Principio Abierto/Cerrado (OCP):**
   - **Violación:** El código original era menos extensible, requiriendo modificaciones para nuevas características.
   - **Refactorización:** Diseñado para ser extensible, permitiendo la adición de nuevas características sin modificar las clases existentes.

3. **Principio de Inversión de Dependencias (DIP):**
   - **Violación:** El código original presentaba un alto acoplamiento.
   - **Refactorización:** Se siguió el DIP dependiendo de abstracciones, mejorando la flexibilidad y la capacidad de prueba.

### Violaciones de patrones de diseño abordadas:

1. **Patrón Observador para el manejo de eventos:**
   - **Violación:** El código original utilizaba escuchas de eventos en línea.
   - **Refactorización:** Se empleó el patrón Observador encapsulando el manejo de eventos dentro de la clase `UIManager`.

2. **Patrón Estrategia para el formato de tareas:**
   - **Violación:** El código original carecía de una estrategia clara para formatear las tareas.
   - **Refactorización:** Se introdujo una clase `TodoItemFormatter`, aplicando el patrón Estrategia para un formato de tareas consistente.

3. **Patrón Singleton para el manejo de temas:**
   - **Violación:** El código original carecía de una estructura clara para el manejo de temas.
   - **Refactorización:** Se introdujo una clase `ThemeSwitcher`, aplicando el patrón Singleton para la gestión centralizada y persistencia del tema.

### Responsabilidades de las clases:

1. **TodoItemFormatter:**
   - Responsable de formatear los elementos de tareas individuales.
   - Implementa el patrón Estrategia para garantizar un formato de tareas consistente y uniforme.

2. **TodoManager:**
   - Gestiona la lógica general relacionada con las tareas.
   - Responsable de crear, editar, eliminar y alternar el estado de los elementos de las tareas.
   - Encapsula el arreglo de tareas, garantizando un control centralizado sobre el estado de la aplicación.

3. **UIManager:**
   - Gestiona los componentes de la interfaz de usuario y las interacciones.
   - Maneja los escuchas de eventos para acciones del usuario, como agregar, editar y eliminar tareas.
   - Responsable de mostrar las tareas en el HTML, manejar las entradas del usuario y mostrar mensajes de alerta.
   - Garantiza la separación de responsabilidades entre las actividades relacionadas con la UI y la lógica de la aplicación.

4. **ThemeSwitcher:**
   - Maneja las funcionalidades relacionadas con el tema.
   - Implementa el patrón Singleton para asegurar una única instancia responsable del cambio de tema.
   - Gestiona el tema de la aplicación actualizando el atributo data-theme del HTML.

## 7. Implementación

La aplicación TO-DOIT está implementada y accesible en línea. Puedes utilizar el siguiente enlace para acceder a la aplicación: [TO-DOIT](https://todotify.vercel.app/)

## 8. Uso

1. **Agregar una tarea:**
   - Escribe la tarea en el campo de entrada.
   - Opcionalmente, establece una fecha de vencimiento utilizando el campo de fecha.
   - Presiona Enter o haz clic en el botón "+" para agregar la tarea.

2. **Editar una tarea:**
   - Haz clic en el botón "Edit" en una tarea.
   - Modifica los detalles de la tarea.
   - Haz clic en el botón "Check" para guardar los cambios.

3. **Completar una tarea:**
   - Haz clic en el botón "Check" en una tarea para alternar su estado de finalización.

4. **Eliminar una tarea:**
   - Haz clic en el botón "Trash" en una tarea para eliminarla.

5. **Filtrar tareas:**
   - Utiliza el menú desplegable "Filter" para filtrar las tareas por estado (All, Pending, Completed).

6. **Limpiar todas las tareas:**
   - Haz clic en el botón "Delete All" para borrar todas las tareas.

7. **Cambio de tema:**
   - Utiliza el icono de paleta en la esquina superior derecha para abrir el conmutador de temas.
   - Selecciona un tema entre las opciones disponibles.


## 9. Licencia

Este proyecto está licenciado bajo la [Licencia MIT](https://opensource.org/licenses/MIT) y fue desarrollado originalmente por [@abdellatif-laghjaj](https://github.com/abdellatif-laghjaj) con la colaboración de [@takitajwar17](https://github.com/takitajwar17).
