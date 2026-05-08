# Estimación
 
Al finalizar el Sprint 1, se realizó un análisis de estimación con el objetivo de evaluar la precisión de las estimaciones iniciales y detectar oportunidades de mejora para el Sprint 2. A continuación, se presenta una tabla comparativa entre el tiempo estimado y el tiempo real dedicado a cada tarea.
 
| **Sprint 1** | | | | |
|---|---|---|---|---|
| **Tarea** | **Tiempo estimado (horas)** | **Tiempo real (horas)** | **Estado** | **Desviación** |
| Crear pantalla de catálogo de álbumes | 4 | 3 | Completa | -0,250 |
| Consumir API y mostrar datos de lista de álbumes | 5 | 4 | Completa | -0,200 |
| Arquitectura base del proyecto | 15 | 17 | Completa | 0,133 |
| Pruebas E2E con Espresso | 5 | 6 | Completa | 0,200 |
 
> La desviación se calcula como: `(tiempo real - tiempo estimado) / tiempo estimado`
 
En general, se observa un comportamiento mixto en las estimaciones del Sprint 1. Las tareas de desarrollo de interfaz y consumo de API presentaron una desviación negativa, lo que indica que se completaron en menos tiempo del estimado. Por otro lado, las tareas de arquitectura base y pruebas E2E superaron el tiempo previsto.
 
La desviación en la arquitectura base (+0,133) se atribuye principalmente al proceso de configuración inicial del proyecto, la definición de patrones de diseño y la curva de aprendizaje del equipo con las herramientas y tecnologías adoptadas. Este tipo de desviación es esperada en el primer sprint, ya que el equipo aún se está familiarizando con el stack tecnológico.
 
En cuanto a las pruebas E2E (+0,200), la desviación se explica por la complejidad adicional encontrada al configurar Espresso y resolver errores de dependencias durante la integración con el proyecto.
 
Como conclusión, se sugiere ajustar las estimaciones para el Sprint 2 considerando los siguientes aprendizajes:
 
- Las tareas de UI y consumo de API pueden estimarse con un margen ligeramente menor al inicial, dado que el equipo ya tiene experiencia con los componentes utilizados.
- Las tareas de infraestructura y pruebas deben contemplar un margen adicional del 15–20%, especialmente cuando involucren configuraciones nuevas.
- Se recomienda incorporar sesiones cortas de refinamiento antes de estimar, para identificar riesgos técnicos con anticipación.