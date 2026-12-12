# Propuesta de valor — Grupo 1 — ÍndicePartidas

## 1. Identificación de los actores

ÍndicePartidas está orientado a contratistas independientes y pequeñas empresas que requieren elaborar cotizaciones, registrar los costos asociados a la ejecución de sus trabajos y conocer sus resultados económicos.

Durante la investigación se identificaron diferentes actores que participan en los procesos de presupuestación, ejecución, supervisión y contratación de herramientas digitales.

| Actor | Perfil | Responsabilidad | Evidencia |
|---|---|---|---|
| Usuario principal | Contratista independiente o propietario de una pequeña empresa | Elaborar cotizaciones y consultar resultados económicos | [E-01][E-02] |
| Usuario operativo | Administrador de obra, supervisor o responsable de terreno | Registrar materiales, cantidades y costos de ejecución | [E-05][E-06] |
| Decisor | Propietario o responsable de administración | Evaluar la incorporación de herramientas digitales | [E-01][E-02][E-03][H] |
| Pagador | Propietario o responsable económico del negocio | Autorizar y financiar la suscripción | [H] |
| Cliente secundario | Contratista general | Consultar referencias económicas y localizar prestadores | [E-03] |
| Cliente institucional futuro | Tasadores, aseguradoras, inmobiliarias y mandantes | Consultar información agregada de costos | [H] |
| Recomendador | Proveedores y profesionales relacionados con el sector | Facilitar la incorporación de nuevos usuarios | [H] |

El segmento inicial seleccionado corresponde a contratistas independientes y pequeñas empresas de vidriería y ventanería.

La construcción, electricidad y climatización representan especialidades consideradas para la evaluación de la adaptabilidad del producto.

### Criterio de trazabilidad

- [E-NN]: Evidencia obtenida mediante entrevistas.
- [P-NN]: Evidencia obtenida mediante pruebas del prototipo.
- [H]: Hipótesis o interpretación del equipo.
- [C]: Resultado de un cálculo realizado sobre datos o supuestos identificados.
- [SIM-NN]: Simulación conceptual.

---

# 2. Perfil del cliente principal

## 2.1. Contratista independiente y propietario de pequeña empresa

El cliente principal corresponde a una persona que participa directamente en la elaboración de cotizaciones, adquisición de materiales, ejecución de trabajos y administración económica de su negocio.

En este perfil pueden concentrarse las responsabilidades de usuario, decisor y pagador.

Las entrevistas E-01 y E-02 permitieron identificar dificultades relacionadas con el tiempo utilizado para presupuestar, la actualización de precios y el desconocimiento de los resultados económicos reales.

## 2.2. Trabajos del cliente (Customer Jobs)

### Trabajos funcionales

| Código | Trabajo que necesita realizar | Evidencia |
|---|---|---|
| TC-01 | Elaborar cotizaciones adaptadas a las necesidades de cada cliente | [E-01][E-02] |
| TC-02 | Determinar materiales, cantidades y componentes necesarios | [E-01][E-02] |
| TC-03 | Consultar y actualizar precios de materiales | [E-01][E-06] |
| TC-04 | Calcular costos de materiales y mano de obra | [E-01][E-02][E-04] |
| TC-05 | Establecer un precio de venta que permita obtener utilidad | [E-01][E-02][E-04] |
| TC-06 | Modificar presupuestos cuando cambian las condiciones solicitadas | [E-01] |
| TC-07 | Registrar gastos asociados a cada trabajo | [E-01][E-02][E-06] |
| TC-08 | Comparar los costos presupuestados con los costos reales | [E-01][E-02][E-06] |
| TC-09 | Reutilizar información de trabajos anteriores | [E-03][E-04][E-05] |
| TC-10 | Preparar documentos comerciales comprensibles para sus clientes | [E-01][E-02][H] |

### Trabajos emocionales

| Código | Necesidad emocional | Evidencia |
|---|---|---|
| TE-01 | Sentir seguridad respecto del precio ofrecido al cliente | [E-01][E-02][H] |
| TE-02 | Reducir la incertidumbre sobre el resultado económico de un trabajo | [E-02][H] |
| TE-03 | Disminuir la preocupación por gastos imprevistos | [E-01][E-06][H] |
| TE-04 | Mantener el control sobre la información económica del negocio | [E-05][E-06][H] |

### Trabajos sociales

| Código | Necesidad social | Evidencia |
|---|---|---|
| TS-01 | Transmitir profesionalismo mediante propuestas comerciales claras | [H] |
| TS-02 | Mantener la confianza de sus clientes durante la negociación | [E-01][H] |
| TS-03 | Fortalecer la reputación de su negocio | [H] |
| TS-04 | Generar nuevas oportunidades de contratación | [E-01][E-02][H] |

## 2.3. Frustraciones (Pains)

| Código | Frustración | Consecuencia | Evidencia |
|---|---|---|---|
| FC-01 | Tiempo elevado destinado a elaborar cotizaciones | Menor disponibilidad para otras actividades | [E-01][E-02] |
| FC-02 | Desconocimiento del margen real de ganancia | Dificultad para evaluar el resultado del trabajo | [E-02] |
| FC-03 | Variación de precios de materiales | Diferencias entre costos estimados y efectivos | [E-01][E-06] |
| FC-04 | Gastos adicionales durante la ejecución | Disminución de la utilidad esperada | [E-01][E-05][E-06] |
| FC-05 | Información económica distribuida en diferentes registros | Dificultad para reconstruir los costos de un trabajo | [E-01][E-02][H] |
| FC-06 | Elevado costo de herramientas especializadas | Barrera para incorporar software de gestión | [E-02] |
| FC-07 | Tiempo requerido para registrar información adicional | Riesgo de abandonar el procedimiento | [E-01][E-02][H] |
| FC-08 | Dificultad para calcular productos personalizados | Repetición de cálculos y configuraciones | [E-01][E-02] |
| FC-09 | Riesgo de divulgar información comercial sensible | Reticencia a compartir información económica | [E-05] |
| FC-10 | Dificultad para interpretar referencias generales de precios | Estimaciones poco representativas de las condiciones propias | [E-06] |

## 2.4. Alegrías y beneficios esperados (Gains)

| Código | Beneficio esperado | Evidencia |
|---|---|---|
| AC-01 | Disponer de más tiempo para actividades productivas | [E-01][E-02][H] |
| AC-02 | Conocer cuánto costó realmente ejecutar un trabajo | [E-01][E-02][E-06] |
| AC-03 | Identificar oportunamente diferencias económicas | [E-05][E-06][H] |
| AC-04 | Elaborar presupuestos utilizando información histórica propia | [E-03][E-04][E-05] |
| AC-05 | Mantener precios y condiciones comerciales personalizadas | [E-06] |
| AC-06 | Reutilizar configuraciones de productos habituales | [E-01][E-02] |
| AC-07 | Disponer de una herramienta económicamente accesible | [E-02] |
| AC-08 | Mantener protegidos los costos internos del negocio | [E-01][E-05] |
| AC-09 | Registrar información con un esfuerzo administrativo reducido | [E-01][E-02][E-06] |
| AC-10 | Tomar decisiones de precio utilizando resultados de trabajos anteriores | [E-03][E-04][H] |

---

# 3. Perfil del usuario operativo

## 3.1. Administrador de obra y responsable de terreno

Este perfil corresponde a quienes supervisan actividades, reciben materiales, coordinan trabajadores y administran información relacionada con la ejecución de los proyectos.

Las entrevistas E-05 y E-06 permitieron identificar la importancia de considerar las condiciones reales de trabajo en terreno.

## 3.2. Trabajos del usuario operativo

| Código | Trabajo | Evidencia |
|---|---|---|
| TO-01 | Supervisar la ejecución de las actividades | [E-05][E-06] |
| TO-02 | Registrar cantidades de materiales utilizados | [E-05] |
| TO-03 | Informar gastos adicionales | [E-05][E-06] |
| TO-04 | Comunicar avances al responsable del proyecto | [E-06] |
| TO-05 | Identificar contingencias durante la ejecución | [E-05][E-06] |
| TO-06 | Mantener información actualizada sobre los recursos utilizados | [E-05][H] |

## 3.3. Frustraciones

| Código | Frustración | Evidencia |
|---|---|---|
| FO-01 | Disponibilidad limitada de tiempo para registrar información | [E-05][E-06] |
| FO-02 | Procedimientos administrativos extensos | [E-05][H] |
| FO-03 | Información distribuida entre fotografías, mensajes y reportes | [E-06] |
| FO-04 | Gastos provocados por tiempos muertos y restricciones de acceso | [E-06] |
| FO-05 | Dificultad para incorporar modificaciones durante la ejecución | [E-05][H] |
| FO-06 | Riesgo de registrar información incompleta | [H] |

## 3.4. Alegrías y beneficios esperados

| Código | Beneficio esperado | Evidencia |
|---|---|---|
| AO-01 | Registrar información rápidamente desde terreno | [E-05][E-06] |
| AO-02 | Disminuir la duplicación de registros administrativos | [H] |
| AO-03 | Identificar fácilmente el trabajo al que pertenece cada gasto | [E-05][H] |
| AO-04 | Comunicar contingencias de manera oportuna | [E-06][H] |
| AO-05 | Facilitar la supervisión económica de la ejecución | [E-05][E-06][H] |
| AO-06 | Contar con procedimientos de registro fáciles de aprender | [E-05][P-01][P-02][H] |

---

# 4. Perfil del cliente secundario

## 4.1. Contratista general

El cliente secundario corresponde a profesionales o empresas que necesitan evaluar presupuestos elaborados por terceros, contratar especialistas y consultar referencias económicas para sus proyectos.

Este perfil se encuentra principalmente respaldado por la entrevista E-03.

## 4.2. Trabajos del cliente secundario

| Código | Trabajo | Evidencia |
|---|---|---|
| TCS-01 | Comparar presupuestos de diferentes prestadores | [E-03] |
| TCS-02 | Consultar antecedentes históricos de precios | [E-03] |
| TCS-03 | Identificar especialistas disponibles por rubro | [E-03] |
| TCS-04 | Evaluar la razonabilidad de una oferta económica | [E-03] |
| TCS-05 | Coordinar diferentes especialidades dentro de un proyecto | [E-03] |

## 4.3. Frustraciones

| Código | Frustración | Evidencia |
|---|---|---|
| FCS-01 | Dependencia de múltiples consultas para verificar precios | [E-03] |
| FCS-02 | Incertidumbre sobre la veracidad de la información compartida | [E-03] |
| FCS-03 | Dificultad para encontrar prestadores confiables | [E-03] |
| FCS-04 | Falta de referencias económicas comparables | [E-03][H] |

## 4.4. Alegrías y beneficios esperados

| Código | Beneficio esperado | Evidencia |
|---|---|---|
| ACS-01 | Consultar referencias actualizadas de precios | [E-03] |
| ACS-02 | Conocer la cantidad de registros utilizados para calcular referencias | [E-03] |
| ACS-03 | Disponer de información segmentada por especialidad | [E-03] |
| ACS-04 | Encontrar prestadores especializados | [E-03] |
| ACS-05 | Reducir el tiempo necesario para verificar presupuestos | [E-03][H] |

La disposición efectiva a pagar por estos servicios continúa siendo una hipótesis comercial.

El cliente secundario se considera dentro de la evolución futura del producto.

---

# 5. Priorización de necesidades

La priorización se realizó considerando la recurrencia de los problemas identificados, su relevancia económica y su relación con el alcance del MVP.

La clasificación de prioridad corresponde a una decisión cualitativa del equipo [H].

| Necesidad | Evidencia | Prioridad | Etapa |
|---|---|---|---|
| Elaborar cotizaciones personalizadas | [E-01][E-02] | Alta | MVP |
| Registrar costos reales | [E-01][E-02][E-05][E-06] | Alta | MVP |
| Conocer desviaciones económicas | [E-01][E-02][E-05][E-06] | Alta | MVP |
| Disminuir el tiempo administrativo | [E-01][E-02] | Alta | MVP |
| Proteger información económica | [E-01][E-05] | Alta | MVP |
| Reutilizar componentes | [E-01][E-02] | Alta | MVP |
| Administrar listas avanzadas de proveedores | [E-06] | Media | Posterior |
| Consultar indicadores históricos avanzados | [E-03][E-04][E-05] | Media | Posterior |
| Consultar referencias agregadas de mercado | [E-03] | Media | Posterior |
| Encontrar prestadores especializados | [E-03] | Media | Posterior |
| Configurar rubros completamente diferentes | [SIM-01][H] | Exploratoria | Posterior |

La prioridad inicial se concentra en las necesidades que permiten entregar valor económico al usuario mediante el control de sus propios trabajos.

---

# 6. Mapa de valor (Value Map)

## 6.1. Productos y servicios

La propuesta de valor de ÍndicePartidas se organiza mediante tres funcionalidades principales que corresponden al alcance del producto mínimo viable.

| Código | Producto o servicio | Necesidad atendida |
|---|---|---|
| MVP-01 | Cotizador modular mediante partidas reutilizables | Preparar presupuestos personalizados y organizar los costos estimados |
| MVP-02 | Registro simplificado de costos reales | Mantener información actualizada sobre los gastos de ejecución |
| MVP-03 | Comparación económica entre costos presupuestados y ejecutados | Identificar desviaciones y conocer el resultado económico del trabajo |

Las funcionalidades complementarias se incorporan dentro de estos tres procesos para mantener un recorrido completo y coherente.

## 6.2. Cotizador modular

El usuario podrá elaborar presupuestos mediante partidas configurables de acuerdo con las características de cada trabajo.

La estructura permitirá incorporar:

- Materiales.
- Cantidades.
- Unidades de medida.
- Precios unitarios.
- Mano de obra.
- Transporte.
- Gastos adicionales.
- Utilidad definida por el contratista.

La necesidad de configurar productos mediante componentes fue identificada principalmente durante las conversaciones con E-01 y E-02.

### Ejemplo de aplicación en vidriería

| Componente | Configuración |
|---|---|
| Vidrio | Tipo y espesor |
| Dimensiones | Ancho y alto |
| Estructura | Aluminio o PVC |
| Perfil | Línea correspondiente |
| Manilla | Tipo o ausencia |
| Rodamientos | Cantidad |
| Accesorios | Según configuración |
| Mano de obra | Fabricación e instalación |
| Transporte | Costo de traslado |

La configuración permitirá calcular internamente el costo de la partida y determinar su precio de venta.

### Documento comercial

El documento comercial entregado al cliente incluirá la descripción del producto, cantidades, dimensiones, precio de venta y condiciones comerciales.

Los costos individuales, condiciones de compra, gastos internos y márgenes permanecerán disponibles únicamente para los usuarios autorizados de la empresa.

### Ejemplo conceptual

Ventana de aluminio línea 5000.

- Dimensiones: ancho y alto definidos por el usuario.
- Tipo de vidrio: seleccionado según requerimiento.
- Cantidad: definida por el cliente.
- Precio de venta: calculado según los componentes configurados.

El ejemplo representa una aplicación conceptual del cotizador modular [H].

## 6.3. Registro simplificado de costos reales

El usuario podrá asociar los gastos realizados durante la ejecución a una orden de trabajo y a sus respectivas partidas.

Se priorizará el ingreso de los siguientes datos:

- Orden de trabajo.
- Partida correspondiente.
- Categoría de costo.
- Monto.
- Cantidad, cuando corresponda.
- Tratamiento del monto neto o con IVA.

Los campos complementarios deberán mantenerse disponibles sin dificultar el ingreso de información habitual.

Esta decisión considera los hallazgos obtenidos durante las pruebas P-01 y P-02, donde los participantes priorizaron los montos y cantidades sobre campos adicionales.

## 6.4. Comparación económica

La plataforma permitirá consultar las diferencias entre los costos presupuestados y ejecutados.

El usuario podrá identificar:

- Costo presupuestado.
- Costo ejecutado acumulado.
- Diferencia monetaria.
- Desviación porcentual.
- Partidas con sobrecostos.
- Resultado económico parcial o definitivo.

El resultado definitivo requerirá que el usuario confirme la incorporación de todos los costos relevantes y el cierre del trabajo.

---

# 7. Aliviadores de frustraciones (Pain Relievers)

| Frustración identificada | Respuesta propuesta | Evidencia y estado |
|---|---|---|
| FC-01. Tiempo elevado de presupuestación | Reutilización de partidas y componentes previamente configurados | [E-01][E-02][P-01][P-02][H] |
| FC-02. Desconocimiento del margen real | Comparación de costos e ingresos asociados al trabajo | [E-02][H] |
| FC-03. Variación de precios | Actualización de precios propios y consulta de antecedentes históricos | [E-01][E-06][H] |
| FC-04. Gastos imprevistos | Incorporación de costos adicionales durante la ejecución | [E-01][E-05][E-06][H] |
| FC-05. Información dispersa | Centralización de cotizaciones, órdenes y registros económicos | [E-01][E-02][H] |
| FC-06. Costo de herramientas especializadas | Plan inicial de $9.990 mensuales más IVA | [E-02][H] |
| FC-07. Carga administrativa | Formulario simplificado de registro | [P-01][P-02][H] |
| FC-08. Productos personalizados | Configuración modular de componentes | [E-01][E-02][H] |
| FC-09. Riesgo de divulgación comercial | Separación entre información interna y documento comercial | [E-05][H] |
| FC-10. Precios generales poco representativos | Utilización de precios propios por empresa | [E-06][H] |
| FO-01. Tiempo limitado en terreno | Acceso directo al registro de costos | [E-05][E-06][P-01][P-02][H] |
| FO-03. Reportes distribuidos en diferentes medios | Asociación de cada registro con una orden de trabajo | [E-06][H] |
| FCS-02. Desconfianza en referencias económicas | Evaluación futura de mecanismos de validación del índice | [E-03][H] |

La evidencia permite identificar las frustraciones y orientar las funcionalidades propuestas.

La capacidad efectiva de cada funcionalidad para disminuir dichas frustraciones deberá comprobarse mediante la utilización del producto en condiciones reales.

---

# 8. Creadores de alegrías (Gain Creators)

| Beneficio esperado | Funcionalidad propuesta | Evidencia y estado |
|---|---|---|
| AC-01. Mayor disponibilidad de tiempo | Plantillas y partidas reutilizables | [E-01][E-02][P-01][P-02][H] |
| AC-02. Conocimiento de los costos reales | Registro acumulado por trabajo | [E-01][E-02][E-06][H] |
| AC-03. Identificación de desviaciones | Comparación monetaria y porcentual | [E-05][E-06][H] |
| AC-04. Aprovechamiento de trabajos anteriores | Historial privado de presupuestos y ejecución | [E-03][E-04][E-05][H] |
| AC-05. Condiciones comerciales personalizadas | Configuración de precios e insumos propios | [E-06][H] |
| AC-06. Reutilización de productos | Configurador modular | [E-01][E-02][H] |
| AC-07. Acceso económico | Suscripciones diferenciadas según necesidades | [E-02][H] |
| AC-08. Protección de información | Control de acceso y separación de documentos | [E-05][H] |
| AO-01. Registro rápido | Interfaz simplificada y adaptable a dispositivos móviles | [E-05][E-06][P-01][P-02][H] |
| AO-05. Seguimiento económico | Consulta del costo acumulado de las partidas | [E-05][E-06][H] |
| ACS-01. Acceso a referencias económicas | Índice agregado de costos reales | [E-03][H] |
| ACS-04. Localización de especialistas | Directorio voluntario de prestadores | [E-03][H] |

---

# 9. Encaje entre el perfil del cliente y el mapa de valor

El encaje entre las necesidades identificadas y las funcionalidades propuestas se establece mediante la siguiente matriz.

| Necesidad prioritaria | Evidencia del problema | Funcionalidad | Indicador de evaluación |
|---|---|---|---|
| Disminuir el tiempo de presupuestación | [E-01][E-02] | MVP-01 | Tiempo de elaboración de una cotización |
| Configurar trabajos personalizados | [E-01][E-02] | MVP-01 | Capacidad de configurar productos sin rehacer los cálculos |
| Registrar gastos de ejecución | [E-01][E-02][E-06] | MVP-02 | Tiempo y frecuencia de registro |
| Disminuir la carga administrativa | [E-05][E-06] | MVP-02 | Cantidad de campos y solicitudes de asistencia |
| Conocer las diferencias económicas | [E-01][E-02][E-05][E-06] | MVP-03 | Identificación correcta de sobrecostos |
| Aprovechar información histórica | [E-03][E-04][E-05] | MVP-03 | Reutilización de resultados en cotizaciones posteriores |

## 9.1. Encaje problema-solución

Las entrevistas realizadas permiten respaldar la existencia de dificultades relacionadas con la elaboración de cotizaciones y el control económico de los trabajos.

Las pruebas del prototipo aportan evidencia inicial sobre la posibilidad de completar determinadas actividades dentro de los tiempos establecidos.

El encaje problema-solución presenta un nivel de validación parcial favorable.

## 9.2. Encaje producto-mercado

El encaje producto-mercado requiere comprobar que los usuarios utilizan la plataforma de manera recurrente, obtienen beneficios suficientes y están dispuestos a pagar por mantener el servicio.

Durante la PEP 1 se efectuó una evaluación preliminar mediante entrevistas, pruebas de usabilidad, análisis competitivo y estimaciones económicas.

La comprobación comercial mediante suscripciones pagadas y renovaciones corresponde a una etapa posterior.

---

# 10. Valor económico de la propuesta

## 10.1. Valor económico del tiempo

La entrevista E-01 identificó un tiempo de elaboración de cotizaciones de entre 30 minutos y dos horas.

Para dimensionar el problema se utiliza el siguiente escenario de referencia.

| Variable | Valor | Fuente |
|---|---:|---|
| Cotizaciones mensuales | 10 | [H] |
| Tiempo de referencia por cotización | 1,25 horas | [E-01][H] |
| Valor económico de una hora | $10.000 | [H] |
| Tiempo mensual destinado a cotizar | 12,5 horas | [C] |
| Valor económico mensual del tiempo | $125.000 | [C] |

El cálculo detallado se encuentra documentado en `Pricing.md`.

## 10.2. Valor mínimo que debería entregar la solución

Considerando una valorización de $10.000 por hora, se estima el tiempo que debería recuperar el usuario para compensar el precio neto de cada suscripción.

| Plan | Precio mensual neto | Tiempo mensual equivalente |
|---|---:|---:|
| Independiente | $9.990 | 60 minutos |
| Pyme | $24.990 | 150 minutos |
| Empresa | $59.990 | 360 minutos |

Estos valores corresponden a cálculos realizados sobre supuestos económicos [C][H].

La propuesta también podría generar beneficios mediante la detección de omisiones, identificación de sobrecostos y reutilización de información histórica.

Estos beneficios adicionales todavía requieren una medición económica directa [H].

---

# 11. Evidencia obtenida mediante el prototipo

## 11.1. Participantes

| Participante | Perfil |
|---|---|
| P-01 / E-01 | Instalador independiente de vidriería |
| P-02 / E-02 | Instalador de vidriería y aluminio |
| P-03 / E-03 | Contratista general de construcción y electricidad |

## 11.2. Resultados observados

Los siguientes resultados corresponden a las mediciones documentadas de P-01, P-02 y P-03.

| Indicador | Resultado | Estado |
|---|---:|---|
| Tiempo promedio de registro de cuenta | 70,33 segundos | Cumplimiento parcial |
| Tiempo promedio de cotización | 4 minutos y 36,67 segundos | Meta alcanzada en la muestra |
| Tiempo promedio de registro de costos | 31,67 segundos | Promedio superior a 30 segundos |
| Registros dentro de 30 segundos | 44,44 % | Inferior a la meta del 80 % |
| Registros posteriores dentro de 30 segundos | 66,67 % | Resultado favorable |
| Reducción del tiempo después de la primera interacción | 42,05 % | Evidencia inicial favorable |

Fuente: [P-01][P-02][P-03][C].

La participación de P-03 incorpora el contexto de construcción y electricidad. Los tiempos de P-03 confirmados por el equipo están incorporados al análisis cuantitativo.

## 11.3. Cambios derivados de las pruebas

| Hallazgo | Modificación propuesta | Evidencia |
|---|---|---|
| Dificultad para localizar el registro de costos | Acceso directo desde la orden de trabajo | [P-01][P-02] |
| Confusión entre montos netos y con IVA | Identificación explícita de los valores monetarios | [P-01][P-02] |
| Omisión de campos complementarios | Simplificación del formulario | [P-01][P-02] |
| Dificultades de navegación | Incorporación de acciones de continuidad | [P-01][P-02] |
| Dudas durante la selección inicial del rubro | Incorporación de ejemplos de configuración | [P-01] |

La efectividad de las modificaciones deberá comprobarse mediante una nueva prueba de usabilidad.

---

# 12. Confiabilidad, privacidad e índice agregado

La generación de un índice agregado constituye una oportunidad de desarrollo posterior al MVP.

E-03 manifestó interés en consultar información de mercado y destacó la necesidad de asegurar la confiabilidad de los datos.

E-05 identificó restricciones relacionadas con la confidencialidad comercial.

E-06 señaló que la utilidad de los precios generales puede disminuir cuando existen convenios particulares y productos especializados.

A partir de estos hallazgos se propone considerar los siguientes mecanismos [H]:

- Separación entre información privada y datos agregados.
- Autorización voluntaria para utilizar registros.
- Exclusión de información identificatoria.
- Segmentación por especialidad.
- Segmentación geográfica cuando exista información suficiente.
- Identificación de la cantidad de registros utilizados.
- Presentación de medianas y rangos de precios.
- Detección de valores anómalos.
- Evaluación de la antigüedad de los datos.
- Restricción de resultados cuando la muestra sea insuficiente.

La participación en el índice agregado será independiente de la utilización de las funcionalidades principales de control económico.

La plataforma deberá entregar valor al contratista incluso cuando este decida mantener su información completamente privada.

---

# 13. Directorio voluntario y adaptabilidad

## 13.1. Directorio de prestadores

E-03 manifestó interés en disponer de un mecanismo para identificar especialistas y prestadores adecuados para diferentes trabajos.

E-01 y E-02 expresaron interés en mantener visibilidad profesional sin revelar públicamente sus precios individuales.

Se propone evaluar un directorio voluntario que permita incorporar:

- Especialidad.
- Servicios ofrecidos.
- Zona de cobertura.
- Información profesional de contacto.
- Experiencia declarada.
- Certificaciones verificables cuando corresponda.

La publicación de información profesional requerirá una autorización independiente de la participación en el índice agregado.

Esta funcionalidad permanece fuera del MVP.

## 13.2. Adaptabilidad a otros rubros

La plataforma considera inicialmente las especialidades de:

- Vidriería y ventanería.
- Construcción.
- Electricidad.

La climatización representa una oportunidad adicional de evaluación respaldada por E-06.

Se contempla posteriormente una opción «Otro» que permita configurar categorías, componentes, unidades de medida y estructuras de cálculo personalizadas [H].

### Caso de simulación conceptual: florería

El escenario SIM-01 permite explorar la posibilidad de reutilizar la estructura modular de cotizaciones en un rubro diferente.

| Elemento | Vidriería | Florería |
|---|---|---|
| Producto | Ventana | Arreglo floral |
| Material principal | Vidrio | Flores |
| Componentes | Perfiles, manillas y accesorios | Follajes, bases y decoración |
| Variables | Dimensiones y cantidades | Cantidad, variedad y tamaño |
| Mano de obra | Fabricación e instalación | Preparación y armado |
| Costos adicionales | Transporte e instalación | Despacho y merma |

El escenario de florería corresponde exclusivamente a una simulación conceptual [SIM-01].

Su incorporación permite analizar la flexibilidad del diseño y no constituye evidencia de validación con usuarios de dicho sector.

---

# 14. Diferenciación frente a las alternativas existentes

El análisis competitivo identificó soluciones disponibles en Chile que incorporan elaboración de presupuestos y control de ejecución, entre ellas RukaOS, KRANIO y Opencode.

La diferenciación propuesta de ÍndicePartidas se concentra en los siguientes aspectos:

| Atributo | Propuesta de ÍndicePartidas | Estado |
|---|---|---|
| Segmento inicial | Instaladores independientes y pequeñas empresas de especialidades | Respaldado por entrevistas |
| Configuración | Productos personalizados mediante componentes reutilizables | Necesidad identificada |
| Registro de ejecución | Procedimiento simplificado desde terreno | Evidencia inicial de usabilidad |
| Control económico | Comparación privada entre presupuesto y ejecución | Funcionalidad propuesta |
| Precio de entrada | $9.990 mensuales más IVA | Hipótesis comercial fundamentada |
| Capacidad de utilización | Hasta 30 cotizaciones en Independiente y 80 en Pyme | Hipótesis comercial |
| Privacidad | Separación de información interna y comercial | Necesidad identificada |
| Índice agregado | Información autorizada y anonimizada | Desarrollo posterior |
| Directorio voluntario | Localización de especialistas | Desarrollo posterior |

La existencia de plataformas que realizan actividades similares obliga a comprobar que la solución propuesta representa una mejora relevante para el segmento seleccionado.

La ventaja competitiva deberá evaluarse mediante comparaciones de tiempo, esfuerzo de configuración, facilidad de uso, precio y continuidad de utilización.

---

# 15. Frase de posicionamiento

## 15.1. Propuesta de valor principal

**Para contratistas independientes y pequeñas empresas de vidriería que elaboran presupuestos personalizados y necesitan conocer cuánto les cuesta realmente ejecutar sus trabajos, ÍndicePartidas es una plataforma que permite reutilizar componentes, registrar gastos desde terreno y comparar los costos presupuestados con los ejecutados, manteniendo la información económica de cada negocio bajo su control.**

## 15.2. Posicionamiento frente a las alternativas actuales

**A diferencia de los procedimientos basados en cuadernos, planillas aisladas y presupuestos anteriores, ÍndicePartidas propone mantener vinculados la cotización, los gastos de ejecución y el resultado económico de cada trabajo dentro de un mismo recorrido.**

## 15.3. Frase comercial

> Cotiza con tus propios precios, registra lo que gastas y descubre cuánto te dejó cada trabajo.

## 15.4. Promesa de valor comprobable

Se propone comprobar si un contratista puede elaborar una cotización utilizando partidas previamente configuradas en diez minutos o menos y registrar al menos el 80 % de sus costos habituales en un tiempo máximo de 30 segundos por registro [H].

La primera parte de esta promesa presenta evidencia inicial favorable en P-01, P-02 y P-03.

La segunda parte todavía requiere mejoras y nuevas pruebas, debido a que el cumplimiento general observado fue del 44,44 %.

---

# 16. Estado de validación y conclusión

## 16.1. Aspectos respaldados durante la PEP 1

- Existencia de procedimientos manuales de presupuestación [E-01][E-02].
- Dificultades para conocer los resultados económicos reales [E-01][E-02][E-06].
- Necesidad de mantener información histórica de costos [E-03][E-04][E-05].
- Importancia de la confidencialidad comercial [E-05].
- Necesidad de adaptar los precios a las condiciones particulares de cada empresa [E-06].
- Preferencia por productos configurables mediante componentes [E-01][E-02].
- Existencia de fricciones durante la primera utilización del prototipo [P-01][P-02].
- Capacidad inicial de elaborar cotizaciones dentro del tiempo objetivo [P-01][P-02].

## 16.2. Aspectos desarrollados mediante análisis y estimaciones

- Identificación de los actores principales y secundarios.
- Elaboración del perfil del cliente.
- Construcción del mapa de valor.
- Identificación del encaje entre necesidades y funcionalidades.
- Definición de la frase de posicionamiento.
- Estimación del valor económico del problema.
- Definición de precios y planes comerciales.
- Evaluación económica inicial mediante Unit Economics.
- Identificación de alternativas competitivas nacionales.

## 16.3. Hipótesis para la siguiente fase

- Ahorro efectivo de tiempo frente al procedimiento tradicional.
- Registro recurrente de costos durante trabajos reales.
- Disminución de errores de presupuestación.
- Identificación efectiva de desviaciones económicas.
- Conversión de usuarios gratuitos en clientes pagados.
- Permanencia de los clientes después de la contratación.
- Adaptabilidad completa a diferentes especialidades.
- Generación de un índice agregado confiable.
- Existencia de compradores institucionales interesados en información agregada.

## 16.4. Conclusión

El análisis de la propuesta de valor permitió identificar que una de las principales necesidades de los contratistas entrevistados consiste en conocer el resultado económico de sus trabajos y disponer de información que les permita mejorar sus decisiones futuras.

Las entrevistas permitieron reorientar la propuesta inicial hacia el control privado de costos, manteniendo el índice agregado y el directorio de prestadores como oportunidades posteriores.

Las pruebas de usabilidad aportaron evidencia inicial favorable respecto de la elaboración de cotizaciones y la familiarización de los usuarios con el registro de gastos.

A partir de estos antecedentes, el equipo decidió priorizar el desarrollo de un producto mínimo viable compuesto por cotización modular, registro simplificado de costos reales y comparación económica.

La siguiente fase permitirá comprobar si estas funcionalidades generan beneficios suficientes para justificar la utilización recurrente y la contratación del servicio.

---
