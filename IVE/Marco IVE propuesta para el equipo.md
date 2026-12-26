# Marco IVE: propuesta para el equipo

Dec 10, 2026

## El problema

Nos falta tiempo para revisar, probar y controlar la calidad porque nadie es responsable de hacerlo. Todos desarrollamos, todos publicamos y todos vamos a todas las reuniones.

Somos 4 a 5 personas con unas 200 horas por semana en total. Las reuniones consumen entre 4 y 8 horas por persona, es decir 20 a 40 horas del equipo (10 a 20 % de la capacidad). Ese tiempo es justo el que falta para verificar.

La propuesta: **cada semana una persona verifica en lugar de desarrollar, nadie aprueba su propio trabajo y bajamos las reuniones a 3 horas por persona como máximo.**

## Las reglas

1. **Nadie aprueba su propio trabajo.** Todo cambio lo aprueba otra persona.
2. **Nadie publica directo.** Se publica solo martes y jueves, y solo lo que aprobó el Verificador de la semana. Todos proponemos, el Verificador libera.
3. **Límite de trabajo en curso.** Máximo 1 contrato activo por desarrollador y máximo 3 esperando verificación. Si hay 3 en espera, el siguiente que termine ayuda a verificar antes de empezar algo nuevo.
4. **Criterios antes de código.** Ningún trabajo empieza sin criterios de aceptación escritos (el Contrato de Cambio).

## La semana

El ritmo es semanal, con una sola reunión interna y dos ventanas de publicación.

| Día | Qué pasa | Quién |
| --- | --- | --- |
| Lunes | Reunión de equipo, 45 min: evidencia de la semana anterior (20), prioridades y contratos (15), retro rápida (10) | Todos |
| Martes | Ventana de publicación | Verificador |
| Jueves | Ventana de publicación | Verificador |
| Todos los días | Bitácora asíncrona en el canal: qué cerré, qué me bloquea (2 líneas) | Todos |

Reuniones con clientes: va el dueño del contrato y, como mucho, una persona más. Los demás se enteran por una minuta de 5 líneas en el canal.

| Reuniones por persona y semana | Hoy | Meta |
| --- | --- | --- |
| Internas | 3 a 5 h | 45 min |
| Con clientes | 1 a 3 h | 1 a 2 h, solo si eres dueño |
| **Total** | **4 a 8 h** | **3 h o menos** |

## Rotación de verificadores

Cada semana una persona es Verificador: no desarrolla funcionalidades nuevas, revisa, prueba en staging y libera. Con 5 personas eso equivale al 20 % de la capacidad, que es la reserva para calidad. A cada uno le toca una vez cada 4 o 5 semanas.

| Semana del | Verificador | Respaldo |
| --- | --- | --- |
| 4 ene 2027 | (nombre) | (nombre) |
| 11 ene 2027 | (nombre) | (nombre) |
| 18 ene 2027 | (nombre) | (nombre) |
| 25 ene 2027 | (nombre) | (nombre) |
| 1 feb 2027 | (nombre) | (nombre) |

El respaldo cubre si el Verificador está enfermo o en una reunión con cliente, y es el Verificador de la semana siguiente.

## Qué debe tener un cambio para publicarse

- [ ] Criterios de aceptación escritos antes de desarrollar
- [ ] Tests automatizados que prueban esos criterios (los agentes pueden generarlos; el Verificador revisa que prueben lo importante)
- [ ] Prueba manual en staging con datos parecidos a los reales
- [ ] Revisión básica de seguridad, manejo de errores y rendimiento
- [ ] Plan para deshacer el cambio si falla

**Urgencias:** una urgencia real de un cliente puede saltarse la ventana de publicación, pero nunca la verificación. El Verificador la prioriza y la revisa ese mismo día.

## Cómo empezamos

1. **Semana 1:** nadie aprueba lo suyo + ventanas de publicación martes y jueves.
2. **Semana 2:** primer Verificador + bitácora asíncrona en lugar de la daily.
3. **Semanas 3 y 4:** límites de trabajo en curso + presupuesto de reuniones.
4. **Semana 5:** retro de la adopción: qué ajustamos, qué quitamos.
