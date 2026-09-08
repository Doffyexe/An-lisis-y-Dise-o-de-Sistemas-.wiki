# Capítulo 6 — Análisis de un Sistema

> **Fuente:** Dathan, B. & Ramnath, S. (2015). *Object-Oriented Analysis, Design and Implementation*, Cap. 6: "Analysing a System". Springer, Undergraduate Topics in Computer Science.
>
> **Caso de estudio del capítulo:** un sistema para administrar una **biblioteca pequeña** (préstamo y devolución de libros, registro de miembros, reservas, consultas).

---

## Índice

- [0. Introducción del capítulo](#0-introducción-del-capítulo)
- [6.1 Panorama de la fase de análisis](#61-panorama-de-la-fase-de-análisis)
- [6.2 Etapa 1: Recolección de requerimientos](#62-etapa-1-recolección-de-requerimientos)
  - [6.2.1 Introducción al caso de estudio: la biblioteca](#621-introducción-al-caso-de-estudio-la-biblioteca)
- [6.3 Especificación de requerimientos funcionales](#63-especificación-de-requerimientos-funcionales)
  - [6.3.1 Análisis de casos de uso](#631-análisis-de-casos-de-uso)
  - [Reglas de negocio y su relación con los casos de uso](#reglas-de-negocio-y-su-relación-con-los-casos-de-uso)
  - [Guías para escribir casos de uso](#guías-para-escribir-casos-de-uso)
- [6.4 Definición de clases conceptuales y relaciones](#64-definición-de-clases-conceptuales-y-relaciones)
  - [Cómo encontrar las clases correctas](#cómo-encontrar-las-clases-correctas)
- [6.5 Uso del conocimiento del dominio](#65-uso-del-conocimiento-del-dominio)
- [6.6 Discusión y lecturas adicionales](#66-discusión-y-lecturas-adicionales)
- [6.7 Ejercicios: ideas que suelen evaluarse](#67-ejercicios-ideas-que-suelen-evaluarse)
- [Chuleta rápida para el quiz](#chuleta-rápida-para-el-quiz)
- [Enunciado propuesto: diagrama de clases de la biblioteca](#enunciado-propuesto-diagrama-de-clases-de-la-biblioteca)

---

## 0. Introducción del capítulo

**Idea central:** los capítulos 6, 7 y 8 recorren el proceso completo del desarrollo orientado a objetos —**análisis → diseño → implementación → refactorización**— usando siempre el mismo ejemplo: una biblioteca que presta libros a sus miembros.

### Puntos clave

| Fase | Pregunta que responde | Capítulo |
|---|---|---|
| Análisis | **¿Qué debe hacer el sistema?** | Cap. 6 |
| Diseño | **¿Cómo lo va a hacer?** (partes, responsabilidades, lenguaje, plataforma, paquetes) | Cap. 7 (1.ª parte) |
| Implementación | Detalles de bajo nivel, características del lenguaje | Cap. 7 (2.ª parte) |
| Refactorización | ¿Mi diseño *sí* es orientado a objetos? Reglas para detectar y corregir errores comunes | Cap. 8 |

- En análisis el foco es **qué** debe hacer el sistema, **sin importar la metodología** ni la tecnología.
- El trabajo lo realiza un equipo de analistas; el resultado se documenta en la *Especificación de Requerimientos* (o *System Requirements*).
- El **producto final del análisis** es un **modelo conceptual** que: (1) describe la funcionalidad, (2) identifica las entidades conceptuales y (3) registra la naturaleza de las asociaciones entre ellas.
- La **refactorización** normalmente se presenta como técnica para mejorar código existente, pero también sirve para **revisar el diseño antes de implementarlo**.
- El libro deliberadamente **omite** temas de ingeniería de software y gestión de proyectos (por ejemplo, marcos ágiles) y usa **UML solo en la medida necesaria**, no de forma exhaustiva.

### En el ejemplo de la biblioteca

El sistema es intencionalmente simple: prestar libros a los miembros, recibirlos de vuelta, consultar, registrar miembros y llevar la traza de esas transacciones. Nada de multas ni de reportes gerenciales.

---

## 6.1 Panorama de la fase de análisis

**Idea central:** el análisis responde a una sola pregunta básica: **¿qué debería hacer el sistema?**

### Puntos clave

- El enfoque "de estudiante" (el profesor escribe los requerimientos, el alumno diseña, codifica y entrega) **no sirve** para proyectos de la vida real, por cuatro razones:
  1. Los sistemas reales son **mucho más grandes** en alcance y tamaño.
  2. Los requerimientos son **complejos y ambiguos**.
  3. Hay **mucho dinero** involucrado.
  4. Las **fechas límite son críticas** ("¡los usuarios son más quisquillosos que los profesores!").
- Igual que en el aula, siempre hay **dos partes**: la **comunidad de usuarios** (que necesita el sistema) y el **equipo de desarrollo**.
- El proceso se divide en **tres actividades**:
  1. **Recolectar los requerimientos** (entrevistas, lectura de documentación existente).
  2. **Documentar con precisión** la funcionalidad requerida.
  3. **Desarrollar un modelo conceptual**: listar las clases conceptuales y sus relaciones.
- ⚠️ **Estas actividades NO ocurren necesariamente en ese orden.** Son **iterativas y solapadas**: al documentar se descubren huecos que obligan a volver a recolectar información. Se presentan como secuencia solo por razones pedagógicas.

---

## 6.2 Etapa 1: Recolección de requerimientos

**Idea central:** definir *qué* debe hacer el sistema nuevo. Es la etapa más crítica, porque **un error aquí produce el sistema equivocado**, y corregirlo después de implementado es **caro**.

### Por qué los requerimientos salen incompletos o erróneos

1. **El cliente no tiene claro qué quiere:** es difícil imaginar el funcionamiento de un sistema que aún no existe. Solo al usar una aplicación se descubren su poder y sus limitaciones.
2. **El cliente no tiene la habilidad técnica** para saber qué puede y qué no puede entregar la tecnología.
3. **El cliente conoce demasiado bien su negocio:** asume conocimiento en el analista o se salta los "detalles obvios".

### Cómo se obtienen

Interactuando con el **cliente** (quien paga) y con la **comunidad de usuarios** (quien usará el sistema a diario), mediante **entrevistas, encuestas, observación y estudio de manuales existentes**.

### Clasificación de los requerimientos

| Tipo | Definición | Ejemplos |
|---|---|---|
| **Funcionales** | Describen la **interacción** entre el sistema y sus usuarios, y entre el sistema y otros sistemas que le suministran o reciben datos. | "Debe ser posible imprimir cheques selectivamente"; "los cheques se imprimen cada dos semanas" |
| **No funcionales** | **Todo lo demás**: tiempo de respuesta, usabilidad, exactitud. También restricciones al desarrollo: hardware/software específico, presupuesto y tiempo. | "La recuperación de la BD no debe tardar más de una hora"; "el sistema debe implementarse en C++" |

> 💡 **Pregunta típica de quiz:** clasificar requerimientos en funcionales vs. no funcionales (ejercicio 9 del capítulo).

- Antes del ciclo de desarrollo existe una fase previa de **concepción y planificación inicial**: el cliente ya determinó que existe una necesidad, y el negocio tiene un **dominio con su propia jerga**.

### 6.2.1 Introducción al caso de estudio: la biblioteca

Se asume que los desarrolladores reciben un documento que describe cómo se conduce el negocio, expresado como una lista de **procesos de negocio** (*business processes*):

| # | Proceso de negocio | Detalle relevante |
|---|---|---|
| 1 | **Registrar nuevos miembros** | La persona aporta nombre, teléfono y dirección; la biblioteca le asigna un **ID único** |
| 2 | **Agregar libros a la colección** | Se guarda título, nombre del autor y un **ID único** generado por el empleado según un sistema estándar de clasificación. Se asume **un solo autor por libro** |
| 3 | **Prestar un libro a un miembro** | El usuario se identifica ante el *clerk*; se pueden prestar **varios libros en una sola transacción** |
| 4 | **Registrar la devolución** | El sistema marca el libro como "no prestado"; si hay una reserva, **recuerda al empleado apartar el libro** |
| 5 | **Retirar libros de la colección** | Por desgaste, desinterés u otras razones |
| 6 | **Imprimir las transacciones de un usuario** | Interacciones (préstamos, devoluciones) de un usuario en una fecha dada |
| 7 | **Colocar / quitar una reserva (*hold*)** | Se aporta ID del libro, ID del usuario y la cantidad de días tras los cuales ya no se necesita. **No se puede reservar un libro que no está prestado** |
| 8 | **Renovar libros** | El sistema muestra los libros pertinentes, el usuario selecciona y el sistema informa el resultado |
| 9 | **Notificar disponibilidad** | Una vez al final del día: el empleado ingresa el ID de cada libro apartado y el sistema devuelve nombre y teléfono del siguiente usuario en la fila |

Además, tres requerimientos **no relacionados con el negocio de una biblioteca** pero esenciales:

- Comando para **guardar** los datos a largo plazo.
- Comando para **cargar** los datos desde almacenamiento.
- Comando para **salir** de la aplicación (preguntando antes si se desean guardar los datos).

> 🔎 **Nota de los autores:** el sistema es deliberadamente simplista (una biblioteca real tendría multas, reportes, autoservicio). La simplificación busca **reducir detalle innecesario** para enfocarse en el *proceso de desarrollo*.

---

## 6.3 Especificación de requerimientos funcionales

**Idea central:** el documento de especificación de requerimientos funciona como un **contrato** entre usuarios y desarrolladores.

### Puntos clave

- Elimina confusiones sobre las expectativas al momento de entregar el sistema.
- Le dice a los **diseñadores** cuál es la funcionalidad esperada.
- El propio acto de documentar con precisión **revela errores y omisiones**.
- La técnica aceptada para lograrlo es el **análisis de casos de uso**.

### 6.3.1 Análisis de casos de uso

Un **caso de uso** es una **narrativa** que describe la secuencia de eventos (acciones) de un **agente externo (actor)** que usa el sistema para completar un proceso.

- Tiene **dos o más partes**: los agentes que interactúan y el sistema mismo.
- 🔑 **En la biblioteca, los miembros NO usan el sistema directamente**: reciben el servicio a través del personal (*clerk*). Por eso **el actor es el empleado de la biblioteca**, incluso en el préstamo de libros.
- Se escriben en **formato de dos columnas**: izquierda = acciones del actor, derecha = respuestas del sistema.

#### El menú del sistema (lista de formas de uso)

```
 1. Agregar un miembro          8. Procesar reservas
 2. Agregar libros             9. Renovar libros
 3. Prestar libros            10. Imprimir transacciones de un miembro
 4. Devolver libros           11. Guardar datos en disco
 5. Retirar libros            12. Recuperar datos de disco
 6. Colocar una reserva       13. Salir
 7. Quitar una reserva
```

Hay **requerimientos implícitos** asociados: por ejemplo, al prestar un libro el sistema debe **emitir la fecha de vencimiento** para que el empleado la selle.

#### Los cinco aspectos que ilustra el caso de uso *Register New Member*

1. **Todo caso de uso tiene un nombre.**
2. **Debe representar una actividad de tamaño razonable.** No toda acción es un caso de uso — ejemplo extremo: *sellar la fecha de vencimiento en el libro* **no** es un caso de uso. Un caso de uso es un proceso **de punta a punta** que captura un proceso de negocio.
3. **El primer paso describe el evento del "mundo real" que dispara el intercambio.** Sirve para verificar que todos los eventos externos fueron atendidos.
4. **No especifica CÓMO se implementa la funcionalidad** (ni cómo el empleado ingresa los datos, ni qué componentes de software existen).
5. **No cubre todas las situaciones posibles.** Describe solo el **flujo principal** (*main flow*); las desviaciones por errores y excepciones no se detallan.

#### Casos de uso desarrollados en el capítulo

| Caso de uso | Detalle distintivo |
|---|---|
| **Register New Member** | El sistema genera un ID (que no es un número en sentido literal, igual que los números telefónicos) y hace eco de nombre, dirección, teléfono e ID |
| **Adding New Books** | Proceso **repetitivo** capturado con un *go-to*: "si la respuesta es afirmativa, el sistema vuelve al paso 3". El analista **no especifica cómo se genera el identificador**: es tarea del actor |
| **Book Checkout** | Versión inicial con dos defectos: no dice cómo se calculan las fechas de vencimiento, ni qué hacer si algo falla (persona no es miembro, ID de libro inválido) |
| **Book Checkout (revisado)** | Valida el ID de usuario en el paso 5 y en el paso 7 verifica que el libro sea prestable (**Regla 2**) y genera la fecha de vencimiento (**Regla 1**) |
| **Return Book** | Si hay una reserva sobre el libro, esa información se imprime para uso posterior del empleado |
| **Removing Books** | Aplica la **Regla 3**; se contempla que la eliminación **pueda fallar** con un mensaje significativo |
| **Member Transactions** | El sistema **no imprime**, solo despliega; se asume que la plataforma subyacente aporta la impresión. Muestra tipo de transacción y título |
| **Place a Hold** | Verifica identificadores y la **Regla 6** |
| **Remove a Hold** | Elimina la reserva "si tal reserva existe" |
| **Process Holds** | Devuelve nombre y teléfono del **primer miembro con una reserva no vencida** |
| **Renew Books** | El sistema muestra el título de **cada** libro prestado y pregunta si se renueva (**Regla 4**) |

#### Las reglas de negocio de la biblioteca (Tabla 6.4)

| Regla | Enunciado |
|---|---|
| **Regla 1** | La fecha de vencimiento es **un mes** desde la fecha de emisión |
| **Regla 2** | **Todos** los libros son prestables |
| **Regla 3** | Un libro es **removible** si **no está prestado** y **no tiene reservas** |
| **Regla 4** | Un libro es **renovable** si **no tiene reservas** |
| **Regla 5** | Cuando se devuelve un libro con reserva, se **notifica al miembro** correspondiente |
| **Regla 6** | Las reservas **solo** pueden colocarse sobre libros que **están actualmente prestados** |

> 💡 **Por qué existen las reglas:** meter el cálculo de la fecha de vencimiento dentro del caso de uso lo volvería **desordenado y difícil de entender**. Una regla de negocio puede aplicar a **uno o varios** casos de uso.

#### Sobre el caso *Process Holds* (cohesión temporal)

Una vez impresa la información de contacto, se asume que la biblioteca contactará al miembro. Si el miembro no llega a tiempo, se contacta al siguiente. **Eso no se incluye en el caso de uso**, porque el sistema quedaría esperando la respuesta del usuario por un período largo; en su lugar, simplemente **se vuelve a procesar la reserva** sobre ese libro.

### Reglas de negocio y su relación con los casos de uso

Las reglas de negocio son **los detalles mediante los cuales un negocio implementa su estrategia**. Se clasifican en **cuatro categorías**:

| Categoría | Qué explica | Ejemplo en la biblioteca |
|---|---|---|
| **Definicionales** (*definitional*) | Qué significa una palabra en el contexto del negocio | "*Libro*" se refiere a un libro **propiedad de la biblioteca** |
| **Factuales** (*factual*) | Cosas básicas de la operación; cómo se conectan los términos | "Los libros se prestan a los miembros"; "los miembros pueden colocar reservas sobre libros" |
| **Restricciones** (*constraints*) | Condiciones específicas que gobiernan cómo pueden conectarse los términos | "Las reservas solo pueden colocarse sobre libros actualmente prestados" |
| **Derivaciones** (*derivations*) | Conocimiento **deducible** de hechos y restricciones | De "el saldo no puede ser menor que cero" se deriva que un retiro mayor al saldo falla |

- ⚠️ **Al escribir casos de uso interesan principalmente las restricciones y las derivaciones**, que van **en línea** con la lógica del caso de uso (citando la regla o mencionando que el sistema responderá conforme a ella).
- Existen además **reglas implícitas** que permean todo el sistema, como la **validación de datos de entrada** (p. ej., validar un código postal contra una base de datos). Estas **no pertenecen a los casos de uso**: se colocan en las **clases que almacenan** ese dato, porque especifican **propiedades de un dato**, no cómo se conectan las entidades.

### Guías para escribir casos de uso

- Un caso de uso debe **aportar valor** a un actor o al negocio → por tanto **todo caso de uso tiene al menos un actor**. Las funciones que no aportan valor son solo **pasos dentro** de un caso de uso.
- **Cohesión funcional:** encapsulan **un único servicio** del sistema.
- **Cohesión temporal:** aplica al marco de tiempo. Como la notificación de una reserva ocurre **después de un retraso**, no se combina con la devolución. Otro ejemplo: registrar a un estudiante y **facturarle** son casos de uso separados.
- Si hay **múltiples actores**, cada uno debe participar en **al menos uno** (típicamente varios) casos de uso. Si la biblioteca permitiera autoservicio, "miembro" sería otro actor.
- El modelo es un **conjunto** de casos de uso: **no hay relación entre casos de uso individuales**.
- Las **condiciones de salida excepcionales no se manejan** (si el sistema se cae a la mitad, no se describe qué hacer).
- Se escriben **desde el punto de vista del actor, en voz activa**.
- Describen un **escenario**: el resultado visible, sin otros requerimientos impuestos al sistema.
- **Cambian a lo largo del análisis**: pueden fusionarse, agregarse o eliminarse en cualquier momento.

---

## 6.4 Definición de clases conceptuales y relaciones

**Idea central:** último gran paso del análisis. Determinar las **clases conceptuales** y establecer sus **relaciones**. En la biblioteca, las clases centrales son **miembros** y **libros**; el hecho de que los miembros toman prestados libros establece una relación.

### Cuatro justificaciones de este paso

1. **Facilitar el diseño** — los diseñadores necesitan saber qué clases definir, qué objetos crear y cómo interactúan.
2. **Conocimiento agregado** — los casos de uso **no especifican completamente** el sistema; el diagrama de clases llena huecos.
3. **Reducción de errores** — obliga a mirar el sistema con más cuidado, y el resultado puede mostrarse al cliente para que verifique.
4. **Documentación útil** — introduce rápidamente el sistema a personal nuevo de diseño, implementación o mantenimiento.

### La técnica usada: extraer los sustantivos

Se examinan los casos de uso y se **seleccionan todos los sustantivos**. Del caso *Register New Member* salen:

> customer, application form, customer's name, address, phone number, clerk, request, system, data, identification number, member, user, member information, member's name

⚠️ **Advertencia:** los lenguajes naturales son **imprecisos** y aparecen **sinónimos**. La depuración:

| Sustantivo | Destino | Razón |
|---|---|---|
| **customer** | ❌ eliminado | Se convierte en *member*: es un sinónimo |
| **user** | ❌ eliminado | La biblioteca llama *users* a los miembros: sinónimo |
| **application form**, **request** | ❌ eliminados | El formulario es un artefacto externo de recolección; *request* es solo un ítem del menú. Ninguno es parte de las estructuras de datos |
| **customer's name, address, phone number** | ➡️ atributos | Serán **campos** de la clase `Member` |
| **clerk** | ❌ eliminado | Es solo un **agente** que facilita el funcionamiento: **no tiene representación en software** |
| **identification number** | ➡️ atributo | Pasa a ser parte del miembro |
| **data**, **information** | ➡️ atributos | Se almacenan como parte del miembro |
| **system** | ✅ clase | Implica una clase conceptual que representa **todo el software**: la llamamos **`Library`** |
| **member** | ✅ clase | Entidad compuesta que califica como clase |

### Las clases conceptuales resultantes

| Clase | Atributos |
|---|---|
| `Library` | *(sin atributos ni métodos por ahora — solo se anota su existencia)* |
| `Member` | `name`, `address`, `phone`, `id` (generado por el sistema) |
| `Book` | `id`, `title`, `author` |

> Convención UML: rectángulo con el **nombre de la clase arriba**, una línea debajo, y los **atributos** listados bajo esa línea.

### Las asociaciones

| Asociación | Entre | Multiplicidad | Origen |
|---|---|---|---|
| *maintains a collection of* | `Library` — `Member` | **1 — \*** | El caso de uso dice que el sistema "recuerda información sobre el miembro" |
| *maintains a collection of* | `Library` — `Book` | **1 — \*** | Una biblioteca tiene cero o más libros ("normalmente esperarías al menos uno, ¡pero nuestro diseño no se arriesga!") |
| **Borrows** | `Member` — `Book` | **1 — \*** (uno a muchos) | En un instante dado un libro puede estar prestado a **un** miembro, y un miembro puede tener **cualquier número** de libros |
| **Holds** | `Member` — `Book` | **\* — \*** (muchos a muchos) | Varios usuarios pueden reservar un libro y un usuario puede reservar varios libros |

#### Asociaciones estáticas vs. dinámicas

- **Estáticas** = permanentes.
- **Dinámicas** = **cambian como resultado de las transacciones** registradas por el sistema. Típicamente **se asocian con verbos** (*Borrows*, *Holds*).

#### 🔑 El diagrama dice MÁS que el caso de uso

El caso de uso *Issue Book* **no** decía cuántos libros puede prestar un usuario. Al obligarnos a **poner etiquetas en los dos extremos** de la asociación, **capturamos información faltante**: aquí se declara que **no hay límite** y que **dos usuarios no pueden prestar el mismo libro al mismo tiempo**.

> Recordatorio: una asociación **no implica** que los objetos estén siempre enlazados — puede ocurrir que ningún libro esté prestado.

#### Clases de asociación (información propia de la relación)

Una relación entre dos entidades a veces trae **información adicional relevante solo en el contexto de esa relación**:

| Clase conceptual | Atributo | Significado |
|---|---|---|
| `Borrows` | `dueDate` | Fecha en que el libro debe devolverse |
| `Holds` | `date` | Fecha después de la cual el libro ya no se necesita |

Ambas se **adjuntan a la línea** que representa la asociación correspondiente.

### ⚠️ Advertencia final de la sección

> Las clases conceptuales **no dicen de ninguna manera cómo se va a almacenar o acceder la información**. Esas decisiones se **difieren al diseño e implementación**. Puede que algunas clases conceptuales tengan realización física, **otras desaparezcan** y su información quede distribuida como campos en varias clases. Por ejemplo, `dueDate` podría guardarse como campo del libro, o como un objeto separado con referencias al libro y al usuario. **El diagrama de clases conceptual es simplemente eso: conceptual.**

### Cómo encontrar las clases correctas

Encontrar las clases correctas **no es trivial** y es un **proceso iterativo**: se parte de un conjunto de clases, se completa un diseño conceptual y al recorrer las implementaciones de los casos de uso se **descartan** unas y se **agregan** otras. La familiaridad con **patrones de diseño** ayuda.

**Reglas prácticas y advertencias:**

- ❌ **No construir clases alrededor de funciones.** Si la descripción de la clase empieza con "*Esta clase realiza…*", probablemente hay un problema. Si el nombre es **imperativo** (`print`, `parse`), o la clase o el nombre están mal.
- Una clase **usualmente tiene más de un método**; si tiene uno solo, probablemente es un método que debería ir adherido a otra clase.
- ❌ **No formar jerarquías de herencia demasiado pronto**, salvo que exista una taxonomía preexistente (la herencia es una relación entre **abstracciones bien entendidas**).
- ⚠️ Desconfiar de clases **sin métodos** (o solo con métodos de consulta). Casos legítimos: (i) representar objetos del mundo exterior, (ii) encapsular facilidades, constantes o variables compartidas, (iii) clases aplicativas que describen objetos **no modificables** (p. ej., `Integer` en Java genera enteros nuevos pero no permite modificarlos).
- ✅ **Propiedades de la clase ideal:** (i) una abstracción claramente asociada, que debe ser una **abstracción de datos** (no de procesos); (ii) un **sustantivo/adjetivo descriptivo** como nombre; (iii) un conjunto **no vacío** de objetos en tiempo de ejecución; (iv) consultas y comandos; (v) propiedades abstractas describibles como **precondiciones, poscondiciones e invariantes**.

---

## 6.5 Uso del conocimiento del dominio

**Idea central:** el **análisis de dominio** es el proceso de analizar sistemas de aplicación relacionados dentro de un dominio para **descubrir qué es común entre ellos y qué es variable**.

### Puntos clave

- En lugar de mirar el problema **desde cero**, se aplica conocimiento previo de sistemas similares para **acelerar** la creación de especificaciones, diseño y código. **Meta principal: la reutilización (*reuse*).**
- **Cualquier área** en la que se desarrolle software califica como dominio: bibliotecas, reservas de hotel, matrícula universitaria.
- Un dominio puede **dividirse en subdominios interrelacionados** (universidad = gestión de cursos + admisiones + planillas…), lo que lo vuelve complejo por las interacciones entre ellos.

### Qué hay que conocer del dominio "bibliotecas"

1. **El entorno, clientes y usuarios:** las bibliotecas tienen **ítems prestables** (libros, CDs, publicaciones periódicas); sus clientes son **miembros**; **compran libros a editoriales**.
2. **Terminología única del dominio:** por ejemplo, el sistema de clasificación **decimal Dewey (DDC)**.
3. **Tareas y procedimientos que se ejecutan actualmente:**
   - Los miembros pueden **prestar** ítems.
   - Algunos ítems son **solo de referencia** y no pueden prestarse.
   - Los miembros pueden colocar **reservas**.
   - Los miembros **pagan una multa** si devuelven después de la fecha de vencimiento.

> 🔑 Una de las **actividades mayores** del análisis de dominio es **descubrir las reglas de negocio** a las que todo sistema correcto de ese dominio debe conformarse.

- **Fuentes del conocimiento:** encuestas, aplicaciones existentes, reportes técnicos, manuales de usuario.
- **Costo/beneficio:** hay que invertir un **esfuerzo significativo antes** de abordar el problema específico, pero después los productos (especificaciones, diseños, código, datos de prueba) se **reutilizan en cualquier número de aplicaciones** del dominio, reduciendo **tiempo y costo** de desarrollo.

---

## 6.6 Discusión y lecturas adicionales

- Obtener la especificación de requerimientos es parte de una **"fase de planificación y elaboración"** mayor, que incluye concepción inicial, investigación de alternativas, planificación y presupuesto. Sus productos: el **Plan** (cronograma, recursos, presupuesto), un **reporte de investigación preliminar**, la **especificación de requerimientos**, un **glosario** del vocabulario del dominio y quizá un modelo conceptual preliminar.
- El **modelado de casos de uso** es una de las técnicas del campo más amplio del **modelado de uso** (*usage modeling*), que emplea: **casos de uso esenciales, casos de uso de sistema, diagramas UML de casos de uso, historias de usuario y features**.
- Lo visto en el capítulo son **casos de uso esenciales**: tratan **solo la tarea de negocio fundamental**, sin traer cuestiones tecnológicas.
- Verificar que los casos de uso **cubren todos los procesos de negocio** es no trivial: eso corresponde al **modelado de procesos de negocio**, que usa **diagramas de flujo de datos, flowcharts y diagramas de actividad UML**.
- **No existe una técnica prescrita** que el diseñador deba seguir a toda costa. Hay debate: algunos ven las metodologías OO como un **cambio revolucionario**; otros argumentan que son **una elaboración del diseño estructurado**.

---

## 6.7 Ejercicios: ideas que suelen evaluarse

- **Ej. 1** — Modificar *Issue Book* para que las transacciones se muestren **una sola vez al final**.
- **Ej. 8** — *Explique por qué los errores en la etapa de análisis son los más caros de corregir.*
- **Ej. 9** — Clasificar requerimientos **funcionales vs. no funcionales**.
- **Ej. 6** — Para un supermercado, decidir si `Customer`, `Vegetable`, `Milk`, `Stock`, `Canned food`, `Quantity on hand` son clases posibles y por qué.
- **Ej. 10** — Préstamo interbibliotecario: ¿qué clases y casos de uso hay que cambiar?
- **Ej. 12** — Si el usuario puede pagar con cajero o en autoservicio, ¿deben existir **dos versiones** del caso de uso? (relaciónelo con la guía de "múltiples actores").
- **Ej. 13** — Ventajas de **ignorar aspectos de implementación** durante el análisis.
- **Proyecto 1 (bodega)** — Caso interesante: imprimir la factura y recoger el producto de los estantes los hacen **actores distintos**, lo que introduce un **retraso indefinido**. Por eso el proceso se **parte en dos casos de uso**: `create-invoice` y `fill-invoice`. (Mismo principio de **cohesión temporal**.)
- **Proyecto 2 (matrícula)** — Distinguir un **curso** de una **oferta del curso** ("CS 430" existe en el catálogo, pero se ofrece en otoño y primavera, con distinto horario, lugar y estudiantes).

---

## Chuleta rápida para el quiz

| Pregunta | Respuesta corta |
|---|---|
| ¿Cuál es la meta del análisis? | **¿Qué debe hacer el sistema?** (no *cómo*) |
| ¿Producto final del análisis? | Un **modelo conceptual**: funcionalidad + entidades conceptuales + asociaciones |
| ¿Las 3 actividades del análisis? | Recolectar requerimientos → documentar funcionalidad → modelo conceptual (**iterativas, no secuenciales**) |
| ¿Quién es el actor en la biblioteca? | El **empleado (clerk)**; los miembros **no usan el sistema directamente** |
| ¿Qué NO especifica un caso de uso? | El **cómo** (implementación), los **flujos alternos/errores**, y las **fallas excepcionales** |
| ¿Qué es el *main flow*? | El escenario más común; las desviaciones no se detallan |
| ¿Para qué sirven las reglas de negocio? | Sacar la lógica compleja fuera del caso de uso para no volverlo desordenado; una regla puede aplicar a **varios** casos de uso |
| ¿Categorías de reglas de negocio? | Definicionales, factuales, restricciones, derivaciones (**los casos de uso usan las 2 últimas**) |
| ¿Dónde van las reglas de validación de datos? | **En las clases** que almacenan el dato, **no** en los casos de uso |
| ¿Técnica para hallar clases conceptuales? | **Extraer los sustantivos** de los casos de uso y depurar sinónimos/atributos/agentes |
| ¿Por qué `clerk` no es clase? | Es solo un **agente facilitador**: no tiene representación en software |
| ¿Por qué `Library` sí es clase? | El sustantivo *system* implica una clase conceptual que representa **todo el software** |
| ¿*Borrows* es qué tipo de relación? | Asociación **dinámica** 1—* con clase asociativa (`dueDate`) |
| ¿*Holds* es qué tipo de relación? | Asociación **dinámica** *—* con clase asociativa (`date`) |
| ¿Qué es el análisis de dominio y para qué? | Analizar sistemas relacionados para hallar lo común y lo variable → **reutilización** |
| ¿Cohesión temporal, ejemplo? | Devolver un libro y **notificar la reserva** son casos de uso separados por el retraso |

---

# Enunciado propuesto: diagrama de clases de la biblioteca

> Elaborado con el mismo formato que el *Caso de estudio: empresa de fabricación* visto en clase, pero usando el dominio del capítulo 6.

## Caso de estudio: sistema de biblioteca

### El enunciado (1 de 2)

- La **biblioteca** es la entidad que **mantiene una colección** de muchos **libros** y una colección de muchos **miembros**. Un libro y un miembro pertenecen a una única biblioteca
- Un **libro** tiene un **identificador único**, un **título** y el nombre de su **autor**. Se asume que cada libro tiene **un solo autor**
- Un **miembro** (también llamado usuario) tiene un **identificador**, **nombre**, **dirección** y **teléfono**. El identificador es **generado por el sistema** al momento del registro
- El **empleado (clerk)** opera el sistema en nombre de los miembros: los miembros **nunca interactúan directamente** con el sistema

### El enunciado (2 de 2)

- Un miembro puede **tomar prestados** muchos libros, pero en un instante dado un libro está prestado **a lo sumo a un miembro**. De cada préstamo se quiere saber su **fecha de vencimiento**, que es **un mes** posterior a la fecha de emisión
- Un miembro puede **reservar** muchos libros y un libro puede ser reservado por muchos miembros. De cada reserva se quiere saber la **fecha** después de la cual el libro **ya no es requerido**
- Cada interacción entre un miembro y la biblioteca queda registrada como una **transacción**, de la que se conoce su **tipo** (préstamo, devolución o reserva), su **fecha** y el **libro** involucrado
- **Solo se pueden reservar libros que están actualmente prestados**, y un libro **solo puede retirarse de la colección si no está prestado y no tiene reservas**

### Lo que se pide

1. Identifique las **clases conceptuales**, sus **atributos** y descarte los sustantivos que sean sinónimos, atributos o agentes sin representación en software. Justifique cada descarte.
2. Determine las **asociaciones**, su **nombre**, su **multiplicidad en ambos extremos** y si son **estáticas o dinámicas**.
3. Identifique las **clases asociativas** necesarias y ubique en ellas la información que **solo tiene sentido dentro de la relación**.
4. Indique cuáles de las restricciones del enunciado **no se representan** en el diagrama de clases y explique **dónde deberían expresarse** (regla de negocio, caso de uso o invariante de clase).

---

<details>
<summary>💡 Solución sugerida (abrir solo después de intentarlo)</summary>

**Sustantivos descartados:** *empleado/clerk* (agente sin representación en software), *usuario* (sinónimo de miembro), *solicitud/menú* (ítem de interfaz), *nombre / dirección / teléfono / identificador* (atributos, no clases).

**Clases:** `Library`, `Member`, `Book`, más las clases asociativas `Borrows` y `Holds`, y opcionalmente `Transaction`.

**Restricciones que NO se dibujan:** "solo se reserva lo prestado" y "solo se retira lo no prestado y sin reservas" son **reglas de negocio** (Reglas 6 y 3); se citan dentro de los casos de uso *Place a Hold* y *Removing Books*. La generación del ID y la validación de formato del teléfono son **invariantes de la clase** que almacena el dato.

```mermaid
classDiagram
    class Library {
    }
    class Member {
        +String id
        +String name
        +String address
        +String phone
    }
    class Book {
        +String id
        +String title
        +String author
    }
    class Borrows {
        +Date dueDate
    }
    class Holds {
        +Date date
    }
    class Transaction {
        +String type
        +Date date
    }

    Library "1" -- "*" Member : maintains a collection of
    Library "1" -- "*" Book : maintains a collection of
    Member "1" -- "*" Book : Borrows
    Member "*" -- "*" Book : Holds
    Member "1" -- "*" Transaction : registers
    Transaction "*" -- "1" Book : refers to
    Borrows .. Book
    Holds .. Book
```

*(En Mermaid las clases asociativas no tienen notación propia; en UML `Borrows` y `Holds` se adjuntan con línea punteada a la línea de la asociación correspondiente, tal como en las Figs. 6.7 y 6.8 del libro.)*

</details>
