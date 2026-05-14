# ¿Cómo has utilizado en la práctica tus conocimientos de prueba y cobertura de pruebas?

La existencia previa de `VideoClubTest.testAlquiler` con cobertura superior al ochenta por ciento fue la red de seguridad que hizo viable toda la refactorización, ya que pudimos ejecutar la prueba después de cada paso para confirmar que el comportamiento observable no había cambiado.

Trabajamos en pasos pequeños, ejecutando JUnit tras cada Extract Method y cada Move Method, lo cual nos permitió detectar cualquier regresión de forma inmediata y atribuirla al cambio concreto que la había provocado, en lugar de tener que depurar una refactorización grande al final.

Para cerrar la issue #1 añadí `testAlquilerHtml`, replicando el mismo escenario funcional que el test original pero validando la salida HTML, de modo que el nuevo método `htmlStatement` quedó cubierto desde su primera versión y se garantizó que tanto el formato de texto como el de HTML producen resultados coherentes para los mismos datos de entrada.

Esta práctica refuerza la idea de que la cobertura no es un fin en sí mismo sino una condición previa indispensable para poder refactorizar con confianza.

---

[← Volver al inicio](Home)