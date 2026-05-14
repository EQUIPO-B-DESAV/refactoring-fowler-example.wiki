# Simulación de un proceso de refactorización

Práctica de la asignatura Diseño Avanzado de Sistemas Software (DASS), Grado en Ingeniería Informática, Universidad de Burgos.

Esta práctica aborda la refactorización del sistema de un videoclub propuesto por Martin Fowler en *Refactoring: Improving the Design of Existing Code*, aplicando el catálogo de code smells y refactorizaciones asociadas sobre un proyecto Java existente. El objetivo es eliminar defectos de diseño del método `Customer.statement()`, mejorar la mantenibilidad del sistema y añadir un nuevo requerimiento que genere un informe de alquiler en formato HTML, todo ello respaldado por pruebas unitarias y trazado mediante control de versiones e issues.

## Repositorio

[refactoring-fowler-example](https://github.com/EQUIPO-B-DESAV/refactoring-fowler-example)

## Equipo

- [Lucía Martín Asenjo](https://github.com/Lalucira) ([lma1006@alu.ubu.es](mailto:lma1006@alu.ubu.es))
- [Sandro Martín Rubio](https://github.com/sandromartin) ([smr1012@alu.ubu.es](mailto:smr1012@alu.ubu.es))
- [Rodrigo Solbes Davalos](https://github.com/rsolbes) ([rsd1015@alu.ubu.es](mailto:rsd1015@alu.ubu.es))

## Issues abordadas

- **Issue #1**: Generación del informe de alquiler en formato HTML. Se añadió el método `htmlStatement()` reutilizando la lógica de negocio ya extraída por refactorizaciones previas.
- **Issue #2**: Clasificación de películas mediante la refactorización Replace Type Code with State/Strategy. Se introdujo la jerarquía `MoviePrice` con las subclases `RegularPrice`, `NewReleasePrice` y `ChildrenPrice`, eliminando el switch statement original y permitiendo que cada tipo de película encapsule su propia lógica de cálculo de importe y puntos de fidelidad.

## Preguntas de reflexión

1. [[Defectos de diseño]]
2. [[Métricas de código]]
3. [[Prueba y cobertura de pruebas]]
4. [[Automatización del proceso de refactorización]]
5. [[Control de tareas y versiones]]