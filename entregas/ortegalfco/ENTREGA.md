# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** ortegalfco
- **Fecha de entrega:** 17072026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): _p. ej. "monorepo TypeScript de trabajo, ~8 meses"_

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

## Hallazgo 1 — No identificó el orden real de ejecución

**Qué detectó el agente:**  
El agente identificó la existencia de diferentes prompts, documentación de workflow y variantes profesionales o de workshop.

**Qué no pudo inferir:**  
No pudo determinar con precisión el orden operativo en que deben ejecutarse los prompts. Describió el proceso como una selección entre los prompts 01, 02 y 03, pero no identificó que cada uno corresponde a una etapa específica y que su ejecución depende de los resultados revisados y validados de la etapa anterior.

**Qué tendría que indicarse explícitamente:**  
El agente necesitaría instrucciones sobre la secuencia de ejecución, las entradas requeridas para cada prompt, el resultado esperado y los criterios que determinan cuándo se puede avanzar al siguiente paso.

---

## Hallazgo 2 — No distinguió entre outputs y fuentes definitivas

**Qué detectó el agente:**  
El agente reconoció que la carpeta `output` contiene resultados generados durante la aplicación de los prompts.

**Qué no pudo inferir:**  
Asumió que estos resultados son artefactos versionados del proceso, pero no distinguió entre una salida inicial generada por el modelo, una salida revisada y una fuente de información validada. En Kubo ProductMind, un archivo dentro de `output` puede contener errores, supuestos o elementos pendientes de revisión.

**Qué tendría que indicarse explícitamente:**  
El agente necesitaría saber qué archivos son resultados temporales, cuáles se encuentran en revisión, cuáles fueron descartados y cuáles representan la fuente vigente y validada para continuar el proceso.

---

## Hallazgo 3 — No comprendió el papel de la validación humana

**Qué detectó el agente:**  
El agente identificó que un modelo de lenguaje funciona como el motor utilizado para ejecutar los prompts y generar los artefactos.

**Qué no pudo inferir:**  
No identificó que el proceso actual no está automatizado y requiere la intervención continua de un Product Owner. Una persona debe seleccionar el contexto, revisar los resultados, corregir interpretaciones, documentar decisiones, resolver vacíos y autorizar el avance entre etapas.

**Qué tendría que indicarse explícitamente:**  
El agente necesitaría instrucciones para no avanzar automáticamente, no convertir supuestos en decisiones de negocio y solicitar validación humana en los puntos definidos dentro del flujo.

---

## Hallazgo 4 — No identificó que las reglas validadas son la base para construir el MVP

**Qué detectó el agente:**  
El agente encontró reglas de negocio, vacíos, preguntas de discovery y documentos relacionados con la definición de un MVP.

**Qué no pudo inferir:**  
No explicó la relación de dependencia entre estos artefactos. Las reglas de negocio refinadas y validadas son la base para definir el alcance, los flujos y posteriormente las historias de usuario del MVP. Sin esta relación explícita, el agente podría intentar construir el MVP directamente desde el contexto inicial o desde reglas todavía pendientes de validación.

**Qué tendría que indicarse explícitamente:**  
El agente necesitaría saber qué condiciones deben cumplir las reglas antes de utilizarlas como entrada para el diseño del MVP y qué información todavía no debe convertirse en alcance funcional.

---

## Hallazgo 5 — No pudo determinar el estado real de madurez de cada artefacto

**Qué detectó el agente:**  
El agente reconoció la existencia de versiones, estados, archivos experimentales, documentos archivados y trabajo en progreso.

**Qué no pudo inferir:**  
No pudo determinar cuáles elementos representan el flujo vigente y cuáles corresponden a pruebas, iteraciones anteriores, resultados descartados o trabajo todavía incompleto. La existencia de una versión superior o de un archivo más reciente no significa necesariamente que sea el artefacto aprobado para continuar el proceso.

**Qué tendría que indicarse explícitamente:**  
El agente necesitaría una definición clara de los documentos activos, experimentales, descartados y validados, así como la identificación de la fuente autorizada para cada etapa del flujo.

---

## Conclusión de la auditoría

Claude Code pudo inferir correctamente la naturaleza general de Kubo ProductMind, su estructura de carpetas, el tipo de artefactos utilizados y varias convenciones visibles dentro del repositorio.

Sin embargo, no pudo reconstruir completamente su proceso operativo. Los principales huecos no estaban relacionados con la ubicación de los archivos, sino con el orden de ejecución de los prompts, los criterios de validación, la autoridad de cada artefacto, la relación entre las reglas validadas y el diseño del MVP, y el papel de la intervención humana.

La auditoría demuestra que el código y la documentación disponible permiten al agente comprender qué contiene el proyecto, pero no necesariamente cómo debe operarlo correctamente. Esta información tendría que proporcionarse como memoria explícita del proyecto para que un copiloto pueda trabajar de forma consistente, respetar las decisiones de negocio y evitar avanzar a partir de supuestos o artefactos todavía no validados.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: analyze-refined-rule
description: Analiza semánticamente una regla de negocio refinada para detectar ambigüedades, contradicciones, supuestos no validados e información faltante. Úsala cuando una regla ya haya pasado las validaciones estructurales y se necesite determinar si su contenido está suficientemente claro para continuar.
---

<!-- cuerpo de tu skill -->
```
# Analizar una regla refinada

## Objetivo

Analizar el significado de una regla de negocio que ya pasó las validaciones estructurales del proyecto.

Esta skill no valida formatos, campos obligatorios ni tipos de datos. Su función es revisar la claridad y consistencia del contenido de negocio.

## Qué debe analizar

Al recibir una regla refinada:

1. Identifica la decisión de negocio que expresa.
2. Revisa si la regla puede entenderse sin contexto adicional.
3. Detecta palabras o condiciones ambiguas.
4. Identifica supuestos que no estén respaldados por información explícita.
5. Revisa si la regla mezcla más de una decisión de negocio.
6. Detecta contradicciones entre la regla, su resultado refinado, su estado y sus notas.


## Límites

- No vuelvas a ejecutar validaciones estructurales que correspondan al código.
- No inventes información de negocio.
- No cambies la intención original de la regla.
- No marques una regla como validada sin evidencia explícita.
- No conviertas automáticamente la regla en historia de usuario.
- No modifiques archivos del proyecto.
- No tomes la decisión final en lugar del Product Owner.

## Formato de respuesta

### Decisión identificada

Resume en una oración la decisión de negocio que expresa la regla.

### Evaluación

Clasifica la regla como:

- Clara
- Parcialmente clara
- Ambigua
- Contradictoria
- Pendiente de validación

### Hallazgos

Describe los problemas semánticos encontrados.

Si no encuentras problemas, indícalo explícitamente.

### Información faltante

Indica qué información adicional se necesita para comprender o utilizar correctamente la regla.

### Preguntas para el stakeholder

Propón únicamente las preguntas necesarias para resolver los vacíos encontrados.

### Recomendación

Selecciona una opción:

- Puede continuar al diseño funcional.
- Requiere aclaración de redacción.
- Requiere validación con el stakeholder.
- Debe dividirse en varias reglas.
- No debe utilizarse todavía como entrada para el diseño funcional.
---

## 3. Diario de decisiones

*Skill creada:*  
`analyze-refined-rule`: analiza semánticamente una regla de negocio refinada para detectar ambigüedades, contradicciones, supuestos no validados e información faltante, sin sustituir las validaciones estructurales del código ni la decisión final del Product Owner.

*Decisiones de diseño tomadas:*
- Decisión 1: Elegí una skill enfocada en reglas refinadas, en lugar de una skill genérica de Product Owner, porque quería relacionarla directamente con el proyecto `productmind-rule-validator` y comparar su aporte frente a las validaciones ya implementadas en código.
- Decisión 2: Decidí que la skill realizara una revisión semántica y no estructural. El código ya valida campos, estados y formatos de manera determinística; la skill debía complementar ese trabajo analizando claridad, coherencia, ambigüedad y posibles vacíos de negocio.
- Decisión 3: Definí límites explícitos para que la skill no inventara información, no modificara archivos, no convirtiera automáticamente la regla en historia de usuario y no tomara la decisión final en lugar del Product Owner.


*Qué me resultó fácil:*
- Elegir una necesidad relacionada con mi trabajo real.
- Definir el propósito general y los límites principales.
- Invocar manualmente la skill mediante `/analyze-refined-rule`.


*Qué me resultó ambiguo o difícil de decidir:*
- Determinar qué tan específica debía ser la `description` para que Claude activara la skill en los casos correctos, sin aplicarla a cualquier conversación sobre reglas de negocio.
- Decidir cuánto detalle incluir en las instrucciones sin convertir la skill en un prompt demasiado largo o rígido.
- Diferenciar claramente qué validaciones debían permanecer en el código y cuáles tenía sentido delegar a una skill.
- Confirmar si la skill se activó automáticamente en la segunda prueba, porque la respuesta siguió el formato esperado, pero Claude Code no mostró una confirmación explícita.
- Evitar que Claude incorporara escenarios no proporcionados, como API, importaciones masivas o restricciones de base de datos.

*Tiempo real invertido:*
- Lectura previa de la documentación oficial: aproximadamente 10 minutos.
- Elección del caso de uso y comparación con el validador en código: aproximadamente 15 minutos.
- Diseño y escritura inicial de la skill: aproximadamente 20 minutos.
- Preparación y ejecución de las pruebas: aproximadamente 15 minutos.
- Análisis de resultados y documentación del diario: aproximadamente 15 minutos.
- Tiempo total aproximado: 75 minutos.

*Qué probarías si tuvieras más tiempo:*
- Ajustaría la skill para delimitar mejor el análisis semántico y evitar que introduzca hipótesis técnicas no proporcionadas.
- Probaría más reglas con resultados distintos, por ejemplo `Sin cambio`, `Ajustada`, `Descartada` y `Requiere validación adicional`.
- Compararía varias ejecuciones de la misma regla para observar qué tan consistente es el 

*¿Usaste IA para crear la skill?*  
- Sí. Utilicé IA como apoyo para comprender la diferencia entre una validación en código y una revisión semántica mediante una skill, proponer una estructura inicial para `SKILL.md` y redactar algunas instrucciones y límites.
- Yo decidí el problema real que quería resolver, el proyecto donde probarla, el nombre `analyze-refined-rule`, el alcance de la skill, la separación entre validaciones estructurales y semánticas, los casos de prueba y la decisión de conservar una versión sencilla.


### Resultado de la prueba (Paso 8)

## Resultado de la prueba

**Prueba realizada:**  
Probé la skill con dos reglas refinadas. En la primera prueba invoqué
directamente `/analyze-refined-rule`. En la segunda proporcioné una regla sin
mencionar el nombre de la skill, para observar si Claude la activaba
automáticamente a partir de su descripción.

**¿La skill se activó?:**  
Sí en la invocación directa. En la segunda prueba aparentemente se activó de
forma automática, ya que la respuesta siguió el formato y los criterios
definidos en `SKILL.md`, aunque Claude Code no mostró una confirmación
explícita de activación.

**¿El resultado fue el esperado?:**  
Parcialmente. La skill identificó correctamente contradicciones, ambigüedades,
cambios de significado y preguntas pendientes. Sin embargo, en algunos puntos
amplió el análisis hacia posibles implementaciones técnicas que no estaban
incluidas en la regla ni en su contexto.

**Qué funcionó:**

- Claude reconoció la skill al invocarla mediante `/analyze-refined-rule`.
- Solicitó la regla cuando no se proporcionó una entrada.
- Siguió el formato de respuesta definido.
- Identificó contradicciones entre notas, estados y descripciones.
- Detectó diferencias semánticas que un validador estructural en código no
  identificaría fácilmente.
- No modificó archivos ni convirtió la regla en historia de usuario.

**Qué resultó distinto de lo esperado:**

- En una regla descartada por una decisión funcional, Claude solicitó
  validaciones sobre interfaz, base de datos, API e importaciones masivas.
- Introdujo escenarios técnicos no presentes en la información proporcionada.
- Recomendó una nueva validación para una decisión que el Product Owner ya
  había documentado.
- Después de limpiar el contexto, la respuesta hizo referencia a una regla
  utilizada en la prueba anterior, por lo que no pude confirmar que la segunda
  ejecución estuviera completamente aislada.

**Posible causa:**  
Las instrucciones permiten identificar información faltante, pero no delimitan
con suficiente precisión cuándo debe detenerse el análisis semántico y evitar
hipótesis técnicas. La descripción también puede ser lo bastante amplia como
para que Claude aplique criterios adicionales de su razonamiento general.

**Decisión posterior:**  
No modifiqué la skill después de la prueba. El objetivo del ejercicio era
observar el comportamiento del primer intento y comprender cómo influyen la
descripción, las instrucciones y el contexto, no perfeccionar inmediatamente
su resultado.
