# Punto de vista — Grupo 1 — Desafío: ÍndicePartidas

## Con quién hablamos

| Código | Rol y sector                                                                               | Fecha                                  |
| ------ | ------------------------------------------------------------------------------------------ | -------------------------------------- |
| E-01   | Contratista independiente de instalación de vidrios y ventanas                             | 02-10-2026                             |
| E-02   | Instalador de vidrios y ventanas con apoyo de un ayudante                                  | 02-10-2026                             |
| E-03   | Contratista general de construcción y electricidad                                         | 03-10-2026                             |
| E-04   | Profesional de ingeniería y finanzas, con experiencia como propietario de una pyme técnica | 02-10-2026 (seguimiento el 03-10-2026) |
| E-05   | Constructor civil del sector de terminaciones y edificación en altura                      | Semana del 05 al 09-10-2026            |
| E-06   | Contratista de instalación y mantención de sistemas de climatización y ventilación         | 09-10-2026                             |

Las seis entrevistas corresponden a conversaciones realizadas por integrantes del equipo con personas vinculadas al problema estudiado, pertenecientes a diferentes especialidades y contextos empresariales.

Los registros de contacto y los resúmenes anonimizados de cada conversación se encuentran disponibles en `bitacora-contactos.md` y `resumen-entrevistas.md`, respectivamente.

Los entrevistados E-01 y E-02 representan el segmento inicial de validación del producto, correspondiente al rubro de vidriería y ventanería. Los demás entrevistados permiten contrastar las necesidades identificadas con las prácticas de otras especialidades técnicas, empresas contratistas y profesionales relacionados con la gestión económica de proyectos.

### Escenario de simulación conceptual

| Código | Rubro | Tipo de evidencia |
|---|---|---|
| SIM-01 | Florería | Simulación conceptual [H] |

El caso de florería corresponde a un ejercicio de modelado conceptual desarrollado para explorar la capacidad de adaptación del sistema a otros rubros mediante la opción «Otro».

Este escenario no corresponde a una entrevista realizada y se mantiene separado de la evidencia obtenida directamente con usuarios. Su propósito es explorar la flexibilidad del modelo de componentes y fórmulas reutilizables.

### Criterio de trazabilidad

- [E-NN]: Información respaldada por una entrevista documentada.
- [H]: Hipótesis, interpretación del equipo o supuesto pendiente de validación.
- [SIM-NN]: Escenario de simulación conceptual.

En los mapas de empatía, las secciones «Dice» y «Hace» se construyen a partir de las declaraciones y prácticas descritas por los entrevistados. Las secciones «Piensa» y «Siente» corresponden a interpretaciones del equipo [H] cuando no fueron expresadas directamente por los participantes.

---

# Mapas de empatía

## E-01 — Contratista independiente

### Dice

"Poco, ya que soy yo el único que hace todo."

### Hace

Prepara cotizaciones manualmente y ejecuta personalmente los trabajos.

### Piensa

Necesita herramientas que simplifiquen sus actividades sin aumentar el trabajo administrativo.

### Siente

Preocupación por los sobrecostos y por mantener protegida su información comercial.

---

## E-02 — Contratista / Pyme

### Dice

"No, no lo comparo, no sé realmente cuál es mi margen de ganancia."

### Hace

Prepara cotizaciones utilizando métodos manuales y no realiza comparaciones sistemáticas de costos.

### Piensa

Una herramienta digital puede ser útil si es accesible, sencilla y reduce trabajo.

### Siente

Frustración por errores de cálculo y preocupación por el costo de programas especializados.

---

## E-03 — Contratista general

### Dice

"Una de las desventajas que considero es que se depende de la buena fe de las empresas."

### Hace

Compara precios históricos y solicita presupuestos a diferentes prestadores.

### Piensa

El índice puede ser útil si contiene datos confiables, actualizados y representativos.

### Siente

Desconfianza frente a estadísticas generadas con información que no ha sido verificada.

---

## E-04 — Profesional de finanzas

### Dice

"Muchas empresas quiebran por no hacer los presupuestos como corresponde."

### Hace

Analiza costos, precios históricos, márgenes y riesgos económicos.

### Piensa

La confiabilidad de las estimaciones es fundamental para la sostenibilidad empresarial.

### Siente

Preocupación por las pérdidas económicas provocadas por presupuestos incorrectos.

---

## E-05 — Constructor Civil

### Dice

"En la construcción, el presupuesto es una apuesta, una apuesta que puede ser buena o mala."

### Hace

Utiliza cubicaciones, APU, información histórica y herramientas de planificación.

### Piensa

El registro de datos debe adaptarse a las responsabilidades del personal y ser muy sencillo.

### Siente

Preocupación por las desviaciones y la confidencialidad de la información empresarial.

---
## E-06 — Contratista de climatización y ventilación

### Dice

> "Cotizar con precios generales sería poco útil en nuestro rubro; los equipos tienen especificaciones muy particulares y dependen de los descuentos y convenios que cada uno tiene con sus proveedores."

Fuente: [E-06], `resumen-entrevistas.md`.

### Hace

- Elabora sus presupuestos utilizando Microsoft Excel.
- Consulta semanalmente los precios de equipos e insumos con sus proveedores.
- Trabaja con listas de precios, descuentos y convenios comerciales específicos.
- Supervisa las actividades del personal mediante fotografías y reportes enviados desde terreno.
- Ha comenzado a implementar controles para comparar los costos presupuestados con los costos reales de ejecución.
- Identifica desviaciones de hasta un 15 % en obras medianas o grandes, asociadas principalmente a tiempos muertos, protocolos de ingreso y contingencias de montaje.

Fuente: [E-06].

### Piensa

- Los precios generales de mercado tienen una utilidad limitada cuando los equipos presentan especificaciones técnicas particulares.
- El control de costos debe considerar las condiciones comerciales negociadas directamente con los proveedores.
- Una herramienta de registro en terreno puede resultar útil si simplifica el proceso de supervisión.
- La posibilidad de mantener listas de precios personalizadas podría aportar mayor valor que un catálogo de precios estandarizados [H].

### Siente

- Preocupación por las desviaciones económicas provocadas por tiempos muertos y situaciones imprevistas durante la ejecución [H].
- Desconfianza frente a la utilización de precios generales que no representan las condiciones comerciales reales de su empresa [H].
- Necesidad de mantener el control sobre sus costos internos y condiciones de compra [H].

### Aprendizaje para el proyecto

La entrevista permitió identificar que la utilidad de un índice de precios depende de las características de cada especialidad.

En climatización, las diferencias entre equipos, especificaciones técnicas, descuentos y acuerdos comerciales limitan la utilidad de los precios estandarizados.

Este hallazgo cuestiona la hipótesis inicial de que un índice general de precios sería igualmente valioso para todos los rubros y refuerza la importancia de permitir el registro de costos reales, la administración de precios propios y la comparación privada entre lo presupuestado y lo ejecutado.

Fuente: [E-06].

---
# Patrones

## Se repite

A partir del análisis de las seis entrevistas realizadas, se identificaron los siguientes patrones:

| Patrón identificado | Evidencia |
|---|---|
| Utilización de métodos manuales, cuadernos y planillas de cálculo para elaborar presupuestos. | [E-01] [E-02] [E-04] [E-05] [E-06] |
| Ausencia o implementación incipiente de mecanismos sistemáticos de comparación entre costos presupuestados y ejecutados. | [E-01] [E-02] [E-06] |
| Necesidad de mejorar la precisión económica de las cotizaciones. | [E-01] [E-02] [E-04] [E-05] [E-06] |
| Importancia de conservar información histórica para elaborar presupuestos futuros. | [E-03] [E-04] [E-05] |
| Dificultad para mantener actualizados los precios de materiales, insumos y equipos. | [E-01] [E-04] [E-06] |
| Necesidad de interfaces sencillas que faciliten el registro de información en terreno. | [E-02] [E-05] [E-06] |
| Preocupación por la confidencialidad de la información comercial y económica. | [E-01] [E-02] [E-05] |
| Existencia de desviaciones entre los costos estimados y los costos reales de ejecución. | [E-01] [E-05] [E-06] |
| Necesidad de adaptar la información de costos a las características particulares de cada especialidad. | [E-01] [E-02] [E-06] |

## Nos sorprendió

1. Algunos contratistas elaboran presupuestos y ejecutan trabajos sin conocer con precisión su margen real de ganancia [E-01] [E-02].

2. El tiempo y la cantidad de información necesaria para registrar costos pueden representar una barrera para la adopción de una herramienta digital [E-02] [E-05] [E-06].

3. El interés por consultar información económica de otras empresas varía según el perfil del entrevistado y el nivel de confidencialidad requerido [E-03] [E-05].

4. Los contratistas generales pueden encontrar valor adicional en un directorio de prestadores especializados [E-03].

5. Los usuarios de vidriería identifican la necesidad de configurar productos mediante componentes reutilizables, considerando las características particulares de cada trabajo [E-01] [E-02].

6. Los entrevistados del segmento inicial manifestaron interés en disponer de una prueba gratuita y descuentos asociados a períodos de suscripción más extensos [E-01] [E-02]. Estas preferencias corresponden a declaraciones y todavía requieren validación comercial.

7. Las desviaciones económicas no dependen exclusivamente de los precios de materiales. También pueden originarse por tiempos muertos, restricciones de acceso, contingencias de montaje y condiciones particulares de ejecución [E-01] [E-06].

8. Los precios estandarizados de mercado pueden presentar una utilidad limitada en especialidades donde existen descuentos particulares, convenios comerciales y equipos con especificaciones técnicas variables [E-06].

## Hallazgos que contradicen nuestra hipótesis inicial

Inicialmente, el equipo consideraba que disponer de un índice agregado de precios reales constituiría una propuesta de valor transversal para diferentes especialidades.

Sin embargo, las entrevistas identificaron diferencias relevantes entre los perfiles consultados.

- E-03 manifestó interés en consultar precios actualizados y referencias de mercado, condicionado a la confiabilidad de los datos.
- E-05 manifestó reticencia frente al intercambio de información económica con competidores directos.
- E-06 indicó que los precios generales presentan una utilidad limitada para equipos especializados sujetos a descuentos y convenios comerciales particulares.

Estos resultados permitieron reorientar la propuesta de valor hacia el control privado de costos, la comparación entre lo cotizado y lo ejecutado y la reutilización de información histórica propia.

El índice agregado de precios se mantiene como una oportunidad de desarrollo posterior, cuya utilidad y viabilidad comercial requieren validación adicional [H].    

---

# Punto de vista

## Punto de vista principal

Un contratista independiente o propietario de una pequeña empresa de servicios técnicos que elabora cotizaciones y ejecuta trabajos necesita conocer sus costos reales y reutilizar esa información para preparar futuros presupuestos, porque actualmente puede trabajar con registros dispersos, desconocer su rentabilidad efectiva y detectar desviaciones económicas cuando los gastos ya se han producido [E-01] [E-02] [E-06].

## Necesidades específicas del segmento inicial

Los contratistas de vidriería y ventanería necesitan elaborar cotizaciones adaptadas a las características particulares de cada trabajo, considerando materiales, dimensiones, accesorios, mano de obra y otros componentes que pueden variar entre proyectos [E-01] [E-02].

Asimismo, necesitan mantener la confidencialidad de sus costos internos y presentar al cliente una propuesta comercial clara, evitando exponer información sensible relacionada con sus márgenes y estructura de costos [E-01] [E-02].

## Necesidades de otras especialidades

Los contratistas de especialidades técnicas, como climatización y ventilación, necesitan gestionar condiciones comerciales particulares, actualizar precios de proveedores y considerar costos asociados a situaciones imprevistas durante la ejecución [E-06].

Este hallazgo permite plantear como hipótesis que la plataforma debería admitir listas de precios privadas y configuraciones adaptables a las características de cada empresa [H].

## Punto de vista del cliente secundario

Los contratistas generales que subcontratan trabajos necesitan acceder a referencias de precios actualizadas y confiables, además de identificar prestadores adecuados para sus proyectos [E-03].

La posibilidad de comercializar información agregada mediante un índice de precios constituye una hipótesis de negocio pendiente de validación, especialmente respecto de la calidad de los datos, la confidencialidad comercial y la disposición efectiva a pagar [H].

## Reencuadre del problema

### Antes de las entrevistas

Considerábamos que el principal problema era la falta de información centralizada y actualizada sobre los precios reales de mercado de las distintas partidas.

### Después de las entrevistas

Identificamos que una dificultad relevante para los contratistas independientes y pequeñas empresas es conocer cuánto les cuesta realmente ejecutar sus trabajos y utilizar esa información para mejorar sus futuras cotizaciones [E-01] [E-02] [E-06].

Además, las diferencias entre especialidades y las condiciones comerciales particulares limitan la posibilidad de utilizar referencias de mercado estandarizadas como única fuente de información [E-05] [E-06].

### Decisión del equipo

Priorizar el desarrollo de una herramienta que permita:

1. Elaborar cotizaciones mediante partidas y componentes reutilizables.
2. Registrar los costos reales durante la ejecución de los trabajos.
3. Comparar los costos presupuestados con los costos ejecutados.

La generación de un índice agregado de precios y la incorporación de un directorio de prestadores se mantienen como alternativas de desarrollo posterior, sujetas a nuevas instancias de validación.

---
---

# ¿Cómo podríamos...?

1. ¿Cómo podríamos permitir que un contratista registre sus costos reales sin aumentar significativamente su trabajo administrativo?
    
2. ¿Cómo podríamos reutilizar información de trabajos anteriores para mejorar las cotizaciones futuras?
    
3. ¿Cómo podríamos construir un índice de precios confiable sin revelar información comercial privada?
    
4. ¿Cómo podríamos permitir que diferentes rubros configuren productos mediante componentes y fórmulas reutilizables?
    
5. ¿Cómo podríamos detectar valores incorrectos o anómalos antes de incorporarlos al índice?
    
6. ¿Cómo podríamos facilitar el contacto entre contratistas y prestadores mediante un directorio voluntario?
    

---

# Qué preguntar en la próxima conversación

1. ¿Cuánto demora realmente configurar una ventana y generar una cotización?
    
2. ¿Qué componentes necesitan estar configurados previamente?
    
3. ¿Qué información deberían mostrar las cotizaciones comerciales?
    
4. ¿Qué datos estarían dispuestos a registrar después de ejecutar un trabajo?
    
5. ¿Contratarían un plan después de utilizar la prueba gratuita?
    
6. ¿Qué información necesitan para confiar en los valores del ÍndicePartidas?
    
7. ¿Estarían dispuestos a publicar voluntariamente su información profesional?
    


---

# Conclusión

La propuesta de ÍndicePartidas debe combinar facilidad de uso, precisión económica y flexibilidad para diferentes especialidades.

La cotización modular aparece como una necesidad relevante para vidriería, mientras que la confiabilidad de los precios y el directorio de prestadores representan oportunidades para el índice.

Sin embargo, la validación de estas funcionalidades requiere pruebas reales de uso, tiempo y contratación.

El objetivo principal continúa siendo permitir que los usuarios comparen lo presupuestado con lo ejecutado y utilicen sus resultados históricos para mejorar futuras cotizaciones.