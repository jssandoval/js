# IVE Framework — Intención, Verificación y Evolución

**Versión 0.2 · Propuesta para validación · Diciembre 2026**  
**Autor de la propuesta original:** Jaime Sandoval  
*Human-led. AI-powered. Evidence-driven.*

## 1. Propósito

IVE es un marco ligero de ciclo de vida de software para equipos que desarrollan con agentes de inteligencia artificial. Su objetivo es construir lo correcto, demostrar que funciona y aprender de sus resultados. La generación de código se ha acelerado, pero la definición de necesidades, la integración, la verificación y la responsabilidad por las decisiones siguen siendo esenciales.

IVE combina prácticas de Scrum, Kanban, Shape Up, Spec-Driven Development (SDD) y gestión de proyectos. No pretende sustituir todas sus prácticas ni afirmar que Scrum exige puntos o que PMBOK exige planificación predictiva. Su aportación propuesta es organizar el trabajo humano y de agentes alrededor de contratos, evidencia y resultados observables.

### Los tres pilares

```mermaid
flowchart LR
 I["Intención: construir lo correcto"] --> V["Verificación: demostrar que funciona"]
 V --> E["Evolución: aprender del resultado"]
 E --> I
```

## 2. Principios y reglas fundamentales

1. La intención precede a la implementación: ningún cambio comienza sin contrato aprobado.
2. Hecho significa verificado; compilar o pasar pruebas no basta por sí solo.
3. Nadie aprueba su propio trabajo. La revisión de otro agente es un filtro, no una aprobación humana independiente.
4. Terminar antes de empezar: limitar el trabajo en curso y atender primero la cola de verificación.
5. Apetito antes que compromiso de alcance: definir cuánto vale invertir y ajustar el alcance dentro de ese límite sin sacrificar controles de calidad.
6. Separar flujo operativo y gobierno: trabajar continuamente y revisar prioridades en un pulso periódico.
7. Convertir el aprendizaje en cambios versionados del Playbook.
8. Los agentes ejecutan y las personas responden por las decisiones.
9. Verificación proporcional al riesgo, con mínimos obligatorios para todos los cambios.
10. Seguridad, privacidad, trazabilidad y reversibilidad desde el diseño.
11. Medir valor entregado, no cantidad de código ni productividad individual.
12. La documentación debe ser suficiente y útil; no un fin en sí mismo.

### Núcleo obligatorio frente a configuración

| Núcleo obligatorio | Configurable por equipo |
|---|---|
| Contrato aprobado y criterios verificables | Formato y extensión del contrato |
| Aprobación humana independiente de evidencia | Rotación y especialización de verificadores |
| Trazabilidad de criterio, código, prueba y release | Herramientas y estructura de repositorio |
| Evaluación posterior de valor | Plazo de medición según resultado esperado |
| Controles de seguridad proporcionales al riesgo | Ventanas de publicación y capacidad reservada |
| Límites explícitos de trabajo en curso | Número de contratos y frecuencia del pulso |

## 3. IVE Foundation: preparar el producto

Foundation se ejecuta al iniciar un producto o incorporar uno existente. Es incremental: solo se exige el conocimiento necesario para comenzar con seguridad. No es una fase predictiva de diseño exhaustivo. Los artefactos se mantienen vivos.

| Actividad | Entregable mínimo | Responsable de aceptación |
|---|---|---|
| Descubrimiento | Problema, usuarios, objetivos y alcance inicial | Dueño de Intención |
| Requerimientos | DERCAS o especificación equivalente; criterios iniciales | Dueño de Intención |
| Diseño funcional | Procesos, casos de uso y prototipos necesarios | Dueño de Intención |
| Arquitectura | Componentes, stack, integraciones y decisiones ADR | Responsable técnico designado |
| Seguridad y datos | Clasificación de datos, amenazas, permisos y restricciones | Responsable técnico/seguridad |
| Planificación | Mapa de capacidades, dependencias y prioridades | Dueño de Intención |
| Ingeniería | Repositorio, ambientes, pipeline, pruebas y recuperación | Responsable técnico |
| Agentes | Permisos, herramientas, contexto, prompts y skills | Responsable técnico |
| Gobierno | Playbook, roles, apetitos, métricas y políticas de aprobación | Equipo y Dueño de Intención |

```mermaid
flowchart TD
 A{Tipo de producto} -->|Nuevo| B[Descubrimiento y DERCAS]
 A -->|Existente| C[Inventario y diagnóstico de brechas]
 B --> D[Diseño y arquitectura mínima]
 C --> D
 D --> E[Seguridad, datos y riesgos]
 E --> F[Repositorio, pruebas, CI/CD y agentes]
 F --> G[Playbook y mapa de capacidades]
 G --> H{Foundation suficiente?}
 H -->|No| D
 H -->|Sí| I[Primer Contrato de Cambio]
```

**Productos existentes:** documentar arquitectura real, dependencias, deuda técnica, cobertura de pruebas, accesos y ambientes; establecer una línea base; no exigir reescribir el sistema ni documentarlo por completo antes de aportar valor. Las brechas se convierten en contratos priorizados.

## 4. Roles y responsabilidades

| Rol | Responsabilidad |
|---|---|
| Dueño de Intención | Decide qué, por qué, prioridad y apetito; aprueba Intención y evalúa Valor. |
| Dueño del contrato | Conduce el cambio desde intención hasta evaluación; supervisa agentes, comunica riesgos y entrega evidencia. |
| Verificador | Revisa evidencia funcional y técnica con independencia; acepta o rechaza el cambio. |
| Responsable de publicación | Autoriza o ejecuta el despliegue de la versión aprobada, según política. Puede ser el Verificador en equipos pequeños. |
| Especialista | Revisión adicional de seguridad, datos, arquitectura o negocio cuando el riesgo lo requiere. |
| Agentes | Analizan, construyen, prueban y documentan bajo permisos y supervisión humana; no firman puertas. |

Una persona puede asumir varios roles, salvo construir y aprobar evidencia del mismo cambio. El verificador de turno no aprueba contratos que desarrolló antes de su rotación: los deriva al respaldo u otro revisor independiente. Si no existe revisor competente, el contrato permanece bloqueado.

| Actividad | Intención | Dueño contrato | Verificador | Publicador |
|---|---|---|---|---|
| Definir y priorizar | A/R | C | C | I |
| Construir y reunir evidencia | I | A/R | C | I |
| Aprobar evidencia | C | C | A/R | I |
| Publicar versión aprobada | I | C | C | A/R |
| Evaluar valor | A/R | R | C | I |

A: responsable final; R: ejecutor; C: consultado; I: informado. Los especialistas intervienen cuando corresponde.

## 5. Contrato de Cambio (CC)

Unidad de trabajo que puede sustituir o complementar historias de usuario. Un contrato expresa un resultado verificable, no una lista de tareas de programación. Debe incluir un identificador estable, versión y estado.

| Nivel | Ejemplos | Evidencia mínima adicional |
|---|---|---|
| CC-1 Simple | Texto, ajuste visual, corrección aislada | Prueba focalizada y revisión independiente |
| CC-2 Funcional | Reporte, flujo, integración | Pruebas funcionales, regresión relevante y staging |
| CC-3 Crítico | Autorización, datos sensibles, migración, arquitectura | Análisis de impacto, pruebas ampliadas, revisión especializada y recuperación ensayada cuando proceda |

El nivel depende del impacto y no del tamaño del código. Un ajuste de una línea en autorización puede ser crítico. Los controles universales siguen vigentes para CC-1.

### Plantilla de contrato

```markdown
# CC-0001 — Título
Nivel / riesgo: CC-2 / medio
Estado / versión: propuesto / 1
Dueño de Intención:
Dueño del contrato:
Verificador independiente:
Intención: problema, usuario y resultado esperado
Apetito: tiempo máximo; presupuesto monetario y de IA si aplica
Alcance / fuera de alcance:
Criterios de aceptación:
- CA-01: condición observable y umbral esperado
- CA-02: condición observable y umbral esperado
Requisitos no funcionales y restricciones (si aplican):
Dependencias e impacto:
Riesgos y mitigaciones:
Recuperación / rollback:
Valor: indicador, línea base, meta, fuente y fecha de evaluación
Evidencia: criterio → prueba → resultado → commit/release
Aprobaciones: identidad, fecha, versión y decisión
Consumo real / aprendizaje:
```

### Ejemplo ilustrativo

CC-0042: permitir que un usuario autorizado exporte un reporte de proyectos. Apetito: dos días; costo de IA registrado. CA-01: exportación incluye únicamente proyectos permitidos; CA-02: archivo respeta filtros; CA-03: usuario no autorizado recibe rechazo. Fuera de alcance: programación automática de envíos. Evidencia: pruebas de permisos, filtros y exportación; recuperación: desactivar la función mediante configuración. Valor: medir reducción del tiempo de generación respecto de línea base real. Las metas deberán acordarse antes de la aprobación.

**Apetito agotado:** detener y revisar. Reducir alcance conservando valor y seguridad, dividir el contrato, cancelar o renegociar explícitamente. Si se modifica un criterio aprobado, versionar y volver a pasar Intención. Nunca aprobar por excepción un cambio sin evidencias mínimas.

## 6. Ciclo de vida y puertas

```mermaid
flowchart TD
 A[Propuesta] --> B{Puerta 1: Intención}
 B -->|Ajustar| A
 B -->|Aprobada| C[Construcción humana y agentes]
 C --> D[Verificación independiente]
 D --> E{Puerta 2: Evidencia}
 E -->|Rechazo| C
 E -->|Aprobada| F[Publicación controlada]
 F --> G[Observación en producción]
 G --> H{Puerta 3: Valor}
 H -->|Alcanzado| I[Cierre y aprendizaje]
 H -->|Parcial o no alcanzado| J[Decidir ajustar, revertir o aceptar]
 H -->|Datos insuficientes| G
 J --> I
 J --> A
 I --> K[Actualizar Playbook]
 K --> A
```

| Puerta | Condición de paso | Firma |
|---|---|---|
| Intención | Problema, apetito, criterios, riesgos y medición definidos | Dueño de Intención |
| Evidencia | Criterios demostrados, controles superados y recuperación preparada | Verificador independiente; especialista si aplica |
| Valor | Resultado medido y decisión registrada | Dueño de Intención |

La Puerta de Valor ocurre típicamente entre una y cuatro semanas después del release; puede variar según la naturaleza del indicador. Un resultado no alcanzado no se considera éxito por el mero hecho de funcionar técnicamente. Se registra una decisión y, cuando procede, un nuevo contrato. Si hay datos insuficientes, fijar una nueva fecha y responsable. Para cambios regulatorios o de seguridad, el valor puede consistir en cumplimiento o reducción de exposición.

### Estados de un contrato

```mermaid
stateDiagram-v2
 [*] --> Propuesto
 Propuesto --> Aprobado
 Aprobado --> EnConstruccion
 EnConstruccion --> EnVerificacion
 EnVerificacion --> EnConstruccion: Rechazado
 EnVerificacion --> ListoPublicar: Evidencia aprobada
 ListoPublicar --> EnObservacion: Publicado
 EnObservacion --> Cerrado: Valor evaluado
 EnConstruccion --> Pausado: Bloqueo o apetito agotado
 Pausado --> Propuesto: Reformular
 Pausado --> Cancelado
 Propuesto --> Cancelado
 Cerrado --> [*]
 Cancelado --> [*]
```

## 7. Verificación basada en evidencia

Todo contrato requiere una relación explícita entre criterios y resultados de prueba. La evidencia debe corresponder al commit exacto que se despliega. Una modificación posterior que invalide la evidencia obliga a repetir los controles afectados y obtener nueva aprobación.

| Riesgo | Controles propuestos |
|---|---|
| Bajo | Prueba focalizada, revisión de código, controles automáticos básicos |
| Medio | Añadir integración, regresión relevante, validación funcional en staging |
| Alto | Añadir análisis de amenazas, permisos, rendimiento y compatibilidad según impacto |
| Crítico | Añadir aprobación especializada, pruebas de recuperación y autorización reforzada |

Checklist previo a publicación:

- [ ] Contrato aprobado y vigente.
- [ ] Criterios trazados a evidencias y revisados independientemente.
- [ ] Pruebas y controles de seguridad pertinentes superados.
- [ ] Datos de prueba autorizados o anonimizados.
- [ ] Impacto de cambios en datos, dependencias y permisos revisado.
- [ ] Plan de recuperación viable y observabilidad definida.
- [ ] Aprobación humana vinculada a la versión a desplegar.

```mermaid
flowchart LR
 A[Contrato CC y criterios CA] --> B[Commit y Pull Request]
 B --> C[CI: pruebas y controles]
 C --> D[Staging y evidencia]
 D --> E{Aprobación humana independiente}
 E -->|No| B
 E -->|Sí| F[Release identificado]
 F --> G[Telemetría y valor]
 G --> H[Aprendizaje versionado]
```

La cobertura de código es complementaria, no prueba suficiente del cumplimiento. Revisar pruebas negativas, límites, permisos y casos omitidos por los agentes. Para contratos críticos, separar la elaboración de pruebas de aceptación de la generación del código en la medida posible. Un modelo distinto tampoco garantiza independencia por sí mismo.

## 8. Arquitectura de agentes

Los agentes son capacidades lógicas; pueden ejecutarse con una sola herramienta o varias. No se exige un agente permanente por rol.

```mermaid
flowchart TD
 H[Dueño humano del contrato] --> O[Orquestador IVE]
 O --> A[Analista]
 O --> B[Arquitecto y UX]
 O --> C[Desarrollador]
 O --> D[QA]
 O --> E[Seguridad]
 O --> F[Documentación y evolución]
 A --> G[Contrato y evidencias]
 B --> G
 C --> G
 D --> G
 E --> G
 F --> G
 G --> V[Verificador humano independiente]
 V --> P[Publicación autorizada]
```

| Capacidad | Salida esperada |
|---|---|
| Analista | Criterios verificables, dudas y riesgos |
| Arquitectura / UX | Decisiones, interfaces y diseño |
| Desarrollo | Cambios pequeños y trazables |
| QA | Pruebas independientes y evidencia |
| Seguridad | Hallazgos y controles aplicables |
| Documentación | Bitácora, release notes y propuestas de aprendizaje |
| Orquestación | Estado, dependencias, bloqueos y consumo |

Política mínima: acceso de mínimo privilegio; secretos fuera de prompts y repositorios; prohibir datos sensibles en proveedores no autorizados; herramientas permitidas explícitamente; tratar entradas externas como no confiables; registrar herramientas, modelo y versión cuando sea posible; no permitir que los agentes modifiquen controles o autoaprueben releases. Los registros deben evitar guardar secretos o información personal innecesaria.

## 9. Operación del equipo y pulso

Configuración inicial para el equipo original de cuatro a cinco personas. Los valores son hipótesis a validar, no estándares universales.

| Parámetro | Valor inicial |
|---|---|
| Pulso de gobierno | Lunes, 45 minutos |
| Publicación | Martes y jueves; entrega continua controlada si el equipo demuestra capacidad |
| Contratos en construcción | 1 por desarrollador |
| Contratos esperando verificación | Máximo 3 |
| Capacidad de verificación | 20–30 %; un verificador principal y un respaldo |
| Reuniones | Hasta 3 horas por persona y semana como objetivo |
| Bitácora | Diaria, asíncrona: cerrado, próximo paso y bloqueo |

El pulso revisa evidencia y valor (20 min), riesgos y prioridades (15 min), aprendizaje (10 min). Al saturarse la cola, dejar de iniciar contratos y ayudar a verificar sin autoaprobar. El respaldo cubre ausencias y conflictos de independencia. Para equipos de seis a ocho, evaluar dos verificadores y una cola máxima inicial de cinco, ajustando por demanda real. Las urgencias pueden saltar la ventana, nunca la verificación.

### Capacidad de referencia: cinco personas, 40 horas semanales cada una

```mermaid
pie showData
 title Distribución semanal ilustrativa (200 horas)
 "Construcción y demás trabajo: 145 h" : 145
 "Verificación: 40 h" : 40
 "Reuniones: hasta 15 h" : 15
```

Con cinco personas, las reuniones originales de 4–8 h por persona representan 20–40 h semanales; con cuatro serían 16–32 h. La meta de 3 h ahorraría entre 5 y 25 h para cinco personas, respecto de ese rango. No implica automáticamente liberar las 40 h de verificación: es necesario reservar capacidad explícita. La distribución del gráfico es ilustrativa y no una medición del equipo.

## 10. Métricas de flujo, calidad, costo y valor

Medir tendencias del equipo; nunca comparar personas mediante estos indicadores. Levantar línea base antes de fijar objetivos definitivos.

| Indicador | Cálculo / unidad | Alerta inicial |
|---|---|---|
| Intención a producción | Tiempo entre aprobación y publicación; mediana y percentil 85 | Tendencia creciente |
| Espera de verificación | Tiempo acumulado en cola; mediana y P85 | Promedio mayor de 2 días como referencia |
| Retrabajo | Contratos devueltos por ambigüedad / verificados | Mayor de 20 % |
| Defectos escapados | Defectos detectables después de publicación, por severidad | Tendencia creciente |
| Reuniones | Horas por persona por semana | Mayor de 3 h |
| Fuera de apetito | Contratos que exceden límite / evaluables | Mayor de 25 % |
| Calidad de intención | Contratos con criterios aceptados sin reformulación / revisados | Establecer línea base |
| Aprobación inicial | Contratos aprobados en primera revisión / verificados | Tendencia decreciente |
| Cobertura de criterios | Criterios con evidencia válida / criterios aplicables | 100 % antes de publicación |
| Costo por contrato | Horas humanas valorizadas + IA + infraestructura atribuible | Comparar con apetito monetario |
| Consumo de IA | Costo, llamadas o tokens medibles por contrato | Exceso de presupuesto |
| Intervenciones humanas | Intervenciones por bloqueo o corrección, por tipo | Analizar causas, no minimizar indiscriminadamente |
| Deuda técnica | Hallazgos abiertos, antigüedad y severidad | Crecimiento sostenido |
| Valor alcanzado | Contratos con meta lograda / contratos con medición vencida y disponible | Establecer línea base; informar pendientes aparte |
| Fallos de cambios | Releases con incidente o reversión / releases | Tendencia creciente |
| Recuperación | Tiempo de restauración tras fallo de un cambio | Según criticidad |
| Esfuerzo de verificación | Horas de revisión y pruebas por contrato | Saturación sostenida |

No se asigna una puntuación agregada sin validar sus ponderaciones. El tablero inicial puede mostrar cuatro dimensiones: flujo, calidad, costo y valor; cada indicador debe enlazar a su evidencia.

## 11. Evolución y gestión del conocimiento

Mantener los cuatro artefactos originales (Contrato, Bitácora, Registro de riesgos y Playbook) y añadir evidencias y decisiones como registros vinculados, no como duplicación documental. El Playbook contiene Definition of Done, convenciones, políticas de IA, prompts, skills, arquitectura de referencia y lecciones. Cada retro registra una mejora o una decisión explícita de no cambiar nada. Las modificaciones de políticas de seguridad y aprobación requieren revisión humana independiente.

```mermaid
flowchart LR
 A[Resultados e incidentes] --> B[Pulso y análisis causal]
 B --> C[Propuesta de mejora]
 C --> D[Revisión humana]
 D --> E[Playbook, skills y pruebas versionados]
 E --> F[Aplicación en nuevos contratos]
 F --> A
```

## 12. Automatización e integración técnica

Propuesta futura de CLI; los comandos siguientes son diseño conceptual, no una herramienta ya implementada.

| Comando | Finalidad |
|---|---|
| `ive init` | Inicializar estructura y políticas |
| `ive discover` | Descubrir necesidades o diagnosticar legado |
| `ive foundation` | Revisar preparación del producto |
| `ive intent` | Crear y versionar contrato |
| `ive plan` | Definir implementación y pruebas |
| `ive build` | Ejecutar cambios autorizados |
| `ive verify` | Recopilar evidencias y resultados |
| `ive approve` | Registrar aprobación humana autenticada |
| `ive release` | Publicar exclusivamente versiones aprobadas |
| `ive value` | Registrar medición y decisión |
| `ive evolve` | Proponer mejoras al Playbook |
| `ive audit` | Comprobar trazabilidad y políticas |
| `ive status` | Consultar estado y bloqueos |
| `ive rollback` | Ejecutar recuperación autorizada |

```text
.ive/
  foundation/
  contracts/
  architecture/
  agents/
  skills/
  prompts/
  policies/
  evidence/
  risks/
  metrics/
  releases/
  evolution/
  playbook.md
```

Mantener un archivo por contrato con estado en metadatos, evitando copias contradictorias al moverlo entre carpetas. Evidencias grandes o sensibles se almacenan fuera del repositorio con referencias y acceso controlado.

Integración propuesta con GitHub: ramas protegidas, revisiones requeridas, comprobaciones CI obligatorias, invalidación de aprobación obsoleta, ambientes protegidos y registro del release. Los agentes no poseen permisos para saltarse las restricciones. La configuración concreta depende del repositorio y plan contratado. SDD y componentes de SSDD pueden reutilizarse para especificación, diseño e implementación sin imponer sprints dentro de IVE.

## 13. Modalidades y madurez

| Modalidad | Adaptación |
|---|---|
| IVE Solo | Automatización y revisor humano externo independiente para aprobar releases; sin revisor no se declara conformidad con el núcleo. |
| IVE Team | Roles rotativos, pulso y límites de cola; modalidad de referencia. |
| IVE Enterprise | Gobierno transversal, segregación de funciones y requisitos de cumplimiento. |
| IVE Legacy | Foundation incremental, inventario, línea base y reducción de riesgos. |

```mermaid
flowchart LR
 A[1 Controlado] --> B[2 Estandarizado] --> C[3 Automatizado] --> D[4 Medible] --> E[5 Evolutivo]
```

| Nivel | Evidencia para reconocerlo |
|---|---|
| 1 | Contratos y aprobaciones independientes en uso |
| 2 | Playbook, roles y trazabilidad consistente |
| 3 | Controles CI/CD y agentes con permisos delimitados |
| 4 | Métricas de flujo, costos, calidad y valor confiables |
| 5 | Mejoras versionadas con evaluación de resultados |

Los niveles son una propuesta de madurez acumulativa, no una certificación validada.

## 14. Piloto de adopción en cinco semanas

| Semana | Acción | Evidencia |
|---|---|---|
| 1 | Levantar línea base; revisión independiente y ventanas | Datos iniciales y política de publicación |
| 2 | Rotar Verificador y respaldo; bitácora; contratos piloto | Registro de rotación y evidencias |
| 3 | Contrato obligatorio para nuevos cambios y clasificación de riesgo | Contratos aprobados y trazables |
| 4 | Límites de cola, capacidad, controles CI y presupuesto de reuniones | Tablero y comprobaciones |
| 5 | Evaluar tendencias, problemas y resultados disponibles; ajustar Playbook | Informe de piloto y decisiones |

Durante la transición, registrar una intención mínima y criterios para todo cambio desde la primera semana; formalizar la plantilla en la tercera. No esperar cinco semanas para establecer la línea base. Mantener medición posterior de valor para contratos cuya fecha de evaluación supere el piloto.

### Calendario ilustrativo del equipo original

| Semana de 2027 | Verificador | Respaldo |
|---|---|---|
| 4 enero | Persona A | Persona B |
| 11 enero | Persona B | Persona C |
| 18 enero | Persona C | Persona D |
| 25 enero | Persona D | Persona E (o A si son cuatro) |
| 1 febrero | Persona E (o A) | Persona A (o B) |

Son posiciones de ejemplo, no asignaciones reales. Las fechas conservan la propuesta de calendario original.

## 15. Riesgos del marco

| Riesgo | Mitigación |
|---|---|
| Cola de verificación saturada | Límites, respaldo y revisión de capacidad |
| Contratos burocráticos | Plantillas proporcionales al impacto |
| Urgencias que evaden controles | Ruta urgente con verificación independiente |
| Pruebas de IA poco representativas | Revisar criterios, pruebas negativas y supuestos |
| Dependencia de un proveedor o modelo | Adaptadores y artefactos portables |
| Fuga de datos o abuso de herramientas | Clasificación, mínimo privilegio y controles de acceso |
| Incentivos perversos en métricas | Tendencias de equipo y revisión cualitativa |
| Valor difícil de medir | Indicador y método acordados antes de construir |
| Degradación arquitectónica | ADR, revisión de impacto y contratos de deuda técnica |
| Exceso de reuniones con clientes | Interlocutor y minuta breve; excepciones justificadas |
| Falsa independencia | Revisor competente distinto del constructor; escalamiento especializado |

## 16. Hoja de ruta del framework

```mermaid
flowchart LR
 A[0.1 Concepto original] --> B[0.2 Marco revisado]
 B --> C[0.3 Plantillas y agentes]
 C --> D[0.4 CLI y adaptadores]
 D --> E[0.5 GitHub y trazabilidad]
 E --> F[0.9 Pilotos]
 F --> G[1.0 Publicación open source]
```

Posibles extensiones no obligatorias: IVE Dashboard, integración GitHub, evaluación de madurez, protocolo de agentes, guía de seguridad y materiales de capacitación. Priorizar pilotos antes de construir toda la plataforma.

## 17. IVE en cinco minutos

**Problema:** el aumento de capacidad de generación de código puede superar la capacidad de especificación y revisión.

**Solución:** un Contrato de Cambio, tres puertas humanas (Intención, Evidencia, Valor), flujo continuo y aprendizaje versionado. La construcción es una actividad operativa entre Intención y Verificación, no un cuarto pilar.

**Para empezar:** documentar intención y criterios, impedir autoaprobaciones, reservar capacidad de revisión, establecer límites de cola y medir el tiempo y los defectos. Usar agentes como ejecutores y colaboradores, no como responsables finales.

**Propuesta al equipo:** un piloto de cinco semanas, con revisión independiente desde el primer día, un verificador y respaldo, dos ventanas de publicación inicialmente y un pulso semanal de 45 minutos. Ajustar en función de resultados.

## 18. Glosario

| Término | Significado |
|---|---|
| Apetito | Límite de inversión aceptable; ajusta el alcance |
| CC | Contrato de Cambio |
| CA | Criterio de aceptación |
| Foundation | Preparación incremental de las bases del producto |
| Puerta | Decisión humana registrada con criterios explícitos |
| Pulso | Cadencia de gobierno y aprendizaje |
| Evidencia | Resultado verificable asociado a una versión concreta |
| Playbook | Reglas y conocimiento operativo versionado |
| ADR | Registro de decisión arquitectónica |
| Release | Versión identificada y autorizada para producción |

## 19. Decisiones editoriales y validaciones pendientes

- Se consolidan los tres documentos originales en un documento maestro v0.2, conservando sus conceptos y añadiendo una sección breve para comunicación al equipo.
- Se mantienen nombre IVE y tres pilares; se propone usar IVE Framework para reducir ambigüedad con otras siglas, especialmente en Guatemala. No se ha comprobado disponibilidad de marca.
- Foundation, clasificación CC, matriz de roles, métricas, arquitectura de agentes, madurez y CLI son propuestas de extensión, no prácticas demostradas en pilotos.
- Se mantienen martes y jueves, 45 minutos y límites originales como configuración piloto, no reglas universales.
- Se conserva la independencia humana incluso en modalidad individual: las comprobaciones automáticas no sustituyen una aprobación independiente.
- Se adopta una carpeta única de contratos con estados en metadatos por simplicidad y trazabilidad.
- No se han validado empíricamente los umbrales ni implementado los comandos. No se realizó una revisión bibliográfica externa en esta edición.
- Los diagramas están escritos en Mermaid y requieren un visor compatible para renderizarse. El gráfico de capacidad representa un escenario ilustrativo, no datos observados.

**Documentos base:** Marco IVE: Intención, Verificación, Evolución; Marco IVE en 5 minutos; Marco IVE: propuesta para el equipo (10 de diciembre de 2026).
