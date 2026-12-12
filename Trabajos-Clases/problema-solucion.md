# Problema y solución — Grupo 1 — ÍndicePartidas

## Criterio de trazabilidad

- [E-NN]: Evidencia obtenida mediante entrevistas.
- [P-NN]: Evidencia obtenida mediante pruebas del prototipo.
- [H]: Hipótesis o supuesto pendiente de validación.
- [SIM-NN]: Escenario de simulación conceptual.

---

# 1. El problema

## 1.1. Enunciado del problema

Los contratistas independientes y las pequeñas empresas de servicios técnicos que elaboran cotizaciones y ejecutan trabajos personalizados necesitan conocer cuánto les cuesta realmente realizar cada proyecto.

Actualmente, parte de los entrevistados utiliza cuadernos, planillas de cálculo, presupuestos anteriores y consultas directas a proveedores para preparar sus cotizaciones. Sin embargo, la información relacionada con los gastos de ejecución puede permanecer dispersa o carecer de una comparación sistemática con el presupuesto original [E-01][E-02][E-05][E-06].

Esta situación se presenta durante la elaboración de cada cotización y posteriormente durante la ejecución de los trabajos, especialmente cuando existen variaciones en los precios de materiales, contingencias, tiempos muertos o gastos adicionales.

Como consecuencia, algunos contratistas identifican los errores cuando ya han comprado materiales, comprometido recursos o finalizado el trabajo, dificultando la determinación de su resultado económico y la preparación de futuros presupuestos [E-01][E-02][E-06].

## 1.2. Quién tiene el problema

El segmento principal corresponde a contratistas independientes y pequeñas empresas que preparan presupuestos personalizados y tienen responsabilidad directa sobre la ejecución de los trabajos.

| Perfil | Necesidad identificada | Evidencia |
|---|---|---|
| Instalador independiente | Reducir trabajo administrativo y conocer costos reales | [E-01] |
| Instalador con ayudante | Conocer su margen de ganancia y disminuir el tiempo de cotización | [E-02] |
| Contratista general | Verificar precios y coordinar especialidades | [E-03] |
| Profesional de ingeniería y finanzas | Mantener control económico e información histórica | [E-04] |
| Constructor civil | Controlar desviaciones y registrar ejecución en terreno | [E-05] |
| Contratista de climatización | Gestionar precios propios, contingencias y tiempos muertos | [E-06] |

El segmento inicial seleccionado corresponde a los instaladores de vidriería y ventanería, debido a que las entrevistas realizadas permitieron identificar necesidades concretas de presupuestación, configuración de productos y control posterior de costos.

## 1.3. Qué quieren lograr

Los usuarios necesitan:

- Elaborar cotizaciones que cubran correctamente sus costos [E-01][E-02][E-04].
- Disminuir el tiempo destinado a tareas administrativas [E-01][E-02].
- Reutilizar información de trabajos anteriores [E-03][E-04][E-05].
- Conocer los gastos reales asociados a cada trabajo [E-01][E-02][E-06].
- Identificar desviaciones económicas [E-01][E-05][E-06].
- Proteger sus costos internos y condiciones comerciales [E-05][E-06].
- Configurar productos según sus características particulares [E-01][E-02].

## 1.4. Cuándo ocurre el problema

El problema se manifiesta durante distintas etapas del ciclo de trabajo.

| Etapa | Dificultad | Evidencia |
|---|---|---|
| Solicitud del cliente | Identificación de materiales, componentes y condiciones particulares | [E-01][E-02] |
| Elaboración de presupuesto | Actualización de precios y estimación de costos | [E-01][E-04][E-06] |
| Negociación | Ajustes de precio y cambios solicitados por el cliente | [E-01] |
| Compra de materiales | Diferencias entre precios estimados y precios efectivos | [E-01][E-02] |
| Ejecución | Gastos adicionales, contingencias y tiempos muertos | [E-05][E-06] |
| Cierre del trabajo | Dificultades para determinar el resultado económico | [E-01][E-02] |
| Nueva cotización | Dificultad para aprovechar información histórica dispersa | [E-01][E-02][H] |

La frecuencia depende del volumen de cotizaciones y trabajos ejecutados por cada negocio.

El número promedio mensual de cotizaciones por segmento todavía requiere medición directa.

## 1.5. Cuánto cuesta el problema

Las entrevistas permitieron identificar costos asociados al tiempo administrativo y a las diferencias económicas entre lo presupuestado y lo ejecutado.

| Entrevista | Evidencia económica |
|---|---|
| E-01 | Entre 30 minutos y dos horas por cotización. Desviaciones de entre un 20 % y un 30 % en trabajos complejos. |
| E-02 | Entre dos y tres horas por noche destinadas a la elaboración de cotizaciones. Desconocimiento del margen real de ganancia. |
| E-03 | Necesidad de consultar presupuestos alternativos y antecedentes históricos para verificar precios. |
| E-04 | Riesgo económico asociado a la elaboración de presupuestos inferiores al costo real. |
| E-05 | Desviaciones declaradas de entre un 2 % y un 10 % en determinados proyectos de construcción. |
| E-06 | Desviaciones de hasta un 15 % en proyectos medianos o grandes debido a contingencias y tiempos muertos. |

Los porcentajes corresponden a experiencias declaradas por los entrevistados en contextos diferentes. No representan promedios generales del mercado chileno.

### Estimación económica del tiempo de cotización

Para dimensionar económicamente el problema se considera el siguiente escenario de referencia.

| Variable | Valor | Fuente |
|---|---:|---|
| Cotizaciones mensuales | 10 | [H] |
| Tiempo por cotización | 1,25 horas | Punto medio del rango declarado por E-01 [H] |
| Valor de la hora | $10.000 | Pricing.md [H] |
| Tiempo mensual destinado a cotizar | 12,5 horas | Cálculo |
| Valor económico mensual del tiempo | $125.000 | Cálculo |

Cálculo:

10 × 1,25 × $10.000 = $125.000 mensuales.

Esta cifra representa una estimación del valor económico del tiempo utilizado en presupuestación.

El ahorro efectivo dependerá del tiempo que la herramienta consiga reducir y de la capacidad del contratista para aprovechar ese tiempo en otras actividades productivas.

---

# 2. Reencuadre del problema

## 2.1. Planteamiento inicial

Inicialmente se consideró que las principales dificultades de los contratistas eran el tiempo necesario para elaborar cotizaciones y la falta de acceso a referencias actualizadas de precios de mercado.

La propuesta original contemplaba un cotizador capaz de generar información para construir un índice agregado de precios reales.

## 2.2. Qué encontramos

Las entrevistas permitieron identificar que varios contratistas presentan dificultades para conocer los costos reales de sus trabajos una vez iniciada o finalizada la ejecución [E-01][E-02][E-06].

Además, se identificaron diferentes posturas respecto de la utilización de información económica compartida.

- E-03 manifestó interés en acceder a referencias confiables y actualizadas.
- E-05 expresó preocupación por la confidencialidad de la información comercial.
- E-06 indicó que los precios generales pueden resultar poco representativos cuando existen descuentos y convenios particulares.

## 2.3. Nuevo enunciado del problema

Los contratistas independientes y pequeñas empresas necesitan conectar la información utilizada para elaborar sus presupuestos con los costos reales de ejecución, porque la dispersión de los registros y la falta de seguimiento dificultan conocer las desviaciones económicas y utilizar los aprendizajes de trabajos anteriores.

## 2.4. Decisión derivada del reencuadre

Se decidió priorizar una solución que entregue valor directo al contratista mediante el control de sus propios costos.

La construcción de un índice agregado de precios se mantiene como una funcionalidad futura, condicionada a la existencia de información suficiente, representativa y autorizada.

---

# 3. Alternativas actuales

Las entrevistas permitieron identificar diferentes mecanismos utilizados actualmente para resolver el problema.

| Alternativa | Uso actual | Limitación identificada | Evidencia |
|---|---|---|---|
| Cuaderno | Elaboración manual de cotizaciones | Dificultad para organizar y reutilizar información | [E-02] |
| Microsoft Excel | Cálculos, presupuestos y registros históricos | Requiere mantener manualmente las estructuras de cálculo y seguimiento | [E-04][E-05][E-06] |
| Presupuestos anteriores | Referencias para nuevos trabajos | Pueden contener precios desactualizados | [E-03][E-04] |
| Consulta a proveedores | Actualización de precios de materiales y equipos | Requiere consultas periódicas | [E-06] |
| Solicitud de presupuestos paralelos | Verificación de precios de diferentes prestadores | Requiere coordinación adicional | [E-03] |
| Fotografías y mensajería | Supervisión de actividades en terreno | La información puede quedar dispersa [H] | [E-06] |
| Software especializado | Elaboración y gestión de presupuestos | El precio representa una barrera para algunos usuarios | [E-02] |

En el mercado chileno también existen soluciones que integran presupuestación y control de ejecución, entre ellas RukaOS, KRANIO y Opencode.

La oportunidad de diferenciación de ÍndicePartidas se concentra en evaluar una solución accesible, configurable y orientada a contratistas pequeños [H].

El análisis comercial detallado se encuentra en `competencia.md` y `unit-economics.md`.

---

# 4. Hipótesis de solución

## 4.1. Alternativa 1 — Cotizador digital

Permitir la elaboración de presupuestos mediante materiales, cantidades, mano de obra, gastos generales y márgenes.

### Ventajas esperadas

- Disminución de tareas repetitivas.
- Reutilización de partidas.
- Automatización de cálculos.
- Generación de documentos comerciales.

### Limitación

El cotizador por sí solo no permite determinar cuánto costó realmente ejecutar el trabajo.

## 4.2. Alternativa 2 — Control de costos reales

Permitir el registro de materiales, mano de obra, transporte y gastos adicionales durante la ejecución.

### Ventajas esperadas

- Centralización de gastos.
- Registro de cantidades reales.
- Seguimiento económico durante la ejecución.

### Limitación

Sin una vinculación con el presupuesto original, resulta más difícil identificar las desviaciones correspondientes a cada partida.

## 4.3. Alternativa 3 — Plataforma integrada

Conectar la elaboración de cotizaciones, la ejecución de trabajos, el registro de costos reales y la comparación económica dentro de un mismo flujo.

### Ventajas esperadas

- Trazabilidad entre presupuesto y ejecución.
- Reutilización de información histórica.
- Identificación de desviaciones.
- Apoyo a la elaboración de futuras cotizaciones.
- Control privado de información comercial.

## 4.4. Comparación de alternativas

| Criterio | Cotizador digital | Control de costos | Plataforma integrada |
|---|---|---|---|
| Elaboración de presupuestos | Sí | No | Sí |
| Registro de costos reales | No | Sí | Sí |
| Comparación automática | No | Parcial | Sí |
| Aprendizaje histórico | Parcial | Parcial | Sí |
| Complejidad de implementación | Baja | Media | Mayor |
| Cobertura del problema identificado | Parcial | Parcial | Completa en el alcance propuesto |

La comparación corresponde a una evaluación conceptual realizada por el equipo [H].

## 4.5. Alternativa seleccionada

Se seleccionó la plataforma integrada debido a su capacidad para abordar el ciclo completo de presupuestación, ejecución y comparación.

Para limitar la complejidad de implementación, se definió un MVP compuesto exclusivamente por tres funcionalidades principales.

---

# 5. Hipótesis principal

Creemos que los contratistas independientes y las pequeñas empresas que elaboran cotizaciones personalizadas utilizarán una plataforma que permita reutilizar partidas, registrar costos reales y comparar lo presupuestado con lo ejecutado, siempre que el procedimiento sea suficientemente sencillo y entregue información útil para sus decisiones económicas [H].

## Hipótesis específicas

| Identificador | Hipótesis | Estado |
|---|---|---|
| H-01 | Los usuarios podrán elaborar una cotización en diez minutos o menos | Evidencia inicial favorable [P-01][P-02] |
| H-02 | Al menos el 80 % de los registros podrá realizarse en 30 segundos o menos | Meta todavía no alcanzada |
| H-03 | Los usuarios registrarán costos durante la ejecución cotidiana | Pendiente de seguimiento |
| H-04 | La comparación económica permitirá identificar desviaciones relevantes | Pendiente de validación en trabajos reales |
| H-05 | La reutilización de componentes disminuirá el tiempo de presupuestación | Evidencia preliminar, falta comparación equivalente |
| H-06 | Los clientes estarán dispuestos a contratar una suscripción | Pendiente de validación comercial |
| H-07 | La plataforma podrá adaptarse a diferentes rubros | En evaluación |

---

# 6. Alcance del MVP

El producto mínimo viable se concentra en resolver tres problemas principales mediante tres funcionalidades directamente relacionadas.

## 6.1. Imprescindible

| ID | Problema | Funcionalidad principal | Evidencia |
|---|---|---|---|
| MVP-01 | Información dispersa y dificultad para elaborar presupuestos personalizados | Cotizador modular mediante partidas reutilizables | [E-01][E-02][E-04] |
| MVP-02 | Falta de registro organizado de los gastos de ejecución | Registro simplificado de costos reales por orden de trabajo | [E-01][E-02][E-05][E-06] |
| MVP-03 | Desconocimiento de las desviaciones económicas | Comparación automática entre costos presupuestados y ejecutados | [E-01][E-02][E-05][E-06] |

### MVP-01 — Cotizador modular

Permitirá:

- Registrar los datos básicos del cliente.
- Crear una cotización.
- Seleccionar partidas reutilizables.
- Configurar materiales y mano de obra.
- Modificar cantidades y precios.
- Calcular costos y precio de venta.
- Generar una propuesta comercial resumida.

### MVP-02 — Registro de costos reales

Permitirá:

- Convertir una cotización aceptada en una orden de trabajo.
- Seleccionar la partida correspondiente.
- Registrar cantidades utilizadas.
- Registrar costos de materiales.
- Registrar costos de mano de obra.
- Incorporar gastos adicionales.
- Guardar la información asociada al trabajo.

### MVP-03 — Comparación económica

Permitirá:

- Consultar el costo presupuestado.
- Consultar el costo real acumulado.
- Calcular diferencias monetarias.
- Calcular desviaciones porcentuales.
- Identificar partidas con sobrecostos.
- Consultar el resultado económico del trabajo.
- Mantener la información necesaria para futuras cotizaciones.

La creación de clientes, aceptación de cotizaciones y generación de órdenes de trabajo corresponden a operaciones de apoyo necesarias para completar el recorrido principal.

---

# 7. Cotizador modular

Las conversaciones con E-01 y E-02 permitieron identificar la necesidad de configurar productos mediante componentes reutilizables.

## 7.1. Ejemplo de aplicación en vidriería

Para elaborar una cotización correspondiente a una ventana de aluminio, el usuario podrá configurar los siguientes componentes:

| Componente | Parámetro configurable |
|---|---|
| Vidrio | Tipo y espesor |
| Dimensiones | Ancho y alto |
| Estructura | Material y línea de perfiles |
| Herrajes | Tipo y cantidad |
| Manillas | Modelo y cantidad |
| Rodamientos | Tipo y cantidad |
| Accesorios | Selección de elementos adicionales |
| Mano de obra | Costo de fabricación e instalación |
| Transporte | Costo asociado al traslado |

## 7.2. Cálculos internos

El sistema deberá calcular:

**Costo de materiales**

Cantidad utilizada × precio unitario.

**Costo directo**

Materiales + mano de obra + otros costos directos.

**Costo total presupuestado**

Costo directo + gastos indirectos asignados.

**Precio de venta neto**

Costo total presupuestado + utilidad definida.

La configuración deberá distinguir entre un porcentaje de recargo aplicado sobre el costo y un margen calculado sobre el precio de venta.

## 7.3. Documento comercial

La propuesta entregada al cliente podrá contener:

- Identificación del prestador.
- Identificación del cliente.
- Descripción del producto o servicio.
- Dimensiones.
- Cantidades.
- Precio de venta.
- Impuestos aplicables.
- Condiciones comerciales.
- Vigencia de la cotización.

Los costos internos, márgenes individuales y condiciones negociadas con proveedores permanecerán dentro de la vista privada del contratista.

---

# 8. Después del MVP

Las siguientes funcionalidades se consideran oportunidades de evolución posteriores a la validación del recorrido principal.

| Funcionalidad | Justificación |
|---|---|
| Panel avanzado de indicadores | Analizar resultados de múltiples trabajos |
| Historial avanzado | Consultar tendencias y rendimientos |
| Control de versiones | Administrar modificaciones de presupuestos |
| Partidas extraordinarias | Gestionar cambios durante la ejecución [E-05] |
| Registro fotográfico | Incorporar evidencia de terreno [E-06] |
| Listas de precios privadas | Gestionar convenios con proveedores [E-06] |
| Actualización de precios | Reducir el uso de referencias desactualizadas |
| Configuración avanzada de otros rubros | Ampliar la adaptabilidad del sistema [H] |
| Índice agregado de precios | Consultar referencias de mercado [E-03][H] |
| Detección de valores anómalos | Mejorar la confiabilidad del índice [E-03][H] |
| Directorio voluntario de prestadores | Facilitar la identificación de especialistas [E-03] |
| Automatización avanzada | Reducir tareas administrativas [H] |
| Aplicación móvil nativa | Evaluar necesidades que excedan la aplicación web [H] |

La incorporación de estas funcionalidades dependerá de la evidencia obtenida durante las siguientes etapas de validación.

---

# 9. Nunca — Fuera del alcance del producto

Se establece que ÍndicePartidas no tendrá como objetivo convertirse en una solución integral de administración empresarial.

Las siguientes funcionalidades quedan excluidas de la definición actual del producto:

- Sistema de contabilidad empresarial completa.
- Administración de remuneraciones.
- Gestión integral de recursos humanos.
- ERP empresarial completo.
- Sistema bancario o de financiamiento.
- Marketplace encargado de administrar transacciones entre contratistas y clientes.
- Plataforma de elaboración de planos arquitectónicos.
- Sistema de cálculo estructural.
- Administración tributaria integral.

Estas exclusiones permiten mantener el enfoque en la presupuestación, el registro de ejecución y el control económico de los trabajos.

La facturación electrónica, lectura automática de planos e inteligencia artificial predictiva permanecen fuera del MVP y requerirían una evaluación independiente antes de considerar su incorporación futura.

---

# 10. Requisitos técnicos asociados al MVP

## 10.1. Requisitos funcionales

1. Crear y administrar clientes.
2. Crear cotizaciones mediante partidas.
3. Configurar componentes básicos.
4. Calcular costos y precios de venta.
5. Generar documentos comerciales.
6. Aceptar una cotización y crear una orden de trabajo.
7. Registrar costos reales por partida.
8. Relacionar los costos con el presupuesto original.
9. Calcular desviaciones monetarias y porcentuales.
10. Consultar información histórica básica.

## 10.2. Requisitos no funcionales

- Interfaz adaptable a dispositivos móviles.
- Navegación comprensible.
- Protección de información comercial.
- Separación de datos entre empresas.
- Integridad de los registros económicos.
- Persistencia de la información.
- Respaldo y recuperación de datos.
- Capacidad de ampliación hacia diferentes especialidades.

## 10.3. Tecnologías seleccionadas

| Componente | Tecnología |
|---|---|
| Frontend | React + JavaScript |
| Backend | Go |
| Base de datos | PostgreSQL |
| Contenedores | Docker |

La selección tecnológica corresponde a la arquitectura propuesta para el desarrollo del producto.

El prototipo de validación representa el comportamiento esperado de la solución y no implica que todos los servicios técnicos se encuentren implementados.

## 10.4. Cálculo de desviaciones

**Desviación monetaria**

Costo real acumulado - costo presupuestado.

**Desviación porcentual**

((Costo real acumulado - costo presupuestado) / costo presupuestado) × 100.

| Resultado | Interpretación |
|---|---|
| Positivo | El costo ejecutado supera el presupuesto |
| Igual a cero | El costo ejecutado coincide con el presupuesto |
| Negativo | El costo ejecutado es inferior al presupuesto |

Cuando el costo presupuestado sea cero, el sistema deberá informar que la desviación porcentual no puede calcularse y mostrar la diferencia monetaria.

Durante la ejecución, los resultados se identificarán como parciales hasta que el usuario confirme el cierre del trabajo y la incorporación de todos sus costos.

---

# 11. Mapa de historias de usuario

## 11.1. Actividades principales

El recorrido se organiza en cuatro actividades consecutivas:

1. Preparar la cotización.
2. Iniciar el trabajo.
3. Registrar la ejecución.
4. Analizar los resultados.

## 11.2. Corte de la primera entrega

| Entrega | Preparar cotización | Iniciar trabajo | Registrar ejecución | Analizar resultados |
|---|---|---|---|---|
| MVP — Primera entrega | Crear cliente, seleccionar una partida, configurar componentes y calcular precio | Aceptar cotización y generar orden de trabajo | Registrar materiales y mano de obra | Comparar costo presupuestado y ejecutado |
| Segunda entrega | Reutilizar cotizaciones y administrar versiones | Registrar modificaciones | Incorporar fotografías y partidas extraordinarias | Consultar historial avanzado |
| Tercera entrega | Configurar nuevos rubros y listas de precios | Administrar múltiples responsables | Incorporar registros avanzados | Consultar indicadores e índice agregado |

La primera entrega representa un recorrido completo que permite elaborar una cotización, ejecutar un trabajo, registrar sus costos y consultar el resultado económico.

## 11.3. Historias de usuario imprescindibles

### HU-01 — Elaborar una cotización

Como contratista, quiero configurar una partida mediante materiales, cantidades y mano de obra para preparar una cotización adaptada a las necesidades del cliente.

**Criterios de aceptación**

- El usuario puede seleccionar una partida.
- El usuario puede modificar cantidades y precios.
- El sistema calcula el costo presupuestado.
- El sistema genera una propuesta comercial.
- Los costos internos permanecen separados del documento comercial.

### HU-02 — Registrar costos reales

Como responsable de un trabajo, quiero registrar los gastos asociados a una orden de trabajo desde mi teléfono para mantener actualizada la información de ejecución.

**Criterios de aceptación**

- El usuario puede acceder a una orden de trabajo activa.
- El usuario puede seleccionar una partida.
- El usuario puede registrar el monto y la cantidad correspondiente.
- El sistema identifica el tratamiento de los valores netos y con IVA.
- El registro permanece vinculado al trabajo correspondiente.

### HU-03 — Comparar resultados económicos

Como contratista, quiero comparar los costos presupuestados con los costos ejecutados para detectar desviaciones y mejorar mis próximas cotizaciones.

**Criterios de aceptación**

- El sistema muestra el costo presupuestado.
- El sistema muestra el costo ejecutado acumulado.
- El sistema calcula la diferencia monetaria.
- El sistema calcula la desviación porcentual cuando corresponda.
- El usuario puede identificar las partidas que presentan sobrecostos.
- El sistema distingue entre resultados parciales y trabajos cerrados.

---

# 12. Prototipo de baja fidelidad

El prototipo representa el flujo principal de ÍndicePartidas mediante una demostración interactiva.

## 12.1. Pantallas principales

| Pantalla | Función |
|---|---|
| 1. Inicio | Acceder a los trabajos y cotizaciones |
| 2. Cliente y cotización | Registrar los datos del cliente y del proyecto |
| 3. Selección de partidas | Incorporar trabajos preconfigurados |
| 4. Edición de partida | Configurar componentes, cantidades y costos |
| 5. Documento comercial | Revisar la propuesta destinada al cliente |
| 6. Orden de trabajo | Iniciar la ejecución de una cotización aceptada |
| 7. Registro de costos | Incorporar gastos reales |
| 8. Comparación | Consultar las diferencias económicas |

## 12.2. Recorrido principal

Crear cliente → Elaborar cotización → Configurar partida → Generar documento comercial → Aceptar cotización → Crear orden de trabajo → Registrar costos reales → Comparar resultados.

## 12.3. Acceso al prototipo

- [Prototipo interactivo](../prototipo/index.html)
- [Documentación del prototipo](../prototipo/README.md)
- [Guía de utilización](../prototipo/guia-abrir-prototipo.md)
- [Pruebas de solución](../prototipo/pruebas-solucion.md)

La versión HTML utiliza información demostrativa y almacenamiento local para representar el recorrido de la solución.

Los datos ficticios utilizados en las pantallas se mantienen separados de la evidencia recopilada mediante entrevistas y pruebas con participantes.

---

# 13. Entrevistas de solución

## 13.1. Participantes

Se realizaron pruebas de usabilidad con tres participantes pertenecientes a los segmentos de vidriería, construcción y electricidad.

| Participante | Entrevista | Objetivo de evaluación |
|---|---|---|
| P-01 | E-01 | Evaluar la facilidad de cotización y registro para un instalador independiente |
| P-02 | E-02 | Evaluar la configuración de productos y el control de costos |
| P-03 | E-03 | Explorar la adaptación de la solución a proyectos de construcción y electricidad |

Los participantes corresponden a personas previamente entrevistadas durante la identificación del problema.

La disponibilidad de los entrevistados condicionó el tamaño de la muestra.

## 13.2. Resultados cuantitativos documentados

| Actividad | P-01 | P-02 | P-03 | Promedio |
|---|---:|---:|---:|---:|
| Registro de cuenta | 75 s | 52 s | 84 s | 70,33 s |
| Elaboración de cotización | 260 s | 190 s | 380 s | 276,67 s |
| Registro exploratorio | 41 s | 36 s | 55 s | 44,00 s |
| Registro de materiales | 22 s | 19 s | 32 s | 24,33 s |
| Registro de mano de obra | 24 s | 21 s | 35 s | 26,67 s |

Los tiempos de P-03 confirmados por el equipo están incorporados al análisis cuantitativo.

Los resultados disponibles permiten identificar:

- Un tiempo promedio de cotización de 4 minutos y 36,67 segundos.
- Un tiempo promedio de registro de costos de 31,67 segundos.
- Un cumplimiento general del 44,44 % respecto del límite de 30 segundos.
- Un cumplimiento del 66,67 % en los seis registros posteriores al primer intento.
- Una reducción del tiempo promedio de registro del 42,05 % después de la primera interacción.

## 13.3. Dónde se perdieron

Durante las pruebas de P-01 y P-02 se identificaron las siguientes dificultades:

- Localización del acceso al registro de costos después de aceptar una cotización.
- Interpretación del formulario de ejecución.
- Navegación entre las diferentes etapas del proceso.
- Selección inicial del rubro en el caso de P-01.

## 13.4. Qué ignoraron

Los participantes priorizaron los campos relacionados con montos y cantidades.

Los campos correspondientes a horas de trabajo y observaciones descriptivas recibieron menor atención.

## 13.5. Qué ayuda necesitaron

- Identificar la ubicación del formulario de registro.
- Comprender la navegación entre pantallas.
- Determinar si los montos correspondían a valores netos o con IVA.

Los registros posteriores de materiales y mano de obra fueron realizados sin asistencia por P-01 y P-02.

## 13.6. Siguiente paso y evidencia de compromiso

Durante el proceso de validación, el participante P-01, correspondiente al entrevistado E-01, realizó una serie de acciones que permitieron complementar la evaluación de la propuesta de solución.

Entre estas acciones se encuentran:

- Entrega de un presupuesto real.
- Presentación de sus registros habituales de cotización.
- Entrega parcial de precios de materiales.
- Aceptación de reuniones adicionales.
- Participación en la prueba del prototipo.
- Referencia de un contratista de construcción y electricidad, posteriormente identificado como E-03.
- Compromiso de probar el MVP funcional.
- Aceptación de un piloto gratuito de 30 días.

Estas acciones representan evidencia de comportamiento favorable, debido a que el participante destinó tiempo, compartió información económica utilizada en su actividad comercial y facilitó el contacto con otro profesional del sector.

La información proporcionada también permite plantear una futura comparación entre el procedimiento habitual del participante y el proceso de cotización implementado en ÍndicePartidas.

El siguiente paso consistirá en incorporar a E-01 al piloto funcional y evaluar:

1. El tiempo de configuración inicial.
2. La elaboración de una cotización equivalente a su presupuesto real.
3. El registro de costos durante la ejecución.
4. La identificación de desviaciones económicas.
5. La utilización recurrente de la plataforma.
6. La disposición efectiva a contratar una suscripción después del período gratuito.

La aceptación del piloto constituye un compromiso de participación futura. La contratación pagada permanece como una hipótesis comercial para la siguiente fase.

---

# 14. Después de las entrevistas

## 14.1. Qué cambió en el alcance

Las entrevistas permitieron redefinir las prioridades del producto.

| Antes | Evidencia | Después |
|---|---|---|
| Índice agregado como elemento central | [E-03][E-05][E-06] | Control privado de costos como propuesta inicial |
| Cotizador basado principalmente en partidas generales | [E-01][E-02] | Incorporación de componentes configurables |
| Registro con múltiples campos visibles | [P-01][P-02] | Priorización de montos y cantidades |
| Navegación distribuida entre diferentes módulos | [P-01][P-02] | Propuesta de acceso directo desde la orden de trabajo |
| Utilización de precios generales | [E-06] | Evaluación futura de listas de precios privadas |
| Desarrollo simultáneo de funcionalidades comerciales y de análisis | [E-01][E-02][E-05] | Priorización de tres funcionalidades imprescindibles |

## 14.2. Qué cambios se definieron para el prototipo

| Modificación | Problema que resuelve | Prioridad |
|---|---|---|
| Acceso directo al registro de costos | Dificultad para continuar después de aceptar una cotización | Alta |
| Identificación de valores netos y con IVA | Confusión en el ingreso de montos | Alta |
| Reducción de campos obligatorios | Sobrecarga durante el registro | Alta |
| Navegación guiada | Dificultad para comprender el recorrido | Alta |
| Configuración de componentes | Necesidad de personalización | Alta |
| Documento comercial resumido | Protección de costos internos | Alta |
| Configuración de categorías adicionales | Diversidad de gastos según el rubro | Media |

La implementación de cada modificación deberá identificarse mediante la versión correspondiente del prototipo y comprobarse en nuevas pruebas de utilización.

## 14.3. Qué sigue siendo hipótesis

- Utilización recurrente de la plataforma en condiciones reales.
- Cumplimiento del objetivo del 80 % de registros dentro de 30 segundos.
- Reducción efectiva del tiempo frente a los métodos tradicionales.
- Adaptabilidad completa a diferentes especialidades.
- Capacidad de mejorar la precisión de futuras cotizaciones.
- Disposición efectiva a pagar una suscripción.
- Calidad y representatividad del índice agregado.
- Interés comercial de otros segmentos profesionales.

## 14.4. Próxima validación

Se propone realizar un piloto de siete días con participantes que dispongan de trabajos activos.

| Indicador | Meta propuesta [H] |
|---|---:|
| Participantes que realizan al menos tres registros | ≥ 60 % |
| Registros completados en 30 segundos o menos | ≥ 80 % |
| Registros realizados sin asistencia | ≥ 80 % |
| Participantes que consultan la comparación económica | ≥ 60 % |

Adicionalmente, se propone realizar un piloto comercial de 30 días con el precio posterior informado desde el inicio.

Este segundo experimento permitirá evaluar la activación, continuidad de uso, conversión a pago y disposición efectiva a contratar el servicio.

---

# 15. Conclusión

El proceso de identificación y validación del problema permitió determinar que los contratistas independientes y pequeñas empresas enfrentan dificultades relacionadas con la elaboración de presupuestos, el registro de costos reales y la identificación de desviaciones económicas.

Las seis entrevistas realizadas permitieron comprender las diferencias existentes entre especialidades y reconocer que la utilidad de los precios de mercado depende de las características particulares de cada actividad.

Las pruebas de usabilidad aportaron evidencia inicial favorable respecto de la elaboración de cotizaciones mediante partidas reutilizables y la facilidad de aprendizaje del registro de costos.

Sin embargo, los resultados también identificaron dificultades de navegación, interpretación de montos y configuración inicial. El cumplimiento general del tiempo de registro permaneció por debajo del objetivo establecido, por lo que se requieren ajustes adicionales.

Como consecuencia de estos aprendizajes, el equipo decidió concentrar el MVP en tres funcionalidades principales: cotización modular, registro de costos reales y comparación económica.

El índice agregado de precios, el directorio de prestadores y las funcionalidades avanzadas se mantienen como oportunidades de evolución condicionadas a los resultados de futuras validaciones.

La decisión actual consiste en perseverar con ajustes y avanzar hacia pruebas de utilización en condiciones reales, manteniendo como objetivo principal que los contratistas puedan conocer cuánto les cuesta ejecutar sus trabajos y utilizar esa información para mejorar sus futuras decisiones de presupuestación.

