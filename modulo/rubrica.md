# Rúbrica pública de Proxecto DAM — 2026–2027

**Curso 2026–2027 · repo-proy**

Única rúbrica para alumnado e profesorado. Os formatos e límites figuran
na [guía](guia.md) e os criterios oficiais, no
[anexo da programación](programacion.md#anexo-curricular).

As follas de [nota documental](tribunal/propuesta-nota.md),
[presentación e demo](tribunal/hoja-individual.md) e
[de consolidación](tribunal/hoja-consolidacion.md) rexistran a valoración.
A [guía](guia.md#fluxo-de-traballo) explica o proceso. As rutas de evidencias
parten da raíz do repositorio.

## 0. Resumo nunha páxina

Consulta rápida. En caso de dúbida, aplícanse as seccións 1 a 5.

| Indicador | Que se valora                                                                 | Puntos |
| --------- | ----------------------------------------------------------------------------- | -----: |
| R1        | Necesidade, contexto, alternativas e alcance viable                           |      1 |
| R2        | Deseño técnico e datos: compoñentes, seguridade, usabilidade e accesibilidade |      1 |
| R3        | Recursos, custos, obrigas legais e condicionantes                             |      1 |
| R4        | Planificación, execución, permisos e riscos                                   |      1 |
| R5        | Seguimento, decisións, incidencias e cambios                                  |      1 |
| R6        | Validación documentada e reproducibilidade da versión                         |      1 |
| P1        | Síntese escrita de ata dúas páxinas                                           |    0,5 |
| P2        | Exposición e respostas                                                        |    1,5 |
| D1        | Demo do alumno e proba de usuario                                             |      2 |

R1–R6 puntúanse coa escala de niveis seguinte. P1, P2 e D1 puntúanse cos
subcriterios equivalentes das súas matrices. Puntúan tres membros do tribunal
e faise a media por indicador. Apróbase cunha **nota oficial de 5 ou máis,
tras o redondeo establecido**, sen mínimos por bloque.

## 1. Estrutura e escala

| Bloque       | Indicadores                                       | Máximo |
| ------------ | ------------------------------------------------- | -----: |
| Repositorio  | R1–R6: un punto cada un                           |      6 |
| Presentación | P1: síntese, 0,5. P2: exposición e respostas, 1,5 |      2 |
| Demo         | D1: demo do alumno e proba de usuario             |      2 |
| **Total**    |                                                   | **10** |

| Nivel                   | Coeficiente |
| ----------------------- | ----------: |
| Sen evidencia avaliable |           0 |
| Insuficiente            |        0,25 |
| Básico                  |        0,50 |
| Adecuado                |        0,75 |
| Avanzado                |           1 |

Para R1–R6: **puntos = máximo do indicador × coeficiente do nivel**.

Para P1, P2 e D1, cada membro asigna a cada subcriterio o nivel máis alto
acreditado: **1** (básico), **2** (adecuado) ou **3** (avanzado). Usa **0**
se, ao valorar a fila, non hai evidencia ou non se alcanza o básico. Se
non houbo ocasión de observala, queda **pendente**, non a cero.
Os subcriterios dun mesmo indicador pesan igual:
`puntos = máximo do indicador × suma dos códigos / (3 × número de subcriterios)`.
Un código 1 representa un terzo do máximo do subcriterio e un código 2, dous
terzos. As filas non se agrupan nunha segunda nota nin se promedian entre si.
Non redondear os puntos parciais.

Puntúan **tres membros do tribunal**. A titoría coordina, pero non puntúa.
A proposta automatizada tampouco entra na media.

Para cada indicador, `media_i = (T1_i + T2_i + T3_i) / 3`.
Súmanse as nove medias sen axustalas a niveis nin redondear indicadores
ou subtotais.

Só o total S se redondea ao **enteiro máis próximo, co medio punto cara
arriba**. Para unha cualificación numérica entre 1 e 10:
`nota = max(1, floor(S + 0.5))`. Así, 4,49 → 4, 4,50 → 5 e 7,50 → 8.
Non se utiliza `ceil` nin redondeo bancario.

Apróbase coa **nota oficial igual ou superior a 5**, sen mínimos
independentes. Non ter MVP, non facer demo ou non defender non anula os
demais bloques.
Se falta unha das tres valoracións, debe resolverse antes de pechar a nota,
sen atribuír cero á casilla nin substituíla pola do tutor ou a automatizada.

## 2. Indicadores do repositorio — 6 puntos

### R1. Contexto, necesidade e alcance — 1 punto

**Evidencias:** `docs/01-contexto.md` e `docs/02-alcance.md`.
**CA principais:** CA1.1–CA1.6, CA2.1–CA2.4.

| Nivel        | Descriptor                                                                                                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | A necesidade é xenérica ou pouco xustificada. Non se entende a quen se dirixe a solución, que resolve ou cal é o alcance viable.                                                                  |
| Básico       | Identifica un contexto profesional e destinatarios concretos. Caracteriza brevemente o sector. Define obxectivos, fases, exclusións e un alcance viable, considerando unha alternativa relevante. |
| Adecuado     | Relaciona a necesidade coa organización e funcións de empresas tipo, demandas e oportunidades do sector. Compara alternativas e xustifica alcance e viabilidade con información pertinente.       |
| Avanzado     | Contrasta fontes e supostos decisivos, fundamenta a elección e identifica incertezas e condicións que obrigarían a revisar o alcance, sen necesitar máis funcionalidades.                         |

### R2. Deseño técnico e datos — 1 punto

**Evidencias:** `docs/03-diseno.md`, diagramas e modelo de datos.
**CA principais:** CA2.8, CA2.9.

| Nivel        | Descriptor                                                                                                                                                                                         |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | O deseño non permite comprender os compoñentes, as relacións ou os datos, ou contradí o alcance en aspectos esenciais.                                                                             |
| Básico       | Explica compoñentes e interaccións, o almacén de datos, a estrutura esencial e o acceso. Identifica os aspectos de calidade relevantes.                                                            |
| Adecuado     | Permite seguir un percorrido de datos entre interface, lóxica e persistencia. Xustifica as decisións e contempla os aspectos pertinentes de integridade, seguridade, usabilidade e accesibilidade. |
| Avanzado     | Contrasta alternativas e compromisos, identifica riscos e xustifica os controis e as decisións principais, distinguindo o deseñado do implementado.                                                |

Un bo deseño documentado non acredita por si mesmo funcionamento: iso
compróbase na demo.

### R3. Recursos, custos e condicionantes — 1 punto

**Evidencias:** `docs/04-recursos.md`, fontes e referencias pertinentes.
**CA principais:** CA1.7–CA1.8, CA2.5–CA2.7, CA3.7.

| Nivel        | Descriptor                                                                                                                                                                                           |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | Omite recursos, custos, financiamento ou condicionantes relevantes, ou nega a súa existencia sen análise.                                                                                            |
| Básico       | Identifica recursos materiais e humanos, estima custos e financiamento e examina obrigas fiscais, laborais e preventivas, axudas e licenzas. Xustifica os casos sen custo ou sen aplicación directa. |
| Adecuado     | Presenta unha estimación coherente co alcance, distingue desembolsos e outros custos e apoia os condicionantes e axudas en fontes identificables.                                                    |
| Avanzado     | Analiza os supostos económicos e legais decisivos e o efecto dunha variación sobre a viabilidade, sen unha análise empresarial innecesaria.                                                          |

Non se esixe contratar servizos nin solicitar axudas reais.

### R4. Planificación, execución e riscos — 1 punto

**Evidencias:** `docs/05-planificacion.md`, tarefas e diagramas de planificación.
**CA principais:** CA1.9, CA3.1–CA3.6, CA3.8.

| Nivel        | Descriptor                                                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | O plan non ofrece unha secuencia utilizable ou omite recursos, tempos, procedementos ou riscos esenciais.                                         |
| Básico       | Ordena tarefas e fitos, estima tempos e recursos e identifica permisos, procedementos de execución e riscos pertinentes, con medidas preventivas. |
| Adecuado     | Relaciona tarefas, dependencias, recursos e prazos e explica a execución e a xestión de riscos cun plan coherente co alcance.                     |
| Avanzado     | Xustifica estimacións e prioridades, identifica tarefas críticas e prevé alternativas proporcionadas ante restricións ou atrasos.                 |

Non se inventarán persoal, permisos ou riscos para completar unha lista:
analízanse e xustifícanse os pertinentes.

### R5. Seguimento, decisións e cambios — 1 punto

**Evidencias:** `docs/06-seguimento.md`, revisións e rexistros referenciados.
**CA principais:** CA4.3–CA4.4.

| Nivel        | Descriptor                                                                                                                             |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | Non permite reconstruír o avance e as decisións esenciais, ou non define como xestionar incidencias e cambios.                         |
| Básico       | Define detección, resolución e rexistro de incidencias e cambios. Conserva as revisións e decisións esenciais.                         |
| Adecuado     | Contrasta avance e plan e xustifica axustes e consecuencias. Se non houbo cambios relevantes, explica esa estabilidade con evidencias. |
| Avanzado     | Detecta anticipadamente desviacións ou riscos, compara opcións e fundamenta decisións que preservan os obxectivos esenciais.           |

Non se puntúa o número de commits nin se esixe inventar incidencias.

### R6. Validación documentada e reproducibilidade — 1 punto

**Evidencias:** `proyecto/README.md`, `docs/07-validacion.md`, scripts, manifests, bloqueos,
preparación dos datos, probas e rexistros.
**CA principais:** CA4.1–CA4.2, CA4.5–CA4.7.

| Nivel        | Descriptor                                                                                                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Insuficiente | Afirma funcionamento sen comprobacións claras ou as instrucións non permiten preparar e revisar a versión entregada.                                                                                                                                         |
| Básico       | Identifica versión e requisitos e documenta como construír ou preparar, cargar datos ficticios e executar. Define comprobacións, indicadores e rexistros, participación de usuarios e control do prego cando exista. Distingue resultados reais e previstos. |
| Adecuado     | O procedemento é reproducible con ferramentas e dependencias identificadas. Relaciona comprobacións e obxectivos e documenta condicións, resultados, fallos e límites. Inclúe os documentos de participación de usuarios e control das condicións acordadas. |
| Avanzado     | Xustifica as comprobacións e os seus límites, permite reconstruír o contorno de revisión e deriva melloras concretas das discrepancias, sen depender de instrucións verbais non documentadas.                                                                |

Valórase o procedemento documentado. Scripts, bloqueos, despregamento e CI
poden apoialo, pero a súa presenza non dá puntos por si mesma. Non se esixen
despregamento, CI, unha tecnoloxía concreta, binarios idénticos bit a bit
nin unha persoa cliente real.

Sen MVP, valórase a documentación existente sen atribuír execucións non
realizadas. O despregamento, se o hai, pode ser local ou remoto.

## 3. Presentación — 2 puntos

### P1. Síntese escrita — 0,5 puntos

**Evidencias:** `docs/sintese.pdf`, de ata dúas páxinas, e as copias impresas
desa mesma versión para os tres membros do tribunal.
**CA principais:** CA5.1–CA5.8.

Puntúase a síntese comunicativa dos elementos indicados na matriz, sen repetir
a nota técnica. Os tres subcriterios teñen o mesmo peso.

Nos cinco minutos de lectura, unha persoa do tribunal que non coñece o
proxecto debe poder entender que problema aborda, que traballo se fixo e
que resultados se comprobaron. En cada fila, valórase se a selección e a
organización da información permiten atopar e entender o esencial. As
imaxes, táboas ou diagramas contan cando axudan a explicalo. Un texto ben
organizado pode cumprir o mesmo propósito. O acabado visual e o uso de IA
non dan nin quitan puntos por si mesmos.

A falta de papel non implica cero se hai PDF avaliable. A lectura previa
e as copias réxense polo [calendario](calendario.md).

#### Matriz de observación da síntese

| Subcriterio                     | Básico (1)                                         | Adecuado (2)                                                        | Avanzado (3)                                                           |
| ------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Problema, obxectivos e solución | Identifica destinatarios, necesidade e solución.   | Explica o obxectivo e como a solución responde á necesidade.        | Explica como detectou a necesidade e delimita que parte resolve.       |
| Proceso e decisións             | Resume as tarefas principais e cita unha decisión. | Explica por que tomou unha decisión de planificación ou seguimento. | Xustifica con evidencias por que mantivo ou cambiou o plan.            |
| Resultados e balance            | Describe un resultado e extrae unha conclusión.    | Relaciona o resultado coa necesidade e sinala un límite ou mellora. | Distingue comprobacións de supostos e xustifica a mellora prioritaria. |

P1 valora o PDF. Os apoios que se mostran durante a exposición valóranse en P2.

### P2. Exposición e respostas — 1,5 puntos

**Evidencias:** exposición individual con apoios informáticos e respostas.
**CA principais:** CA5.9–CA5.10.

Os tres subcriterios da matriz teñen o mesmo peso. Os nervios ou necesitar
aclaración dunha pregunta non implican por si sós unha puntuación baixa.
Sen exposición avaliable, cero en P2. P1 e os demais bloques mantéñense.

#### Matriz de observación da exposición e das respostas

| Subcriterio                     | Básico                                             | Adecuado                                                            | Avanzado                                                                  |
| ------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Organización, ritmo e peche     | Expón a idea principal nunha orde clara.           | Enlaza exposición e demo. Pecha dentro do tempo.                    | Selecciona os detalles que explican o resultado clave e retómao no peche. |
| Recursos visuais e informáticos | Usa un apoio informático lexible desde o tribunal. | Sinala o dato ou a pantalla que explica unha decisión ou resultado. | Usa o apoio para comprobar unha afirmación.                               |
| Aclaracións e defensa           | Responde sobre o traballo realizado.               | Xustifica unha decisión cun exemplo e recoñece os seus límites.     | Ante un cambio, compara opcións e explica as consecuencias.               |

O [calendario](calendario.md) separa 5 minutos de lectura, ata 15 de
presentación coa demo e a proba de usuario, e 5 de preguntas, ampliables
ata 10. En organización e ritmo conta o tempo de presentación. As respostas
valóranse na súa propia fila.
Ante unha dificultade, anotar o feito e o efecto: «esgotou o tempo antes das
conclusións», «non se vía a xanela que explicaba» ou «a escala era ilexible
e non se puido interpretar o gráfico». Distinguir unha incidencia da aula
da xestión do alumno. Non hai desconto fixo por minuto nin por incidencia.
Se se trata o uso de IA, valorar como contrastou a súa achega.

A exposición está prevista para todo o alumnado polo currículo. As incidencias
de participación tramítanse segundo a programación, sen convertela en optativa.

## 4. Demo — 2 puntos

### D1. Demo do alumno e proba de usuario — 2 puntos

D1 distribúe os puntos á metade: **1 punto pola demo realizada polo alumno**
e **1 punto pola proba dunha persoa do tribunal**. Cada unha das catro filas
ten o mesmo peso, 0,5 puntos. Anótase un código do 0 ao 3 en cada fila. A
proporción do código é 0, un terzo, dous terzos ou o total do máximo da fila.
As filas non se promedian nun nivel global.

**Vinculación curricular complementaria:** CA2.9 e CA4.1–CA4.2 para os aspectos
de calidade, o procedemento e os indicadores de avaliación; CA4.6 para a participación de persoas usuarias.
D1 observa a execución do produto. Non substitúe a documentación valorada en R2
e R6 nin crea criterios curriculares independentes.

#### Demo realizada polo alumno — 1 punto

| Subcriterio            | Básico (1)                                            | Adecuado (2)                                            | Avanzado (3)                                                     |
| ---------------------- | ----------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------- |
| Versión e preparación  | Identifica etiqueta ou commit e arranca a aplicación. | Mostra a preparación da versión cos pasos documentados. | Comproba unha condición necesaria para o arranque.               |
| Percorrido e resultado | Executa unha operación principal con datos ficticios. | Completa a tarefa e mostra onde se gardou o resultado.  | Reinicia sen borrar os datos e compara o recuperado co esperado. |

#### Proba feita por unha persoa do tribunal — 1 punto

Un membro recibe un obxectivo concreto da tarefa principal, non unha lista de
pasos. As demais persoas observan. A persoa pode explorar por onde empezar e
como comprobar o resultado. Empregaranse contas e datos ficticios.

| Subcriterio              | Básico (1)                             | Adecuado (2)                                  | Avanzado (3)                                                        |
| ------------------------ | -------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------- |
| Autonomía na tarefa      | Avanza con indicacións paso a paso.    | Completa a tarefa cunha indicación puntual.   | Atopa o percorrido e completa a tarefa sen axuda de manexo.         |
| Comprensión do resultado | Precisa que lle expliquen o resultado. | Recoñece na aplicación se completou a tarefa. | Explica o resultado a partir dun dato, mensaxe ou cambio de estado. |

Unha persoa do tribunal realiza a proba e as demais observan. As tres valoran
por separado a mesma evidencia. Aclarar o obxectivo non conta como axuda de
manexo. Se hai unha incidencia técnica allea ao alumno, rexístrase e non se
lle atribúe como fallo do produto. Un plan alternativo só acredita o que se
puidese comprobar.

## 5. Aplicación común e revisión automatizada

<a id="que-ten-que-existir-para-poder-avaliar"></a>

### Evidencias para avaliar

Resumo do previsto nos indicadores, non mínimos independentes de aprobado:

- A última etiqueta de entrega comunicada e accesible ao peche do prazo
  e o commit ao que apunta.
- Os documentos de `docs/01` a `docs/08` e `proyecto/README.md` da versión
  entregada.
- Unha aplicación que se poida preparar e arrancar, aínda que sexa en
  local.
- A síntese de ata dúas páxinas e as copias impresas indicadas no
  [calendario](calendario.md).
- Presenza na franxa asignada para a exposición e a demo.

### Regras comúns

- **Matrices de P1, P2 e D1:** asignar un código 0–3 a cada subcriterio.
  Todos teñen o mesmo peso dentro do indicador. Calcular os puntos coa fórmula
  da sección 1. Deixar en branco o non observado e resolvelo antes de pechar a nota.
- **Nivel:** o máis alto cuxos elementos esenciais estean acreditados.
  Xustifícao con evidencia localizable e indica o cumprido e o ausente.
- **Carencias:** sen evidencia avaliable, cero no indicador. Evidencia
  incompleta non equivale a ausencia. Os demais indicadores valóranse coa
  súa evidencia, sen descontos adicionais nin medias ocultas por CA.
- **Automatización:** propón R1–R6 sobre a versión identificada, separando
  comprobacións obxectivas e interpretación asistida. Non inventa evidencias.
  O non comprobado polas ferramentas validadas pasa a revisión humana coa
  mesma rúbrica, non a cero.
- **Revisión:** a persoa responsable revisa a proposta e o tribunal refréndaa
  ou corríxea con evidencias e xustificación. P2 e D1 requiren observación
  humana. P1 valora a síntese, non só o formato.
- **Valoracións:** os tres membros puntúan por separado. As discrepancias
  xustifícanse, sen substituír a media por unha nota de consenso. A titoría
  revisa e consolida sen engadir unha cuarta puntuación.
- Non se executará código sen illamento e autorización nin se enviarán
  contidos persoais ou confidenciais a servizos externos sen autorización.
- Os informes e valoracións individuais son privados, non parte da plantilla.

**Sen dobre cómputo:** R2 valora deseño, R6 validación documentada e D1
execución observada. Indica o aspecto distinto comprobado en cada un.
Os CA permiten revisar cobertura, non crean aprobados independentes.
As carencias xustifican o nivel do indicador, sen descontos fóra da escala.

## 6. Exemplos de cálculo

| Caso                                                | Repositorio |    P1 |  P2 |    D1 |     Total |
| --------------------------------------------------- | ----------: | ----: | --: | ----: | --------: |
| Básico en todos os indicadores                      |           3 | 0,167 | 0,5 | 0,667 | **4,333** |
| Adecuado en todos os indicadores                    |         4,5 | 0,333 |   1 | 1,333 | **7,167** |
| Repositorio e sesión adecuados, sen evidencia en D1 |         4,5 | 0,333 |   1 |     0 | **5,833** |
| Repositorio avanzado, P1 básico, sen P2 nin D1      |           6 | 0,167 |   0 |     0 | **6,167** |

Os exemplos supoñen que os tres membros coinciden e mostran totais internos.
P1 e D1 poden producir fraccións periódicas: os valores móstranse con tres
cifras só para facilitar a lectura e o cálculo conserva a fracción exacta.
As notas oficiais serían 4, 7, 6 e 6, respectivamente. O último caso ilustra
o aprobado global sen mínimos. Un texto ben presentado non acredita por si só
o nivel avanzado.

## 7. Organización e devolución

A [guía](guia.md#fluxo-de-traballo) detalla informes, consolidación, arquivo
privado e recuperación. O [calendario](calendario.md) fixa os tempos.
O informe final recolle versión, tres puntuacións por indicador, medias,
total sen redondear, nota oficial e melloras.

## 8. Historial de cambios

| Data       | Cambio                                                                                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-12-10 | Engádese o resumo dunha páxina e a listaxe única de evidencias para avaliar. Aclárase que o despregue e a integración continua son evidencias admisibles de R6.                            |
| 2026-12-11 | Simplifícanse explicacións e referencias. O resumo precisa que o aprobado se determina coa nota oficial tras redondear. Consérvanse os descriptores, con axustes nos signos de puntuación. |
| 2026-12-15 | Reorganízanse P1, P2 e D1 en subcriterios de peso equivalente, con códigos 0–3. D1 separa a demo do alumno da proba de usuario. Proposta pendente de revisión e comunicación.              |
| 2026-12-17 | Sepáranse os tempos de lectura, presentación e preguntas. Aclárase a aplicación dos códigos e simplifícanse os descritores de sesión, cos mesmos pesos e fórmulas.                         |

Esta revisión propón cambios na escala de P1–D1 e no desglose de D1. Non entra
en vigor ata a súa aprobación e comunicación ao alumnado; non introduce
esixencias retroactivas.
