# Experimento — Grupo 1 — ÍndicePartidas

# 1. Nuestros supuestos

|Supuesto|Tipo|Importancia|Evidencia|
|---|---|---|---|
|Los contratistas necesitan comparar costos cotizados y reales|Deseable|Alta|E-01, E-02, E-05|
|Utilizarán una herramienta si el registro es sencillo|Deseable|Alta|E-01, E-02, E-05|
|Es posible registrar costos desde teléfonos|Factible|Alta|Hipótesis técnica|
|Aportarán datos anonimizados|Viable|Alta|Interés condicionado de entrevistados|
|Existirá un segundo cliente para el índice|Viable|Media|E-03|
|El software podrá configurarse para otros rubros|Factible|Media|Hipótesis de diseño|
|Los usuarios valoran cotizaciones por componentes|Deseable|Alta|E-01, E-02|
|Los usuarios contratarán planes después de una prueba gratuita|Viable|Alta|Preferencia declarada, pago pendiente|
|Los mecanismos de validación harán confiable el índice|Factible|Alta|Riesgo identificado por E-03|

---

# 2. Supuesto más riesgoso

Los contratistas registrarán regularmente sus costos reales si el proceso es suficientemente rápido y sencillo.

Este supuesto es fundamental porque el valor principal del software depende de comparar los costos presupuestados con los ejecutados.

Si los usuarios solamente crean cotizaciones, el sistema no podrá construir correctamente el historial de costos reales.

---

# 3. Tarjeta de prueba

## Creemos que

Un contratista independiente o responsable de una pequeña empresa puede completar el ciclo básico en la plataforma sin fricción excesiva si cuenta con una interfaz simplificada y un catálogo con partidas predefinidas. Específicamente creemos que:

1. El registro de cuenta y configuración inicial tomará **menos de 1 minuto**.
2. La elaboración de una cotización para un trabajo estándar (usando partidas preconfiguradas con materiales y mano de obra) tomará **menos de 10 minutos**.
3. La captura de un costo real ejecutado en terreno tomará **30 segundos o menos**.

## Para verificarlo

Se construyó un prototipo funcional en **Figma** que simula el flujo de la aplicación:

- Pantalla de registro de usuario y selección de rubro inicial.
- Módulo de cotización con **partidas base ya predefinidas** (con sus componentes de materiales y mano de obra).
- Generación y aprobación de cotización.
- Formulario móvil simplificado para registrar costos y cantidades reales ejecutadas en terreno.
- Vista de comparación automática entre costo presupuestado y costo real.

## Mediremos

1. Tiempo cronometrado en cada etapa: registro de cuenta, creación de cotización y registro de costos.
2. Errores, desorientaciones y dudas durante la navegación.
3. Tasa de tareas completadas de forma autónoma versus con asistencia del facilitador.
4. Solicitudes de cambio o campos ignorados por el usuario.

## Tenemos razón si

- El registro de cuenta se completa en $\le$ 1 minuto.
- La cotización se elabora en un tiempo igual o inferior a
  10 minutos como criterio exploratorio de eficiencia operativa.

  Esta meta considera las dificultades identificadas durante
  las entrevistas de descubrimiento. E-01 declaró tiempos de
  entre 30 minutos y 2 horas por cotización, dependiendo de
  su complejidad, mientras que E-02 indicó una dedicación de
  entre 2 y 3 horas por sesión de elaboración de cotizaciones.

  La reducción efectiva del tiempo deberá comprobarse mediante
  una comparación entre procedimientos manuales y digitales
  aplicados a trabajos de complejidad equivalente.
- Los registros de costos habituales se completan en $\le$ 30 segundos.
- La mayoría de los evaluados logra completar el recorrido sin bloqueos insalvables y comprende el resultado de la comparación de costos.

---

# 4. Plan

|Actividad|Responsable|Fecha|
|---|---|---|
|Diseñar formulario|Grupo 1|30 de septiembre|
|Realizar prueba interna|Grupo 1|30 de septiembre|
|Contactar participantes|Grupo 1|30 de septiembre|
|Ejecutar piloto|Grupo 1|30 de octubre|
|Revisar registros|Grupo 1|29 oct. al 2 nov.|
|Cerrar experimento|Grupo 1|3 de noviembre|
|Completar aprendizaje|Grupo 1|3 de noviembre|

---

# 5. Resultados de la prueba observada con el prototipo

## 5.1. Participantes

La prueba de usabilidad se realizó con tres participantes pertenecientes a diferentes perfiles del segmento objetivo, previamente entrevistados durante la etapa de identificación y validación del problema.

| Participante | Entrevista | Perfil | Rubro |
|---|---|---|---|
| P-01 | E-01 | Instalador independiente | Vidriería y ventanería |
| P-02 | E-02 | Instalador con apoyo de un ayudante | Vidriería y aluminio |
| P-03 | E-03 | Contratista general y coordinador de obras | Construcción y electricidad |

Inicialmente, el experimento contemplaba la participación de cinco personas. Sin embargo, debido a la disponibilidad de los entrevistados, fue posible realizar la prueba de usabilidad con tres participantes.

La incorporación de participantes de diferentes especialidades permitió ampliar el alcance de la evaluación y explorar la adaptación de la solución a trabajos con distintos niveles de complejidad.

El prototipo utilizado fue desarrollado en Figma y representa el flujo principal de la solución, desde la creación de una cuenta hasta la comparación entre los costos presupuestados y los costos reales de ejecución.

## 5.2. Objetivo de la prueba

Evaluar la facilidad de uso del prototipo y determinar si los participantes pueden completar las principales actividades del sistema dentro de los tiempos establecidos previamente.

Las actividades evaluadas fueron:

1. Registro de cuenta y configuración inicial.
2. Selección del rubro.
3. Elaboración de una cotización mediante partidas preconfiguradas.
4. Aceptación de la cotización.
5. Creación de una orden de trabajo.
6. Registro de costos reales.
7. Visualización de la comparación entre lo presupuestado y lo ejecutado.

Adicionalmente, se consideraron las diferencias de complejidad entre los trabajos de vidriería y los proyectos de construcción y electricidad.

## 5.3. Criterios de evaluación

| Indicador | Criterio de éxito |
|---|---|
| Registro de cuenta | Tiempo inferior o igual a 1 minuto |
| Elaboración de cotización | Tiempo inferior o igual a 10 minutos |
| Registro de costos reales | Tiempo inferior o igual a 30 segundos |
| Autonomía | Capacidad de completar las tareas sin asistencia |
| Comprensión | Capacidad de interpretar la comparación de costos |
| Facilidad de uso | Identificación de campos innecesarios, errores y dificultades de navegación |

## 5.4. Tiempos por tarea

| Etapa evaluada            | Meta     | P-01 (E-01) | P-02 (E-02) | P-03 (E-03) |
| ------------------------- | -------- | ----------- | ----------- | ----------- |
| Registro de cuenta        | ≤ 1 min  | 1 min 15 s  | 52 s        | 1 min 24 s  |
| Elaboración de cotización | ≤ 10 min | 4 min 20 s  | 3 min 10 s  | 6 min 20 s  |
| Registro exploratorio     | ≤ 30 s   | 41 s        | 36 s        | 55 s        |
| Registro de materiales    | ≤ 30 s   | 22 s        | 19 s        | 32 s        |
| Registro de mano de obra  | ≤ 30 s   | 24 s        | 21 s        | 35 s        |



## 5.5. Evaluación complementaria del sector construcción

La incorporación de P-03 responde a la necesidad de evaluar la solución en un contexto de mayor diversidad de partidas, materiales, servicios y recursos asociados a la ejecución de una obra.

A diferencia del escenario de vidriería utilizado en las primeras pruebas, un proyecto de construcción puede involucrar diferentes especialidades, subcontrataciones, transportes, herramientas y gastos adicionales.

Los tiempos confirmados de P-03 son 84 s para registro de cuenta, 380 s para cotización y 55, 32 y 35 s para los tres registros de costos. Se excluyen los tiempos hipotéticos adicionales que no forman parte de las mediciones confirmadas.

## 5.6. Análisis cuantitativo de los resultados documentados

Los cálculos incluyen los tiempos de P-01, P-02 y P-03 confirmados por el equipo.

| Actividad | P-01 | P-02 | P-03 | Promedio |
|---|---:|---:|---:|---:|
| Registro de cuenta | 75 s | 52 s | 84 s | 70,33 s |
| Elaboración de cotización | 260 s | 190 s | 380 s | 276,67 s |
| Registro exploratorio | 41 s | 36 s | 55 s | 44,00 s |
| Registro de materiales | 22 s | 19 s | 32 s | 24,33 s |
| Registro de mano de obra | 24 s | 21 s | 35 s | 26,67 s |

| Indicador | Resultado |
|---|---:|
| Registro de cuenta, promedio | 70,33 s |
| Registro de cuenta, cumplimiento ≤ 1 min | 1 de 3 (33,33 %) |
| Cotización, promedio | 4 min 36,67 s |
| Cotización, cumplimiento ≤ 10 min | 3 de 3 (100 %) |
| Registros de costos analizados | 9 |
| Registros de costos ≤ 30 s | 4 (44,44 %) |
| Registros de costos > 30 s | 5 |
| Registro de costos, promedio | 31,67 s |
| Registro de costos, mínimo y máximo | 19 s y 55 s |
| Primer registro, promedio | 44,00 s |
| Registros posteriores, promedio | 25,50 s |
| Registros posteriores ≤ 30 s | 4 de 6 (66,67 %) |
| Reducción entre el promedio inicial y posterior | 42,05 % |

El promedio general de costos se calcula como (41 + 22 + 24 + 36 + 19 + 21 + 55 + 32 + 35) / 9 = 31,67 segundos.
El cumplimiento temporal es (4 / 9) × 100 = 44,44 %, inferior al criterio del 80 %.

La reducción se calcula con los promedios sin redondear como ((44 - 25,5) / 44) × 100 = 42,05 %.
Las diferencias entre tareas y el tamaño de la muestra impiden atribuir esta reducción únicamente al aprendizaje. El cumplimiento temporal por sí solo tampoco acredita autonomía ni uso recurrente.

## 5.7. Interpretación de la reducción temporal

Los tres participantes completaron la cotización dentro de diez minutos. Los tres superaron los treinta segundos en el primer registro. P-03 también superó ese límite en los dos registros posteriores, por lo que conviene evaluar mejoras del formulario y repetir mediciones con tareas comparables.

## 5.8. Fricciones y hallazgos observados

### Dónde se pierden los usuarios

Durante las pruebas documentadas de P-01 y P-02 se identificaron las siguientes dificultades:

1. Después de aceptar una cotización, los participantes no identificaban inmediatamente dónde registrar los costos reales.

2. El formato del formulario de ingreso de costos produjo dudas durante la primera interacción.

3. La transición entre las diferentes pantallas requirió asistencia en determinados momentos.

4. La selección inicial del rubro generó dudas en uno de los participantes.

### Qué elementos ignoran

Los participantes priorizaron el ingreso de información directamente relacionada con el costo de ejecución.

Los campos que recibieron menor atención fueron:

- Horas de trabajo.
- Notas descriptivas.
- Información complementaria del registro.

Los usuarios concentraron su atención principalmente en el monto económico y las cantidades utilizadas.

### Qué ayuda necesitaron

- Identificar la ubicación del registro de costos reales.
- Comprender la navegación entre las distintas etapas.
- Determinar si los montos debían ingresarse como valores netos o con IVA.
- Interpretar la estructura inicial del formulario.

Los registros posteriores de materiales y mano de obra fueron realizados de manera autónoma por P-01 y P-02.

## 5.9. Mejoras identificadas a partir de las pruebas

| Problema identificado | Mejora propuesta | Prioridad |
|---|---|---|
| Dificultad para encontrar el registro de costos | Incorporar un acceso directo desde la orden de trabajo | Alta |
| Confusión entre valores netos y valores con IVA | Incorporar etiquetas explícitas y criterios uniformes de ingreso | Alta |
| Exceso de campos visibles | Mantener visibles únicamente los campos indispensables | Alta |
| Dificultades de navegación | Incorporar botones de continuidad y accesos claramente identificables | Alta |
| Dudas durante la configuración inicial | Simplificar la selección del rubro y ofrecer ejemplos | Media |
| Repetición de información | Permitir reutilizar partidas y registros anteriores | Media |
| Diversidad de costos en proyectos complejos [H] | Incorporar categorías de costos configurables | Media |

Estas mejoras deberán verificarse mediante nuevas pruebas de usabilidad, considerando tanto usuarios que conocen el prototipo como personas que interactúan con él por primera vez.

## 5.10. Evaluación del cumplimiento del experimento

| Criterio | Meta original | Resultado documentado | Estado |
|---|---|---|---|
| Participantes | 5 | 3 participantes en la prueba de usabilidad | Parcial |
| Registro de cuenta | ≤ 1 min | 33,33 % de las mediciones disponibles | Parcial |
| Elaboración de cotización | ≤ 10 min | 100 % de las mediciones disponibles | Cumplido en la muestra medida |
| Registro de costos | 80 % en ≤ 30 s | 44,44 % | No cumplido |
| Registro posterior a la exploración | ≤ 30 s | 66,67 % de los seis registros posteriores documentados | Cumplimiento parcial |
| Registro recurrente durante varios días | Al menos 3 de 5 participantes | Sin seguimiento longitudinal completo | Inconcluso |
| Autonomía durante todo el recorrido | Completar el flujo sin asistencia | Se identificaron solicitudes de ayuda | Parcial |

El experimento permitió obtener evidencia inicial sobre la facilidad de uso y los tiempos de interacción con el prototipo.

La disponibilidad de los participantes limitó el tamaño de la muestra y el seguimiento durante períodos prolongados.

Por esta razón, los resultados permiten evaluar parcialmente la usabilidad de la solución, mientras que la adopción recurrente continúa pendiente de validación.

---

# 6. Tarjeta de aprendizaje

## 6.1. Creíamos que

Los contratistas independientes y las pequeñas empresas estarían dispuestos a registrar sus costos reales de manera recurrente si disponían de una herramienta sencilla, rápida y adaptada a sus actividades habituales.

Considerábamos que la utilización de partidas preconfiguradas permitiría reducir el tiempo necesario para elaborar cotizaciones y que un formulario simplificado facilitaría el registro de costos dentro de un límite de 30 segundos.

Asimismo, planteamos que una misma estructura de presupuestación podría adaptarse a diferentes especialidades mediante la configuración de partidas y componentes reutilizables.

## 6.2. Para verificarlo hicimos

Se desarrolló un prototipo en Figma que representa el recorrido principal de ÍndicePartidas.

Se realizaron pruebas de usabilidad con tres participantes previamente entrevistados:

- P-01 / E-01: instalador independiente de vidriería.
- P-02 / E-02: instalador de vidriería y aluminio.
- P-03 / E-03: contratista general de construcción y electricidad.

Las pruebas permitieron explorar la interacción de los usuarios con las principales funcionalidades de la solución.

El análisis cuantitativo se realizó utilizando los registros cronometrados disponibles de P-01, P-02 y P-03.

## 6.3. El criterio era

El experimento original estableció los siguientes criterios:

- Contar con cinco participantes.
- Conseguir que al menos tres participantes realizaran tres registros de costos reales.
- Lograr que al menos el 80 % de los registros se completara en 30 segundos o menos, sin asistencia.
- Evaluar la continuidad del registro durante varios días.

Adicionalmente, para la prueba de usabilidad se establecieron los siguientes umbrales:

- Registro de cuenta en un minuto o menos.
- Elaboración de cotizaciones en diez minutos o menos.
- Comprensión del proceso de comparación entre los costos presupuestados y ejecutados.

## 6.4. Observamos que

- Los dos participantes con mediciones completas elaboraron sus cotizaciones dentro del límite establecido de diez minutos.

- El tiempo promedio de elaboración de cotizaciones fue de 4 minutos y 36,67 segundos.

- El tiempo promedio de registro de costos fue de 31,67 segundos.

- El 44,44 % de los registros documentados cumplió el límite de 30 segundos.

- Los primeros registros presentaron mayores dificultades y tiempos de ejecución.

- Los registros posteriores alcanzaron un tiempo promedio de 25,50 segundos.

- Se observó una reducción del 42,05 % en el tiempo promedio respecto de la primera interacción.

- Los participantes presentaron dificultades para identificar el acceso al registro de costos después de aceptar una cotización.

- Existieron dudas respecto del tratamiento de los valores netos y los valores con IVA.

- Los participantes priorizaron el ingreso de montos y cantidades sobre los campos complementarios.

- La disponibilidad de los entrevistados limitó la participación y el seguimiento prolongado planteado originalmente.

## 6.5. Aprendimos que

La rapidez de interacción depende tanto de la cantidad de información solicitada como de la claridad de la navegación y de la familiarización del usuario con la herramienta.

La utilización de partidas preconfiguradas presenta resultados favorables para la elaboración de cotizaciones dentro de los tiempos establecidos.

Asimismo, las dificultades observadas durante el primer registro indican que existe una oportunidad de mejora en la experiencia inicial del usuario.

La reducción de los tiempos en los registros posteriores sugiere que los participantes pueden familiarizarse rápidamente con el procedimiento de captura de costos.

Otro aprendizaje relevante corresponde a la necesidad de mantener una estructura flexible que permita representar diferentes especialidades, considerando que los proyectos de construcción pueden incorporar una mayor diversidad de partidas y categorías de costos [H].

Finalmente, la facilidad de uso constituye una condición necesaria para favorecer la adopción de la herramienta, aunque todavía debe comprobarse si los usuarios mantendrán el registro de información durante la ejecución cotidiana de sus trabajos.

## 6.6. Qué hipótesis se mantienen pendientes

- Registro recurrente de costos reales durante períodos prolongados.
- Cumplimiento del 80 % de registros dentro de 30 segundos en condiciones reales de trabajo.
- Utilización completamente autónoma de la plataforma.
- Adaptación del sistema a proyectos de mayor complejidad.
- Reducción efectiva del tiempo frente al método habitual de cada contratista.
- Disposición efectiva a contratar una suscripción.
- Retención de usuarios después del período de prueba gratuita.
- Calidad y confiabilidad de la información destinada a la generación del índice agregado de precios.

## 6.7. Decisión

**Perseverar con ajustes en la solución y ampliar la validación en condiciones reales de trabajo.**

La evidencia disponible permite continuar con el desarrollo de la propuesta, manteniendo como núcleo principal las siguientes funcionalidades:

1. Elaboración de cotizaciones mediante partidas reutilizables.
2. Registro simplificado de costos reales.
3. Comparación entre los costos presupuestados y los costos ejecutados.

Se priorizarán las siguientes mejoras:

- Simplificación del formulario de registro.
- Reducción de la cantidad de campos obligatorios.
- Acceso directo al registro de costos desde la orden de trabajo.
- Identificación explícita del tratamiento de los montos netos y con IVA.
- Reutilización de partidas y componentes.
- Mejora de la navegación entre las etapas del proceso.
- Evaluación de categorías de costos adaptables a diferentes especialidades.

La decisión de perseverar se fundamenta en los resultados favorables obtenidos en la elaboración de cotizaciones, la disminución de los tiempos posteriores de registro y la existencia de dificultades de usabilidad que pueden abordarse mediante ajustes específicos de diseño.

## 6.8. Próximo experimento

Se propone realizar un piloto de utilización en condiciones reales de trabajo durante un período de siete días.

### Hipótesis

Los contratistas utilizarán recurrentemente la plataforma para registrar sus costos reales si el procedimiento requiere pocos pasos y puede completarse desde un dispositivo móvil.

### Procedimiento

1. Seleccionar participantes que dispongan de trabajos activos durante el período de evaluación.
2. Configurar las partidas correspondientes a sus especialidades.
3. Solicitar la creación de una cotización asociada a un trabajo real.
4. Registrar los costos a medida que se produzcan durante la ejecución.
5. Medir los tiempos de registro, la frecuencia de utilización y las solicitudes de asistencia.
6. Solicitar al participante que consulte la comparación entre lo presupuestado y lo ejecutado.
7. Realizar una entrevista de seguimiento al finalizar el período.

### Criterios de evaluación propuestos [H]

| Indicador | Meta |
|---|---|
| Participantes que realizan al menos tres registros | ≥ 60 % |
| Registros completados en 30 segundos o menos | ≥ 80 % |
| Registros realizados sin asistencia | ≥ 80 % |
| Participantes que consultan la comparación de costos | ≥ 60 % |
| Duración del seguimiento | 7 días |

Los criterios deberán quedar establecidos antes de iniciar el nuevo experimento.

Se registrará la cantidad efectiva de participantes, incluyendo los abandonos, las dificultades encontradas y los casos en que no existan gastos o actividades que registrar durante el período.

---

# 7. Conclusión

Las pruebas de usabilidad realizadas permitieron obtener evidencia inicial sobre el funcionamiento de ÍndicePartidas y su capacidad para facilitar la elaboración de cotizaciones y el registro de costos reales.

Los resultados cronometrados disponibles muestran que la elaboración de cotizaciones mediante partidas preconfiguradas puede completarse dentro del tiempo establecido, alcanzando un promedio de 4 minutos y 36,67 segundos en los dos participantes con mediciones documentadas.

Respecto del registro de costos reales, se obtuvo un tiempo promedio de 31,67 segundos. Sin embargo, solamente el 44,44 % de los registros cumplió individualmente el límite de 30 segundos, situándose por debajo del objetivo original del 80 %.

La disminución del 42,05 % en los tiempos posteriores al primer registro constituye una señal favorable respecto de la facilidad de aprendizaje de la interfaz y permite identificar oportunidades concretas de mejora en la experiencia inicial del usuario.

La participación de contratistas pertenecientes a los rubros de vidriería, construcción y electricidad permitió ampliar el alcance de la evaluación y plantear nuevas necesidades relacionadas con la configuración de partidas, la diversidad de costos y la adaptación a diferentes contextos de trabajo.

Entre las principales limitaciones del experimento se encuentran el tamaño de la muestra, la disponibilidad de los participantes, la falta de seguimiento prolongado y la necesidad de consolidar las mediciones de todos los participantes.

En consecuencia, el equipo considera que la hipótesis de facilidad de uso presenta evidencia parcial favorable, mientras que la hipótesis de utilización recurrente y la viabilidad comercial continúan pendientes de validación.

A partir de estos resultados, se decide perseverar con ajustes en el diseño y avanzar hacia una nueva etapa de experimentación en condiciones reales de trabajo.

El objetivo principal de ÍndicePartidas se mantiene centrado en permitir que los contratistas conozcan sus costos reales, identifiquen desviaciones económicas y utilicen la información histórica de sus trabajos para mejorar la precisión de sus futuras cotizaciones.