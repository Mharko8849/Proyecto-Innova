# Notas de entrevistas de solución — ÍndicePartidas

## 1. Objetivo

Evaluar la facilidad de uso del prototipo de ÍndicePartidas mediante la observación directa de participantes pertenecientes al segmento objetivo, identificando dificultades de navegación, tiempos de ejecución, necesidades de asistencia y oportunidades de mejora.

La prueba busca determinar si los usuarios pueden completar el recorrido principal de la solución, desde la elaboración de una cotización hasta la comparación entre los costos presupuestados y los costos reales de ejecución.

Los resultados se encuentran vinculados con la tarjeta de prueba y la tarjeta de aprendizaje documentadas en `Trabajos-Clases/experimento.md`.

---

## 2. Participantes

Se realizaron pruebas de usabilidad con tres participantes previamente entrevistados durante la etapa de identificación del problema.

| Participante | Entrevista | Perfil | Especialidad |
|---|---|---|---|
| P-01 | E-01 | Instalador independiente | Vidriería y ventanería |
| P-02 | E-02 | Instalador con apoyo de un ayudante | Vidriería y aluminio |
| P-03 | E-03 | Contratista general y coordinador de obras | Construcción y electricidad |

Los códigos P-01, P-02 y P-03 identifican a los participantes durante las pruebas de solución y corresponden a los mismos entrevistados registrados como E-01, E-02 y E-03.

La cantidad de participantes estuvo condicionada por la disponibilidad de los entrevistados.

La incorporación de diferentes especialidades permitió ampliar el alcance de la evaluación y explorar la adaptabilidad de la solución a distintos contextos de trabajo.

---

## 3. Metodología

Se utilizó un prototipo desarrollado en Figma que representa las principales funcionalidades de ÍndicePartidas.

El recorrido de evaluación contempló las siguientes actividades:

1. Registrar una cuenta.
2. Seleccionar el rubro correspondiente.
3. Crear un cliente.
4. Elaborar una cotización utilizando partidas preconfiguradas.
5. Revisar el documento comercial.
6. Aceptar la cotización.
7. Generar una orden de trabajo.
8. Registrar costos reales de ejecución.
9. Consultar la comparación entre los costos presupuestados y ejecutados.

Durante las pruebas se consideraron los siguientes indicadores:

- Tiempo de ejecución de cada tarea.
- Dificultades de navegación.
- Errores de interpretación.
- Campos ignorados.
- Solicitudes de asistencia.
- Comprensión de los resultados.
- Oportunidades de mejora.

### Criterios de evaluación

| Actividad | Criterio de éxito |
|---|---|
| Registro de cuenta | ≤ 1 minuto |
| Elaboración de cotización | ≤ 10 minutos |
| Registro de costo real | ≤ 30 segundos |
| Navegación | Completar el recorrido sin bloqueos |
| Autonomía | Realizar las actividades sin asistencia |
| Comprensión | Interpretar las diferencias entre costos presupuestados y ejecutados |

---

## 4. Participante P-01 / E-01

### Perfil

Instalador independiente dedicado a trabajos de vidriería, ventanería y obras menores.

Realiza personalmente las actividades de presupuestación y ejecución, por lo que la disponibilidad de tiempo constituye una limitación importante para incorporar nuevas tareas administrativas.

### Resultados obtenidos

| Actividad | Tiempo | Cumplimiento |
|---|---:|---|
| Registro de cuenta | 1 min 15 s | No |
| Elaboración de cotización | 4 min 20 s | Sí |
| Registro exploratorio de costo | 41 s | No |
| Registro de compra de materiales | 22 s | Sí |
| Registro de mano de obra | 24 s | Sí |

### Dónde se perdió

El participante presentó dudas durante la selección inicial del rubro, lo que aumentó el tiempo necesario para completar el registro de cuenta.

Durante el primer ingreso de costos necesitó familiarizarse con la estructura del formulario y la información solicitada.

### Qué ignoró

Durante la prueba se identificó una preferencia por ingresar directamente el monto económico y las cantidades utilizadas, dejando en segundo plano los campos correspondientes a horas de trabajo y observaciones adicionales.

### Qué ayuda necesitó

Las dificultades compartidas con P-02 estuvieron relacionadas con la navegación entre pantallas, la ubicación del registro de costos y la interpretación de los montos netos y con IVA.

Los dos últimos registros de costos fueron completados sin asistencia.

### Aprendizaje obtenido

La facilidad de aprendizaje resulta especialmente relevante para trabajadores independientes que concentran las responsabilidades administrativas y operativas de su negocio.

La disminución de los tiempos posteriores al primer registro sugiere que una interfaz simplificada puede facilitar la incorporación del procedimiento dentro de sus actividades habituales.

### Siguiente paso y acciones concretas del participante

Además de participar en la prueba de usabilidad, P-01 mantuvo una colaboración activa con el equipo durante el proceso de investigación y validación de la solución.

Entre las acciones realizadas se encuentran:

- Entrega de un presupuesto real utilizado en su actividad comercial.
- Presentación de sus registros habituales de cotización.
- Entrega parcial de información relacionada con precios de materiales.
- Aceptación de todas las reuniones adicionales solicitadas por el equipo.
- Facilitación del contacto de un contratista de construcción y electricidad, posteriormente identificado como E-03.
- Compromiso de probar el software cuando se encuentre disponible una versión funcional.
- Aceptación de participar en un piloto gratuito de 30 días.

Estas acciones representan evidencia de interés mediante comportamientos que implicaron dedicar tiempo, compartir información económica y facilitar la incorporación de un nuevo participante al proceso de validación.

La colaboración de P-01 permitió complementar las observaciones obtenidas durante la prueba de usabilidad con antecedentes asociados a su procedimiento real de trabajo.

El siguiente paso consistirá en realizar el piloto comprometido una vez que se encuentre disponible el MVP funcional.

Durante esta etapa se evaluarán la utilización recurrente, el registro de costos reales, el beneficio económico obtenido y la decisión de continuar mediante una suscripción pagada.

---

## 5. Participante P-02 / E-02

### Perfil

Instalador de vidrios y ventanas que trabaja con apoyo de un ayudante y utiliza procedimientos manuales para elaborar sus presupuestos.

Durante la entrevista inicial manifestó dificultades para conocer su margen real de ganancia y señaló que la elaboración de cotizaciones representa una carga administrativa importante.

### Resultados obtenidos

| Actividad | Tiempo | Cumplimiento |
|---|---:|---|
| Registro de cuenta | 52 s | Sí |
| Elaboración de cotización | 3 min 10 s | Sí |
| Registro exploratorio de costo | 36 s | No |
| Registro de compra de materiales | 19 s | Sí |
| Registro de mano de obra | 21 s | Sí |

### Dónde se perdió

El participante completó autónomamente el registro de cuenta.

Durante la primera interacción con el formulario de costos presentó dificultades relacionadas con la interpretación de los campos y la estructura de ingreso de información.

### Qué ignoró

Se concentró principalmente en los campos relacionados con las cantidades y los montos económicos.

Los campos de horas de trabajo y observaciones descriptivas recibieron menor atención.

### Qué ayuda necesitó

Durante el recorrido se identificaron dificultades compartidas con P-01 relacionadas con la navegación posterior a la aceptación de la cotización y la interpretación de los valores monetarios.

Los registros posteriores de materiales y mano de obra fueron completados sin asistencia.

### Aprendizaje obtenido

La utilización de partidas preconfiguradas permitió completar la elaboración de la cotización dentro del tiempo establecido.

La reducción del tiempo de registro después del primer intento constituye una señal favorable respecto de la facilidad de aprendizaje de la plataforma.

### Siguiente paso

Se propone evaluar la configuración de productos mediante componentes reutilizables y comprobar si el participante puede utilizar la herramienta durante varios trabajos consecutivos.

Asimismo, se buscará determinar si las funcionalidades de registro y comparación económica permiten mejorar el conocimiento de su margen real de ganancia.

La participación de P-02 en la prueba permitió obtener evidencia de interacción directa con la solución.

No se dispone de un compromiso comercial posterior confirmado para este participante.

---

## 6. Participante P-03 / E-03

### Perfil

Contratista general dedicado a proyectos de construcción y electricidad, con responsabilidades relacionadas con la elaboración de presupuestos, coordinación de especialistas y supervisión de trabajos.

Durante la entrevista inicial manifestó que utiliza información histórica y solicita presupuestos a diferentes prestadores para verificar los precios de sus proyectos.

También identificó la importancia de disponer de información económica confiable y actualizada, además de contar con referencias de especialistas calificados.

### Objetivo específico de la prueba

Evaluar la adaptación del prototipo a proyectos que pueden presentar una mayor cantidad de partidas, materiales, actividades y categorías de costos.

La participación de P-03 permite ampliar la evaluación hacia un contexto diferente al de los instaladores de vidriería.

### Categorías de costos consideradas

- Compra de materiales.
- Mano de obra.
- Transporte de materiales.
- Subcontratación de servicios.
- Compra adicional de insumos.
- Arriendo de herramientas.
- Gastos imprevistos.

### Tiempos confirmados por el equipo

| Actividad | Tiempo registrado |
|---|---:|
| Registro de cuenta | 1 min 24 s |
| Elaboración de cotización | 6 min 20 s |
| Registro exploratorio | 55 s |
| Compra de materiales | 32 s |
| Mano de obra | 35 s |

Estos tiempos corresponden a la prueba realizada por P-03 y se incorporan al análisis consolidado. Las categorías adicionales sin mediciones confirmadas quedan excluidas.

### Aspectos que requieren consolidación

- Dificultades específicas durante la navegación.
- Campos ignorados durante el registro.
- Necesidades de asistencia.
- Comprensión de la comparación económica.
- Siguiente paso acordado con el participante.

### Aprendizaje asociado al perfil

La información recopilada durante la entrevista E-03 permite identificar la necesidad de considerar proyectos que involucren diferentes especialidades y prestadores.

Se plantea como hipótesis que la incorporación de categorías configurables, partidas reutilizables y mecanismos de registro simplificado podría facilitar el control económico de estos proyectos [H].

---

## 7. Resultados cuantitativos consolidados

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

---

## 8. Principales fricciones identificadas

| Fricción | Evidencia | Consecuencia |
|---|---|---|
| Dificultad para seleccionar el rubro | P-01 | Aumento del tiempo de configuración inicial |
| Dificultad para localizar el registro de costos | P-01 y P-02 | Interrupción del recorrido |
| Confusión en la estructura del formulario | P-01 y P-02 | Mayor tiempo durante el primer registro |
| Dudas sobre valores netos y con IVA | P-01 y P-02 | Riesgo de inconsistencias económicas |
| Omisión de campos secundarios | P-01 y P-02 | Necesidad de revisar la cantidad de información solicitada |
| Necesidad de asistencia en la navegación | P-01 y P-02 | Menor autonomía durante la primera utilización |

---

## 9. Cambios definidos a partir de las entrevistas

A partir de las dificultades observadas se establecieron las siguientes mejoras para la evolución del prototipo.

| Identificador | Mejora propuesta | Origen | Prioridad |
|---|---|---|---|
| M-01 | Incorporar acceso directo al registro de costos desde la orden de trabajo | P-01 y P-02 | Alta |
| M-02 | Diferenciar explícitamente los montos netos y con IVA | P-01 y P-02 | Alta |
| M-03 | Reducir los campos obligatorios del formulario | P-01 y P-02 | Alta |
| M-04 | Simplificar la navegación entre cotización, orden y ejecución | P-01 y P-02 | Alta |
| M-05 | Incorporar ejemplos durante la selección del rubro | P-01 | Media |
| M-06 | Permitir reutilizar partidas y configuraciones anteriores | E-01 y E-02 | Media |
| M-07 | Evaluar categorías de costos adaptables a distintas especialidades | E-03 [H] | Media |

La implementación y efectividad de cada mejora deberán comprobarse mediante una nueva evaluación del prototipo.

---

## 10. Limitaciones de las pruebas

Durante el proceso de validación se identificaron las siguientes limitaciones:

- Disponibilidad de los participantes.
- Cantidad reducida de usuarios evaluados.
- Participación de personas previamente entrevistadas.
- Utilización de partidas preconfiguradas.
- Ausencia de una comparación cronometrada equivalente con los métodos habituales de trabajo.
- Falta de seguimiento durante períodos prolongados.
- Alcance exploratorio de las mediciones de tres participantes.
- Existencia de un compromiso de participación futura en el piloto gratuito por parte de P-01, cuya ejecución dependerá de la disponibilidad del MVP funcional.
- Ausencia de evidencia de contratación pagada y renovación de suscripciones.


El prototipo utilizado durante las sesiones corresponde a la representación desarrollada en Figma.

La versión HTML incluida en el repositorio constituye una demostración del recorrido de la solución. Los datos ficticios utilizados en dicha demostración se mantienen separados de los resultados obtenidos con los participantes.

---

## 11. Relación con las hipótesis del proyecto

| Hipótesis | Estado | Fundamento |
|---|---|---|
| Los usuarios pueden elaborar cotizaciones en menos de diez minutos | Evidencia inicial favorable | P-01, P-02 y P-03 completaron la tarea dentro del límite |
| Los usuarios pueden registrar costos en menos de treinta segundos | Parcialmente respaldada | Cuatro de nueve registros cumplieron el tiempo establecido |
| La familiarización reduce los tiempos de registro | Evidencia inicial favorable | Reducción observada del 42,05 % |
| Los usuarios pueden completar todo el recorrido sin asistencia | Parcialmente respaldada | Se identificaron dificultades de navegación |
| Los usuarios registrarán costos de manera recurrente | Pendiente de validación | Falta seguimiento longitudinal |
| La solución puede adaptarse a diferentes especialidades | En evaluación | Participación de usuarios de vidriería y construcción |
| Los usuarios contratarán una suscripción | Pendiente de validación | Falta comprobar la conversión efectiva a pago |

---

## 12. Decisión del equipo

**Perseverar con ajustes en la experiencia de usuario y ampliar la validación en condiciones reales de trabajo.**

Las pruebas permitieron identificar oportunidades concretas de mejora en la navegación, la configuración inicial y el registro de información económica.

Los resultados disponibles muestran que los participantes pueden elaborar cotizaciones dentro de los tiempos establecidos y que los registros posteriores a la primera interacción presentan una disminución considerable en su tiempo de ejecución.

Sin embargo, el porcentaje general de registros completados dentro de los treinta segundos fue inferior al objetivo original del 80 %.

En consecuencia, se mantendrán como núcleo de la solución las siguientes funcionalidades:

1. Elaboración de cotizaciones mediante partidas reutilizables.
2. Registro simplificado de costos reales durante la ejecución.
3. Comparación entre los costos presupuestados y ejecutados.

La siguiente etapa deberá comprobar el uso recurrente de estas funcionalidades, la autonomía de los usuarios y la disposición efectiva a contratar el servicio.

---

## 13. Documentos relacionados

- [Bitácora de contactos](../Trabajos-Clases/bitacora-contactos.md)
- [Resumen de entrevistas](../Trabajos-Clases/resumen-entrevistas.md)
- [Punto de vista](../Trabajos-Clases/punto-de-vista.md)
- [Experimento](../Trabajos-Clases/experimento.md)
- [Propuesta de valor](../Trabajos-Clases/propuesta-valor.md)
- [Problema y solución](../Trabajos-Clases/problema-solucion.md)
- [Modelo de negocio](../Trabajos-Clases/Modelo_Negocio.md)
- [Pricing](../Trabajos-Clases/Pricing.md)
- [Unit Economics](../Trabajos-Clases/unit-economics.md)
