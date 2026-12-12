# Pricing — Grupo 1 — ÍndicePartidas

## 1. Objetivo de la estrategia de precios

La estrategia de precios de ÍndicePartidas busca establecer un modelo comercial accesible para contratistas independientes y pequeñas empresas que necesitan mejorar la elaboración de cotizaciones y controlar los costos reales de sus trabajos.

Para determinar los precios iniciales se consideran cuatro elementos:

1. El valor económico del problema identificado mediante entrevistas.
2. Los precios de las alternativas disponibles en el mercado chileno.
3. Los costos asociados a la prestación del servicio.
4. La disposición declarada de los potenciales clientes frente a las modalidades de contratación.

Debido a que el proyecto se encuentra en una etapa de validación, los precios establecidos corresponden a hipótesis comerciales que deberán comprobarse mediante experimentos de contratación y pagos efectivos.

### Criterio de trazabilidad

- [E-NN]: Evidencia obtenida mediante entrevistas.
- [P-NN]: Evidencia obtenida mediante pruebas de usabilidad.
- [H]: Hipótesis o supuesto pendiente de validación.
- [F-NN]: Fuente comercial externa identificada en este documento.

Todos los precios propuestos para ÍndicePartidas se expresan en pesos chilenos (CLP), antes de IVA, salvo que se indique expresamente lo contrario.

---

# 2. Métrica de valor

## 2.1. Unidad de cobro

La unidad de cobro propuesta corresponde a una cuenta empresarial que contrata una suscripción para utilizar la plataforma.

Cada cuenta podrá administrar sus propias cotizaciones, clientes, partidas, órdenes de trabajo, costos reales e información histórica.

## 2.2. Métrica comercial seleccionada

La estrategia de precios considera dos variables principales:

- Cantidad de cotizaciones elaboradas mensualmente.
- Cantidad de usuarios asociados a una cuenta.

Se considera que estas variables permiten representar diferentes niveles de utilización y necesidades operativas [H].

Un contratista independiente puede administrar sus propios presupuestos y trabajos, mientras que una pequeña empresa puede requerir la participación de diferentes personas encargadas de cotizar, supervisar y registrar información en terreno.

## 2.3. Justificación de la métrica

Las entrevistas permitieron identificar que los contratistas elaboran cotizaciones de manera recurrente y que solamente una parte de ellas termina convirtiéndose en trabajos adjudicados.

E-01 manifestó que aproximadamente cuatro de cada diez cotizaciones se convierten en trabajos efectivos.

E-04 señaló que una pequeña empresa técnica puede concretar aproximadamente dos de cada diez cotizaciones enviadas.

Estas cifras corresponden a experiencias particulares y no representan tasas generales del mercado.

El volumen de cotizaciones permite considerar el trabajo administrativo realizado incluso cuando una propuesta comercial no termina siendo aceptada.

Por esta razón, se propone utilizar la cantidad de cotizaciones como una variable comercial, complementada con la cantidad de usuarios y las funcionalidades disponibles.

## 2.4. Alternativas de cobro evaluadas

| Modalidad | Ventaja | Limitación | Decisión |
|---|---|---|---|
| Cobro por usuario | Facilita la diferenciación según el tamaño del equipo | Puede limitar la incorporación de trabajadores de terreno | Utilizar como variable complementaria |
| Cobro por cotización individual | Relaciona el precio con la utilización | Puede desincentivar la creación de presupuestos | Descartado inicialmente |
| Cobro por obra activa | Relaciona el precio con proyectos en ejecución | Puede afectar a contratistas con numerosos trabajos pequeños | Evaluación posterior |
| Comisión sobre trabajos adjudicados | Vincula el ingreso con el resultado comercial | Requiere verificar contratos, pagos e ingresos del cliente | Descartado inicialmente |
| Suscripción mensual por tramos | Permite conocer anticipadamente el gasto mensual | Requiere validar los límites de utilización | Seleccionada |
| Licencia de pago único | Evita cobros recurrentes al cliente | Dificulta financiar soporte e infraestructura continua | Descartada inicialmente |

La modalidad seleccionada corresponde a una suscripción mensual por tramos de utilización [H].

---

# 3. Cuánto vale el problema

## 3.1. Evidencia obtenida mediante entrevistas

| Entrevista | Hallazgo económico |
|---|---|
| E-01 | Una cotización puede requerir entre 30 minutos y dos horas. Reporta desviaciones de entre un 20 % y un 30 % en trabajos complejos. |
| E-02 | Dedica entre dos y tres horas por noche a elaborar cotizaciones. Considera que el software especializado evaluado anteriormente presenta un costo difícil de asumir. |
| E-03 | Consulta antecedentes históricos y solicita presupuestos a diferentes especialistas para verificar precios. |
| E-04 | Destaca la importancia de conocer los costos reales y evitar presupuestos inferiores al costo de ejecución. |
| E-05 | Identifica desviaciones de entre un 2 % y un 10 % en determinados proyectos de construcción. |
| E-06 | Reporta desviaciones de hasta un 15 % en proyectos medianos o grandes debido a contingencias, protocolos de acceso y tiempos muertos. |

Estas entrevistas permiten identificar dos dimensiones económicas del problema:

- Tiempo destinado a elaborar y administrar presupuestos.
- Posibles pérdidas económicas asociadas a errores de estimación y desviaciones de costos.

## 3.2. Estimación del valor económico del tiempo

Para establecer una referencia económica inicial se considera un contratista que elabora diez cotizaciones mensuales.

E-01 manifestó que una cotización puede requerir entre 30 minutos y dos horas.

Se utiliza el punto medio del intervalo como escenario de referencia.

Tiempo estimado por cotización:

(0,5 + 2) / 2 = 1,25 horas.

| Variable | Valor | Fuente | Confianza |
|---|---:|---|---|
| Cotizaciones mensuales | 10 | [H] | Baja |
| Tiempo mínimo por cotización | 0,5 horas | [E-01] | Media |
| Tiempo máximo por cotización | 2 horas | [E-01] | Media |
| Tiempo de referencia por cotización | 1,25 horas | Cálculo sobre rango declarado [H] | Media-baja |
| Valor económico de una hora | $10.000 | [H] | Baja |
| Tiempo mensual destinado a cotizar | 12,5 horas | Cálculo | Media-baja |
| Valor económico mensual | $125.000 | Cálculo | Baja |

### Fórmula

Valor mensual del tiempo = cantidad de cotizaciones × tiempo por cotización × valor de la hora.

### Sustitución

10 × 1,25 × $10.000 = $125.000 mensuales.

El valor de $125.000 corresponde a una estimación del costo de oportunidad del tiempo empleado en la elaboración de cotizaciones.

El volumen de diez cotizaciones mensuales representa un escenario de utilización y es independiente del límite máximo de cada plan comercial.

Este cálculo no representa un gasto monetario observado ni supone que la plataforma pueda eliminar la totalidad del tiempo destinado a cotizar.

## 3.3. Sensibilidad según volumen de cotizaciones

Manteniendo un tiempo de referencia de 1,25 horas por cotización y una valorización de $10.000 por hora, se obtienen los siguientes escenarios.

| Cotizaciones mensuales | Horas mensuales | Valor económico del tiempo |
|---:|---:|---:|
| 5 | 6,25 | $62.500 |
| 10 | 12,50 | $125.000 |
| 15 | 18,75 | $187.500 |
| 20 | 25,00 | $250.000 |
| 30 | 37,50 | $375.000 |
| 40 | 50,00 | $500.000 |
| 60 | 75,00 | $750.000 |
| 80 | 100,00 | $1.000.000 |

Los valores representan escenarios hipotéticos de utilización [H].

La tabla permite observar cómo el volumen de cotizaciones puede modificar la importancia económica del tiempo administrativo.

En empresas con varios usuarios, las horas indicadas pueden corresponder al trabajo acumulado de diferentes personas.

## 3.4. Impacto económico de las desviaciones

Para dimensionar las diferencias entre los costos presupuestados y ejecutados se utiliza un ejemplo hipotético de un trabajo cuyo costo presupuestado es de $1.000.000.

| Desviación | Costo presupuestado | Costo ejecutado | Sobrecosto |
|---:|---:|---:|---:|
| 2 % | $1.000.000 | $1.020.000 | $20.000 |
| 5 % | $1.000.000 | $1.050.000 | $50.000 |
| 10 % | $1.000.000 | $1.100.000 | $100.000 |
| 15 % | $1.000.000 | $1.150.000 | $150.000 |
| 20 % | $1.000.000 | $1.200.000 | $200.000 |
| 30 % | $1.000.000 | $1.300.000 | $300.000 |

Los porcentajes utilizados permiten ilustrar situaciones relacionadas con los rangos declarados por E-01, E-05 y E-06.

El monto presupuestado de $1.000.000 corresponde a un ejemplo de cálculo [H].

ÍndicePartidas busca facilitar la identificación de estas diferencias y permitir que el usuario utilice la información histórica para mejorar futuras estimaciones.

La reducción efectiva de los sobrecostos permanece pendiente de validación.

---

# 4. Paquetes y precios

## 4.1. Estructura comercial propuesta

Se establecen tres planes de suscripción destinados a diferentes perfiles de utilización.

| Característica | Independiente | Pyme | Empresa |
|---|---:|---:|---:|
| Precio mensual neto | $9.990 | $24.990 | $59.990 |
| Usuarios | 1 | Hasta 5 | Hasta 15 |
| Cotizaciones mensuales | Hasta 30 | Hasta 80 | Sin límite inicial definido |
| Cotizador modular | Sí | Sí | Sí |
| Registro de ejecución | Sí | Sí | Sí |
| Comparación de costos | Sí | Sí | Sí |
| Historial | Básico | Completo | Completo |
| Roles y permisos | Básico | Sí | Avanzado |
| Panel de indicadores | Básico | Sí | Avanzado |
| Configuración personalizada | Por validar | Sí | Sí |

Los precios y límites corresponden a propuestas comerciales pendientes de validación [H].

Las funcionalidades reflejan la estructura comercial proyectada del producto. Algunas características avanzadas se desarrollarán posteriormente al MVP.

## 4.2. Plan Independiente

**Precio mensual: $9.990 + IVA.**

### Cliente objetivo

Trabajadores independientes que elaboran sus propias cotizaciones y ejecutan directamente sus trabajos.

### Características principales

- Un usuario.
- Hasta 30 cotizaciones mensuales.
- Cotizador modular.
- Registro de costos reales.
- Comparación entre presupuesto y ejecución.
- Historial básico.
- Indicadores básicos.
- Configuración inicial mediante plantillas.

### Justificación

E-01 y E-02 identificaron dificultades relacionadas con el tiempo administrativo, la elaboración manual de presupuestos y el acceso económico a herramientas especializadas.

El precio propuesto busca establecer una barrera de entrada reducida para usuarios que actualmente utilizan procedimientos manuales.

El límite de 30 cotizaciones representa aproximadamente 1,5 cotizaciones por día de trabajo, considerando un escenario de 20 días laborales mensuales [H].

Este volumen deberá comprobarse mediante registros reales de utilización.

## 4.3. Plan Pyme

**Precio mensual: $24.990 + IVA.**

### Cliente objetivo

Pequeñas empresas que requieren la participación de diferentes personas en los procesos de presupuestación, supervisión y ejecución.

### Características principales

- Hasta cinco usuarios.
- Hasta 80 cotizaciones mensuales.
- Cotizador modular.
- Registro de costos reales.
- Comparación económica.
- Historial completo.
- Roles y permisos.
- Panel de indicadores.
- Configuración personalizada.

### Justificación

Las entrevistas E-02, E-03, E-05 y E-06 permiten identificar necesidades relacionadas con la coordinación de personas, organización de costos, supervisión de trabajos y administración de información económica.

El límite de 80 cotizaciones representa aproximadamente cuatro cotizaciones por día de trabajo para el conjunto de la empresa, considerando 20 días laborales mensuales [H].

El valor adicional del plan se relaciona con la colaboración entre usuarios, la administración de información compartida y la capacidad de gestionar un mayor volumen de presupuestos.

El plan Pyme constituye el paquete intermedio y el principal candidato para la validación comercial asistida.

## 4.4. Plan Empresa

**Precio mensual: $59.990 + IVA.**

### Cliente objetivo

Empresas que administran diferentes equipos de trabajo y requieren mayor capacidad de gestión, configuración y seguimiento.

### Características principales

- Hasta 15 usuarios.
- Sin límite inicial definido de cotizaciones.
- Registro de ejecución.
- Comparación de costos.
- Historial completo.
- Administración avanzada de permisos.
- Indicadores avanzados.
- Configuración personalizada.

### Justificación

Este plan busca representar una alternativa para organizaciones que requieren mayor capacidad operativa y participación de diferentes responsables.

El precio considera una hipótesis de mayor generación de valor mediante la administración de información centralizada y la coordinación de equipos [H].

El límite de utilización deberá definirse después de analizar los costos de infraestructura, almacenamiento, soporte y procesamiento.

Actualmente este segmento requiere mayor investigación comercial y no se incorpora al escenario base de Unit Economics.

---

# 5. Evaluación económica de los planes

## 5.1. Precio equivalente por cotización

Para evaluar la estructura comercial se calcula el precio equivalente por cotización utilizando la capacidad máxima de los planes que tienen un límite definido.

### Plan Independiente

$9.990 / 30 = $333 por cotización.

### Plan Pyme

$24.990 / 80 = $312,38 por cotización.

| Plan | Precio mensual | Cotizaciones incluidas | Precio equivalente por cotización |
|---|---:|---:|---:|
| Independiente | $9.990 | 30 | $333,00 |
| Pyme | $24.990 | 80 | $312,38 |
| Empresa | $59.990 | Sin límite inicial definido | No determinado |

El precio equivalente por cotización del plan Pyme es aproximadamente un 6,19 % inferior al del plan Independiente cuando ambos utilizan su capacidad máxima.

Este cálculo permite evaluar la progresividad de los planes. El cobro efectivo corresponde a una suscripción mensual por cuenta.

## 5.2. Precio equivalente por usuario

| Plan | Precio mensual | Usuarios incluidos | Precio equivalente por usuario |
|---|---:|---:|---:|
| Independiente | $9.990 | 1 | $9.990 |
| Pyme | $24.990 | 5 | $4.998 |
| Empresa | $59.990 | 15 | $3.999,33 |

Los cálculos consideran la utilización completa de los usuarios disponibles en cada plan.

La disminución del precio equivalente por usuario busca facilitar la incorporación de trabajadores y responsables de diferentes actividades dentro de una empresa [H].

## 5.3. Diferencia entre planes

| Comparación | Diferencia mensual | Beneficio adicional |
|---|---:|---|
| Independiente a Pyme | $15.000 | 50 cotizaciones adicionales, hasta cuatro usuarios adicionales y funciones de gestión |
| Pyme a Empresa | $35.000 | Hasta diez usuarios adicionales, mayor capacidad de utilización y funciones avanzadas |

La diferenciación busca que el cliente pueda seleccionar un plan según sus necesidades operativas.

Un contratista con menos de 30 cotizaciones mensuales podría requerir el plan Pyme si necesita incorporar usuarios adicionales, permisos o configuraciones particulares.

---

# 6. Justificación económica del precio para el cliente

## 6.1. Relación entre precio y valor del problema

Considerando el escenario de referencia de $125.000 mensuales asociados al tiempo destinado a cotizaciones, se obtiene la siguiente relación.

| Plan | Precio mensual neto | Porcentaje del valor estimado del tiempo |
|---|---:|---:|
| Independiente | $9.990 | 7,99 % |
| Pyme | $24.990 | 19,99 % |
| Empresa | $59.990 | 47,99 % |

El escenario de diez cotizaciones mensuales resulta especialmente pertinente para evaluar el plan Independiente.

Para los planes Pyme y Empresa deberán comprobarse volúmenes mayores, necesidades de colaboración y beneficios adicionales.

## 6.2. Tiempo mínimo que el cliente debería ahorrar

Para calcular cuánto tiempo debería recuperar el cliente para compensar económicamente la suscripción se utiliza una valorización de $10.000 por hora [H].

### Fórmula

Horas de ahorro necesarias = precio mensual / valor económico de una hora.

### Resultados

| Plan | Precio mensual | Horas de ahorro necesarias | Minutos mensuales aproximados |
|---|---:|---:|---:|
| Independiente | $9.990 | 0,999 | 60 minutos |
| Pyme | $24.990 | 2,499 | 150 minutos |
| Empresa | $59.990 | 5,999 | 360 minutos |

El plan Independiente requeriría generar un ahorro equivalente a aproximadamente una hora mensual.

El plan Pyme requeriría generar un ahorro equivalente a aproximadamente dos horas y treinta minutos mensuales.

El plan Empresa requeriría generar un ahorro equivalente a aproximadamente seis horas mensuales, considerando el tiempo acumulado de sus usuarios.

Estos resultados dependen de que el tiempo recuperado pueda utilizarse en actividades productivas y del valor económico efectivo de la hora de trabajo.

## 6.3. Ahorro necesario por cotización

| Plan | Cotizaciones mensuales consideradas | Minutos de ahorro necesarios por cotización |
|---|---:|---:|
| Independiente | 10 | 5,99 |
| Independiente | 20 | 3,00 |
| Independiente | 30 | 2,00 |
| Pyme | 30 | 5,00 |
| Pyme | 40 | 3,75 |
| Pyme | 60 | 2,50 |
| Pyme | 80 | 1,87 |

Los valores representan el tiempo mínimo que debería recuperarse para compensar el precio neto mensual bajo los supuestos establecidos.

## 6.4. Relación con las pruebas de usabilidad

Las pruebas realizadas con P-01, P-02 y P-03 permitieron obtener los siguientes resultados:

| Participante | Tiempo de elaboración de cotización |
|---|---:|
| P-01 | 4 minutos y 20 segundos |
| P-02 | 3 minutos y 10 segundos |
| P-03 | 6 minutos y 20 segundos |
| Promedio | 4 minutos y 36,67 segundos |

Estos resultados constituyen una señal favorable respecto de la posibilidad de elaborar cotizaciones mediante partidas preconfiguradas.

Sin embargo, las pruebas se realizaron utilizando un prototipo y componentes previamente preparados.

Para determinar el ahorro económico efectivo será necesario comparar el mismo trabajo mediante:

1. El procedimiento habitual del contratista.
2. La plataforma ÍndicePartidas.
3. El tiempo requerido para configurar inicialmente los componentes.
4. El tiempo destinado a registrar los costos reales.
5. El tiempo necesario para revisar y corregir la cotización.

Hasta completar esta comparación, el ahorro económico se mantiene como hipótesis [H].

---

# 7. Comparación con el mercado chileno

## 7.1. Referencias comerciales nacionales

| Alternativa | Precio publicado | Modalidad | Características principales |
|---|---:|---|---|
| RukaOS Pyme | Desde 3,5 UF + IVA | Mensual | Presupuestos, APU, ejecución y comparación de costos. Una obra activa y cinco usuarios [F-01]. |
| KRANIO Profesional | $40.000 + IVA | Mensual | Gestión de obras, presupuesto, compras, personal e inventario. Una obra activa y un usuario [F-02]. |
| Opencode | Requiere cotización | Comercial | Control presupuestario y seguimiento de compras por partidas [F-03]. |
| APU Chile | Según producto | Herramientas y bases de información | Recursos de presupuestación y análisis de precios unitarios [F-04]. |
| ÍndicePartidas Independiente | $9.990 + IVA | Mensual | Un usuario y hasta 30 cotizaciones [H]. |
| ÍndicePartidas Pyme | $24.990 + IVA | Mensual | Hasta cinco usuarios y 80 cotizaciones [H]. |
| ÍndicePartidas Empresa | $59.990 + IVA | Mensual | Hasta 15 usuarios y funciones avanzadas [H]. |

## 7.2. Comparación con KRANIO Profesional

Se utiliza el plan Profesional de KRANIO como referencia económica nacional debido a la disponibilidad de un precio mensual publicado en pesos chilenos.

| Indicador | Independiente | Pyme | Empresa |
|---|---:|---:|---:|
| Precio mensual KRANIO Profesional | $40.000 | $40.000 | $40.000 |
| Precio mensual ÍndicePartidas | $9.990 | $24.990 | $59.990 |
| Diferencia respecto de KRANIO | -$30.010 | -$15.010 | +$19.990 |
| Diferencia porcentual | -75,03 % | -37,53 % | +49,98 % |

Los planes Independiente y Pyme presentan un precio mensual inferior al plan Profesional utilizado como referencia.

El plan Empresa presenta un precio superior y contempla una mayor cantidad de usuarios dentro de la estructura propuesta.

Las diferencias de precio deberán interpretarse considerando que las funcionalidades, cantidad de obras activas, usuarios y condiciones comerciales son diferentes.

## 7.3. Comparación con RukaOS

RukaOS constituye una referencia especialmente relevante debido a que ofrece funcionalidades de presupuestación y comparación de costos reales.

Su plan Pyme considera un precio de lanzamiento desde 3,5 UF mensuales más IVA, incluyendo una obra activa y cinco usuarios.

ÍndicePartidas Pyme propone un precio de $24.990 mensuales más IVA, incluyendo cinco usuarios y hasta 80 cotizaciones.

Ambas soluciones presentan diferencias en su unidad comercial.

| Característica | RukaOS Pyme | ÍndicePartidas Pyme |
|---|---|---|
| Precio mensual neto | Desde 3,5 UF | $24.990 |
| Usuarios | 5 | Hasta 5 |
| Unidad comercial principal | Obras activas | Cotizaciones mensuales |
| Presupuestación | Sí | Propuesta |
| Comparación de costos | Sí | Propuesta |
| Configuración específica de vidriería | Por verificar | Propuesta |

La intención de ÍndicePartidas es evaluar una estructura económica adaptada a pequeños contratistas que elaboran numerosos presupuestos y trabajos de corta duración.

La capacidad de diferenciación deberá comprobarse mediante pruebas comparativas con usuarios reales [H].

## 7.4. Interpretación competitiva

El análisis permite identificar que existen soluciones comerciales en Chile que abordan necesidades similares a las de ÍndicePartidas.

La estrategia de precios propuesta se concentra en:

- Establecer un precio de entrada accesible.
- Permitir la incorporación gradual de usuarios.
- Ofrecer diferentes capacidades de cotización.
- Facilitar el cambio desde procedimientos manuales.
- Mantener ingresos recurrentes para financiar la operación.
- Evaluar la disposición a pagar por funcionalidades especializadas.

La diferencia de precios constituye una referencia competitiva. La preferencia efectiva del cliente por ÍndicePartidas continúa pendiente de validación comercial.

---

# 8. Modalidades de pago y descuentos

## 8.1. Modalidades propuestas

Las entrevistas E-01 y E-02 permitieron identificar preferencias por:

- Pagos mensuales.
- Pagos semestrales.
- Pagos anuales.
- Descuentos por contratación anticipada.
- Período de prueba gratuito.

Se propone conservar estas modalidades como alternativas comerciales sujetas a validación.

## 8.2. Plan Independiente

| Modalidad | Precio neto | Equivalente mensual | Ahorro total |
|---|---:|---:|---:|
| Mensual | $9.990 | $9.990 | $0 |
| Semestral | $49.990 | $8.331,67 | $9.950 |
| Anual | $99.900 | $8.325 | $19.980 |

### Cálculo semestral

Seis mensualidades:

6 × $9.990 = $59.940.

Precio semestral propuesto:

$49.990.

Ahorro:

$59.940 - $49.990 = $9.950.

Descuento porcentual:

($9.950 / $59.940) × 100 = 16,60 %.

### Cálculo anual

Doce mensualidades:

12 × $9.990 = $119.880.

Precio anual propuesto:

$99.900.

Ahorro:

$119.880 - $99.900 = $19.980.

Descuento porcentual:

($19.980 / $119.880) × 100 = 16,67 %.

Los descuentos semestrales y anuales presentan una diferencia reducida.

Se deberá evaluar si esta estructura genera incentivos suficientes para contratar el período anual y si resulta sostenible para el modelo de negocio.

## 8.3. Propuesta de descuentos para Pyme y Empresa

Como hipótesis comercial inicial, se propone evaluar un descuento semestral del 10 % y un descuento anual equivalente a dos mensualidades.

Estas condiciones corresponden a una propuesta de análisis [H].

### Plan Pyme

| Modalidad | Precio neto | Equivalente mensual | Ahorro total |
|---|---:|---:|---:|
| Mensual | $24.990 | $24.990 | $0 |
| Semestral | $134.946 | $22.491 | $14.994 |
| Anual | $249.900 | $20.825 | $49.980 |

### Plan Empresa

| Modalidad | Precio neto | Equivalente mensual | Ahorro total |
|---|---:|---:|---:|
| Mensual | $59.990 | $59.990 | $0 |
| Semestral | $323.946 | $53.991 | $35.994 |
| Anual | $599.900 | $49.991,67 | $119.980 |

### Fórmulas utilizadas

Precio semestral = precio mensual × 6 × 0,90.

Precio anual = precio mensual × 10.

Los descuentos deberán validarse considerando su impacto sobre el ingreso promedio, la recuperación del costo de adquisición y la permanencia de los clientes.

El escenario base de Unit Economics utiliza exclusivamente las tarifas mensuales sin descuentos.

---

# 9. Prueba gratuita

## 9.1. Duración

Se propone ofrecer un período de prueba gratuita de 30 días.

Esta duración se encuentra respaldada como preferencia declarada por E-01 y E-02 durante las conversaciones complementarias.

## 9.2. Objetivo

Permitir que los usuarios evalúen la utilidad de ÍndicePartidas utilizando información relacionada con sus propios trabajos.

Durante el período gratuito se espera que los participantes puedan:

1. Configurar su empresa.
2. Seleccionar su especialidad.
3. Incorporar materiales y componentes.
4. Elaborar cotizaciones.
5. Crear órdenes de trabajo.
6. Registrar costos reales.
7. Consultar desviaciones económicas.
8. Evaluar la utilidad de la información obtenida.

## 9.3. Condiciones comerciales propuestas

- Informar el precio posterior antes de comenzar la prueba.
- Identificar las funcionalidades incluidas en cada plan.
- Informar los límites de usuarios y cotizaciones.
- Permitir al usuario decidir si desea continuar.
- Evitar cobros sin aceptación expresa.
- Registrar las razones de contratación o abandono.
- Mantener protegida la información comercial del usuario.

## 9.4. Indicadores de seguimiento

| Indicador | Qué se medirá |
|---|---|
| Inicio de prueba | Cantidad de cuentas que comienzan el piloto |
| Activación | Cuentas que completan una primera comparación de costos |
| Utilización | Cantidad de cotizaciones y trabajos gestionados |
| Registro recurrente | Frecuencia de incorporación de nuevos costos |
| Conversión | Cuentas que realizan un primer pago |
| Retención | Cuentas que continúan utilizando el servicio |
| Abandono | Cuentas que dejan de utilizar la plataforma |
| Soporte | Tiempo de asistencia requerido por cuenta |

La prueba gratuita deberá evaluarse también como parte del costo de adquisición de clientes.

---

# 10. Relación entre precios y Unit Economics

## 10.1. Ingreso promedio por cuenta

El escenario económico base considera una distribución hipotética de clientes correspondiente a:

- 70 % de cuentas Independiente.
- 30 % de cuentas Pyme.
- 0 % de cuentas Empresa.

Esta distribución permite evaluar el funcionamiento inicial del modelo sin depender de la contratación de los planes de mayor precio [H].

### Cálculo del ARPA

ARPA = ($9.990 × 0,70) + ($24.990 × 0,30).

ARPA = $6.993 + $7.497.

**ARPA = $14.490 mensuales por cuenta.**

El cambio en los límites de cotizaciones no modifica directamente el ARPA mientras se mantengan los precios y la distribución de clientes.

Sin embargo, un aumento en la utilización efectiva podría modificar los costos de infraestructura y soporte técnico.

## 10.2. Costos directos por plan

Se considera el escenario económico desarrollado en `unit-economics.md`, compuesto por 50 cuentas activas.

| Concepto | Independiente | Pyme |
|---|---:|---:|
| Precio mensual neto | $9.990 | $24.990 |
| Comisión estimada de pasarela | $344 | $859 |
| Infraestructura prorrateada | $1.598 | $1.598 |
| Soporte técnico mensual | $1.000 | $3.000 |
| Costo directo aproximado | $2.942 | $5.457 |
| Contribución mensual aproximada | $7.048 | $19.533 |
| Margen bruto aproximado | 70,55 % | 78,16 % |

Las comisiones se estiman utilizando una tarifa de referencia del 2,89 % aplicada sobre el monto procesado con IVA [F-05][F-07].

La infraestructura considera un servidor de referencia de $79.900 mensuales antes de IVA, distribuido entre 50 cuentas activas [F-06][H].

Los costos de soporte constituyen hipótesis internas pendientes de medición.

## 10.3. Evaluación económica por segmento

Considerando un costo de adquisición de $75.000 y una tasa de cancelación mensual del 10 %, se obtienen los siguientes resultados.

| Indicador | Independiente | Pyme |
|---|---:|---:|
| Contribución mensual | $7.048 | $19.533 |
| Vida promedio estimada | 10 meses | 10 meses |
| LTV aproximado | $70.484 | $195.326 |
| CAC estimado | $75.000 | $75.000 |
| LTV/CAC | 0,94 | 2,60 |
| Recuperación | 10,64 meses | 3,84 meses |

Estos resultados corresponden a escenarios hipotéticos que utilizan costos de adquisición y cancelación iguales para ambos segmentos.

El escenario evidencia que una estrategia de venta personalizada puede resultar económicamente difícil de sostener para el plan Independiente.

El plan Pyme presenta una mayor contribución económica potencial, aunque todavía requiere comprobar los costos efectivos de adquisición y retención.

## 10.4. Costo máximo de adquisición

Considerando como referencia una relación LTV/CAC de 3, se calcula el costo máximo de adquisición compatible con dicho objetivo.

### Fórmula

CAC máximo = LTV / 3.

| Plan | LTV estimado | CAC máximo para LTV/CAC de 3 |
|---|---:|---:|
| Independiente | $70.484 | $23.495 |
| Pyme | $195.326 | $65.109 |

La relación LTV/CAC de 3 corresponde a una referencia metodológica estudiada en la clase 14.

No constituye una garantía de rentabilidad ni un requisito obligatorio de aprobación del proyecto.

## 10.5. Estrategia comercial derivada del análisis

### Independiente

- Registro autónomo.
- Tutoriales.
- Plantillas reutilizables.
- Incorporación mediante recomendaciones.
- Soporte remoto limitado y medido.
- Reducción del tiempo comercial por cliente.

### Pyme

- Demostraciones asistidas.
- Configuración inicial personalizada.
- Apoyo en la incorporación de partidas.
- Seguimiento durante el período gratuito.
- Evaluación de contratación y renovación.

### Empresa

- Evaluación de requerimientos.
- Demostración comercial.
- Configuración según necesidades.
- Medición del costo de implementación.
- Evaluación de soporte y capacidad de infraestructura.

El plan Empresa permanecerá fuera del escenario económico base hasta disponer de información suficiente para estimar sus costos y comportamiento comercial.

---

# 11. Validación de precios

## 11.1. Evidencia obtenida

Durante las conversaciones complementarias, E-01 y E-02 manifestaron conformidad con los precios presentados y expresaron preferencias relacionadas con:

- Una prueba gratuita de 30 días.
- Disponibilidad de pagos mensuales.
- Disponibilidad de pagos semestrales.
- Disponibilidad de pagos anuales.
- Descuentos por contratación de períodos mayores.

Estas respuestas constituyen evidencia cualitativa sobre la percepción inicial de la propuesta comercial.

Los nuevos límites de 30 y 80 cotizaciones mensuales deberán comprobarse específicamente con los participantes, debido a que corresponden a una modificación posterior de la estructura comercial.

## 11.2. Interpretación de la evidencia

| Evidencia                                                      | Estado                                                           |
| -------------------------------------------------------------- | ---------------------------------------------------------------- |
| Existencia de dificultades relacionadas con la presupuestación | Respaldada mediante entrevistas                                  |
| Existencia de barreras económicas para adquirir software       | Identificada en E-02                                             |
| Interés en una prueba gratuita                                 | Declarado por E-01 y E-02                                        |
| Preferencia por diferentes modalidades de contratación         | Declarada por E-01 y E-02                                        |
| Aceptación verbal de los precios presentados                   | Evidencia cualitativa inicial                                    |
| Utilidad comercial de los nuevos límites de cotizaciones       | Pendiente de validación                                          |
| Primer pago de suscripción                                     | Pendiente de validación                                          |
| Renovación de suscripción                                      | Pendiente de validación                                          |
| Entrega de información económica real                          | Presupuesto y antecedentes de cotización proporcionados por E-01 |
| Referencia de un nuevo contratista                             | E-01 facilitó el contacto de E-03                                |
| Compromiso de utilización del MVP funcional                    | Aceptado por E-01                                                |
| Participación futura en piloto gratuito de 30 días             | Aceptada por E-01                                                |
| Compromiso comercial con precio y plan definitivos informados  | Pendiente de confirmación específica                             |
Las pruebas de usabilidad realizadas con P-01, P-02 y P-03 permiten estudiar la interacción con la solución.

La participación en estas pruebas no acredita por sí misma la disposición efectiva a contratar una suscripción.

---

# 12. Experimento de precio

## 12.1. Creemos que

Los contratistas y pequeñas empresas que identifican dificultades para controlar sus costos estarán dispuestos a participar en un piloto comercial de ÍndicePartidas conociendo previamente el precio de la suscripción [H].

Asimismo, creemos que una parte de los participantes contratará el servicio después de comprobar su utilidad mediante trabajos reales [H].

## 12.2. Para verificarlo

Se propone presentar la oferta comercial a cinco potenciales clientes que tengan responsabilidad sobre la decisión de contratar herramientas digitales.

El experimento original considera la presentación del plan Pyme con las siguientes condiciones:

| Característica | Oferta comercial |
|---|---|
| Precio mensual | $24.990 + IVA |
| Período gratuito | 30 días |
| Usuarios | Hasta 5 |
| Cotizaciones | Hasta 80 mensuales |
| Cotizador modular | Incluido |
| Registro de ejecución | Incluido |
| Comparación económica | Incluida |
| Historial | Completo |
| Roles y permisos | Incluidos |
| Configuración personalizada | Incluida |

La oferta del piloto deberá ajustarse a las funcionalidades efectivamente disponibles al momento de comenzar la prueba.

Cuando un participante presente necesidades correspondientes al plan Independiente, se registrará esta situación como un hallazgo comercial y se evaluará separadamente.

## 12.3. Guion de presentación comercial

> Estamos desarrollando ÍndicePartidas, una plataforma que permite elaborar cotizaciones mediante partidas reutilizables, registrar los gastos reales de cada trabajo y comparar los resultados con el presupuesto original.
>
> El plan Pyme contempla hasta cinco usuarios y 80 cotizaciones mensuales, con un valor de $24.990 más IVA al mes.
>
> Queremos ofrecerle una prueba gratuita de 30 días para que pueda evaluar la herramienta utilizando información de sus propios trabajos.
>
> Si las condiciones y funcionalidades presentadas se mantienen, ¿le interesaría participar en el piloto y agendar una sesión para configurar su primera cotización?

## 12.4. Qué mediremos

- Cantidad de clientes contactados.
- Cantidad de clientes que responden.
- Cantidad de demostraciones realizadas.
- Cantidad de compromisos verificables.
- Cantidad de cuentas activadas.
- Cantidad de cotizaciones elaboradas.
- Cantidad de registros de ejecución.
- Cantidad de comparaciones realizadas.
- Tiempo de asistencia proporcionado.
- Cantidad de clientes que realizan un primer pago.
- Cantidad de clientes que renuevan su suscripción.
- Motivos de rechazo o abandono.

## 12.5. Criterio de éxito original

El criterio comercial establecido consiste en obtener al menos dos compromisos verificables entre cinco potenciales clientes.

Tasa de compromiso esperada:

(2 / 5) × 100 = 40 %.

Se considerará un compromiso verificable cuando el responsable de la decisión comercial confirme su participación en el piloto conociendo el precio posterior y las condiciones ofrecidas.

La confirmación deberá quedar respaldada mediante correo electrónico, mensajería, reunión agendada u otro registro comprobable.

Un compromiso de participación no equivale a una suscripción pagada.

## 12.6. Niveles de evidencia comercial

| Nivel | Acción del cliente | Interpretación |
|---|---|---|
| 1 | Manifiesta interés verbal | Opinión favorable |
| 2 | Acepta una nueva reunión | Disposición a invertir tiempo |
| 3 | Facilita información anonimizada de un trabajo | Disposición a aportar recursos |
| 4 | Confirma su participación con el precio informado | Compromiso verificable |
| 5 | Realiza el primer pago | Conversión comercial efectiva |
| 6 | Renueva la suscripción | Evidencia inicial de retención |

## 12.7. Estado del experimento comercial

Durante el proceso de investigación se obtuvo evidencia de interés comercial y participación activa por parte de E-01, identificado posteriormente como P-01 durante la prueba del prototipo.

El participante realizó distintas acciones que permiten evaluar su nivel de compromiso con la propuesta de solución.

| Acción | Resultado | Nivel de evidencia |
|---|---|---|
| Manifestación de interés en la solución | Realizada | Interés declarado |
| Aceptación de reuniones adicionales | Realizada | Disponibilidad de tiempo |
| Entrega de un presupuesto real | Realizada | Aporte de información económica |
| Presentación de registros de cotización | Realizada | Evidencia del procedimiento actual |
| Entrega de precios de materiales | Parcial | Aporte de información comercial |
| Referencia de otro contratista | Realizada | Recomendación a un tercero |
| Participación en la prueba del prototipo | Realizada | Interacción directa con la solución |
| Compromiso de probar el software funcional | Aceptado | Intención de adopción |
| Participación en piloto gratuito de 30 días | Aceptada | Compromiso de participación futura |
| Contratación de suscripción pagada | Sin comprobar | Conversión comercial |
| Renovación de suscripción | Sin comprobar | Retención comercial |

### Interpretación del resultado

La participación de E-01 constituye una señal favorable para la validación comercial inicial.

La entrega de información utilizada en su actividad económica, la disponibilidad para reuniones adicionales y la referencia de otro contratista representan acciones que implicaron una inversión efectiva de tiempo y recursos por parte del participante.

Asimismo, la aceptación del piloto gratuito permite identificar un primer participante dispuesto a utilizar el producto durante la siguiente etapa de desarrollo.

Considerando que E-01 corresponde a un trabajador independiente que realiza personalmente las actividades de su negocio, se plantea inicialmente evaluar su incorporación mediante el plan Independiente de $9.990 mensuales más IVA [H].

La selección definitiva del plan dependerá del volumen mensual de cotizaciones, cantidad de usuarios y funcionalidades requeridas.

### Relación con el criterio original del experimento

El experimento comercial original contempla obtener al menos dos compromisos verificables entre cinco potenciales clientes con el precio posterior informado.

Actualmente se dispone de un compromiso de participación en el piloto gratuito por parte de E-01.

Debido a que el experimento original considera específicamente el plan Pyme de $24.990 mensuales más IVA, este compromiso se registra separadamente hasta confirmar el plan comercial adecuado y las condiciones de contratación conocidas por el participante.

La conversión a una cuenta pagada se evaluará al finalizar el período gratuito.

### Decisión

Mantener la estructura de precios propuesta y priorizar la incorporación de E-01 al piloto funcional.

La siguiente etapa deberá permitir comprobar:

- Utilización efectiva de las funcionalidades principales.
- Frecuencia de elaboración de cotizaciones.
- Registro autónomo de costos.
- Utilidad de la comparación económica.
- Cantidad de usuarios requeridos.
- Adecuación del plan comercial.
- Decisión de contratación al finalizar los 30 días.

La referencia proporcionada por E-01 también permitirá orientar la evaluación de las recomendaciones entre contratistas como canal potencial de adquisición de clientes.

## 12.8. Registro de resultados

Por cada potencial cliente se deberá documentar:

| Campo | Información requerida |
|---|---|
| Código | Identificador anónimo |
| Especialidad | Actividad económica |
| Rol | Usuario, propietario o responsable de contratación |
| Volumen mensual | Cantidad de cotizaciones realizadas |
| Usuarios requeridos | Personas que utilizarían el sistema |
| Plan presentado | Independiente, Pyme o Empresa |
| Precio informado | Valor mensual antes de IVA |
| Respuesta | Aceptación, rechazo o solicitud de información |
| Objeción | Motivo económico, técnico u operativo |
| Acción posterior | Reunión, entrega de datos, piloto o contratación |
| Evidencia | Referencia al respaldo anonimizado |
| Tiempo comercial | Horas dedicadas a la adquisición |
| Resultado económico | Primer pago y renovaciones, cuando corresponda |

---

# 13. Segunda línea de negocio

La información histórica registrada por los usuarios podría permitir el desarrollo futuro de un índice agregado de costos y rendimientos reales.

## 13.1. Clientes potenciales

- Contratistas generales.
- Tasadores.
- Aseguradoras.
- Inmobiliarias.
- Mandantes.
- Profesionales encargados de revisar presupuestos.

## 13.2. Información potencialmente comercializable

- Precios referenciales por partida.
- Valores mínimos y máximos.
- Medianas y rangos de costos.
- Cantidad de registros considerados.
- Segmentación por especialidad.
- Segmentación geográfica.
- Evolución histórica.
- Rendimientos de ejecución.

E-03 manifestó interés en disponer de referencias actualizadas y mecanismos que permitan evaluar la confiabilidad de la información.

Por otro lado, E-05 y E-06 identificaron restricciones relacionadas con la confidencialidad y la representatividad de los precios.

## 13.3. Estrategia de cobro futura

Se plantea evaluar una suscripción profesional independiente para acceder a información agregada [H].

El precio de esta segunda línea permanecerá sin definir hasta contar con:

- Información suficiente para generar estadísticas representativas.
- Autorización para utilizar los datos.
- Procedimientos de anonimización.
- Mecanismos de evaluación de calidad.
- Entrevistas con compradores institucionales.
- Evidencia de disposición efectiva a pagar.

Esta línea de negocio no se incorpora al cálculo actual de ingresos, ARPA, LTV ni rentabilidad.

---

# 14. Estado de validación de la estrategia comercial

## 14.1. Resultados desarrollados durante la fase de validación

Durante la preparación de la PEP 1 se desarrollaron los siguientes elementos del modelo comercial y económico.

| Elemento | Resultado obtenido | Respaldo |
|---|---|---|
| Segmento inicial | Contratistas independientes y pequeñas empresas de vidriería | [E-01][E-02] |
| Identificación del problema económico | Tiempo administrativo y dificultades de control de costos | [E-01][E-02][E-04][E-05][E-06] |
| Valor económico mensual del tiempo de cotización | $125.000 estimados | Cálculo basado en [E-01] y supuestos [H] |
| Métrica comercial | Cotizaciones mensuales y cantidad de usuarios | Estrategia comercial [H] |
| Plan Independiente | $9.990 mensuales + IVA | Pricing y análisis competitivo [H] |
| Plan Pyme | $24.990 mensuales + IVA | Pricing y análisis competitivo [H] |
| Plan Empresa | $59.990 mensuales + IVA | Estrategia comercial [H] |
| Período de prueba | 30 días | Preferencia declarada [E-01][E-02] |
| Ingreso promedio por cuenta (ARPA) | $14.490 mensuales | Cálculo de Unit Economics |
| Costo directo promedio mensual | $3.696 por cuenta | Referencias comerciales y supuestos |
| Margen bruto | 74,49 % | Cálculo de Unit Economics |
| Costo de adquisición (CAC) | $75.000 estimados | Metodología de la clase 14 y supuestos |
| Churn mensual | 10 % estimado | Supuesto explícito [H] |
| Vida promedio del cliente | 10 meses | Cálculo de Unit Economics |
| Valor de vida del cliente (LTV) | $107.937 estimados | Cálculo de Unit Economics |
| Relación LTV/CAC | 1,44 | Cálculo de Unit Economics |
| Período de recuperación | 6,95 meses | Cálculo de Unit Economics |
| Análisis de sensibilidad | Tres escenarios y puntos de ruptura | unit-economics.md |

Los cálculos económicos corresponden a una evaluación preliminar del modelo de negocio realizada mediante la metodología estudiada en la clase 14.

Cada resultado se encuentra vinculado con sus respectivos supuestos, fuentes de información y procedimientos de cálculo.

Los resultados permiten evaluar la coherencia económica de la propuesta y determinar las condiciones necesarias para su sostenibilidad comercial.

## 14.2. Hipótesis que requieren validación empírica durante la siguiente fase

Una vez implementado el MVP funcional, se deberán contrastar las estimaciones realizadas durante la PEP 1 con el comportamiento efectivo de los usuarios.

| Hipótesis comercial | Estimación o propuesta actual | Método de comprobación |
|---|---|---|
| Capacidad de adquisición de clientes | CAC estimado de $75.000 | Registrar las horas comerciales, gastos y clientes adquiridos efectivamente |
| Ingreso promedio por cuenta | ARPA estimado de $14.490 | Medir la distribución efectiva de suscripciones |
| Permanencia de los clientes | Churn mensual estimado del 10 % | Registrar cancelaciones y renovaciones |
| Sostenibilidad del margen bruto | Margen estimado del 74,49 % | Medir costos efectivos de infraestructura, soporte y procesamiento de pagos |
| Capacidad del plan Independiente | Hasta 30 cotizaciones mensuales | Analizar el volumen real de cotizaciones |
| Capacidad del plan Pyme | Hasta 80 cotizaciones mensuales | Analizar utilización y saturación del plan |
| Disposición efectiva a pagar | Precios definidos para los tres planes | Ejecutar un piloto comercial y registrar contrataciones |
| Utilización recurrente | Registro periódico de costos reales | Seguimiento de actividad durante trabajos reales |
| Efectividad del período gratuito | Prueba de 30 días | Medir activaciones y conversiones a pago |
| Efectividad de los descuentos | Modalidades semestrales y anuales propuestas | Analizar la modalidad seleccionada por los clientes |

Estas hipótesis constituyen aspectos que requieren información operacional y comercial obtenida mediante la utilización efectiva del producto.

## 14.3. Decisión comercial para la siguiente fase

A partir del análisis económico y competitivo realizado, se decide mantener provisionalmente los tres planes de suscripción y priorizar la validación comercial del segmento Pyme.

El análisis de sensibilidad identifica el costo de adquisición, la conversión a pago y la retención como variables determinantes para la sostenibilidad económica.

Durante la siguiente fase se buscará comprobar si los valores estimados representan adecuadamente el comportamiento real del negocio y determinar qué ajustes deben realizarse en la estrategia de precios, los canales de adquisición y la estructura de costos.

---

# 15. Conclusión

La estrategia de precios de ÍndicePartidas se fundamenta en las necesidades identificadas durante las entrevistas, el análisis de alternativas disponibles en el mercado chileno y la evaluación preliminar de los costos asociados a la prestación del servicio.

Se propone un modelo de suscripción compuesto por tres planes mensuales de $9.990, $24.990 y $59.990 antes de IVA, diferenciados principalmente por el volumen de cotizaciones, cantidad de usuarios y funcionalidades de gestión.

La incorporación de límites de 30 cotizaciones para el plan Independiente y 80 para el plan Pyme busca entregar una capacidad de utilización compatible con contratistas que elaboran múltiples presupuestos durante el mes.

El análisis económico permite identificar que el precio del plan Independiente podría compensarse mediante un ahorro equivalente a una hora mensual de trabajo, mientras que el plan Pyme requeriría aproximadamente dos horas y treinta minutos, considerando una valorización hipotética de $10.000 por hora.

La comparación con soluciones nacionales identifica una diferencia favorable en el precio de entrada frente a determinados competidores, aunque las prestaciones y condiciones comerciales presentan diferencias que deberán evaluarse directamente.

Los resultados de Unit Economics muestran que el plan Pyme presenta una mayor contribución económica potencial bajo los supuestos establecidos. El plan Independiente requiere una estrategia de adquisición de menor costo para alcanzar una relación sostenible entre el valor del cliente y el costo de captación.

Las entrevistas aportan evidencia inicial respecto de las preferencias comerciales de los usuarios. Sin embargo, todavía resulta necesario comprobar la disposición efectiva a pagar, la continuidad de utilización y la capacidad de cubrir los costos completos de operación.

Por esta razón, se decide mantener provisionalmente los precios propuestos y avanzar hacia experimentos comerciales que permitan confirmar o modificar la estructura de suscripción utilizando evidencia de comportamiento real.

---

# 16. Fuentes y documentos de respaldo

## Fuentes externas

| Código | Fuente | Información utilizada |
|---|---|---|
| F-01 | [RukaOS](https://rukaos.com/presupuesto-de-obras) | Precios, usuarios, obras activas y funcionalidades de presupuestación |
| F-02 | [KRANIO](https://www.kranio.cl/) | Precio mensual del plan Profesional y características comerciales |
| F-03 | [Opencode](https://www.opencode.cl/servicios/constructoras) | Control de presupuestos y compras por partidas |
| F-04 | [APU Chile](https://apuchile.cl/) | Herramientas de presupuestación y análisis de precios unitarios |
| F-05 | [Flow Chile](https://web.flow.cl/es-cl/tarifas/) | Comisión de referencia para procesamiento de pagos |
| F-06 | [HostingCenter Chile](https://www.hostingcenter.cl/servidores-vps) | Precio de referencia de infraestructura VPS |
| F-07 | [Servicio de Impuestos Internos](https://www.sii.cl/preguntas_frecuentes/impuestos_mensuales/001_130_0572.htm) | Tasa general de IVA utilizada en el escenario económico |

