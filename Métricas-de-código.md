# ¿Cómo has utilizado en la práctica tus conocimientos de métricas de código?

Las métricas orientadas a objetos sirvieron como instrumento objetivo para validar que las refactorizaciones aplicadas mejoraban realmente el diseño y no solo cambiaban su forma. Antes de refactorizar, la clase `Customer` mostraba valores elevados de WMC y de complejidad ciclomática concentrados en `statement`, junto con una LCOM alta que reflejaba poca cohesión interna, indicios cuantitativos del Long Method que ya habíamos detectado por inspección.

Tras mover responsabilidades a `Rental` y a `Movie`, la complejidad se distribuyó de forma más equilibrada entre las tres clases, el WMC de `Customer` se redujo y la cohesión mejoró, mientras que el acoplamiento CBO se mantuvo dentro de unos márgenes razonables al limitarse a las relaciones estructurales naturales del modelo del videoclub.

La aplicación posterior de Replace Type Code with State/Strategy introdujo cuatro clases nuevas (`MoviePrice`, `RegularPrice`, `NewReleasePrice` y `ChildrenPrice`) y por tanto un incremento de NOC y DIT en la jerarquía de precios, pero a cambio redujo drásticamente la complejidad ciclomática de los métodos que antes contenían el switch, ya que cada subclase concreta solo encierra la lógica de un único tipo de película.

Esta evolución ilustra que no todas las métricas mejoran a la vez y que la lectura conjunta es la que permite valorar si la dirección del refactor es la correcta, ya que el ligero aumento del número de clases queda compensado con creces por la simplificación del comportamiento de cada una. Estos indicadores permitieron decidir cuándo parar de refactorizar, porque el objetivo no era alcanzar valores arbitrariamente bajos en cada métrica sino confirmar que la nueva estructura era más mantenible y que cada nuevo cambio, incluida la incorporación del informe en HTML, no degradaba esos valores.

---

[← Volver al inicio](Home)