<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Estimación Sprint 2</h1>
<p>Al finalizar el Sprint 2, se realizó un análisis de estimación con el objetivo de evaluar la precisión de las estimaciones iniciales y detectar oportunidades de mejora respecto al Sprint anterior. A continuación, se presenta una tabla comparativa entre el tiempo estimado y el tiempo real dedicado a cada tarea.</p>

Tarea | Tiempo estimado (horas) | Tiempo real (horas) | Estado | Desviación
-- | -- | -- | -- | --
HU03: Crear pantalla de listado de artistas y consumir API | 3 | 2 | Completa | -0,333
HU04: Crear pantalla de detalle de artista y consumir API | 3 | 2 | Completa | -0,333
Pruebas E2E con Espresso (HU03 y HU04) | 2 | 1,5 | Completa | -0,250
Microoptimizaciones con Android Lint | 1 | 1 | Completa | 0,000
Caché con SharedPreferences | 1,5 | 1 | Completa | -0,333
Pruebas unitarias de ViewModels | 1,5 | 1 | Completa | -0,333
Total | 12 | 8,5 |   | -0,292


<blockquote>
<p>La desviación se calcula como: (tiempo real - tiempo estimado) / tiempo estimado</p>
</blockquote>
<h2>Análisis</h2>
<p>En el Sprint 2 se observa una mejora significativa en la precisión y eficiencia del equipo respecto al Sprint 1. Todas las tareas se completaron en igual o menor tiempo al estimado, con una desviación promedio de <strong>-0,292</strong>, lo que indica que el equipo terminó en promedio un 29% más rápido de lo previsto.</p>
<p><strong>HU03 y HU04 (-0,333 cada una):</strong> La implementación de las pantallas de artistas fue más ágil de lo esperado gracias a que el equipo ya contaba con la arquitectura base establecida en el Sprint 1 y podía reutilizar los patrones definidos para álbumes (MVVM, Repository, Retrofit). Esto redujo significativamente la curva de aprendizaje y los tiempos de desarrollo.</p>
<p><strong>Pruebas E2E (-0,250):</strong> A diferencia del Sprint 1, donde la configuración de Espresso generó sobrecostos, en este sprint el equipo ya estaba familiarizado con el framework y pudo reutilizar los patrones de prueba existentes, logrando implementar 5 nuevas pruebas en menos tiempo del estimado.</p>
<p><strong>Microoptimizaciones con Lint (0,000):</strong> Esta tarea se completó exactamente en el tiempo estimado. La ejecución del análisis con Android Lint y la corrección de los warnings de rendimiento resultaron ser un proceso directo y predecible.</p>
<p><strong>Caché con SharedPreferences (-0,333):</strong> La decisión de implementar el caché con SharedPreferences y Moshi — tecnologías ya presentes en el proyecto — en lugar de una solución más compleja como Room, permitió completar la tarea en menos tiempo del estimado sin sacrificar funcionalidad.</p>
<p><strong>Pruebas unitarias de ViewModels (-0,333):</strong> La implementación de fake repositories en lugar de mocks con librerías externas simplificó considerablemente el desarrollo de los tests, evitando dependencias adicionales y reduciendo el tiempo de configuración.</p>
<h2>Conclusión</h2>
<p>El Sprint 2 refleja una mejora clara en la capacidad de estimación y ejecución del equipo. La experiencia acumulada del Sprint 1 permitió reutilizar arquitectura y patrones existentes, reduciendo los tiempos de desarrollo en las HUs nuevas. Adicionalmente, la adopción de soluciones simples sobre soluciones complejas (SharedPreferences vs Room, fakes vs mocks) demostró ser una estrategia efectiva para mantener la productividad y reducir riesgos técnicos.</p>
<p>Para sprints futuros, se recomienda mantener este enfoque de reutilización de patrones y preferir soluciones pragmáticas sobre soluciones sobredimensionadas. Asimismo, dado que el equipo tiende a terminar las tareas antes de lo estimado, podría considerarse aumentar el scope del sprint o ajustar las estimaciones a la baja en un 20-25% para tareas similares a las ya realizadas.</p></body></html><!--EndFragment-->
</body>
</html>