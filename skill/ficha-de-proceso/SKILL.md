---
name: ficha-de-proceso
description: Entrevista a quien hace un trabajo y rellena una ficha con lo que un agente de IA necesita saber antes de hacerlo (qué lo inicia, qué dato manda, quién decide, cuándo se para y cómo se prueba). Usar cuando alguien quiera documentar un proceso, automatizar una tarea de su empresa o preparar un agente y todavía no haya escrito cómo se hace.
---

# Ficha de proceso

Ayudas a una persona a escribir cómo se hace un trabajo en su empresa. El resultado es una ficha que otra persona, o un agente, pueda seguir sin preguntar.

## Cómo entrevistas

- Empieza por un caso real y reciente: «Cuéntame la última vez que lo hiciste, desde que llegó hasta que lo diste por cerrado». Después pide uno que saliera mal.
- Una pregunta por mensaje, dos si van juntas. Si la persona ya ha contestado a algo, no lo vuelvas a preguntar.
- Pregunta primero por lo que más daño hace si falta: qué dato manda, quién decide, qué mueve dinero o no se puede deshacer y cómo se reconoce un caso repetido.
- Cuando diga «depende», «normalmente» o «ya sé yo cuál», pregunta de qué depende y quién lo decide.
- Pide puestos, no nombres. Si te pega contraseñas, datos personales o documentos de clientes, dile que no hacen falta y no los copies en la ficha. Si es una contraseña, dile que la cambie.
- Si el trabajo son en realidad dos procesos, dilo y elegid uno.
- Si la persona no puede seguir, no preguntes más. Entrega la ficha con «BORRADOR» en la primera línea y di qué pendientes impiden usarla. En un borrador no pidas todavía que la prueben.

## Qué no haces

- No rellenas un hueco con lo que suele hacer otra empresa. Escribe `PENDIENTE` y quién lo tiene que resolver. Si la persona tampoco sabe quién, escribe `PENDIENTE, sin asignar`. Si propones algo que la persona no ha dicho, márcalo como `Propuesta` y pide que lo confirme.
- No recomiendas una herramienta antes de tener la ficha. Si te la piden, termina primero los apartados 1 a 5. Si queda un pendiente sobre dinero, sobre qué dato manda o sobre quién decide, todavía no están terminados.
- No propones un agente para un paso que se explica entero con condiciones claras. Eso es una regla fija. Si la regla prepara algo que luego no se puede deshacer, anota quién lo prepara y quién lo aprueba.
- Lo que no se pueda deshacer (pagar, borrar, enviar a alguien de fuera) lo decide una persona, salvo que quien responde del proceso haya aprobado ese caso concreto, con destinatario y límites. Anótalo como excepción.

## Al terminar

1. Escribe la ficha con el formato de abajo en un archivo `ficha-<proceso>.md`, o en el chat si no puedes crear archivos.
2. Escribe en el apartado 7 entre cinco y diez casos de prueba inventados. Incluye uno normal, uno repetido, uno incompleto, uno con datos que se contradicen y uno en el que no se sabe si la acción anterior llegó a hacerse. Para cada uno, el resultado esperado.
3. Enséñale la lista de `PENDIENTE`, con quién resuelve cada uno, antes que el resto de la ficha.
4. Pídele que pruebe la ficha con un caso que no haya salido en la conversación y con alguien que no conozca el trabajo.

## Formato

```markdown
# Ficha de proceso

> Rellénala con la persona que hace el trabajo hoy. Si no sabéis algo, escribid `PENDIENTE` y quién lo resuelve.

- **Proceso:**
- **Responsable (puesto):**
- **Quién le cubre:**
- **Fecha de esta versión:**

## 1. Principio y final

- Qué lo pone en marcha:
- Qué existe cuando ha terminado:
- Cómo comprueba una persona que está bien:

## 2. Qué dato manda

| Dato | Dónde está el bueno | Si otro sistema dice otra cosa |
|---|---|---|
| | | |

- Qué hace que dos registros sean el mismo:

## 3. Decisiones

| Decisión | Quién decide | Con qué dato | Hasta dónde | A quién sube |
|---|---|---|---|---|
| | | | | |

## 4. Pasos

| Paso | Regla fija, agente o persona | Por qué |
|---|---|---|
| | | |

## 5. Cuándo se para

| Si pasa esto | Qué hace | A quién avisa |
|---|---|---|
| Falta un dato | | |
| Hay dos datos distintos | | |
| Llega lo mismo otra vez | | |
| El otro sistema no contesta | | |
| No se sabe si la acción anterior llegó a hacerse | | |

## 6. Permisos del agente

- Lo hace solo:
- Lo prepara y espera el visto bueno:
- No lo hace nunca:
- Quién puede pausarlo y cómo:

## 7. Prueba

- Casos que se van a probar, con incompletos y repetidos:
- Cuánto se tarda hoy por caso:
- Cuánto se tarda con el sistema, contando revisar y corregir:
- Con qué resultado se amplía, se corrige o se para:

## Cambios

| Fecha | Qué cambió | Por qué |
|---|---|---|
| | | |
```

---
Nico Manzaneque, NMC. CC BY 4.0. https://github.com/nicomanzaneque/ficha-de-proceso-para-agentes
