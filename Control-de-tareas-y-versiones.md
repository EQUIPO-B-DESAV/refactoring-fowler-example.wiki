# ¿Qué relación encuentras entre el proceso de refactorización y la utilización de sistemas de control de tareas y versiones?

La refactorización y los sistemas de control de tareas y versiones forman un binomio natural, porque la disciplina de avanzar en pasos pequeños y verificables solo es practicable cuando cada paso queda registrado de forma trazable y reversible.

En esta práctica cada refactorización se materializó en un commit independiente con un mensaje que indicaba el tipo de transformación aplicada, lo que permite reconstruir el razonamiento del refactor a posteriori, revertir un cambio concreto si introduce problemas y revisar el trabajo entre miembros del equipo con claridad.

La issue #2 es un buen ejemplo, ya que la introducción del patrón State/Strategy se desglosó en cuatro commits sucesivos que primero movieron `getCharge` desde `Rental` hacia `Movie`, después crearon la jerarquía abstracta `MoviePrice` con sus tres subclases concretas, a continuación trasladaron el cálculo del importe a esa jerarquía eliminando el switch, y por último movieron también el cálculo de los puntos de fidelidad y limpiaron las firmas de los métodos.

El uso de issues para cada requerimiento, la issue #1 para la salida HTML y la issue #2 para la clasificación de películas, organiza el trabajo en unidades de propósito bien delimitado y enlaza los commits con la motivación funcional detrás de ellos, de modo que el historial documenta no solo qué cambió en el código sino por qué cambió.

Esta combinación es además esencial para el trabajo en equipo, ya que permitió que Lucía y Sandro completaran el refactor inicial y la introducción de la jerarquía de estrategias en sus propios commits y que yo construyera la implementación del HTML sobre esa base sin pisar su trabajo, integrando los cambios mediante operaciones estándar de git y dejando un historial conjunto coherente que sirve como memoria del proceso completo.

---

[← Volver al inicio](Home)