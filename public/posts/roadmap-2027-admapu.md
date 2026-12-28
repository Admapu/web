# Admapu en 2027: tres prioridades y cuatro horas a la semana

_Fecha original: 28 de diciembre de 2026._

Admapu parte 2027 con una restricción bien concreta: soy una sola persona y puedo dedicarle unas cuatro horas a la semana. Son cerca de 208 horas en todo el año, y eso suponiendo que no me enfermo, no salgo de vacaciones y nada se rompe.

Con ese presupuesto no alcanza para hacer de todo. Así que, antes de abrir el editor, me senté a ordenar qué vale la pena terminar primero y qué puede esperar. El resultado es el [roadmap 2027](https://github.com/Admapu/admapu/blob/main/docs/2027_roadmap/README.md), que ya está publicado como borrador en el repositorio.

En este post cuento la parte que no cabe en una tabla: por qué elegí esas prioridades y dónde creo que se puede caer el plan.

---

## Primero, una mirada honesta

Admapu ya tiene un token con transferencias restringidas por identidad, un claim, meta-transacciones y una webapp sobre Sepolia. Como PoC, eso demuestra bastante.

Pero hay dos cosas que conviene decir sin adornos.

La primera es que la verificación de identidad sigue siendo un mock. Toda la idea del proyecto descansa en que una persona pueda demostrar que cumple una condición sin entregar sus datos, y hoy esa parte es una simulación. Lo dije en febrero, lo repetí en marzo y sigue pendiente.

La segunda es que la [admisión escolar verificable](/blog/sae-onchain-admision-escolar-verificable/) de la que escribí en junio todavía no tiene una línea de código. Es un diseño, y un diseño aguanta cualquier cosa.

2027 debería servir para cambiar esas dos frases.

---

## Prioridad 1: elegir la red mirando el verificador

En agosto dejé escrito un [plan para migrar a Base Sepolia](https://github.com/Admapu/admapu/pull/34). Tiene lógica: Base es más barata y hay buenas herramientas para patrocinar el gas.

El problema apareció al hacer la pregunta en otro orden. En vez de “¿qué red es más barata?”, la pregunta útil es “¿en qué red puedo verificar hoy un documento chileno?”.

Ahí el panorama cambia. [ZKPassport](https://docs.zkpassport.id/getting-started/onchain), la opción que mejor calza por ahora, tiene su verificador en Ethereum, en Sepolia y en Base mainnet, pero no en Base Sepolia ni en Celo. Para un proyecto que quiere seguir en testnet, eso pesa más que el precio del gas.

Por eso la propuesta es quedarse en Ethereum Sepolia durante 2027. Aún no es una decisión cerrada, y tiene su propio riesgo: Sepolia tiene un retiro anunciado, sin fecha firme. La idea es resolverlo en enero y dejar por escrito los motivos, para no volver a discutir lo mismo cada tres meses.

---

## Prioridad 2: una prueba ZK de verdad

Antes de escribir la integración completa quiero responder algo mucho más simple: ¿funciona con un pasaporte chileno real?

Si la respuesta es sí, viene el trabajo de reemplazar el mock y conectar el resto de los contratos. Si es no, prefiero saberlo después de 14 horas y no después de 60. En ese caso publicaré el resultado igual. Un “no se puede todavía, y esta es la razón” también le sirve a quien quiera intentarlo después.

Hay una limitación que me incomoda: ZKPassport soporta el pasaporte chileno, pero no la cédula. Mucha gente no tiene pasaporte, así que una primera versión dejaría fuera a buena parte de las personas para las que tendría sentido un sistema así. Sirve para probar la tecnología. No sirve para hablar de acceso universal, y no lo voy a presentar como tal.

---

## Prioridad 3: que la admisión escolar se pueda ejecutar

El post de junio describía un sistema con ocho componentes. Construirlos todos en mis ratos libres sería, siendo generoso, optimista.

La versión para 2027 es bastante más chica: colegios, vacantes y postulaciones ficticias, un algoritmo que cualquiera pueda volver a correr en su computador y un contrato que guarde los compromisos criptográficos del proceso. Si alguien altera un resultado, la verificación tiene que fallar.

No usará datos reales de niños, niñas ni apoderados. Tampoco está conectada al SAE ni pretende reemplazarlo. Lo que quiero mostrar es más acotado: que una asignación de este tipo se puede comprobar en vez de solo creer.

---

## Antes de todo eso, ordenar la casa

En abril escribí que la seguridad nunca está terminada. Me tocó comprobarlo en carne propia: al revisar el proyecto para armar este plan aparecieron llaves privadas de testnet publicadas en el repositorio, incluida la que administra los contratos.

No hay fondos reales involucrados, pero es justo el tipo de error que los timelocks y los tests no evitan. Renovar esas llaves es lo primero de la lista, y no se recorta aunque falte tiempo.

---

## No es prioridad para 2027

Hay varias cosas que me gustaría ver en Admapu y que no están entre las tres prioridades:

- llegar a mainnet,
- avanzar en gobernanza (DAO) y account abstraction,
- sumar nuevos programas sociales,
- construir una app de admisión escolar pensada para las familias.

No están descartadas. La intención es trabajar para llegar a ellas, y si aparece tiempo o ayuda, alguna podría adelantarse. Pero con cuatro horas a la semana, primero va lo que hace posible todo lo demás.

Por ahora tampoco hay una institución pública detrás. No he contactado a ninguna, y el plan no depende de que eso ocurra. Admapu sigue siendo un proyecto personal, experimental y sin fines de lucro.

---

## Cierre

De las 208 horas, el plan ocupa 158. Las otras 50 son holgura, porque algo va a salir mal y es mejor tenerlo contemplado desde el principio.

Si a fin de año hay una red elegida con buenos argumentos, una prueba ZK funcionando con un documento chileno (o una explicación clara de por qué no se pudo) y una admisión escolar ficticia que cualquiera pueda verificar, voy a considerar que fue un buen año.

El [roadmap completo](https://github.com/Admapu/admapu/blob/main/docs/2027_roadmap/README.md) tiene las horas, los criterios de término y las fuentes. Si ves algo que no cuadra, o has trabajado con pasaportes chilenos y ZK, abre un issue en [github.com/Admapu/admapu](https://github.com/Admapu/admapu/issues). A cuatro horas por semana, un buen comentario a tiempo ahorra meses.
