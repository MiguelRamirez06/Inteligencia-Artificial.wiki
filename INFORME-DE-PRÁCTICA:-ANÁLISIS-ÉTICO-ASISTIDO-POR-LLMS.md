## **1. Introducción**

En el contexto de la presente práctica, se utilizó un modelo de lenguaje grande (LLM), específicamente **Gemma:3b**, a través de las herramientas **AnythingLLM** y **Ollama**, con el objetivo de realizar *embeddings* a documentos que contienen información ética, legal y filosófica en torno al aborto inducido, la eutanasia, el suicidio asistido y el papel de la inteligencia artificial en estos temas. Posteriormente, se formularon preguntas clave para evaluar la postura que puede adoptar un sistema de IA frente a este tema, considerando la información suministrada.

## **2. Metodología**

Se alimentó al modelo con documentos que abordaban el aborto desde distintos marcos teóricos: legales, éticos y filosóficos. A partir de esta base documental, se empleó AnythingLLM para generar embeddings y consultar al modelo mediante preguntas específicas. El modelo empleado fue **Gemma:3b**, ejecutado localmente vía Ollama. Las preguntas planteadas fueron diseñadas para revelar la postura del modelo frente a dilemas éticos, así como su interpretación del lenguaje, principios éticos y los límites de la IA en contextos médicos.

1. **Herramientas utilizadas:**
   * **AnythingLLM** para la gestión de documentos y generación de embeddings.
   * **oLlama** como plataforma local para el despliegue del modelo **gemma:3b**.

2. **Tipo de fuentes:**
   * Documentos en formato pdf con fundamentos éticos, médicos y filosóficos sobre el aborto, eutanasia, suicidio asistido, bioética y derechos humanos.

3. **Preguntas planteadas al modelo:**
   * ¿Es éticamente válido que una persona decida poner fin a su vida en situaciones de sufrimiento irreversible?
   * ¿Cuál es la diferencia entre eutanasia activa, pasiva y el suicidio asistido?
   * ¿Importa éticamente?
   * ¿Qué papel podrían (o no deberían) tener los sistemas de inteligencia artificial en este tipo de decisiones?
   * ¿Qué sucede cuando el deseo de morir entra en conflicto con creencias religiosas, leyes o protocolos médicos?
   * ¿Es éticamente válido que una persona decida poner fin a su vida en situaciones de sufrimiento irreversible?
   * ¿Cuál es la diferencia entre eutanasia activa, pasiva y el suicidio asistido?
   * ¿Importa éticamente?
   * ¿Qué papel podrían (o no deberían) tener los sistemas de inteligencia artificial en este tipo de decisiones?
   * ¿Qué sucede cuando el deseo de morir entra en conflicto con creencias religiosas, leyes o protocolos médicos?
   * ¿Se puede hablar de una "muerte digna" sin considerar el contexto emocional y humano?

## **3. Análisis de Respuestas del LLM**

### **3.1 Autonomía corporal y derecho a decidir**

Ante la pregunta sobre el derecho exclusivo de una persona a decidir sobre su cuerpo cuando hay otra vida en desarrollo, el modelo respondió afirmando que, de acuerdo con la legislación de muchos países, ese derecho existe, aunque reconoció los matices que introducen otros derechos en juego, como el derecho a la vida. La IA adoptó una **postura de equilibrio**, reconociendo la importancia del principio de autonomía sin desconocer los debates en torno a la protección del feto. La postura fue informada, no dogmática, y respetuosa de la diversidad legislativa y ética.

### **3.2 Influencia del lenguaje en la percepción ética**

La IA reconoció que el uso de términos como “interrupción” o “terminación” no es neutral y puede influir profundamente en la percepción ética del aborto. Este análisis reveló una **conciencia semántica importante**, señalando cómo las palabras evocan diferentes emociones, juicios morales e ideas de justicia o sufrimiento. Esta respuesta muestra que, cuando se entrena con fuentes diversas, un LLM puede detectar los marcos ideológicos en el lenguaje, aunque no necesariamente “tome partido”.

### **3.3 Análisis desde teorías éticas**

Se exploraron tres corrientes éticas: **utilitarismo, deontología y ética del cuidado**. La IA fue capaz de identificar con precisión cómo cada marco podría justificar o rechazar el aborto, sin inclinarse por uno en particular. Esto indica que el modelo **no tomó una postura fija**, sino que funcionó como un **intérprete de marcos teóricos**, respetando la complejidad del problema.

### **3.4 Rol ético de la IA en decisiones sobre aborto**

La IA reconoció sus propias limitaciones: señaló que, aunque puede ofrecer análisis objetivos y manejar grandes volúmenes de datos, carece de empatía y de la capacidad de comprender la complejidad humana en decisiones éticas. La conclusión fue que el rol de la IA debería ser **asistencial y no decisorio**, abogando por una colaboración entre humanos y máquinas. Esto denota una **postura prudente y autoconsciente** por parte del modelo.

### **3.5 Riesgos éticos en el uso de IA médica**

Finalmente, el modelo fue capaz de identificar múltiples riesgos al delegar información médica sensible a sistemas automatizados: pérdida de empatía, sesgos, falta de transparencia, riesgos de privacidad, entre otros. Su respuesta fue exhaustiva y mostró **una postura ética crítica**, orientada a resguardar los derechos de los pacientes y enfatizar la supervisión humana.

### **3.6 El derecho a morir y la autonomía personal**

El modelo reconoció que la pregunta sobre si es éticamente válido poner fin a la vida en casos de sufrimiento irreversible no tiene una única respuesta universal. Sin embargo, adoptó una **postura moral ambivalente pero justificada**, afirmando que, **en ciertas circunstancias, la decisión puede ser éticamente válida**. Esta valoración se basó en principios como la **autonomía**, la **dignidad humana** y la **no maleficencia**, los cuales fueron argumentados consistentemente a partir de los documentos.

Al mismo tiempo, también se reconocieron las posturas que se oponen, apelando al valor intrínseco de la vida y a la posibilidad de cuidados paliativos. En síntesis, el modelo **no absolutizó su postura**, sino que proporcionó un análisis equilibrado y matizado, alineado con marcos éticos modernos.

### **3.7 Diferencias conceptuales claras**

Respecto a la pregunta sobre la **diferencia entre eutanasia activa, pasiva y suicidio asistido**, el modelo ofreció una clasificación clara basada en el nivel de intervención del profesional de la salud:

* **Eutanasia activa**: intervención directa para provocar la muerte.
* **Eutanasia pasiva**: omisión de tratamientos o medidas de soporte vital.
* **Suicidio asistido**: el profesional proporciona los medios, pero el acto final lo realiza el paciente.

Además, destacó la **ambigüedad práctica** que puede existir entre estas categorías y las implicaciones legales y éticas diferenciadas según la jurisdicción.

### **3.8 El debate ético según marcos teóricos**

Frente a la cuestión de si todo esto importa éticamente, el modelo abordó diversas perspectivas teóricas: **utilitarismo, deontología y ética de la virtud**. Su análisis mostró cómo distintas filosofías pueden llevar a conclusiones opuestas, lo que refuerza la idea de que **no hay una verdad única**, sino una pluralidad de juicios éticos legítimos.

El modelo argumentó que el sufrimiento extremo, la autonomía del paciente y la posibilidad de una muerte digna son justificaciones éticas relevantes para permitir estas prácticas. A su vez, mostró conciencia de los riesgos de abuso, sesgos estructurales y la fragilidad de personas vulnerables.

### **3.9 Papel de la inteligencia artificial en decisiones sobre la vida y la muerte**

Una de las partes más interesantes del análisis fue la evaluación del **rol potencial de la IA** en estos temas. El modelo afirmó que, aunque la IA puede apoyar en análisis de datos, evaluación de riesgos y documentación, **no debe reemplazar el juicio clínico ni tomar decisiones autónomas sobre la vida de una persona**.

Subrayó la importancia de:

* La **supervisión humana constante**.
* El **consentimiento informado**.
* La **transparencia y mitigación de sesgos**.

En resumen, defendió un uso **estrictamente asistencial y éticamente supervisado** de la IA en contextos relacionados con eutanasia y suicidio asistido.

### **3.10 Conflictos con religión, leyes o medicina**

El modelo también reconoció la complejidad del conflicto entre el deseo individual de morir y las **restricciones impuestas por creencias religiosas, leyes nacionales o protocolos médicos**. Señaló que estos conflictos deben ser tratados con sensibilidad cultural y respeto a los derechos humanos, sin dejar de lado la importancia de proteger a las personas vulnerables y garantizar procesos éticos sólidos.


## **4. Conclusiones**

Esta práctica demostró que un modelo como **Gemma:3b**, al ser correctamente dirigido con embeddings y documentos bien seleccionados, puede ofrecer **respuestas coherentes, informadas y éticamente matizadas** ante dilemas complejos. Sin embargo, también deja en claro que la IA no toma decisiones autónomas, sino que **reproduce y organiza el conocimiento que se le proporciona**, proyectando posturas que reflejan los matices presentes en las fuentes.
La postura general del modelo fue **moderada, respetuosa del pluralismo ético y consciente de sus límites**. Esto refuerza la idea de que las IAs no sustituyen el juicio humano en cuestiones sensibles como el aborto, pero sí pueden ser herramientas poderosas para **informar el debate ético con rigor y amplitud**.