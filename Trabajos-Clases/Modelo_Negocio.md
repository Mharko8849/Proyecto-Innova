# Modelo de negocio — Grupo 1 — ÍndicePartidas

## Criterio de trazabilidad

- [E-NN]: Evidencia obtenida mediante entrevistas.
- [P-NN]: Evidencia obtenida mediante pruebas del prototipo.
- [H]: Hipótesis o supuesto pendiente de validación.
- [F-NN]: Fuente externa documentada en unit-economics.md.

---

# 1. Tarjeta de aprendizaje

## 1.1. Creíamos que

Los contratistas independientes y las pequeñas empresas de servicios técnicos estarían dispuestos a registrar sus costos reales de manera recurrente si contaban con una herramienta sencilla, rápida y adaptable a sus actividades habituales.

Asimismo, considerábamos que la posibilidad de comparar los costos presupuestados con los costos ejecutados permitiría identificar desviaciones económicas y mejorar la precisión de futuras cotizaciones.

Inicialmente, también se planteó que la generación de un índice agregado de precios reales constituiría una propuesta de valor transversal para diferentes especialidades [H].

## 1.2. Para verificarlo hicimos

Se realizaron seis entrevistas de identificación y validación del problema con personas pertenecientes a diferentes especialidades.

| Código | Perfil | Especialidad |
|---|---|---|
| E-01 | Instalador independiente | Vidriería y ventanería |
| E-02 | Instalador con apoyo de un ayudante | Vidriería y aluminio |
| E-03 | Contratista general | Construcción y electricidad |
| E-04 | Profesional de ingeniería y finanzas | Ingeniería y servicios mineros |
| E-05 | Constructor civil | Construcción y terminaciones |
| E-06 | Contratista de instalaciones y mantenciones | Climatización y ventilación |

Posteriormente, se desarrolló un prototipo en Figma y se realizaron pruebas de usabilidad con tres participantes previamente entrevistados.

| Participante | Entrevista | Especialidad |
|---|---|---|
| P-01 | E-01 | Vidriería y ventanería |
| P-02 | E-02 | Vidriería y aluminio |
| P-03 | E-03 | Construcción y electricidad |

La prueba contempló el recorrido principal de la solución, desde la creación de una cuenta y elaboración de una cotización hasta el registro de costos reales y la comparación económica.

Adicionalmente, se exploraron preferencias relacionadas con los precios, modalidades de suscripción, períodos de prueba, privacidad de la información y configuración de productos mediante componentes.

## 1.3. El criterio era

El experimento original estableció los siguientes criterios:

- Contar con cinco participantes.
- Conseguir que al menos tres participantes realizaran tres registros de costos reales.
- Lograr que al menos el 80 % de los registros se completara en 30 segundos o menos, sin asistencia.
- Evaluar la continuidad del registro durante varios días.

La prueba de usabilidad incorporó los siguientes criterios adicionales:

- Registro de cuenta en un minuto o menos.
- Elaboración de cotizaciones en diez minutos o menos.
- Comprensión de la comparación entre costos presupuestados y ejecutados.

## 1.4. Observamos

Las entrevistas permitieron identificar dificultades relacionadas con la elaboración de presupuestos, actualización de precios, registro de gastos y desconocimiento del resultado económico de los trabajos.

Los principales hallazgos fueron:

- E-01 manifestó que una cotización puede requerir entre 30 minutos y dos horas, además de presentar desviaciones de costos de entre un 20 % y un 30 % en trabajos complejos.
- E-02 indicó que dedica entre dos y tres horas por noche a preparar cotizaciones y que desconoce su margen real de ganancia.
- E-03 manifestó interés en disponer de información económica confiable y un directorio de prestadores especializados.
- E-04 destacó la importancia de mantener información histórica y evitar presupuestos inferiores al costo real.
- E-05 identificó desviaciones de entre un 2 % y un 10 % en determinados proyectos y manifestó preocupación por la confidencialidad comercial.
- E-06 informó desviaciones de hasta un 15 % en proyectos medianos o grandes y destacó la importancia de considerar tiempos muertos y condiciones comerciales particulares.

Los resultados cuantitativos documentados de las pruebas P-01, P-02 y P-03 fueron los siguientes:

| Indicador | Resultado |
|---|---:|
| Tiempo promedio de registro de cuenta | 70,33 segundos |
| Tiempo promedio de elaboración de cotización | 4 minutos y 36,67 segundos |
| Tiempo promedio de registro de costos | 31,67 segundos |
| Cumplimiento del tiempo de cotización | 100 % |
| Cumplimiento del tiempo de registro de costos | 44,44 % |
| Cumplimiento posterior al primer registro | 66,67 % |
| Reducción del tiempo promedio después de la primera interacción | 42,05 % |

La participación de P-03 permitió incorporar al proceso de evaluación el perfil de construcción y electricidad. Los tiempos de P-03 confirmados por el equipo están incorporados al análisis cuantitativo.

El seguimiento prolongado inicialmente planteado quedó inconcluso debido a la disponibilidad de los participantes.

Los resultados detallados se encuentran en `experimento.md` y `../prototipo/pruebas-solucion.md`.

## 1.5. De eso aprendimos que

La facilidad de uso representa una condición fundamental para la adopción de una herramienta de control económico.

La posibilidad de reutilizar partidas y componentes presenta un potencial relevante para disminuir el tiempo destinado a la elaboración de cotizaciones [E-01][E-02][P-01][P-02].

Asimismo, las pruebas permitieron identificar que los usuarios priorizan el ingreso de montos económicos y cantidades, mientras que los campos complementarios pueden representar una barrera durante el registro.

Las entrevistas también evidenciaron que el valor de un índice agregado de precios depende de las características particulares de cada especialidad.

Mientras E-03 manifestó interés en consultar referencias de mercado, E-05 expresó preocupación por la confidencialidad de la información y E-06 cuestionó la utilidad de precios generales para equipos sujetos a convenios comerciales específicos.

Estos hallazgos permitieron priorizar el control privado de costos como propuesta de valor inicial.

## 1.6. Lo que todavía no sabemos

- Si los usuarios registrarán costos reales durante períodos prolongados.
- Si utilizarán la plataforma sin asistencia del equipo.
- Si contratarán una suscripción después del período gratuito.
- Cuál será el costo efectivo de adquirir un cliente.
- Cuál será la tasa mensual de cancelación.
- Cuánto costará atender y mantener una cuenta activa.
- Si el índice agregado tendrá suficiente información para generar referencias confiables.
- Si existe una disposición efectiva a pagar por consultar el índice.

---

# 2. Decisión

**Perseverar con ajustes en la propuesta de valor, la experiencia de usuario y el modelo comercial.**

El proyecto continuará priorizando tres funcionalidades principales:

1. Elaboración de cotizaciones mediante partidas y componentes reutilizables.
2. Registro simplificado de costos reales durante la ejecución.
3. Comparación entre los costos presupuestados y ejecutados.

La generación del índice agregado y la incorporación de un directorio de prestadores se mantendrán como oportunidades de desarrollo posterior.

Desde el punto de vista comercial, se priorizará la evaluación del segmento Pyme debido a su mayor contribución económica potencial por cuenta, manteniendo el plan Independiente como una alternativa de entrada mediante autoservicio [H].

La sostenibilidad económica deberá comprobarse mediante conversiones reales, mediciones de adquisición y seguimiento de la retención.

---

# 3. Business Model Canvas

| Bloque | Propuesta y evidencia |
|---|---|
| Segmentos de clientes | Contratistas independientes y pequeñas empresas de servicios técnicos que elaboran cotizaciones y ejecutan trabajos personalizados. El segmento inicial corresponde a vidriería y ventanería [E-01][E-02]. Construcción, electricidad y climatización representan segmentos de expansión [E-03][E-05][E-06][H]. |
| Propuesta de valor | Elaborar cotizaciones mediante componentes reutilizables, registrar costos reales en terreno y comparar lo presupuestado con lo ejecutado, manteniendo la privacidad de la información económica [E-01][E-02][E-05][E-06][P-01][P-02][H]. |
| Canales | Contacto directo, recomendaciones entre contratistas, sitio web, demostraciones comerciales y referidos mediante proveedores de materiales [H]. |
| Relaciones con clientes | Autoservicio, período de prueba gratuito de 30 días, configuración inicial asistida, tutoriales y soporte técnico [E-01][E-02][H]. |
| Fuentes de ingresos | Suscripciones SaaS de $9.990, $24.990 y $59.990 mensuales más IVA, según el plan contratado [H]. Posible comercialización futura de información agregada [E-03][H]. |
| Recursos clave | Plataforma web adaptable a dispositivos móviles, catálogo de partidas, análisis de precios unitarios, base de datos de costos históricos, infraestructura tecnológica y capital humano [H]. |
| Actividades clave | Desarrollo y mantenimiento de la plataforma, gestión de partidas, procesamiento de costos, soporte técnico, adquisición de clientes, protección de información y evaluación de la experiencia de usuario [H]. |
| Socios clave | Proveedores de infraestructura tecnológica, plataformas de procesamiento de pagos, distribuidores de materiales y asociaciones de contratistas [H]. Flow y HostingCenter se consideran referencias comerciales para la estimación de costos [F-01][F-03]. |
| Estructura de costos | Infraestructura tecnológica, comisiones por procesamiento de pagos, soporte técnico, adquisición de clientes, desarrollo, mantenimiento y administración. El escenario económico considera un costo directo promedio de $3.696 mensuales por cuenta y un CAC estimado de $75.000 [H]. |

Los nueve bloques del modelo se encuentran sujetos a revisión conforme se obtenga evidencia comercial y operativa.

---

# 4. Segmentos de clientes

## 4.1. Cliente inicial

Contratistas independientes y pequeñas empresas de vidriería y ventanería que elaboran presupuestos personalizados y ejecutan directamente los trabajos.

### Características

- Utilizan cuadernos, procedimientos manuales o planillas de cálculo [E-01][E-02].
- Preparan cotizaciones que requieren diferentes materiales y componentes [E-01][E-02].
- Presentan dificultades para determinar el costo real de ejecución [E-01][E-02].
- Necesitan herramientas sencillas que reduzcan la carga administrativa [E-01][E-02].
- Valoran la posibilidad de configurar productos reutilizables [E-01][E-02].

## 4.2. Segmentos de expansión

- Contratistas de construcción [E-03][E-05].
- Empresas de instalaciones eléctricas [E-03].
- Empresas de climatización y ventilación [E-06].
- Empresas de remodelación y terminaciones [E-05].
- Otros prestadores de servicios personalizados [H].

## 4.3. Identificación de actores

| Actor | Función | Evidencia |
|---|---|---|
| Usuario principal | Elabora cotizaciones y consulta resultados económicos | [E-01][E-02] |
| Usuario operativo | Registra información de ejecución en terreno | [E-05][E-06] |
| Decisor | Evalúa la incorporación de herramientas digitales | [E-01][E-02][E-03] |
| Pagador | Propietario o responsable económico del negocio | [H] |
| Cliente secundario | Consulta referencias agregadas de precios | [E-03][H] |
| Recomendador | Proveedores, profesionales técnicos y asociaciones del rubro | [H] |

## 4.4. Cliente futuro

Se considera la posibilidad de ofrecer información agregada y anonimizada a:

- Contratistas generales.
- Tasadores.
- Aseguradoras.
- Inmobiliarias.
- Mandantes.
- Profesionales encargados de revisar presupuestos.

El interés identificado en E-03 representa una señal inicial para esta línea de negocio.

La existencia de demanda institucional y su disposición a pagar continúan pendientes de validación [H].

---

# 5. Propuesta de valor

ÍndicePartidas busca facilitar el control económico de los trabajos realizados por contratistas independientes y pequeñas empresas mediante la integración de cotizaciones, registros de ejecución y comparación de costos.

## 5.1. Beneficios esperados

| Necesidad | Respuesta propuesta | Evidencia |
|---|---|---|
| Reducir el tiempo destinado a cotizar | Reutilización de partidas y componentes | [E-01][E-02][P-01][P-02][H] |
| Evitar omisiones en los presupuestos | Estructura organizada de materiales, mano de obra y gastos | [E-04][H] |
| Conocer los costos reales | Registro de gastos asociados a cada orden de trabajo | [E-01][E-02][E-06][H] |
| Detectar desviaciones económicas | Comparación automática entre presupuesto y ejecución | [E-01][E-05][E-06][H] |
| Proteger información comercial | Separación entre costos internos y documento comercial | [E-05][H] |
| Adaptarse a diferentes especialidades | Configuración de partidas y listas de precios propias | [E-01][E-02][E-06][H] |

## 5.2. Frase de posicionamiento

Para contratistas independientes y pequeñas empresas que necesitan conocer cuánto les cuesta realmente ejecutar un trabajo, ÍndicePartidas ofrece una plataforma que permite cotizar mediante partidas reutilizables, registrar gastos desde terreno y comparar los resultados económicos de cada trabajo sin exponer los costos internos al cliente.

La facilidad de configuración, la rapidez de registro y el acceso económico constituyen atributos diferenciadores que deberán comprobarse frente a las alternativas existentes [H].

---

# 6. Fuentes de ingresos

## 6.1. Modelo de suscripción SaaS

La principal fuente de ingresos propuesta corresponde al cobro de una suscripción por cuenta empresarial.

La métrica comercial considera el volumen de cotizaciones gestionadas mensualmente y la cantidad de usuarios asociados a cada cuenta.

| Característica              | Independiente |     Pyme |                     Empresa |
| --------------------------- | ------------: | -------: | --------------------------: |
| Precio mensual neto         |        $9.990 |  $24.990 |                     $59.990 |
| Usuarios                    |             1 |  Hasta 5 |                    Hasta 15 |
| Cotizaciones mensuales      |      Hasta 30 | Hasta 80 | Sin límite inicial definido |
| Cotizador modular           |            Sí |       Sí |                          Sí |
| Registro de ejecución       |            Sí |       Sí |                          Sí |
| Comparación de costos       |            Sí |       Sí |                          Sí |
| Historial                   |        Básico | Completo |                    Completo |
| Roles y permisos            |        Básico |       Sí |                    Avanzado |
| Panel de indicadores        |        Básico |       Sí |                    Avanzado |
| Configuración personalizada |   Por validar |       Sí |                          Sí |

Todos los precios se expresan en pesos chilenos antes de IVA.

Los precios, límites y diferencias funcionales corresponden a hipótesis comerciales documentadas en `Pricing.md` [H].

## 6.2. Modalidades de contratación

Se propone ofrecer:

- Suscripción mensual.
- Suscripción semestral.
- Suscripción anual.
- Descuentos por contratación anticipada.
- Período de prueba gratuita de 30 días.

E-01 y E-02 manifestaron preferencias favorables hacia estas modalidades durante las conversaciones complementarias.

La aceptación declarada todavía requiere comprobarse mediante compromisos comerciales y pagos efectivos.

## 6.3. Segunda línea de ingresos

Se plantea la posibilidad de comercializar una suscripción profesional para consultar información agregada del ÍndicePartidas [E-03][H].

Esta información podría incluir:

- Precios referenciales por especialidad.
- Rangos de costos reales.
- Rendimientos de ejecución.
- Cantidad de registros utilizados.
- Segmentación geográfica.
- Evolución histórica de precios.

Esta segunda línea dependerá de la disponibilidad, representatividad, calidad y autorización de uso de los datos.

No se consideran ingresos provenientes de esta línea dentro del escenario económico inicial.

---

# 7. Canales y relaciones con clientes

## 7.1. Canales de adquisición

| Canal | Estrategia propuesta | Estado |
|---|---|---|
| Venta directa | Contactar contratistas y realizar demostraciones | [H] |
| Referidos | Incorporar usuarios mediante recomendaciones | [H] |
| Proveedores | Evaluar alianzas con distribuidores de materiales | [H] |
| Sitio web | Facilitar el registro autónomo y acceso al período gratuito | [H] |
| Asociaciones gremiales | Realizar demostraciones dirigidas a pequeñas empresas | [H] |

## 7.2. Relación con el cliente

Se propone una relación basada en el autoservicio asistido.

### Plan Independiente

- Registro autónomo.
- Tutoriales de configuración.
- Plantillas preconfiguradas.
- Soporte remoto.
- Centro de ayuda.

### Plan Pyme

- Demostración inicial.
- Configuración asistida.
- Apoyo en la incorporación de partidas.
- Capacitación básica.
- Seguimiento durante el período gratuito.

Esta diferenciación busca reducir el costo de adquisición del plan Independiente y reservar la atención personalizada para las cuentas con mayor contribución económica potencial [H].

---

# 8. Recursos clave

## 8.1. Recursos tecnológicos

- Aplicación web adaptable a dispositivos móviles.
- Catálogo de partidas y componentes.
- Motor de cálculo de costos.
- Base de datos relacional.
- Infraestructura de alojamiento.
- Sistema de autenticación y permisos.
- Registro histórico de cotizaciones y costos ejecutados.
- Mecanismos de respaldo y recuperación de información.

## 8.2. Recursos humanos

- Desarrollo de software.
- Diseño de experiencia de usuario.
- Administración de infraestructura.
- Soporte técnico.
- Gestión comercial.
- Conocimiento de procesos de presupuestación y ejecución.

## 8.3. Recursos de información

- Historial privado de cotizaciones.
- Costos reales registrados por cada empresa.
- Catálogos configurables.
- Precios de materiales proporcionados por los usuarios.
- Información de rendimientos.
- Datos agregados autorizados para futuras etapas.

La disponibilidad de información histórica propia constituye una oportunidad de generación de valor para el cliente [H].

---

# 9. Actividades clave y estructura de costos

## 9.1. Actividades clave

- Desarrollar y mantener la plataforma.
- Facilitar la configuración de partidas.
- Mantener un proceso de registro sencillo.
- Procesar y comparar información económica.
- Proteger los datos comerciales.
- Incorporar nuevos clientes.
- Proporcionar soporte técnico.
- Medir la utilización y retención de las cuentas.
- Evaluar la calidad de los datos históricos.

## 9.2. Socios y proveedores potenciales

| Proveedor o aliado | Función | Estado |
|---|---|---|
| HostingCenter Chile | Infraestructura de alojamiento | Referencia comercial [F-03] |
| Flow Chile | Procesamiento de pagos | Referencia comercial [F-01] |
| Distribuidores de materiales | Canal potencial de adquisición | [H] |
| Asociaciones de contratistas | Difusión y acceso al segmento | [H] |
| Especialistas técnicos | Evaluación de partidas y necesidades sectoriales | [H] |

Los proveedores mencionados corresponden a alternativas evaluadas para el modelo económico. No existen acuerdos comerciales confirmados.

## 9.3. Estructura de costos

| Concepto | Clasificación | Estimación o tratamiento |
|---|---|---|
| Servidor VPS | Fijo dentro de la capacidad contratada | $79.900 mensuales + IVA [F-03] |
| Procesamiento de pagos | Variable | 2,89 % + IVA sobre el monto procesado [F-01] |
| Soporte técnico | Variable | $1.600 mensuales por cuenta promedio [H] |
| Adquisición de clientes | Comercial | $75.000 por cuenta adquirida [H] |
| Desarrollo de software | Fijo o por proyecto | Pendiente de cuantificación |
| Administración | Fijo | Pendiente de cuantificación |
| Mantenimiento y respaldos | Operacional | Pendiente de cuantificación |

## 9.4. Unit Economics

Se considera una unidad económica como una cuenta empresarial que contrata una suscripción.

El escenario base contempla una cartera hipotética de 50 cuentas activas, distribuidas en un 70 % de cuentas Independiente y un 30 % de cuentas Pyme.

| Indicador | Escenario base |
|---|---:|
| Cuentas activas | 50 |
| Ingreso mensual recurrente (MRR) | $724.500 |
| Ingreso promedio mensual por cuenta (ARPA) | $14.490 |
| Costo directo mensual por cuenta | $3.696 |
| Contribución mensual por cuenta | $10.794 |
| Margen bruto | 74,49 % |
| Costo de adquisición (CAC) | $75.000 |
| Tasa mensual de cancelación (Churn) | 10 % |
| Vida promedio estimada | 10 meses |
| Valor de vida del cliente (LTV) | $107.937 |
| Relación LTV/CAC | 1,44 |
| Período de recuperación | 6,95 meses |

Los valores corresponden a estimaciones y cálculos realizados sobre supuestos explícitos [H].

## 9.5. Sensibilidad del modelo comercial

| Escenario | Conversiones de cinco prospectos | CAC | LTV/CAC | Recuperación |
|---|---:|---:|---:|---:|
| Pesimista | 1 | $150.000 | 0,72 | 13,90 meses |
| Base | 2 | $75.000 | 1,44 | 6,95 meses |
| Optimista | 4 | $37.500 | 2,88 | 3,47 meses |

El análisis muestra que la sostenibilidad económica depende considerablemente del costo de adquisición, la conversión a pago y la permanencia de los clientes.

En el escenario base, la contribución económica de una cuenta supera su costo de adquisición, aunque permanece por debajo de la referencia LTV/CAC de 3 estudiada en la clase 14.

La rentabilidad global del negocio sigue pendiente de validación debido a la necesidad de incorporar los costos completos de desarrollo, mantenimiento y administración.

El desarrollo de las fórmulas, fuentes nacionales, supuestos, niveles de confianza y puntos de ruptura se encuentra disponible en [Unit Economics](unit-economics.md).

---

# 10. Directorio de prestadores

E-03 manifestó interés en encontrar prestadores especializados y disponer de información que permita evaluar su confiabilidad.

Adicionalmente, E-01 y E-02 expresaron interés en disponer de visibilidad profesional sin revelar públicamente sus costos individuales.

Se propone evaluar posteriormente un directorio voluntario que permita publicar:

- Especialidad.
- Zona de cobertura.
- Experiencia declarada.
- Servicios ofrecidos.
- Información profesional de contacto.
- Disponibilidad.
- Certificaciones verificables, cuando corresponda.

La participación en el directorio será voluntaria e independiente de la autorización para contribuir al índice agregado.

Esta funcionalidad queda fuera del MVP inicial.

---

# 11. ¿Cuenta una sola historia?

El modelo comienza entregando valor directo a contratistas independientes y pequeñas empresas que necesitan mejorar sus procesos de presupuestación y control económico.

El cliente utiliza la plataforma para preparar una cotización, registrar los costos asociados a su ejecución y consultar las desviaciones producidas durante el trabajo.

La utilización recurrente permitiría construir un historial privado que facilite la elaboración de futuros presupuestos.

La suscripción constituye la principal fuente de ingresos y permite financiar la operación de la plataforma [H].

En una etapa posterior, la información agregada y autorizada podría utilizarse para generar referencias de mercado y desarrollar una segunda línea de ingresos [H].

La coherencia del modelo depende de que el cliente obtenga suficiente valor mediante el control de sus propios costos, incluso cuando todavía no exista un índice agregado representativo.

---

# 12. Tres hipótesis pendientes

| Hipótesis | Método de validación | Indicador |
|---|---|---|
| Los usuarios registrarán sus costos de manera recurrente | Piloto durante siete días con trabajos activos | Al menos el 60 % realiza tres registros [H] |
| Los usuarios contratarán una suscripción después del período gratuito | Piloto comercial de 30 días con precio informado desde el inicio | Compromisos verificables, conversiones a pago y renovaciones |
| Los canales permitirán captar clientes de manera sostenible | Comparación entre venta directa, autoservicio y referidos | CAC, LTV/CAC y período de recuperación |

Adicionalmente, permanecen pendientes las siguientes hipótesis:

- El motor configurable permitirá adaptarse a diferentes especialidades.
- La reutilización de componentes reducirá el tiempo efectivo de presupuestación.
- Los mecanismos de validación permitirán construir un índice confiable.
- Los usuarios autorizarán la incorporación de información anonimizada.
- Existirá demanda suficiente para comercializar información agregada.

---

# 13. Lo que cambió respecto del desafío inicial

| Supuesto inicial | Evidencia encontrada | Decisión |
|---|---|---|
| Un índice de precios generales sería útil para todas las especialidades | E-05 y E-06 identificaron limitaciones de confidencialidad y representatividad | Priorizar el historial privado de cada empresa |
| El cotizador sería suficiente para generar valor | E-01 y E-02 presentan dificultades para conocer sus costos reales | Incorporar el registro de ejecución y la comparación económica |
| Las partidas predeterminadas serían suficientes | E-01 y E-02 identificaron la necesidad de configurar productos | Incorporar componentes reutilizables |
| Los usuarios podrían registrar costos rápidamente desde la primera interacción | P-01, P-02 y P-03 superaron los 30 segundos en el primer intento | Simplificar la configuración y el formulario |
| El mismo proceso comercial serviría para todos los planes | El análisis económico muestra diferencias de contribución entre Independiente y Pyme [H] | Evaluar autoservicio para independientes y atención asistida para pymes |
| El índice sería la principal oportunidad comercial | E-03 valoró el índice, mientras E-05 y E-06 plantearon restricciones | Mantener el índice como una segunda línea de negocio |

---

# 14. Conclusión

ÍndicePartidas propone un modelo de negocio basado en suscripciones SaaS, dirigido inicialmente a contratistas independientes y pequeñas empresas que necesitan mejorar la elaboración de cotizaciones y el control económico de sus trabajos.

La información obtenida durante las entrevistas permitió identificar necesidades relacionadas con el registro de costos reales, la reutilización de componentes y la protección de información comercial.

Las pruebas de usabilidad aportaron evidencia inicial favorable respecto de la elaboración de cotizaciones y la facilidad de aprendizaje del proceso de registro, aunque todavía existen dificultades asociadas a la navegación y configuración inicial.

El análisis económico identifica una oportunidad comercial potencial en el segmento Pyme y evidencia la necesidad de reducir los costos de adquisición del plan Independiente.

La continuidad del proyecto estará condicionada a la comprobación del uso recurrente, la conversión efectiva a pago, la retención de clientes y la capacidad de cubrir los costos completos de operación.

La decisión actual consiste en perseverar con ajustes, manteniendo una separación explícita entre los hallazgos obtenidos, los supuestos económicos y las funcionalidades futuras.

