# Bitácora de decisiones — Grupo 1 — ÍndicePartidas

## 1. Objetivo

Documentar las principales decisiones adoptadas durante el proceso de investigación, validación del problema, definición de la propuesta de valor y evaluación del modelo de negocio de ÍndicePartidas.

La bitácora permite identificar la relación entre los supuestos iniciales, la evidencia recopilada, los aprendizajes obtenidos y las modificaciones realizadas durante el desarrollo del proyecto.

## 2. Metodología de registro

Cada decisión se documenta considerando:

- Identificador de la decisión.
- Fecha o período de referencia.
- Supuesto inicial.
- Evidencia disponible.
- Decisión adoptada o propuesta.
- Justificación.
- Documentos relacionados.

La presente bitácora consolida retrospectivamente las decisiones documentadas en el repositorio, los resultados de entrevistas, las pruebas del prototipo y las revisiones posteriores del equipo.

Las fechas asociadas a commits corresponden al registro documental disponible y pueden diferir del momento exacto en que se discutió internamente cada decisión.

### Criterio de trazabilidad

- [E-NN]: Evidencia de entrevistas.
- [P-NN]: Evidencia de pruebas de solución.
- [H]: Hipótesis o interpretación del equipo.
- [C]: Resultado de un cálculo.
- [GIT]: Antecedente disponible en el historial del repositorio.

---

# 3. Registro cronológico de decisiones

## D-01 — Reencuadre del problema principal

**Período de referencia:** Octubre de 2026.

**Registro documental:** Commit `e4dfbdf` — 27/10/2026.

### Qué pensábamos

Inicialmente se consideraba que el problema principal correspondía a la dificultad de elaborar cotizaciones y acceder a información actualizada sobre precios de mercado.

### Qué encontramos

- E-01 no realiza una comparación sistemática al finalizar sus trabajos.
- E-02 desconoce su margen real de ganancia.
- E-05 identifica desviaciones económicas durante la ejecución.
- E-06 reporta sobrecostos asociados a contingencias y tiempos muertos.

### Qué cambiamos

Se amplió el alcance del problema hacia la relación entre presupuestación, ejecución y resultado económico.

### Decisión

Priorizar el desarrollo de una solución que permita comparar los costos presupuestados con los costos reales de cada trabajo.

### Justificación

La elaboración del presupuesto representa solamente una parte del ciclo económico del contratista.

La información obtenida durante la ejecución puede utilizarse para identificar desviaciones y mejorar futuras cotizaciones.

### Documentos relacionados

- `punto-de-vista.md`
- `problema-solucion.md`
- `propuesta-valor.md`
- `resumen-entrevistas.md`

---

## D-02 — Priorización del control privado de costos

**Período de referencia:** Octubre de 2026.

**Registro documental relacionado:** Commit `8b93eb2` — 28/10/2026.

### Qué pensábamos

El índice agregado de precios reales constituiría la principal propuesta de valor para los usuarios.

### Qué encontramos

E-03 manifestó interés en consultar referencias económicas actualizadas.

E-05 expresó preocupación por la exposición de márgenes comerciales.

E-06 identificó limitaciones en la utilización de precios generales debido a convenios y descuentos específicos con proveedores.

### Qué cambiamos

Se estableció como prioridad la generación de valor mediante el control de los costos propios de cada empresa.

### Decisión

Mantener el historial privado y la comparación económica dentro del recorrido principal.

El índice agregado se conserva como una oportunidad de evolución posterior.

### Tipo de cambio

Reorientación de la propuesta de valor dentro del desafío original.

### Justificación

El producto debe entregar beneficios al usuario incluso cuando todavía no exista una base agregada de información suficientemente representativa.

### Documentos relacionados

- `propuesta-valor.md`
- `Modelo_Negocio.md`
- `problema-solucion.md`
- `../coding-template-main/Implementation_phases.md`

---

## D-03 — Definición del segmento inicial

**Período de referencia:** Octubre de 2026.

### Qué pensábamos

La solución podría atender simultáneamente a contratistas pertenecientes a diferentes especialidades técnicas.

### Qué encontramos

E-01 y E-02 permitieron identificar necesidades específicas relacionadas con:

- Presupuestación manual.
- Configuración de productos.
- Uso de materiales y componentes variables.
- Desconocimiento del margen real.
- Necesidad de registros simplificados.

Las demás entrevistas permitieron identificar diferencias relevantes entre los procedimientos utilizados por cada especialidad.

### Decisión

Utilizar vidriería y ventanería como segmento inicial de evaluación del recorrido principal.

Construcción, electricidad y climatización se consideran contextos complementarios para comprobar la adaptabilidad del producto.

### Justificación

La selección permite trabajar con un caso delimitado, comparar las necesidades de dos usuarios pertenecientes a un mismo rubro y reducir la complejidad de la primera implementación.

### Documentos relacionados

- `resumen-entrevistas.md`
- `punto-de-vista.md`
- `propuesta-valor.md`
- `problema-solucion.md`

---

## D-04 — Incorporación de partidas configurables mediante componentes

**Período de referencia:** Noviembre de 2026.

**Registro documental:** Commit `19bbd5e` — 09/11/2026.

### Qué pensábamos

Un conjunto de partidas predeterminadas permitiría cubrir las principales necesidades de presupuestación.

### Qué encontramos

E-01 y E-02 identificaron la necesidad de configurar productos según diferentes características:

- Tipo de vidrio.
- Espesor.
- Dimensiones.
- Material de estructura.
- Línea de perfiles.
- Manillas.
- Rodamientos.
- Accesorios.

### Qué cambiamos

Se incorporó el concepto de cotización modular mediante componentes reutilizables.

### Decisión

Integrar un configurador mínimo dentro de la funcionalidad de elaboración de cotizaciones.

### Justificación

El mecanismo permite representar diferentes productos sin obligar al usuario a reconstruir completamente el presupuesto cada vez que cambian las características del trabajo.

### Documentos relacionados

- `Entrevista-Validar Hipotesis.md`
- `propuesta-valor.md`
- `problema-solucion.md`
- `../requerimientos-funcionales.md`

---

## D-05 — Simplificación del registro de costos

**Registro documental:** Commit `fd6a81d` — 10/11/2026.

### Qué pensábamos

Los usuarios podrían registrar costos reales en 30 segundos o menos desde la primera interacción.

### Qué encontramos

| Indicador | Resultado |
|---|---:|
| Primer registro P-01 | 41 segundos |
| Primer registro P-02 | 36 segundos |
| Primer registro P-03 | 55 segundos |
| Cumplimiento general | 44,44 % |
| Cumplimiento posterior al primer intento | 66,67 % |
| Reducción promedio del tiempo de registro | 42,05 % |

Los participantes presentaron dificultades relacionadas con la navegación, interpretación de montos y comprensión de los campos del formulario.

### Qué cambiamos

Se definieron ajustes en la experiencia de usuario orientados a reducir la complejidad de la primera interacción.

### Decisión

- Priorizar montos y cantidades.
- Reducir los campos obligatorios.
- Incorporar acceso directo desde la orden de trabajo.
- Identificar claramente los valores netos y con IVA.
- Simplificar la navegación.

### Justificación

El resultado general fue inferior al objetivo establecido del 80 %.

La disminución de los tiempos posteriores al primer intento constituye una señal favorable de aprendizaje y permite justificar nuevas iteraciones del diseño.

### Estado

Mejoras definidas. Su efectividad requiere una nueva prueba posterior a la implementación.

### Documentos relacionados

- `experimento.md`
- `../prototipo/pruebas-solucion.md`
- `problema-solucion.md`

---

## D-06 — Delimitación del producto mínimo viable

**Período de referencia:** Octubre y noviembre de 2026.

**Registro documental relacionado:** Commit `8b93eb2` — 28/10/2026.

### Qué pensábamos

La primera versión podría incorporar cotizaciones, control de costos, historial avanzado, índice de mercado, directorio y configuración general de diferentes rubros.

### Qué encontramos

El análisis de las entrevistas y de los requerimientos técnicos permitió identificar que el desarrollo simultáneo de todas las funcionalidades incrementaría la complejidad del producto y dificultaría la evaluación del beneficio principal.

### Decisión

Limitar el MVP a tres funcionalidades principales.

| Código | Funcionalidad |
|---|---|
| MVP-01 | Elaboración de cotizaciones mediante partidas reutilizables |
| MVP-02 | Registro simplificado de costos reales |
| MVP-03 | Comparación entre costos presupuestados y ejecutados |

### Funcionalidades postergadas

- Índice agregado de precios.
- Directorio de prestadores.
- Historial avanzado.
- Detección de valores anómalos.
- Administración avanzada de permisos.
- Configuración avanzada de nuevos rubros.

### Justificación

La primera entrega debe permitir completar un recorrido de principio a fin y comprobar la utilidad principal de la solución.

### Documentos relacionados

- `problema-solucion.md`
- `propuesta-valor.md`
- `../coding-template-main/Implementation_phases.md`

---

## D-07 — Selección del modelo de suscripción SaaS

**Registro documental:** Commit `05313f5` — 03/11/2026.

### Qué pensábamos

La solución podría comercializarse mediante diferentes mecanismos de cobro, incluyendo licencias, cobros por utilización o suscripciones periódicas.

### Qué encontramos

E-02 identificó el precio como una barrera para adquirir herramientas especializadas.

E-01 y E-02 manifestaron interés en modalidades flexibles de contratación y períodos de prueba gratuitos.

E-03 manifestó interés en una suscripción mensual para consultar referencias económicas.

### Decisión

Adoptar una estructura de suscripción SaaS mediante tres planes comerciales.

| Plan | Precio mensual neto |
|---|---:|
| Independiente | $9.990 |
| Pyme | $24.990 |
| Empresa | $59.990 |

Los precios corresponden a hipótesis comerciales.

### Justificación

La suscripción permite evaluar una fuente recurrente de ingresos para financiar infraestructura, soporte y mantenimiento.

### Documentos relacionados

- `Pricing.md`
- `Modelo_Negocio.md`
- `unit-economics.md`

---

## D-08 — Revisión de los límites comerciales

**Fecha de revisión documental:** 11/12/2026.

### Qué pensábamos

La primera estructura comercial contemplaba hasta diez cotizaciones mensuales para el plan Independiente y hasta cuarenta para el plan Pyme.

### Qué encontramos

Durante la revisión interna del modelo comercial se consideró necesario ampliar la capacidad de utilización incluida en los planes y mantener los precios previamente propuestos.

### Qué cambiamos

| Plan | Límite anterior | Límite actualizado |
|---|---:|---:|
| Independiente | 10 cotizaciones | 30 cotizaciones |
| Pyme | 40 cotizaciones | 80 cotizaciones |
| Empresa | Sin límite inicial definido | Sin límite inicial definido |

### Decisión

Mantener los precios mensuales y ampliar los límites de cotizaciones.

### Justificación

La modificación busca evaluar una estructura comercial que permita gestionar un mayor volumen de presupuestos sin obligar a los usuarios a cambiar anticipadamente de plan [H].

Los límites actualizados todavía requieren comprobarse mediante información de utilización efectiva.

### Impacto económico

El cambio mantiene el ARPA estimado de $14.490 mientras se conserven los precios y la distribución de clientes.

Los costos de infraestructura y soporte deberán revisarse si aumenta significativamente la utilización.

### Documentos relacionados

- `Pricing.md`
- `Modelo_Negocio.md`
- `unit-economics.md`

---

## D-09 — Revisión de la diferenciación competitiva

**Fecha de revisión documental:** 11/12/2026.

### Qué pensábamos

La integración entre cotizaciones, registro de costos reales y comparación económica constituiría una característica diferenciadora exclusiva.

### Qué encontramos

La investigación del mercado chileno permitió identificar soluciones que ofrecen funcionalidades similares.

Entre ellas se encuentran:

- RukaOS.
- KRANIO.
- Opencode.
- APU Chile.

### Decisión

Eliminar las afirmaciones de exclusividad comercial que no contaban con suficiente respaldo.

La diferenciación propuesta se concentra en:

- Especialización en pequeños contratistas.
- Configuración de productos mediante componentes.
- Registro simplificado.
- Menor precio inicial frente a determinadas alternativas.
- Cobro por volumen de cotizaciones y usuarios.

### Justificación

La existencia de alternativas comerciales obliga a comprobar que la solución entrega beneficios relevantes para el segmento seleccionado.

### Documentos relacionados

- `competencia.md`
- `Pricing.md`
- `propuesta-valor.md`
- `por-que-ahora.md`

---

## D-10 — Revisión del modelo económico

**Fecha de revisión documental:** 11/12/2026.

### Qué pensábamos

El escenario económico original contemplaba un CAC de $30.000 y una relación LTV/CAC de 3,65.

### Qué encontramos

El cálculo inicial presentaba diferencias documentales respecto de la incorporación del tiempo de captación, la atención de prospectos y los costos asociados a la prueba gratuita.

También se identificó la necesidad de respaldar las estimaciones de infraestructura y procesamiento de pagos mediante referencias comerciales nacionales.

### Qué cambiamos

| Indicador | Escenario original | Escenario revisado |
|---|---:|---:|
| ARPA | $14.490 | $14.490 |
| Costo directo mensual | $3.550 | $3.696 |
| Margen bruto | 75,50 % | 74,49 % |
| CAC | $30.000 | $75.000 |
| LTV | $109.400 | $107.937 |
| LTV/CAC | 3,65 | 1,44 |
| Recuperación | 2,74 meses | 6,95 meses |

Los dos escenarios corresponden a estimaciones económicas.

### Decisión

Adoptar el escenario revisado como referencia para evaluar la viabilidad inicial del proyecto.

### Justificación

El cálculo actualizado identifica explícitamente el valor del tiempo comercial, los contactos que no generan ventas y los costos de soporte e infraestructura.

También permite evaluar escenarios pesimistas y optimistas y determinar los puntos de ruptura del modelo.

### Documentos relacionados

- `unit-economics.md`
- `Pricing.md`
- `Modelo_Negocio.md`

---

## D-11 — Diferenciación de la estrategia comercial por segmento

**Fecha de revisión documental:** 11/12/2026.

### Qué pensábamos

El mismo procedimiento de venta y atención personalizada podría utilizarse para todos los planes comerciales.

### Qué encontramos

El análisis económico por cuenta presentó diferencias relevantes entre los planes Independiente y Pyme.

| Indicador | Independiente | Pyme |
|---|---:|---:|
| Contribución mensual | $7.048 | $19.533 |
| LTV/CAC estimado | 0,94 | 2,60 |
| Recuperación estimada | 10,64 meses | 3,84 meses |

### Decisión propuesta

Evaluar una estrategia de autoservicio para el plan Independiente y una estrategia de acompañamiento comercial para el plan Pyme.

### Justificación

La contribución económica estimada del plan Independiente dificulta sostener un proceso de adquisición intensivo en horas de atención personalizada.

La estrategia deberá comprobarse mediante mediciones reales de adquisición, conversión y retención.

### Documentos relacionados

- `Pricing.md`
- `unit-economics.md`
- `Modelo_Negocio.md`

---

## D-12 — Evaluación de referidos como canal de adquisición

**Fecha de consolidación documental:** 12/12/2026.

### Qué pensábamos

El contacto directo con empresas y profesionales permitiría acceder a potenciales participantes y futuros clientes.

### Qué encontramos

Durante la investigación se registraron:

- Doce contactos realizados.
- Seis conversaciones efectivas.
- Seis contactos sin respuesta.
- Una referencia proporcionada por E-01 que permitió contactar a E-03.

La tasa de respuesta observada durante la investigación fue del 50 %.

### Decisión propuesta

Evaluar las recomendaciones entre contratistas y los referidos de proveedores como canales complementarios de adquisición.

### Justificación

La referencia de E-01 permitió acceder a un participante de otra especialidad.

Esta experiencia constituye un antecedente para formular una hipótesis de adquisición mediante recomendaciones.

La tasa de respuesta observada durante las entrevistas no equivale a una tasa de conversión comercial.

### Documentos relacionados

- `bitacora-contactos.md`
- `resumen-entrevistas.md`
- `Modelo_Negocio.md`
- `unit-economics.md`

---

## D-13 — Incorporación de evidencia documental y compromiso de piloto

**Fecha de consolidación documental:** 12/12/2026.

### Qué encontramos

E-01 realizó diferentes acciones durante la investigación:

- Entregó un presupuesto real.
- Mostró sus registros habituales de cotización.
- Compartió parte de los precios de materiales.
- Aceptó participar en reuniones adicionales.
- Facilitó el contacto de E-03.
- Aceptó probar el software funcional.
- Aceptó participar en un piloto gratuito de 30 días.

### Decisión

Incorporar a E-01 como participante prioritario para la evaluación futura del MVP funcional.

### Justificación

La participación del entrevistado incluye acciones concretas que requieren tiempo y entrega de información utilizada en su actividad económica.

El presupuesto proporcionado permite plantear una futura comparación entre su procedimiento habitual y la elaboración de una cotización equivalente mediante ÍndicePartidas.

La aceptación del piloto gratuito constituye una señal de adopción futura. La contratación pagada permanece pendiente de comprobación.

### Documentos relacionados

- `bitacora-contactos.md`
- `resumen-entrevistas.md`
- `../prototipo/pruebas-solucion.md`
- `Pricing.md`

---

# 4. Resumen de las decisiones principales

| Código | Decisión | Estado |
|---|---|---|
| D-01 | Reencuadrar el problema hacia el control económico | Incorporada |
| D-02 | Priorizar el control privado de costos | Incorporada |
| D-03 | Seleccionar vidriería como segmento inicial | Incorporada |
| D-04 | Incorporar componentes configurables | Incorporada al diseño |
| D-05 | Simplificar el registro de costos | Ajustes definidos |
| D-06 | Delimitar el MVP a tres funcionalidades | Incorporada |
| D-07 | Seleccionar un modelo de suscripción SaaS | Propuesta comercial |
| D-08 | Ampliar los límites de cotizaciones | Incorporada a la propuesta comercial |
| D-09 | Revisar la diferenciación competitiva | Incorporada |
| D-10 | Actualizar los cálculos económicos | Incorporada al modelo económico |
| D-11 | Diferenciar la adquisición por segmento | Estrategia propuesta |
| D-12 | Evaluar el canal de referidos | Hipótesis comercial |
| D-13 | Priorizar a E-01 para el piloto funcional | Compromiso de participación identificado |

---

# 5. Registro de versiones del repositorio

Los siguientes registros permiten consultar antecedentes de la evolución documental del proyecto.

| Fecha | Commit | Descripción |
|---|---|---|
| 27/10/2026 | `e4dfbdf` | Actualización de trabajos de clase y definición del criterio experimental |
| 27/10/2026 | `551c63d` | Correcciones documentales |
| 28/10/2026 | `8b93eb2` | Incorporación de fases de implementación |
| 03/11/2026 | `05313f5` | Incorporación de pricing, modelo de negocio y entrevista de validación |
| 09/11/2026 | `19bbd5e` | Actualización de archivos con nuevas entrevistas |
| 10/11/2026 | `57a1128` | Corrección de entrevistas, bitácora y creación del guion |
| 10/11/2026 | `fd6a81d` | Actualización del experimento |
| 10/11/2026 | `985c035` | Actualización del modelo de negocio y antecedentes económicos |
| 10/11/2026 | `496335a` | Incorporación de etiquetas de evidencia en el Canvas |

Las revisiones posteriores deberán quedar asociadas a sus respectivos commits una vez incorporadas al repositorio.

---

# 6. Conclusión

La evolución de ÍndicePartidas estuvo determinada por los antecedentes obtenidos en entrevistas, las dificultades observadas durante las pruebas de solución y los resultados del análisis económico y competitivo.

El cambio principal consistió en priorizar el control privado de costos y la comparación económica de cada trabajo, manteniendo la generación de un índice agregado como una oportunidad de desarrollo posterior.

La delimitación del MVP permitió concentrar el proyecto en un recorrido completo de cotización, registro y comparación.

El análisis económico también permitió identificar que la estrategia de adquisición y el segmento seleccionado influyen considerablemente en la sostenibilidad del negocio.

El equipo continuará evaluando estas decisiones mediante la implementación del MVP funcional y la recopilación de evidencia operacional y comercial.