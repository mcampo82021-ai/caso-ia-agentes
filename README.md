# Estudio de caso: un proyecto real llevado con agentes de IA

> **English summary.** Over several months of 2026, one person ran a small education business (a book, a website with a store and a dividend screener) with several AI tools, each in its own role:
> - **Claude Code** did engineering and server work;
> - **Codex** audited;
> - **Claude in a project chat** wrote drafts and checked facts.
>
> The case shows what made this workable:
> - roles by work area;
> - written reports as the contract between sessions;
> - a single writer for the shared status file and a lock for the only production server;
> - read-only agents;
> - a 12-step deployment skill;
> - a strict "NOT VERIFIED" rule instead of guessing.
>
> It also shows what did not work at first. A technical audit rejected the first version of the agent setup, because its "read-only" and "lock" guarantees were promises rather than technical controls.

## Contexto

[Sentido Inversor](https://sentidoinversor.com) es un proyecto de educación financiera en español: un libro sobre inversión en dividendos, una web con tienda y un screener en Python. Lo lleva una sola persona, la autora, que define el método y aprueba cada cambio. El trabajo técnico y de revisión lo hacen herramientas de IA, cada una con un papel distinto.

Dos resultados de este trabajo están en repositorios aparte: el [screener de dividendos en Python](https://github.com/mcampo82021-ai/screener-dividendos-python) y el [estudio de caso de la tienda WooCommerce](https://github.com/mcampo82021-ai/caso-woocommerce-sentido-inversor).

| Herramienta | Papel |
| --- | --- |
| Claude Code (terminal) | Ingeniería: código del screener, generador del libro, despliegues en el servidor por SSH, informes técnicos |
| Codex | Auditor externo: revisa el libro y el código, sin escribir en el proyecto |
| Claude (chat de proyecto) | Redacción, propuestas y verificación de lo que entregan las otras sesiones |
| La autora | Decide, aprueba por escrito y prueba lo que solo una persona puede probar, como abrir un PDF comprado |

## El problema

Con varias sesiones de IA trabajando sobre el mismo repositorio y **un solo servidor de producción, sin entorno de pruebas**, aparecieron problemas concretos:

- **Sesiones que se pisaban.** Una integró secciones del archivo de estado y pisó líneas que otra había escrito un rato antes.
- **Cifras que no cuadraban.** El libro, el código del screener y la página pública de umbrales decían cosas distintas sobre el mismo criterio.
- **Riesgo de romper el sitio** si dos sesiones desplegaban a la vez.
- **Afirmaciones de éxito sin comprobación,** o con una comprobación que no miraba lo que importaba.

## Cómo se organizó

### 1. Roles por frente

Un archivo de roles define cinco modos de trabajo: postulación a un fondo público, libro, web, redes y publicidad, y screener y cartera. Para cada modo fija el criterio de revisión, las fuentes válidas y el formato de entrega. Cada sesión lee primero su ficha.

### 2. Los informes como contrato entre sesiones

Toda tarea termina en un informe con fecha. El informe dice:
- qué se pidió, con la cita textual de la aprobación;
- qué se hizo y cómo se verificó;
- qué **no** se pudo verificar;
- cómo revertirlo.

La sesión siguiente parte del informe, no de la memoria de la anterior.

```mermaid
flowchart LR
    A[Autora: encargo] --> S[Sesión de IA]
    S --> I[Informe con fecha:<br/>alcance, cambios,<br/>verificación, límites,<br/>reversión]
    I --> A2[Autora: decide]
    I --> E[Índice de estado<br/>un solo escritor]
    E --> S2[Sesión siguiente]
    A2 --> S2
```

### 3. Un solo escritor y un candado

- **Un dueño por zona.** Libro, web y servidor, screener y coordinación tienen cada uno una sola sesión que los edita. Las demás solo leen esa zona.
- **Índice de estado con un único escritor.** Las otras sesiones proponen sus líneas en su informe y la sesión de coordinación las integra.
- **Candado del servidor.** Es un archivo local que crea la sesión que va a escribir en el servidor. Si ya existe, la sesión se detiene y avisa.
- **Comprobar antes de escribir, también en local.** Si un archivo cambió en disco desde que se leyó, se relee y se fusiona; nunca se sobrescribe.

### 4. Agentes de solo lectura

Se crearon tres agentes que revisan y no escriben:

| Agente | Revisa |
| --- | --- |
| Verificador de cifras | Cada número de un texto frente a su fuente primaria. Distingue el comunicado leído directamente del texto visto solo en un buscador, y recalcula lo calculable |
| Auditor web–libro | Que lo publicado diga lo mismo que el libro: términos, método y cifras |
| Revisor de anuncios | Cumplimiento: nada que parezca asesoría, sin promesas de rentabilidad, reglas de cada plataforma citadas con fecha |

Devuelven una tabla. La sesión dueña de la zona decide qué se guarda.

### 5. Habilidad de despliegue seguro

Los pasos que se repetían en cada informe de despliegue se reunieron en una sola habilidad, que cualquier sesión debe seguir para tocar el servidor:

```mermaid
flowchart TD
    P0[0. Aprobación escrita + candado] --> P1[1. Respaldo con sha256<br/>en servidor y local]
    P1 --> P2[2. Reemplazo exacto<br/>que aparece una sola vez]
    P2 --> P3{3. ¿El destino tiene<br/>el hash esperado?}
    P3 -->|No| ALTO[ALTO: no se escribe]
    P3 -->|Sí| P4[4. Hash de lo subido = local]
    P4 --> P5[5. Sintaxis: php -l, bash -n, ast.parse]
    P5 --> P6[6. Escritura atómica]
    P6 --> P7[7. Purga de caché]
    P7 --> P8[8. Verificación sin sesión]
    P8 --> P9[9. Límites de la verificación]
    P9 --> P10[10. Reversión escrita, sin ejecutar]
    P10 --> P11[11. Nada de rm; sin credenciales impresas;<br/>conteo de sesiones de administrador]
    P11 --> P12[12. Informe y commit por grupos]
```

### 6. NO VERIFICADO antes que una suposición

La regla más usada del proyecto: **lo que no se puede confirmar se escribe como NO VERIFICADO**, junto con lo que haría falta para confirmarlo. Se aplica a cifras, a pruebas que solo puede hacer la autora y a cosas que el agente no puede ver, como un archivo que la red de distribución recomprime.

### 7. Ciclo de trabajo

Para tareas largas se usó un ciclo **SPEC → BUILD → REVIEW**:
- la especificación fija un objetivo medible y una lista de comprobaciones, cada una con su comando;
- la revisión las ejecuta;
- si falla, se repite, con un máximo de 3 vueltas;
- un error irrecuperable detiene todo sin reintentar.

## Auditoría cruzada entre modelos

Dos ejemplos de un modelo revisando el trabajo de otro:

- **El libro.** Un modelo distinto del que lo editó lo auditó completo. Después, una sesión aparte debatió los **47 hallazgos** uno por uno, con un formato fijo:
  - qué afirmaba la auditoría;
  - la evidencia, separada en **hecho**, **cálculo** y lo comprobado de nuevo;
  - lo incierto, con la **opinión** marcada como tal;
  - una pregunta cerrada para la autora, con opciones.

  La autora decidió cada punto, y las correcciones se aplicaron por tandas con su propia verificación.
- **Código, web y libro.** Un documento comparó línea por línea los umbrales del libro, los del código del screener y los de la página pública. Encontró **7 contradicciones**, entre ellas un criterio de deuda que el código aplicaba distinto del libro. No corrigió nada: listó y dejó la decisión a la autora.

## Lo que no funcionó (y se dijo)

Una auditoría técnica del sistema de agentes, hecha en una sesión aparte de la que lo construyó, dio el veredicto **«No aprobado para producción»**. Los motivos:

- **«Solo lectura» era una instrucción, no una restricción.** Los agentes tenían acceso general a la terminal.
- **El candado coordinaba una sola copia local,** no equipos, clones ni procesos distintos.
- **Datos de configuración interpretados como código.** Un script los evaluaba sin escaparlos.
- **Ventanas entre comprobar un hash y escribir,** temporales predecibles y verificaciones hechas *después* de escribir.

**Lección:** una garantía escrita en un documento no es un control técnico. A la fecha de este estudio, el repositorio no deja constancia de que esos hallazgos se hayan corregido. Se presentan aquí como trabajo pendiente, no como resuelto.

## Resultados

- **Sin cifras inventadas en el libro, la web ni los anuncios.** Cada cifra se verifica contra su fuente, y lo no confirmado queda marcado como NO VERIFICADO.
- **Despliegues en un servidor sin entorno de pruebas** con un mismo protocolo: cada despliegue documentado dejó respaldo, verificación y reversión escrita.
- **Una reorganización completa del repositorio por frentes,** con respaldo congelado, commits por tema y una revisión de secretos antes de cada grupo. No se borró nada.
- **Contradicciones detectadas antes de que llegaran al lector,** gracias a la auditoría cruzada y a la comparación entre código, web y libro.

## Lecciones

1. **El informe es la memoria.** Una sesión nueva no recuerda nada; un informe con fecha, alcance y límites sí.
2. **Separar quién escribe de quién revisa.** Los revisores sin permiso de escritura no pueden «arreglar» de paso lo que deberían reportar.
3. **Un modelo audita mejor el trabajo de otro.** Pero la auditoría hay que debatirla, no aplicarla a ciegas: algunos hallazgos cambian de gravedad al reproducirlos.
4. **Las reglas escritas no sustituyen a los controles técnicos.** La auditoría del sistema de agentes lo mostró con ejemplos concretos.
5. **«No verificado» es una respuesta válida.** Es mejor que una cifra plausible sin fuente.

## Autora

Martha Campo · [sentidoinversor.com](https://sentidoinversor.com) · contacto@sentidoinversor.com

© 2026 Martha Campo. Todos los derechos reservados.
