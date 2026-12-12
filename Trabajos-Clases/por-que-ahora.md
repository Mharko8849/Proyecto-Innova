# Por qué ahora — Grupo 1 — ÍndicePartidas

## 1. Objetivo

El presente documento analiza las condiciones tecnológicas, comerciales y operacionales que permiten desarrollar actualmente una plataforma orientada a la elaboración de cotizaciones, registro de costos reales y comparación económica para contratistas independientes y pequeñas empresas.

El análisis considera antecedentes del mercado chileno, evolución de las tecnologías digitales, alternativas comerciales existentes y evidencia obtenida mediante entrevistas con potenciales usuarios.

### Criterio de trazabilidad

- [E-NN]: Evidencia obtenida mediante entrevistas.
- [P-NN]: Evidencia obtenida mediante pruebas del prototipo.
- [H]: Hipótesis o supuesto del equipo.
- [F-NN]: Fuente externa consultada.
- [C]: Resultado de un cálculo documentado.

---

# 2. Qué cambió

## 2.1. Mayor utilización de Internet móvil en Chile

El desarrollo de la conectividad móvil permite que actividades administrativas anteriormente concentradas en oficinas puedan realizarse desde diferentes ubicaciones.

Según las estadísticas publicadas por la Subsecretaría de Telecomunicaciones de Chile (SUBTEL), durante el primer semestre de 2026 el tráfico de Internet móvil presentó un crecimiento interanual del 16,1 %.

Durante el mismo período se registró un consumo promedio de 30,8 GB mensuales por conexión móvil.

| Indicador | Resultado | Fuente |
|---|---:|---|
| Crecimiento interanual del tráfico móvil | 16,1 % | [F-01] |
| Tráfico móvil registrado durante el período | 7,7 exabytes | [F-01] |
| Consumo promedio mensual por conexión móvil | 30,8 GB | [F-01] |

Estos antecedentes permiten identificar un contexto favorable para el desarrollo de aplicaciones web adaptadas a dispositivos móviles.

La conectividad disponible en cada obra o lugar de trabajo deberá evaluarse individualmente, especialmente en sectores con cobertura limitada.

### Relación con ÍndicePartidas

La disponibilidad de conectividad móvil permite plantear un sistema en el que los usuarios puedan:

- Registrar compras de materiales desde terreno.
- Consultar presupuestos durante la ejecución.
- Incorporar gastos imprevistos.
- Revisar órdenes de trabajo.
- Consultar diferencias entre costos presupuestados y ejecutados.
- Mantener información disponible para los responsables del negocio.

La posibilidad técnica de realizar estas operaciones no garantiza su adopción por parte de los contratistas.

Fuente: [SUBTEL — Estadísticas primer semestre de 2026](https://www.subtel.gob.cl/estadisticas-1o-semestre-subtel-el-5g-avanza-a-paso-firme-para-alcanzar-al-4g-y-brecha-se-reduce-a-solo-627-mil-conexiones/).

---

## 2.2. Utilización de dispositivos móviles durante la ejecución de trabajos

Las entrevistas realizadas permitieron identificar que los teléfonos móviles ya forman parte de determinadas actividades relacionadas con la supervisión y coordinación de trabajos.

E-05 destacó la importancia de que los procedimientos de registro en terreno presenten una complejidad reducida.

E-06 indicó que recibe fotografías y reportes enviados por el personal para supervisar las actividades realizadas.

E-01 y E-02 identificaron la disponibilidad de tiempo y la facilidad de ingreso de información como condiciones relevantes para incorporar herramientas adicionales.

| Evidencia | Hallazgo | Implicancia para el proyecto |
|---|---|---|
| E-01 | Disponibilidad limitada para tareas administrativas | Priorizar procedimientos de registro breves |
| E-02 | Interés en herramientas móviles con pocos campos | Simplificar la captura de información |
| E-05 | Necesidad de procedimientos sencillos para el personal de terreno | Diseñar operaciones fáciles de comprender |
| E-06 | Supervisión mediante fotografías y reportes | Evaluar la centralización de información asociada a cada trabajo |

Estos antecedentes permiten plantear que existe una base de utilización de herramientas móviles sobre la cual podría incorporarse el registro estructurado de costos reales [H].

El desafío principal consiste en comprobar si los usuarios mantendrán este procedimiento dentro de sus actividades habituales.

---

## 2.3. Disponibilidad de tecnologías para desarrollar plataformas SaaS

El desarrollo de aplicaciones web, bases de datos relacionales, servicios de alojamiento y plataformas de procesamiento de pagos permite estructurar soluciones comerciales basadas en suscripciones.

ÍndicePartidas considera una arquitectura compuesta por tecnologías que permiten desarrollar progresivamente las funcionalidades propuestas.

| Tecnología | Aplicación dentro del proyecto |
|---|---|
| React | Desarrollo de interfaces de usuario |
| JavaScript | Comportamiento e interacción del frontend |
| Go | Procesamiento de operaciones y lógica de negocio |
| PostgreSQL | Almacenamiento estructurado de información |
| Docker | Estandarización de entornos de desarrollo y despliegue |
| Servicios de alojamiento | Disponibilidad remota de la plataforma |
| API | Comunicación entre interfaz, servicios y datos |
| Pasarela de pagos | Procesamiento de suscripciones comerciales |

La arquitectura propuesta permite separar el desarrollo de la interfaz, procesamiento de información y almacenamiento de datos.

La implementación técnica deberá comprobarse durante la siguiente fase mediante el desarrollo del MVP funcional.

---

## 2.4. Disponibilidad de infraestructura tecnológica en Chile

El análisis económico identificó proveedores nacionales que permiten evaluar los costos iniciales de operación de la plataforma.

Como referencia comercial, HostingCenter Chile publica un servidor VPS Estándar con las siguientes características.

| Característica | Referencia comercial |
|---|---|
| Proveedor | HostingCenter Chile |
| Tipo de servicio | VPS Estándar |
| Memoria RAM | 2 GB |
| Almacenamiento | 50 GB SSD NVMe |
| Precio mensual | $79.900 + IVA |
| Administración | No administrado |
| Fuente | [F-02] |

Considerando una cartera hipotética de 50 cuentas activas, el costo mensual de infraestructura distribuido por cuenta sería:

$79.900 / 50 = $1.598 mensuales por cuenta [C][H].

La disponibilidad de esta alternativa permite construir una estimación inicial del costo de alojamiento utilizando referencias del mercado chileno.

La capacidad efectiva del servidor para atender 50 cuentas, su rendimiento, almacenamiento necesario y costos complementarios deberán comprobarse mediante pruebas técnicas.

Fuente: [HostingCenter Chile — Servidores VPS](https://www.hostingcenter.cl/servidores-vps).

---

## 2.5. Disponibilidad de mecanismos de pago digital

Las plataformas de procesamiento de pagos permiten evaluar modelos comerciales destinados al cobro periódico de servicios digitales.

Para el análisis económico inicial se utiliza como referencia la tarifa publicada por Flow Chile.

| Característica | Referencia |
|---|---|
| Proveedor | Flow Chile |
| Modalidad de referencia | Pago web |
| Comisión | 2,89 % + IVA |
| Plazo de abono considerado | Tercer día hábil |
| Fuente | [F-03] |

La disponibilidad de estos servicios permite considerar una estrategia comercial basada en:

- Suscripciones mensuales.
- Contrataciones semestrales.
- Contrataciones anuales.
- Procesamiento digital de pagos.
- Seguimiento de las transacciones.

La modalidad específica de cobro recurrente, sus condiciones y tarifas deberán confirmarse antes de contratar el servicio.

Fuente: [Flow Chile — Tarifas](https://web.flow.cl/es-cl/tarifas/).

---

## 2.6. Existencia de soluciones comerciales en el mercado chileno

El análisis competitivo permitió identificar plataformas que ofrecen funcionalidades relacionadas con la gestión de presupuestos, compras y costos de ejecución.

| Solución | Funcionalidad identificada | Referencia comercial |
|---|---|---|
| RukaOS | Presupuestos, análisis de precios unitarios y comparación de costos reales | Desde 3,5 UF mensuales + IVA [F-04] |
| KRANIO | Presupuestos, compras, inventario y gestión de obras | Plan Profesional de $40.000 mensuales + IVA [F-05] |
| Opencode | Control de presupuestos y compras asociadas a partidas | Precio mediante cotización [F-06] |
| APU Chile | Herramientas y bases de información para presupuestación | Según producto [F-07] |

La existencia de estas soluciones permite identificar una categoría comercial establecida alrededor de la digitalización de los procesos de presupuestación y ejecución.

Las entrevistas muestran que algunos contratistas continúan utilizando procedimientos manuales o herramientas generales, incluso cuando existen soluciones especializadas [E-01][E-02].

Esta situación permite plantear una oportunidad de investigación relacionada con la accesibilidad económica, facilidad de aprendizaje y adaptación a trabajos personalizados [H].

La existencia de competidores demuestra disponibilidad de oferta comercial, pero no permite determinar por sí sola la demanda efectiva de ÍndicePartidas.

---

# 3. Qué problema continúa sin resolverse completamente para el segmento estudiado

A pesar de la disponibilidad de herramientas digitales, las entrevistas realizadas permitieron identificar dificultades que persisten en los procedimientos de los participantes.

| Dificultad | Evidencia |
|---|---|
| Elaboración manual de cotizaciones | [E-01][E-02] |
| Tiempo elevado destinado a presupuestar | [E-01][E-02] |
| Desconocimiento del margen real de ganancia | [E-02] |
| Dificultad para mantener precios actualizados | [E-01][E-04][E-06] |
| Variaciones económicas durante la ejecución | [E-01][E-05][E-06] |
| Necesidad de consultar diferentes fuentes para verificar precios | [E-03] |
| Preocupación por la confidencialidad | [E-05] |
| Barreras económicas para incorporar software especializado | [E-02] |
| Necesidad de procedimientos simples en terreno | [E-05][E-06] |

Estos hallazgos corresponden a las experiencias de los entrevistados y no constituyen una estimación estadística de la totalidad del mercado chileno.

La oportunidad de ÍndicePartidas consiste en investigar si una solución especializada, de precio accesible y alcance reducido puede facilitar la incorporación de herramientas digitales en este segmento.

---

# 4. ¿Por qué ahora?

La oportunidad actual surge de la combinación de condiciones tecnológicas y necesidades operacionales identificadas durante el proceso de validación.

## 4.1. Condiciones tecnológicas

- Disponibilidad de conectividad móvil en Chile [F-01].
- Utilización de teléfonos para coordinar actividades en terreno [E-05][E-06].
- Disponibilidad de infraestructura tecnológica contratable localmente [F-02].
- Existencia de mecanismos de procesamiento digital de pagos [F-03].
- Disponibilidad de tecnologías para implementar aplicaciones web y bases de datos.

## 4.2. Condiciones comerciales

- Existencia de plataformas comerciales que abordan la gestión económica de obras [F-04][F-05][F-06].
- Presencia de contratistas que mantienen procedimientos manuales [E-01][E-02].
- Existencia de barreras económicas frente a herramientas especializadas [E-02].
- Interés declarado en períodos de prueba y modalidades flexibles de contratación [E-01][E-02].

## 4.3. Condiciones operacionales

- Necesidad de actualizar precios y costos de materiales [E-01][E-06].
- Dificultad para identificar el resultado económico de los trabajos [E-02].
- Existencia de desviaciones presupuestarias [E-01][E-05][E-06].
- Necesidad de reutilizar información histórica [E-03][E-04][E-05].
- Importancia de mantener procedimientos sencillos para el registro en terreno [E-05][E-06].

## 4.4. Oportunidad identificada

La combinación de estas condiciones permite plantear actualmente una solución que conecte la elaboración de cotizaciones con el registro de costos reales y el aprendizaje obtenido de trabajos anteriores.

El proyecto puede comenzar con una estructura tecnológica y comercial de alcance limitado, evaluar su utilización y ampliar progresivamente sus funcionalidades según la evidencia obtenida.

La oportunidad comercial dependerá de la capacidad de convertir estas condiciones favorables en beneficios concretos y medibles para los usuarios.

---

# 5. ¿Innovación disruptiva o incremental?

## 5.1. Mercado existente

Actualmente existen soluciones comerciales destinadas a la elaboración de presupuestos, administración de obras y control de costos.

RukaOS, KRANIO y Opencode representan ejemplos de plataformas disponibles en el mercado chileno que incorporan parte de estas funcionalidades.

La existencia de estas alternativas permite establecer que la digitalización de presupuestos y la comparación de costos no constituyen por sí mismas una innovación completamente nueva.

## 5.2. A quién se busca llegar inicialmente

El segmento inicial corresponde a:

- Contratistas independientes.
- Pequeñas empresas de servicios técnicos.
- Instaladores de vidriería y ventanería.
- Trabajadores que utilizan cuadernos y planillas de cálculo.
- Negocios que actualmente no contratan software especializado.

La selección de este segmento se encuentra respaldada principalmente por E-01 y E-02.

## 5.3. Qué necesidades podrían permanecer insuficientemente atendidas

- Acceso económico para negocios de menor tamaño [E-02].
- Configuración de productos personalizados mediante componentes [E-01][E-02].
- Registro rápido de gastos desde terreno [E-05][E-06].
- Protección de condiciones comerciales particulares [E-05][E-06].
- Reutilización de información propia para elaborar futuras cotizaciones [E-03][E-04][H].

La existencia de estas necesidades no significa que ninguna plataforma actual pueda resolverlas.

La oportunidad consiste en comprobar si ÍndicePartidas puede ofrecer una combinación de características más adecuada para el segmento seleccionado [H].

## 5.4. Clasificación de la innovación

ÍndicePartidas se clasifica inicialmente como una innovación incremental de producto y proceso, con potencial de disrupción de nuevo mercado.

### Innovación incremental de producto

Se propone adaptar e integrar funcionalidades existentes dentro de una plataforma orientada a contratistas independientes y pequeñas empresas.

La propuesta considera:

- Configuración modular de productos.
- Elaboración de cotizaciones.
- Registro simplificado de costos.
- Comparación de resultados económicos.
- Reutilización de información histórica.

### Innovación de proceso

Se busca modificar el procedimiento utilizado para elaborar presupuestos y controlar la ejecución de trabajos.

El proceso propuesto conecta las siguientes actividades:

Cotizar → Ejecutar → Registrar → Comparar → Aprender.

La información generada durante la ejecución podrá utilizarse posteriormente como referencia para preparar nuevos presupuestos.

### Potencial de disrupción de nuevo mercado

Se plantea como hipótesis que una solución de menor precio de entrada y menor complejidad de utilización podría facilitar el acceso a herramientas especializadas a personas que actualmente no las contratan [H].

Esta posibilidad se relaciona con la identificación de usuarios que continúan utilizando procedimientos manuales y manifiestan dificultades para asumir el costo de determinados programas [E-01][E-02].

Para comprobar una disrupción de nuevo mercado será necesario demostrar que:

1. Los usuarios que anteriormente no contrataban software especializado comienzan a utilizar la plataforma.
2. La herramienta permite realizar tareas que anteriormente resultaban difíciles o costosas.
3. Los clientes mantienen una utilización recurrente.
4. Existe disposición efectiva a pagar.
5. El modelo económico permite atender sosteniblemente al segmento.

En la etapa actual se mantiene esta clasificación como una hipótesis estratégica de evolución.

---

# 6. La tecnología que lo hace posible

## 6.1. Arquitectura tecnológica

| Componente | Función | Beneficio esperado |
|---|---|---|
| Aplicación web responsiva | Acceso desde computadores y dispositivos móviles | Disminuir la necesidad de instalaciones adicionales |
| React y JavaScript | Interfaz interactiva | Facilitar la navegación y configuración de partidas |
| Go | Procesamiento de operaciones del negocio | Centralizar cálculos y reglas de funcionamiento |
| PostgreSQL | Administración de datos relacionales | Mantener trazabilidad entre cotización y ejecución |
| Docker | Gestión de entornos | Facilitar el desarrollo y despliegue |
| Infraestructura remota | Alojamiento del servicio | Permitir acceso desde diferentes ubicaciones |
| Procesamiento digital de pagos | Cobro de suscripciones | Facilitar la administración comercial |
| Análisis de datos | Comparación de costos e información histórica | Apoyar decisiones económicas |

## 6.2. Qué se vuelve posible mediante esta tecnología

La combinación tecnológica propuesta permite desarrollar las siguientes capacidades:

- Elaborar cotizaciones desde una interfaz web.
- Configurar componentes reutilizables.
- Centralizar la información asociada a cada trabajo.
- Registrar costos desde diferentes dispositivos.
- Relacionar gastos con partidas presupuestadas.
- Calcular desviaciones automáticamente.
- Mantener información histórica por empresa.
- Generar indicadores económicos.
- Evaluar posteriormente la elaboración de referencias agregadas.

## 6.3. Nivel de madurez tecnológica

Los componentes seleccionados corresponden a tecnologías disponibles para el desarrollo de aplicaciones empresariales.

El principal desafío técnico del proyecto se concentra en integrarlas para representar correctamente los procesos de presupuestación, ejecución, cálculo y protección de información.

La factibilidad de la arquitectura deberá comprobarse mediante:

- Desarrollo de funcionalidades.
- Pruebas de integración.
- Validación de cálculos.
- Pruebas de rendimiento.
- Evaluación de seguridad.
- Pruebas de usabilidad.
- Verificación de persistencia e integridad de los datos.

## 6.4. Evidencia disponible durante la PEP 1

Durante la etapa actual se desarrollaron:

- Definición del problema.
- Requerimientos funcionales.
- Requerimientos no funcionales.
- Arquitectura propuesta.
- Diseño del modelo de datos.
- Definición de tecnologías.
- Prototipo de la solución.
- Pruebas iniciales de usabilidad.
- Evaluación económica preliminar.

La existencia de estos elementos permite orientar el desarrollo posterior del producto.

La implementación completa del MVP funcional y la comprobación de su comportamiento operacional corresponden a la siguiente fase.

---

# 7. ¿La tecnología está disponible para cualquier competidor?

Las tecnologías consideradas para el desarrollo de ÍndicePartidas se encuentran disponibles para otros equipos y empresas de software.

Por esta razón, la selección de React, Go, PostgreSQL o Docker no constituye por sí sola una ventaja competitiva sostenible.

La diferenciación potencial deberá desarrollarse mediante el conocimiento de las necesidades del segmento, la facilidad de utilización y la información acumulada durante el funcionamiento de la plataforma.

## 7.1. Elementos potencialmente diferenciadores

| Elemento | Potencial de diferenciación | Estado |
|---|---|---|
| Configuración especializada de productos | Adaptación a procesos particulares de cada rubro | Necesidad identificada |
| Catálogo reutilizable de partidas | Disminución del trabajo repetitivo | Hipótesis de beneficio |
| Historial privado de costos | Aprovechamiento de experiencias anteriores | Hipótesis de valor recurrente |
| Registro simplificado | Reducción de la carga administrativa | Evidencia inicial de usabilidad |
| Modelo comercial accesible | Incorporación de pequeños contratistas | Hipótesis comercial |
| Datos agregados de ejecución | Generación de referencias económicas propias | Desarrollo futuro |
| Directorio de especialistas | Vinculación entre participantes del sector | Desarrollo futuro |

## 7.2. Información histórica como recurso estratégico

Cada trabajo registrado podría contribuir a la generación de información relacionada con:

- Materiales utilizados.
- Cantidades ejecutadas.
- Costos efectivos.
- Mano de obra.
- Rendimientos.
- Gastos adicionales.
- Desviaciones económicas.
- Condiciones particulares de ejecución.

La acumulación de estos antecedentes permitiría que cada empresa construya una base histórica propia [H].

Posteriormente, una parte de esta información podría contribuir a la elaboración de referencias sectoriales, siempre que exista autorización y se cumplan las condiciones de anonimización y calidad.

La información acumulada únicamente constituirá un recurso estratégico si se mantiene actualizada, resulta confiable y genera beneficios verificables para los usuarios.

---

# 8. El supuesto que puede fallar

## 8.1. Supuesto principal

Los contratistas estarán dispuestos a registrar de manera recurrente los costos reales de ejecución cuando dispongan de un procedimiento sencillo y rápido [H].

Este supuesto representa una de las principales incertidumbres del proyecto.

Si los usuarios elaboran cotizaciones, pero posteriormente omiten el registro de sus gastos, la plataforma perderá capacidad para:

- Comparar resultados económicos.
- Identificar desviaciones.
- Generar información histórica.
- Mejorar futuras cotizaciones.
- Construir referencias agregadas confiables.

## 8.2. Evidencia disponible

Las pruebas de usabilidad realizadas con P-01, P-02 y P-03 permitieron identificar los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Registros cronometrados | 9 |
| Registros dentro de 30 segundos | 4 |
| Cumplimiento general | 44,44 % |
| Tiempo promedio de registro | 31,67 segundos |
| Tiempo promedio del primer registro | 44,00 segundos |
| Tiempo promedio de registros posteriores | 25,50 segundos |
| Reducción del tiempo después de la primera interacción | 42,05 % |

Fuente: `experimento.md` y `../prototipo/pruebas-solucion.md`.

Los resultados muestran que las interacciones posteriores al primer intento presentaron una reducción del tiempo necesario para registrar información.

Sin embargo, el porcentaje general de cumplimiento se mantuvo por debajo del objetivo original del 80 %.

La evidencia obtenida permite respaldar parcialmente la facilidad de aprendizaje del procedimiento.

La utilización recurrente durante la ejecución de trabajos reales continúa siendo una hipótesis que requiere seguimiento.

## 8.3. Pregunta de investigación

¿Los contratistas registrarán de manera autónoma sus costos reales durante la ejecución de trabajos cotidianos cuando el procedimiento pueda realizarse desde un dispositivo móvil en aproximadamente 30 segundos?

## 8.4. Método de comprobación

Se propone realizar un piloto de utilización durante siete días con participantes que dispongan de trabajos activos.

El procedimiento deberá considerar:

1. Configuración inicial de las partidas.
2. Elaboración de una cotización.
3. Creación de una orden de trabajo.
4. Registro de gastos cuando se produzcan.
5. Medición del tiempo de registro.
6. Identificación de solicitudes de asistencia.
7. Consulta de las diferencias entre presupuesto y ejecución.
8. Entrevista de seguimiento.

### Criterios propuestos para la siguiente fase

| Indicador | Meta [H] |
|---|---:|
| Participantes que realizan al menos tres registros | ≥ 60 % |
| Registros completados en 30 segundos o menos | ≥ 80 % |
| Registros realizados sin asistencia | ≥ 80 % |
| Participantes que consultan la comparación económica | ≥ 60 % |

Los participantes que no hayan tenido gastos o actividades durante el período deberán identificarse separadamente para interpretar correctamente los resultados.

---

# 9. Otros supuestos críticos

| Supuesto | Riesgo identificado | Evidencia actual | Método de comprobación |
|---|---|---|---|
| Los usuarios contratarán una suscripción | Baja disposición efectiva a pagar | Preferencia declarada [E-01][E-02] | Piloto comercial de 30 días |
| Los usuarios configurarán sus propias partidas | Abandono durante la configuración inicial | Necesidad identificada [E-01][E-02] | Prueba autónoma de configuración |
| Los costos de adquisición serán sostenibles | Inversión comercial superior al valor del cliente | CAC estimado de $75.000 [C][H] | Medición de gastos y conversiones reales |
| Los clientes permanecerán activos | Cancelaciones frecuentes | Churn mensual estimado del 10 % [H] | Seguimiento de renovaciones |
| La infraestructura será suficiente | Incremento de costos operativos | Estimación inicial de infraestructura [F-02][H] | Pruebas de capacidad y consumo |
| Los usuarios compartirán información | Rechazo por confidencialidad | Evidencia condicionada [E-01][E-05] | Autorización voluntaria y seguimiento |
| El índice será representativo | Insuficiencia o sesgo de registros | Preocupación identificada [E-03][E-06] | Evaluación de calidad y cobertura de datos |
| El modelo será adaptable a otros rubros | Exceso de complejidad funcional | Entrevistas sectoriales y simulación conceptual | Pruebas con usuarios de otras especialidades |

---

# 10. Relación entre oportunidad tecnológica y viabilidad económica

La disponibilidad de infraestructura, tecnologías de desarrollo y procesamiento digital de pagos permite construir una estimación preliminar del costo asociado a la prestación del servicio.

El análisis realizado en `unit-economics.md` presenta los siguientes resultados para el escenario base.

| Indicador | Resultado estimado |
|---|---:|
| Cuentas activas | 50 |
| Ingreso promedio mensual por cuenta | $14.490 |
| Costo directo mensual por cuenta | $3.696 |
| Contribución mensual por cuenta | $10.794 |
| Margen bruto | 74,49 % |
| Costo de adquisición | $75.000 |
| LTV/CAC | 1,44 |
| Período de recuperación | 6,95 meses |

Los resultados permiten identificar que la disponibilidad de tecnologías accesibles facilita la construcción de una estructura económica inicial.

Sin embargo, la sostenibilidad del proyecto dependerá especialmente del costo de adquisición, la permanencia de los usuarios y la capacidad de financiar el desarrollo y mantenimiento del producto.

La existencia de tecnologías disponibles y proveedores comerciales representa una condición favorable para iniciar el proyecto, aunque todavía debe comprobarse la rentabilidad efectiva del negocio.

---

# 11. Conclusión

El desarrollo actual de ÍndicePartidas se encuentra fundamentado en la combinación de condiciones tecnológicas, comerciales y operacionales que permiten evaluar una solución digital orientada a contratistas independientes y pequeñas empresas.

El crecimiento en la utilización de Internet móvil en Chile, la disponibilidad de servicios de alojamiento y procesamiento de pagos y la incorporación de teléfonos en actividades de terreno favorecen la posibilidad de implementar una plataforma accesible desde diferentes ubicaciones.

Las entrevistas realizadas identificaron dificultades relacionadas con la elaboración de cotizaciones, actualización de precios, seguimiento de gastos y desconocimiento de los resultados económicos.

El análisis competitivo confirmó la existencia de soluciones comerciales que abordan necesidades similares, lo que permitió orientar la diferenciación hacia las pequeñas empresas que requieren procedimientos configurables y de menor complejidad administrativa.

En su etapa actual, ÍndicePartidas se considera una innovación incremental de producto y proceso, con potencial de disrupción de nuevo mercado condicionado a la incorporación efectiva de usuarios que actualmente no utilizan software especializado.

La principal incertidumbre continúa siendo la capacidad de conseguir que los contratistas registren sus costos reales de manera recurrente y obtengan beneficios suficientes para mantener una suscripción.

La siguiente fase deberá comprobar estos supuestos mediante el desarrollo del MVP funcional, pruebas de utilización en condiciones reales y seguimiento de los indicadores comerciales y económicos definidos durante la PEP 1.

---

# 12. Fuentes consultadas

## Fuentes externas

| Código | Fuente | Información utilizada |
|---|---|---|
| F-01 | [Subsecretaría de Telecomunicaciones de Chile — Estadísticas primer semestre 2026](https://www.subtel.gob.cl/estadisticas-1o-semestre-subtel-el-5g-avanza-a-paso-firme-para-alcanzar-al-4g-y-brecha-se-reduce-a-solo-627-mil-conexiones/) | Evolución del tráfico de Internet móvil en Chile |
| F-02 | [HostingCenter Chile](https://www.hostingcenter.cl/servidores-vps) | Infraestructura tecnológica y precio de alojamiento |
| F-03 | [Flow Chile](https://web.flow.cl/es-cl/tarifas/) | Procesamiento digital de pagos |
| F-04 | [RukaOS](https://rukaos.com/presupuesto-de-obras) | Presupuestación y comparación de costos de ejecución |
| F-05 | [KRANIO](https://www.kranio.cl/) | Gestión de obras y tarifas comerciales |
| F-06 | [Opencode](https://www.opencode.cl/servicios/constructoras) | Administración de compras y control presupuestario |
| F-07 | [APU Chile](https://apuchile.cl/) | Recursos de presupuestación y análisis de precios unitarios |
