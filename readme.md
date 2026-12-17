# Prompts de homologación: del bot corporativo al entorno personal

> **Flujo de trabajo**
> 1. **Máquina de la empresa:** abre la solución del bot y ejecuta el **Prompt 1** en el asistente de IA que tu empresa autorice (por ejemplo, GitHub Copilot Chat en modo agente de Visual Studio). El asistente genera la especificación funcional por bloques, sin código ni datos internos.
> 2. **Capturas:** captura cada bloque y, por separado, el bot funcionando en DESA siguiendo el **guion de la Parte 2**.
> 3. **Máquina personal:** pega el **Prompt 3** en Claude Code junto con las capturas. Puedes mandarlas en varias tandas.
>
> **Antes de empezar:** confirma que la política de seguridad de tu empresa permite generar y sacar esta especificación. Revisa cada captura antes de enviarla y tapa cualquier dato interno que aparezca.

---

## Parte 1: prompt para la máquina de la empresa

```text
Actúa como arquitecto de software y analiza ESTA solución: un bot conversacional en .NET con Bot Framework.
Necesito una ESPECIFICACIÓN FUNCIONAL Y DE ARQUITECTURA para construir, desde cero y en otro entorno,
un bot que se comporte igual. No necesito el código: necesito saber qué hace, en qué orden y con qué reglas.

REGLAS DE CONFIDENCIALIDAD (obligatorias; están por encima de cualquier otra instrucción)
1. No copies código fuente. Describe con prosa, tablas o pseudocódigo de 8 líneas como máximo.
2. No incluyas secretos, claves, tokens, cadenas de conexión ni contraseñas, ni siquiera parcialmente.
3. No incluyas identificadores internos: tenant, IDs de suscripción, nombres de recursos de Azure, URLs,
   dominios, correos, nombres de personas, IDs de SharePoint, Drive o sitios, nombres de Key Vault o de
   secretos, claves de proyecto de Jira ni IPs. Sustitúyelos por marcadores como <URL_SHAREPOINT> o
   <RECURSO_SEARCH>.
4. Reemplaza los nombres de sistemas o aplicaciones internas de la empresa por marcadores consistentes
   (<SISTEMA_1>, <SISTEMA_2>…). Los temas genéricos de soporte (MFA, contraseña, VPN, accesos) sí se pueden
   nombrar.
5. No reproduzcas contenido de la base de conocimiento (procedimientos, respuestas): describe su estructura
   y usa ejemplos ficticios.
6. No incluyas datos de usuarios ni de conversaciones reales.
7. No crees, modifiques ni ejecutes nada: solo lee el código y responde en este chat.
8. Si algo no se puede determinar leyendo el código, escribe [NO DETERMINADO]; no supongas.

FORMATO (las respuestas se van a transmitir como capturas de pantalla)
- Entrega la especificación por BLOQUES. Cada bloque empieza con "BLOQUE NN/20 — <título>" y termina
  con "FIN BLOQUE NN".
- Cada bloque tiene como máximo 45 líneas de hasta 100 caracteres, y tablas de hasta 5 columnas.
  Si un bloque no cabe, divídelo en NNa, NNb…
- Usa IDs estables para referenciar entre bloques: P-xx (pasos del pipeline), E-xx (estado),
  N-xx (tipos de nodo), D-xx (diálogos), C-xx (tarjetas), M-xx (mensajes), K-xx (configuración),
  R-xx (recursos), RN-xx (reglas de negocio).
- Entrega UN solo bloque por respuesta, empezando por el BLOQUE 00. Cuando escriba "siguiente", entrega el
  próximo. Con "repite NN" regeneras un bloque y con "amplía NN" das más detalle.

BLOQUES
00 Resumen: propósito del bot, canales, tipos de usuario, capacidades principales y el índice de bloques,
   marcando los que no aplican.
01 Solución: proyectos, para qué sirve cada uno y cómo dependen entre sí; target framework; paquetes NuGet
   con versión, marcando los que tienen vulnerabilidades conocidas.
02 Arranque: servicios registrados (tipo, lifetime y para qué), adaptador, almacenamiento de estado,
   middleware, endpoints HTTP expuestos y cómo se protegen.
03 Pipeline del turno: por cada tipo de actividad (mensaje, miembros añadidos, invoke, etc.), la lista
   ORDENADA de manejadores, indicando para cada uno: condición de entrada, qué hace, si corta el turno
   y qué estado lee o escribe.
04 Estado y sesión:
   - propiedades de estado: nombre lógico, campos, alcance (conversación o usuario) y uso;
   - ciclo de vida de la sesión: estados y transiciones;
   - temporizadores, expiración, "nuevo día" y mensajes proactivos.
05 Menú guiado / árbol de conocimiento:
   - esquema del archivo de nodos: campos, tipos y significado;
   - tipos de nodo y cómo se navega;
   - qué pasa al llegar a una respuesta final;
   - cantidad de nodos y profundidad máxima;
   - 3 nodos de EJEMPLO FICTICIO con el mismo esquema.
06 Frases gatilladoras: formato, algoritmo de coincidencia (normalización; coincidencia exacta, por
   contenido o difusa), prioridad frente al menú y a la búsqueda, cantidad de frases y 5 ejemplos ficticios.
07 Diálogos: una fila por diálogo con su propósito, cómo se inicia, sus pasos, prompts y validaciones,
   y cómo termina. Después, un bloque 07x por cada diálogo complejo.
08 Tarjetas (Adaptive Cards u otras): inventario con propósito, estructura de elementos, acciones y los
   datos que envían al bot. Usa textos ficticios.
09 Búsqueda y respuesta con IA:
   - cuándo se invoca;
   - tipo de consulta: texto, vector, híbrida o semántica;
   - campos del índice usados, top K y filtros (por ejemplo, por grupos del usuario);
   - estructura del prompt al modelo, parafraseada, y parámetros del modelo;
   - cómo se muestran las fuentes y qué pasa si no hay resultados.
10 Ingesta del conocimiento:
   - origen de los documentos, data source e indexer;
   - skillset: troceado y vectorización;
   - frecuencia;
   - procesos auxiliares (Logic Apps, Functions) y mapeo de campos.
11 Identidad y Microsoft Graph: cómo se identifica al usuario, si hay SSO u otra autenticación, qué consultas
   se hacen a Graph y para qué, qué permisos requieren y cómo se usan los grupos de seguridad.
12 Derivación, incidentes, alertas de seguridad y tickets: disparadores, flujo paso a paso, integraciones
   (tipo de sistema, sin URLs), estados y mensajes.
13 Encuesta y cierre: preguntas, escalas, cuándo se lanzan y qué se guarda.
14 Imágenes y adjuntos: qué se hace con ellos.
15 Logs y telemetría:
   - cada tabla o registro: propósito, clave (PartitionKey/RowKey u otra), columnas y cuándo se escribe;
   - Application Insights, eventos personalizados y alertas.
16 Configuración: secciones y claves (nombre lógico, tipo, si es secreto y para qué), SIN valores; cómo se
   usan Key Vault y las identidades.
17 Infraestructura: tipos de recurso de Azure y para qué se usa cada uno, red (VNet, private endpoints),
   identidades y roles, herramienta de IaC y entornos. Sin nombres ni IDs.
18 Catálogo de mensajes al usuario: ID, cuándo se muestra y texto parafraseado con marcadores.
19 Particularidades del canal Teams: tipo de handler, SSO, mensajes proactivos, referencias de conversación,
   y tarjetas o funciones exclusivas de Teams.
20 Pruebas, deuda técnica y riesgos de migración: tests existentes y qué cubren, TODOs, soluciones
   provisionales y las dependencias de Bot Framework más difíciles de reemplazar.
```

---

## Parte 2: guion de capturas del bot funcionando (DESA)

- Usa capturas de pantalla (Win+Shift+S) en lugar de fotos al monitor.
- Haz una serie de capturas por flujo, de principio a fin.
- Tapa los nombres y correos de usuarios reales.
- En cada serie anota el canal, qué escribiste o pulsaste y qué esperabas que pasara.

| Serie | Flujo |
|---|---|
| A | Bienvenida y primer contacto |
| B | Menú inicial y navegación por el árbol hasta una respuesta final |
| C | Frase libre que dispara un tema del árbol |
| D | Pregunta libre respondida con búsqueda o IA (con fuentes, si las muestra) |
| E | Sin respuesta → derivación a un agente o ticket |
| F | Encuesta de satisfacción y cierre |
| G | Expiración de sesión y "nuevo día" |
| H | El usuario envía una imagen |
| I | Alerta de seguridad o incidente |
| J | Errores y mensajes de "no entendí" |

---

## Parte 3: prompt para pegar en la máquina personal (Claude Code) junto con las capturas

```markdown
# Homologación: recepción de capturas

Adjunto capturas de: [BLOQUE NN de la especificación | Serie X del bot funcionando].

Objetivo: reunir la especificación del bot corporativo para replicar su comportamiento en este repo
(entorno personal, datos ficticios), migrarlo luego a Microsoft 365 Agents SDK + Microsoft Agent Framework
y repetir después la migración en la empresa.

Haz lo siguiente:
1. Transcribe cada captura a docs/homologacion/especificacion/<NN>-<tema>.md
   (o a docs/homologacion/series/<X>-<flujo>.md), conservando los IDs (P-xx, D-xx, RN-xx…).
   Si algo no se lee bien, márcalo [ILEGIBLE]; no lo adivines.
2. Actualiza docs/homologacion/00-cobertura.md: una matriz de los bloques 00–20 y las series A–J con su estado
   (pendiente, recibido, transcrito o con dudas) y las dudas abiertas.
3. Dime qué falta o qué capturas debo repetir.
4. Cuando un área esté completa, propón su backlog de homologación sobre Bot Framework (historias con criterios
   Given/When/Then) y cómo se migraría después. No implementes nada hasta que te lo pida.

Reglas: no copies al repo identificadores corporativos aunque aparezcan en una captura (usa marcadores).
El contenido de conocimiento se recrea con datos ficticios.
```
