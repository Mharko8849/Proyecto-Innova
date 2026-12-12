# ÍndicePartidas • Grupo 1 

**Decisión propuesta.** Ensayar el plan Pyme en talleres de vidriería y medir el costo de venderlo. En el escenario combinado se recupera la captación en 6,95 meses de pago, pero el aporte de vida equivale a solo 1,44 veces la captación. Si paga una sola de cinco empresas, cae a 0,72. Aún no se puede afirmar que exista rentabilidad.

Una cuenta es un negocio que paga, aunque tenga varios usuarios. Montos mensuales en pesos chilenos netos, redondeados al final. [E] identifica evidencia declarada, [H] una hipótesis y [F] una referencia pública. Los cálculos heredan la incertidumbre de sus datos. No se han observado ventas. Las referencias de diciembre sirven para esta revisión, sin atribuirlas a la entrega de noviembre.

## 1. Supuestos

| Variable                       | Valor y fundamento                                                                                                                                                                                        | Fuente                                                                                                        | Confianza                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Cliente y unidad de valor      | Instalador o taller de ventanas que cotiza por partidas. Se cobra por cuenta según tramo de cotizaciones y usuarios. Medir trabajos comparados.                                                           | E-01 y E-02 para actividad, tramos [H]                                                                        | Media en perfil, baja en volumen                |
| Planes                         | Independiente $9.990 hasta 30 cotizaciones y 1 usuario. Pyme, paquete medio, $24.990 hasta 80 cotizaciones y 5 usuarios. Empresa $59.990, hasta 15 usuarios y sin límite inicial de cotizaciones definido | Pricing.md §3 [H]                                                                                             | Alta en tarifario propuesto, baja en aceptación |
| Cartera                        | 35 independientes y 15 pymes sobre 50 cuentas de pago. Sin descuentos, Empresa ni venta del índice.                                                                                                       | 70/30 de unit_economics.tex y escala ilustrativa [H]                                                          | Baja                                            |
| ARPA                           | $14.490 por cuenta. Una suscripción incluye el tramo completo.                                                                                                                                            | Cálculo ponderado                                                                                             | Baja                                            |
| Pasarela                       | 2,89 % sobre cobro de precio × 1,19. Comisión media neta $498,33.                                                                                                                                         | F1 y F2. Cobro web con abono al tercer día [H]                                                                | Media                                           |
| Infraestructura                | $79.900 ÷ 50 = $1.598 por cuenta. Servidor compartido entre las cuentas del producto.                                                                                                                     | F3, capacidad [H]                                                                                             | Baja                                            |
| Soporte posventa               | 6 y 18 minutos por mes × $10.000/h equivalen a $1.000 y $3.000. Promedio $1.600.                                                                                                                          | Extremos de unit_economics.tex asignados a los planes [H]                                                     | Baja                                            |
| Costo de servir y margen bruto | $3.696,33 y 74,49 %                                                                                                                                                                                       | Cálculo con los tres costos anteriores                                                                        | Baja                                            |
| Cancelación mensual            | 10 % constante. Bajas de cuentas pagadas del mes ÷ pagadas al inicio, sin altas nuevas en el denominador.                                                                                                 | Escenario del informe §5, sin cohorte local [H]                                                               | Baja                                            |
| Venta y prueba                 | 2 h por prospecto, por ejemplo 30 min de contacto, 45 de demostración y 45 de configuración y seguimiento. Incluye intentos sin venta.                                                                    | Adaptación del anexo TEX [H]                                                                                  | Baja                                            |
| Hora comercial                 | $15.000 por hora. Se separa de la hora de soporte posventa.                                                                                                                                               | Plantilla de clase 14 [H], sin cotización laboral                                                             | Baja                                            |
| Contactos por alta             | 5 prospectos ÷ 2 pagos = 2,5. Equivale a 5 horas totales por alta.                                                                                                                                        | Escenario [H] inspirado en Pricing.md §9. Su meta es obtener compromisos, que pueden no convertirse en pagos. | Baja                                            |
| Otros gastos y CAC             | $0 adicionales por publicidad, comisión y traslado en venta remota directa [H]. CAC $75.000.                                                                                                              | Cálculo. Sumar gastos reales y costos incrementales del piloto cuando existan.                                | Baja                                            |

Para la pasarela se separa el IVA de la comisión en este modelo neto. Confirmar condiciones del medio contratado y tratamiento tributario antes de proyectar caja. El servidor es una alternativa presupuestaria local al alojamiento del Canvas. No incluye administración, operación de respaldos ni una prueba de capacidad.

### Evidencia propia relacionada con la adquisición de clientes

Durante la etapa de identificación y validación del problema se realizaron doce contactos, de los cuales seis generaron conversaciones efectivas y seis permanecieron sin respuesta.

| Indicador | Resultado | Fuente |
|---|---:|---|
| Contactos realizados | 12 | bitacora-contactos.md |
| Contactos con respuesta | 6 | bitacora-contactos.md |
| Contactos sin respuesta | 6 | bitacora-contactos.md |
| Tasa de respuesta | 50 % | [C] |
| Participantes en pruebas del prototipo | 3 | pruebas-solucion.md |
| Presupuestos reales proporcionados | 1 | [E-01] |
| Compromisos identificados de piloto gratuito | 1 | [E-01] |
| Nuevos contactos obtenidos mediante referencia | 1 | [E-01][E-03] |

La experiencia de contacto permitió observar que una parte del esfuerzo destinado a la prospección no genera respuestas.

Este antecedente respalda la necesidad de incorporar dentro del cálculo del CAC el tiempo dedicado tanto a los contactos exitosos como a aquellos que no avanzan hacia una contratación.

Adicionalmente, E-01 facilitó el contacto de E-03, permitiendo identificar las recomendaciones entre profesionales como un posible canal de adquisición.

Se plantea como hipótesis que los referidos podrían disminuir el esfuerzo comercial necesario para incorporar nuevos clientes [H].

E-01 también manifestó su compromiso de utilizar el software funcional y participar en un piloto gratuito de 30 días cuando se encuentre disponible.

Esta acción constituye una señal favorable para la evaluación de la adquisición de usuarios y la utilización futura del producto.

La tasa de respuesta del 50 % corresponde a actividades de investigación académica y no se interpreta como una tasa de conversión comercial.

El CAC de $75.000 utilizado en el escenario base se conserva como una estimación económica que deberá contrastarse con los costos y conversiones observados durante la comercialización del MVP.

---


## 2. La cuenta

| Métrica | Cálculo | Resultado |
|---|---|---:|
| Ingreso mensual recurrente hipotético | 35 × $9.990 + 15 × $24.990 | $724.500 |
| ARPA | $724.500 ÷ 50 | $14.490 |
| Costo directo medio | $14.490 × 1,19 × 0,0289 + $1.598 + $1.600 | $3.696,33 |
| Contribución bruta | ARPA menos costo directo | $10.793,67 |
| Margen bruto | $10.793,67 ÷ $14.490 | 74,49 % |
| Vida esperada simplificada | 1 ÷ 0,10 | 10 meses |
| LTV de margen | $10.793,67 ÷ 0,10 | $107.937 |
| CAC | 2 h × $15.000 × (5 ÷ 2) + $0 | $75.000 |
| LTV/CAC | $107.936,74 ÷ $75.000 | 1,44 |
| Recuperación simple | $75.000 ÷ $10.793,67 | 6,95 meses |

La recuperación comienza con el primer cobro y supone que la cuenta sigue activa. Añadir los 30 días gratuitos al estimar tiempo desde el alta en prueba. La fórmula simplificada de LTV supone margen y cancelación constantes, sin expansión ni descuento financiero.

### Qué cambia según el cliente

| Plan | Aporte mensual tras costos directos | LTV/CAC con igual CAC y bajas | Recuperación |
|---|---:|---:|---:|
| Independiente | $7.048 | 0,94 | 10,64 meses |
| Pyme | $19.533 | 2,60 | 3,84 meses |

Manteniendo 50 cuentas, el mismo soporte por plan y bajas del 10 %, el CAC máximo para alcanzar 3 es de $23.495 en Independiente y $65.109 en Pyme. Una venta asistida de cinco horas resulta especialmente cara para el plan menor. Probar autoservicio para independientes y demostración guiada para talleres. Medir por separado si las pymes requieren más horas.

### Qué tendría que ahorrar el cliente

E-01 informa 30 a 120 minutos por cotización. Su punto medio de 75 minutos es una hipótesis de trabajo. Diez cotizaciones mensuales y $10.000 por hora [H, Pricing.md §2] dan 12,5 h × $10.000 = $125.000 de tiempo valorizado. No hay comprobante de ese gasto. La tasa de cierre de E-01 de cuatro por diez se refiere a sus obras, no a ventas de software.

Para cubrir el precio neto solo con tiempo aprovechable, a esa tarifa se necesitan 59,94 minutos al mes en Independiente o 149,94 en Pyme. Con diez cotizaciones serían 6 o 15 minutos por documento. Con diez y un solo usuario cabe el plan menor. Para justificar Pyme hay que medir volumen, colaboración o valor adicional. Cronometrar un mismo encargo con ambos métodos, incluyendo configuración y registro. Las 2 a 3 horas nocturnas de E-02 no son la duración de una cotización.

## 3. Sensibilidad

La mayor incertidumbre comercial es cuántos pagan. Se mantienen cinco contactos, diez horas totales, $150.000 de esfuerzo, margen y bajas. El escenario optimista duplica los pagos del base.

| Escenario | Pagos | LTV | CAC | LTV/CAC | Recuperación |
|---|---:|---:|---:|---:|---:|
| Pesimista | 1/5 | $107.937 | $150.000 | 0,72 | 13,90 meses |
| Base | 2/5 | $107.937 | $75.000 | 1,44 | 6,95 meses |
| Optimista | 4/5 | $107.937 | $37.500 | 2,88 | 3,47 meses |

Con cero pagos se consumen $150.000 sin adquirir cuentas. No hay CAC finito estimable. Con cinco pagos el cociente sería 3,60. El umbral de 3 es una referencia de clase, no un requisito de aprobación ni garantía de utilidad.

- **Por conversión.** CAC = $30.000 ÷ fracción que paga. La razón cae bajo 3 con conversión inferior a 83,38 % y bajo 1 con menos de 27,79 %. En cinco prospectos se necesitan cinco y dos pagos respectivamente para alcanzar esos niveles.
- **Por costo.** Con bajas del 10 %, sobre $35.979 de CAC se pierde el nivel 3 y sobre $107.937 se pierde el nivel 1, aproximadamente.
- **Por bajas.** Con CAC de $75.000, el umbral para una razón R es $10.793,67 ÷ ($75.000 × R). Sobre 4,80 % mensual cae bajo 3 y sobre 14,39 % cae bajo 1. Al 5 % el LTV es $215.873 y la razón 2,88. Al 20 % son $53.968 y 0,72. El plazo simple no cambia.

### Del cliente a la empresa

A escala estable, reponer un 10 % de 50 cuentas cuesta 5 × $75.000 = $375.000 mensuales. Quedan 50 × $10.793,67 − $375.000 ≈ **$164.684 mensuales** para desarrollo, administración y otros costos omitidos. Si superan ese monto, hay pérdida en este escenario. Adquirir las 50 inicialmente al mismo CAC supondría $3.750.000 de esfuerzo económico, sin contar bajas durante el crecimiento.

Para cambiar el tamaño de cartera, separar el servidor fijo. Resultado mensual aproximado = N × ($14.490 − $498,33 − $1.600 − $7.500) − $79.900 − F. F son los otros costos fijos mensuales por cotizar. Con F = 0 se requieren 17 cuentas equivalentes para cubrir servidor y reposición bajo la mezcla supuesta. Con solo cinco, el servidor cuesta $15.980 por cuenta y supera el ARPA. No descontar dos veces el servidor ni extrapolar su capacidad sin pruebas.

## 4. Si no cierra

1. **Primera prueba, canal.** Comparar venta directa con referidos de proveedores de perfiles y vidrios. Registrar horas, comisiones, apoyos, rechazos y primeros pagos hasta terminar los 30 días. Para Pyme buscar hasta 4,34 horas por alta a $15.000/h sin otros gastos, con la retención supuesta.
2. **Precio y segmento.** Presentar el paquete correspondiente al volumen real. Pedir confirmación escrita del piloto con precio informado. Separar aceptación, primer pago y renovación.
3. **Retención.** Probar catálogo inicial cargado frente a configuración autónoma. Medir el trabajo adicional como CAC y observar segunda comparación y renovación.
4. **Decisión.** Si incluso el canal más económico medido deja LTV/CAC bajo 1 con un precio aceptado, suspender ese segmento y documentar la pérdida. Si faltan renovaciones observadas, mantener la conclusión abierta.

## 5. Tres métricas desde el inicio de la fase 3

Metas de piloto [H], con cinco cuentas invitadas a probar. Informar numeradores y denominadores efectivos. Si no hay cuentas elegibles, indicar sin datos.

| Métrica | Definición | Instrumentación prevista | Meta PEP 2 [H] |
|---|---|---|---|
| Activación | Cuentas que comparan una partida con costo real dentro de siete días ÷ cuentas iniciadas con siete días observables | Enlazar cotización aceptada, costo guardado y comparación vista por cuenta, obra, partida y fecha | Al menos 3 de 5 si inician cinco |
| Retención de uso | Activadas que comparan un nuevo costo en días 8 a 14 ÷ activadas con ventana completa | Registrar identificador del nuevo costo y fecha. Excluir reaperturas sin cambios | Al menos 2 de 3 si se activan tres |
| Métrica principal | Trabajos distintos cerrados al mes con comparación consultada y costos confirmados completos | Contar una vez por cuenta y orden, excluir datos de demostración y obras parciales | Al menos 5 trabajos entre 3 cuentas en 30 días |

Registrar por separado cobros y cancelaciones. El uso semanal no permite estimar directamente las bajas de suscripciones. Si la evaluación ocurre antes de cerrar la ventana, informar cuántos días se observaron.

## 6. Referencias para Chile

| Fuente pública | Dato utilizado y límites |
|---|---|
| [F1 · Flow Chile](https://web.flow.cl/es-cl/tarifas/) | Tarifa web de referencia 2,89 % + IVA, sin cargo fijo en la modalidad seleccionada. Verificar modalidad recurrente antes de contratar. |
| [F2 · SII](https://www.sii.cl/preguntas_frecuentes/impuestos_mensuales/001_130_0572.htm) | Tasa general de IVA del 19 %. |
| [F3 · HostingCenter Chile](https://www.hostingcenter.cl/servidores-vps) | VPS Estándar no administrado de 2 GB de RAM, $79.900 + IVA al mes. Es una opción disponible, sin prueba de dimensionamiento. |
| [F4 · RukaOS](https://rukaos.com/presupuesto-de-obras) | Presupuesto por partidas, APU y comparación con costo real. Pyme desde 3,5 UF + IVA mensuales de lanzamiento, una obra activa y cinco usuarios. Se mantiene la UF para evitar conversiones sin fecha. |
| [F5 · KRANIO](https://www.kranio.cl/) | Profesional $40.000 + IVA mensuales, una obra activa y un usuario. Incluye personal, bodega, presupuesto y compras. Tiene mayor alcance operativo. |
| [F6 · Opencode](https://www.opencode.cl/servicios/constructoras) | Control por partida mediante órdenes de compra para constructoras y contratistas. Se usa para comparar funciones, sin imputarle precio. |

El plan Pyme propuesto cuesta $15.010 menos al mes que KRANIO Profesional, pero cambian las prestaciones y límites. La hipótesis diferencial es que un taller pequeño puede configurar una ventana y revisar su desviación con menos esfuerzo. Para comprobarla, comparar tiempo y errores con el método habitual. Ninguna tarifa pública determina por sí sola cuánto pagará ese taller.

Fuentes internas del Grupo 1 — resúmenes E-01 a E-06, síntesis de validación, Pricing.md, Modelo_Negocio.md, pruebas-solucion.md, informe y unit_economics.tex. Método — guía PEP 1 §4.2, clase 14 y plantilla unit-economics.md.
