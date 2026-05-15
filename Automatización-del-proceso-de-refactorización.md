# ¿Se puede automatizar completamente el proceso de refactorización a través de herramientas?

Las herramientas como Eclipse automatizan de forma muy fiable **[^1]** la parte mecánica de la refactorización, es decir, la transformación segura del código una vez que el desarrollador ya ha decidido qué hacer, y de hecho el menú Refactor y su historial fueron suficientes para aplicar todos los Extract Method, Move Method y Rename de esta práctica sin tocar el código a mano.

Sin embargo, la decisión de qué refactorizar, cuándo hacerlo y hasta dónde llevarlo sigue siendo una tarea de criterio humano que combina la detección de code smells, la interpretación de métricas, el conocimiento del dominio y los requisitos futuros del sistema, y ninguna herramienta actual cubre ese ciclo completo de forma autónoma.

Existen detectores automáticos de smells y asistentes basados en métricas o en modelos de aprendizaje que sugieren refactorizaciones plausibles, pero validar que la sugerencia tiene sentido en el contexto del proyecto, que no introduce acoplamientos indeseados y que mejora el diseño en términos cualitativos requiere a una persona.

Por tanto, la automatización completa no es realista hoy, aunque la automatización parcial reduce drásticamente el coste y el riesgo de aplicar refactorizaciones bien identificadas.

[**^1]:** En el sentido de que no suelen afectar al comportamiento externo. Realmente, muchas veces los refactors automáticos no son lo suficientemente sofisticados para evitar e.g. ciclos de dependencias y, a la larga, empeorar el mantenimiento del código. Es necesario revisar el código e intervenir para mejorar el mantenimiento de este.

---

[← Volver al inicio](Home)