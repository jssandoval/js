# Marco IVE: Intención, Verificación, Evolución

Dec 10, 2026

## Resumen

IVE es un marco de ciclo de vida de software para equipos pequeños (3 a 8 personas) que desarrollan con agentes de IA. Organiza el trabajo alrededor de lo que hoy es escaso: **saber exactamente qué se quiere y probar que lo construido es correcto.**

Scrum se diseñó cuando lo escaso era la capacidad humana de escribir código, y por eso mide velocidad y protege sprints. La gestión de proyectos tradicional (PMBOK) se diseñó cuando lo escaso era la certidumbre, y por eso planifica todo al inicio y controla desviaciones. Con agentes, escribir código ya casi no cuesta. Los cuellos de botella ahora son la especificación y la verificación.

El nombre resume el ciclo: **Intención** (qué queremos y cuánto vale), **Verificación** (evidencia de que funciona) y **Evolución** (aprender del resultado y mejorar el sistema).

## Principios

1. **La intención va antes que el código.** Nada se construye sin un objetivo claro y criterios de aceptación verificables.
2. **Hecho significa verificado.** Un cambio no está terminado cuando el código compila, sino cuando hay evidencia de que cumple sus criterios.
3. **Nadie se aprueba a sí mismo.** Ni una persona ni un agente valida su propio trabajo.
4. **Terminar antes que empezar.** El trabajo en curso tiene límite; cerrar lo abierto tiene prioridad sobre abrir algo nuevo.
5. **Apetito, no estimación.** Se decide cuánto vale invertir en algo y el alcance se ajusta a ese límite.
6. **El flujo y el gobierno van separados.** El trabajo fluye todos los días; la rendición de cuentas ocurre en un pulso fijo.
7. **Lo aprendido se guarda en el sistema.** Cada retro actualiza reglas, plantillas, prompts y skills, no solo la memoria del equipo.
8. **Los agentes ejecutan, las personas responden.** La IA genera y revisa; la decisión y la firma son humanas.

## Qué toma de cada enfoque

IVE no parte de cero: combina prácticas probadas y quita las que pierden sentido cuando los agentes escriben gran parte del código.

| Origen | Lo que IVE toma | Lo que IVE deja |
| --- | --- | --- |
| PMBOK / gestión tradicional | Puertas de aprobación, registro de riesgos, gestión de interesados, control de cambios | Plan detallado y Gantt al inicio, estimaciones de esfuerzo exhaustivas |
| Scrum | Ciclos cortos de inspección y adaptación, Definition of Done, dueño de producto con autoridad, retrospectiva | Story points, velocidad, sprints de duración fija, daily presencial |
| Kanban | Límites de trabajo en curso, flujo continuo, métricas de tiempo de ciclo | Tablero como única herramienta de gobierno |
| Shape Up | Apetito en lugar de estimación, alcance que se ajusta | Ciclos de 6 semanas, equipos separados de diseño y construcción |
| Spec-Driven Development | La especificación como fuente de verdad, trazabilidad de criterios a pruebas | — |

## Roles

IVE tiene dos roles humanos y uno para agentes. En equipos pequeños todos desarrollan; los roles definen quién responde por qué en cada momento, no puestos fijos.

| Rol | Responde por | Asignación |
| --- | --- | --- |
| Dueño de Intención | Qué se construye, por qué y cuánto vale. Escribe y prioriza los Contratos de Cambio, aprueba la Puerta de Intención y la de Valor | Fijo por producto o cliente; puede ser el líder o el responsable de la cuenta |
| Verificador | Calidad y coherencia técnica. Revisa, prueba en staging, aprueba la Puerta de Evidencia y libera en las ventanas de publicación | Rota cada pulso; no desarrolla funcionalidades nuevas mientras verifica |
| Agentes | Ejecutar: generar código, tests, documentación y una primera revisión. Dejan registro de lo que hicieron | Los asigna y supervisa el desarrollador dueño del contrato |

Todo contrato tiene un **desarrollador dueño**, que lo lleva de principio a fin. Regla de oro: el desarrollador dueño y el Verificador de un mismo contrato nunca son la misma persona.

## Artefactos

Cuatro artefactos sostienen el marco. Todos son documentos cortos en el repositorio, versionados con el código.

**Contrato de Cambio.** Es la unidad de trabajo y reemplaza a la historia de usuario. Ningún agente toca código sin un contrato aprobado. Campos:

- Intención: qué problema resuelve y para quién, en 2 o 3 líneas
- Apetito: tiempo máximo que vale invertir (por ejemplo 2 días o 1 semana)
- Criterios de aceptación: verificables, escritos como condiciones que una prueba puede confirmar
- Fuera de alcance: lo que explícitamente no se hace
- Riesgos: qué puede salir mal y cómo se deshace
- Dueños: Dueño de Intención y desarrollador dueño
- Evidencia: enlaces a tests, capturas de staging y aprobación (se llena al verificar)

**Bitácora.** Registro asíncrono diario en el canal del equipo: qué cerré, qué me bloquea. Los agentes pueden generar su parte a partir de commits y PRs.

**Registro de riesgos.** Lista viva de riesgos del producto (técnicos, de cliente, de seguridad), con probabilidad, impacto y responsable. Se revisa en cada pulso.

**Playbook.** Las reglas del proyecto: Definition of Done, convenciones, plantillas, prompts y skills de los agentes. Cada retro termina con al menos un cambio aquí o con la decisión explícita de no cambiar nada.

## El ciclo

El trabajo fluye continuamente por cuatro etapas y tres puertas. El gobierno ocurre en un pulso fijo semanal.

&#91;embedded content: ciclo IVE · 4 etapas, 3 puertas\]

**Puerta de Intención.** La aprueba el Dueño de Intención. Pregunta: ¿está claro qué queremos, cuánto vale y cómo sabremos que funciona?

**Puerta de Evidencia.** La aprueba el Verificador. Pregunta: ¿hay pruebas de que cumple cada criterio? Requiere tests, prueba en staging, revisión básica de seguridad y plan para deshacer.

**Puerta de Valor.** La revisa el Dueño de Intención de 1 a 4 semanas después de publicar. Pregunta: ¿logró el resultado esperado? Lo aprendido alimenta el Playbook y los siguientes contratos.

**Pulso semanal (45 min).** Evidencia de lo publicado, registro de riesgos, métricas y prioridades del siguiente ciclo, y una retro corta.

**Ventanas de publicación.** Dos por semana. Solo se publica lo que pasó la Puerta de Evidencia.

## Reglas y límites

| Regla | Valor de referencia (equipo de 4 a 5) | Por qué |
| --- | --- | --- |
| Nadie aprueba su propio trabajo | Siempre | Quien construye no ve sus propios errores |
| Publicación solo en ventanas | 2 por semana (martes y jueves) | Agrupa la verificación y da previsibilidad al cliente |
| Contratos activos por desarrollador | 1 | Obliga a terminar antes de empezar |
| Contratos esperando verificación | Máximo 3 | Si se llena, todos ayudan a verificar |
| Capacidad para verificación | 20 a 30 % (1 Verificador por pulso) | Sin reserva, la calidad se la come la urgencia |
| Reuniones por persona | 3 h por semana o menos | Las reuniones compiten con la verificación |
| Urgencias | Se saltan la ventana, nunca la verificación | Una urgencia mal probada crea otra urgencia |

Los valores escalan con el equipo: con 6 a 8 personas, 2 Verificadores por pulso y hasta 5 contratos en espera.

## Métricas

IVE no mide velocidad ni puntos. Mide cuánto tarda una intención en llegar a producción y cuánta calidad se pierde en el camino. Se revisan en el pulso, como tendencia, nunca para comparar personas.

| Métrica | Qué mide | Señal de alarma |
| --- | --- | --- |
| Tiempo de intención a producción | Días desde que se aprueba un contrato hasta que se publica | Sube varias semanas seguidas |
| Tiempo en espera de verificación | Días que un contrato terminado espera revisión | Más de 2 días en promedio |
| Tasa de retrabajo | % de contratos que regresan por criterios ambiguos o incompletos | Más de 20 % |
| Defectos escapados | Errores encontrados en producción que la Puerta de Evidencia debió detectar | Cualquier tendencia al alza |
| Horas en reuniones | Promedio por persona y semana | Más de 3 h |
| Contratos fuera de apetito | % que superan el tiempo que se decidió invertir | Más de 25 %: los contratos son muy grandes |

## El papel de los agentes de IA

Los agentes trabajan en las tres fases, pero ninguna puerta la firma un agente.

| Fase | Qué hacen los agentes | Qué queda en manos humanas |
| --- | --- | --- |
| Intención | Redactar borradores de contratos, detectar criterios ambiguos, proponer riesgos | Decidir qué vale la pena y aprobar el contrato |
| Construcción | Generar código, tests y documentación desde el contrato | Supervisar, corregir el rumbo, decidir la arquitectura |
| Verificación | Primera revisión de código, ejecutar tests, trazar criterios contra pruebas, resumir el cambio | Probar en staging, juzgar si los tests prueban lo importante, aprobar |
| Evolución | Generar la bitácora, calcular métricas, proponer cambios al Playbook | Decidir qué cambia en el Playbook |

Un agente que revisa código de otro agente sirve como filtro, no como aprobación. Sigue valiendo la regla: nadie se aprueba a sí mismo, y "nadie" incluye al mismo modelo con otro prompt.

## Adopción

IVE se adopta por partes, en unas 5 semanas, empezando por las reglas que más impacto tienen sobre la calidad.

1. **Semana 1:** nadie aprueba lo suyo + ventanas de publicación.
2. **Semana 2:** primer Verificador rotativo + bitácora asíncrona en lugar de la daily.
3. **Semana 3:** Contrato de Cambio obligatorio para todo trabajo nuevo.
4. **Semana 4:** límites de trabajo en curso + presupuesto de reuniones.
5. **Semana 5:** primera medición de métricas y retro de la adopción.

## Riesgos del marco

| Riesgo | Mitigación |
| --- | --- |
| El Verificador se vuelve cuello de botella | Límite de 3 en espera: al llenarse, todos verifican |
| Las urgencias rompen las reglas "solo esta vez" | La regla de urgencias está escrita: se salta la ventana, nunca la verificación |
| Los contratos se vuelven burocracia | Un contrato cabe en media página; si no, el trabajo es demasiado grande y se divide |
| Los clientes exigen a todo el equipo en sus reuniones | Acordar con cada cliente un interlocutor técnico y enviar minuta |
| Confiar en los tests generados por agentes sin revisarlos | El Verificador revisa que los tests prueben los criterios, no solo que pasen |

## Glosario

| Término | Significado |
| --- | --- |
| Apetito | Tiempo máximo que vale invertir en un contrato; el alcance se ajusta a él |
| Contrato de Cambio | Unidad de trabajo: intención, apetito, criterios, riesgos y evidencia |
| Pulso | Ciclo fijo de gobierno (1 semana por defecto); el desarrollo fluye sin esperar al pulso |
| Puerta | Punto de aprobación con criterios explícitos: Intención, Evidencia, Valor |
| Ventana de publicación | Momento fijo en que el Verificador libera lo aprobado |
| Playbook | Reglas, plantillas, prompts y skills del proyecto; lo que el equipo aprendió |
