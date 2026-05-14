# ¿Cómo has utilizado en la práctica tus conocimientos de defectos de diseño?

El punto de partida del ejercicio era un método `Customer.statement()` que presentaba un caso claro de Long Method, un code smell del catálogo de Fowler, agravado además por la presencia de un Switch Statement que dependía del tipo de película y por Feature Envy, ya que `Customer` consultaba constantemente atributos y comportamiento que en realidad pertenecían a `Rental` y a `Movie`. Identificar estos defectos guió todo el proceso de refactorización, puesto que cada smell sugiere un conjunto concreto de refactorizaciones asociadas según la tabla del anexo.

Sobre el Long Method aplicamos Extract Method para separar el cálculo del importe y el cálculo de los puntos de fidelidad en métodos independientes, y sobre el Feature Envy aplicamos Move Method para trasladar `getCharge` y `getFrequentRenterPoints` primero a `Rental` y después a `Movie`, dejando que cada clase asuma la responsabilidad de la información que posee.

Para atacar el Switch Statement aplicamos Replace Type Code with State/Strategy en la issue #2, sustituyendo el código de tipo entero `_priceCode` de `Movie` por una asociación a una jerarquía con superclase abstracta `MoviePrice` y tres subclases concretas `RegularPrice`, `NewReleasePrice` y `ChildrenPrice`, de modo que tanto el cálculo del importe como el de los puntos de fidelidad pasan a resolverse por polimorfismo en lugar de por condicionales y queda encapsulado en la subclase correspondiente a cada tipo de película.

Una vez con el código limpio, añadir `htmlStatement` para cumplir la issue #1 fue una operación de bajo riesgo, porque la lógica de negocio ya estaba aislada y solo había que reutilizarla con un formato de salida distinto, evitando así el Duplicated Code que habría supuesto la solución de copy and paste descartada en el enunciado.

---

[← Volver al inicio](Home)