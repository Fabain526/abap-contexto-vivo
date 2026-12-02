# ABAP Contexto Vivo

**El código ABAP dice qué hace. Nadie guarda por qué.**

Cada desarrollo Z nace de decenas de decisiones: lo que pidió el funcional, lo que se probó y no funcionó, el límite de un campo que alguien descubrió a golpes. Todo eso se pierde en correos, chats y en la cabeza del consultor. El siguiente programador (o la IA que algún día lea el sistema) "corrige" una de esas decisiones y vuelve a meter el error. Y el costo de consultoría se va en reconstruir lo que ya se sabía.

Esta es una propuesta abierta para que cada desarrollo viaje con su contexto, curado y sin datos del cliente, en un repositorio que puedan leer tanto personas como IA.

- **Explicación completa, chat con Claude y bitácora:** [página de la propuesta](https://claude.ai/artifact/MLxSLWAxKp81Hs5uWodV12)
- **Discusión:** la pestaña [Discussions](../../discussions) de este repositorio

## La idea en corto

1. **Una clave estable en cada objeto Z** que apunta a su contexto en el repositorio. Es un ID, no una URL, para que siga funcionando aunque el repositorio se mueva.
2. **Un repositorio de la empresa** con:
   - el código (gCTS o abapGit);
   - un `AGENTS.md` con las reglas y trampas vigentes;
   - las decisiones y los requerimientos, ya depurados;
   - resúmenes curados de las sesiones con IA.
3. **Un commit por cada transporte** que explique la decisión: `Transporte:`, `Requerimiento:`, `Decision:`, `Rechazado:`, `Asistido-por-IA:`.
4. **Un filtro contra filtraciones:** correos, usuarios, importes y códigos del cliente no entran nunca.

**Principio central:** el contexto se escribe como si hubiera salido a la primera. Se guarda lo vigente y lo que pidió el negocio, no los intentos fallidos. Si un intento dejó una lección, se convierte en regla.

## Cómo participar

| Categoría | Para qué |
|---|---|
| **Ideas** | Propuestas y mejoras a la idea |
| **Preguntas** | Dudas sobre la propuesta o sobre cómo aplicarla |
| **Experiencias** | Lo que ya haces o probaste: gCTS, ChaRM, Cloud ALM, documentación, IA |
| **Filtro de datos** | Qué no debe entrar nunca a un repositorio y cómo evitarlo |
| **Anuncios** | Avances y resúmenes de la discusión |

Periódicamente se revisan las discusiones para:

- conectar ideas parecidas ("esto se parece a lo que planteó @alguien en tal hilo; conviene que lo platiquen");
- integrar lo acordado en la bitácora de la página de la propuesta.

## Reglas

1. **Cero datos de clientes:** nada de nombres de empresas, usuarios SAP, correos, importes, códigos reales de proyecto ni capturas sin depurar. Usa ejemplos genéricos (`ZXX_...`, `XX-AAA-26-9XX`).
2. **Nada de código de clientes:** se discuten técnicas y patrones, no fuentes de un proyecto.
3. **Exactitud técnica:** si mencionas una tabla, campo, clase o función, que sea verificable. Si no estás seguro, dilo.
4. **Respeto:** se critican ideas, no personas.

## Autor

Propuesta de José Fabián Hernández, consultor SAP ABAP.
