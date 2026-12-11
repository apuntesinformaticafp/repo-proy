# Rúbrica pública de Proxecto DAM — 2026–2027

**Curso 2026–2027 · repo-proy**

Única rúbrica para alumnado e profesorado. Os formatos e límites figuran
na [guía](guia.md) e os criterios oficiais, no
[anexo da programación](programacion.md#anexo-curricular).

As follas [individual](tribunal/hoja-individual.md) e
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
| P1        | Síntese escrita de dúas páxinas                                               |    0,5 |
| P2        | Exposición e respostas                                                        |    1,5 |
| D1        | Preparación da versión e demostración do MVP                                  |      2 |

Cada indicador recibe un nivel da escala seguinte. Puntúan tres membros
do tribunal e faise a media. Apróbase cunha **nota oficial de 5 ou máis,
tras o redondeo establecido**, sen mínimos por bloque.

## 1. Estrutura e escala

| Bloque       | Indicadores                                       | Máximo |
| ------------ | ------------------------------------------------- | -----: |
| Repositorio  | R1–R6: un punto cada un                           |      6 |
| Presentación | P1: síntese, 0,5. P2: exposición e respostas, 1,5 |      2 |
| Demo         | D1: construción/preparación e demostración do MVP |      2 |
| **Total**    |                                                   | **10** |

| Nivel                   | Coeficiente |
| ----------------------- | ----------: |
| Sen evidencia avaliable |           0 |
| Insuficiente            |        0,25 |
| Básico                  |        0,50 |
| Adecuado                |        0,75 |
| Avanzado                |           1 |

**Puntos = máximo do indicador × coeficiente do nivel.**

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

**Evidencias:** `docs/sintese.pdf`, máximo dúas páxinas, e a mesma copia impresa.
**CA principais:** CA5.1–CA5.8.

| Nivel        | Descriptor                                                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | A síntese é confusa, omite aspectos esenciais ou contradí as evidencias do repositorio.                                                                 |
| Básico       | Resume obxectivos, necesidade, solución, decisións do proceso, resultados e conclusións de forma comprensible, con referencia á versión do repositorio. |
| Adecuado     | Selecciona o esencial en dúas páxinas, explica as decisións de planificación e control e relaciona resultados, límites e melloras coas evidencias.      |
| Avanzado     | Sintetiza criticamente: distingue feitos, supostos e pendentes e fundamenta conclusións e melloras sen repetir a documentación.                         |

Puntúase a síntese comunicativa, sen repetir a nota técnica.
A falta de papel non implica cero se hai PDF avaliable. A lectura previa
e as copias réxense polo [calendario](calendario.md).

### P2. Exposición e respostas — 1,5 puntos

**Evidencias:** exposición individual con apoios informáticos e respostas.
**CA principais:** CA5.9–CA5.10.

| Nivel        | Descriptor                                                                                                                        |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | Non explica decisións esenciais ou as respostas revelan carencias importantes de comprensión do traballo.                         |
| Básico       | Explica con orde a necesidade, solución e resultados e responde suficientemente ás aclaracións, con apoios axeitados.             |
| Adecuado     | Xustifica decisións relevantes, distingue realizado e previsto e responde con fundamento sobre proceso, resultados e límites.     |
| Avanzado     | Razoa sobre alternativas e consecuencias ante escenarios novos, recoñece límites e mantén unha explicación clara e proporcionada. |

Os nervios ou necesitar aclaración dunha pregunta non implican insuficiencia.
Sen exposición e respostas, cero en P2. P1 e os demais bloques mantéñense.

A exposición está prevista para todo o alumnado polo currículo. As incidencias
de participación tramítanse segundo a programación, sen convertela en optativa.

## 4. Demo — 2 puntos

### D1. Preparación da versión e demostración do MVP — 2 puntos

**Evidencias:** construción ou preparación desde unha etiqueta/commit,
arranque e demostración con datos ficticios e persistencia real.

Complementa a valoración documental de CA2.8–CA2.9 e CA4.1–CA4.2 coa
execución práctica, sen repetir puntos polos documentos nin crear outro CA.

| Nivel        | Descriptor                                                                                                                                                                                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insuficiente | Mostra unha parte executable pero non permite relacionar o executado coa versión entregada, completar o percorrido esencial ou comprobar a persistencia. Non explica suficientemente erros ou simulacións.                                                  |
| Básico       | Identifica a versión, móstraa construíndo ou preparando e arranca a aplicación. Completa un percorrido esencial con datos ficticios, identifica o almacén e comproba persistencia entre execucións ou sesións. Distingue partes reais, simuladas e límites. |
| Adecuado     | Ademais, comproba un erro ou límite pertinente, explica os resultados e permite seguir a relación entre operación e datos almacenados. O proceso de preparación e execución é claro e repetible.                                                            |
| Avanzado     | Contrasta os riscos ou supostos máis relevantes mediante comprobacións seleccionadas, interpreta resultados e responde a unha variación razoable da proba. Mostra control do proceso, non máis funcionalidades nin infraestrutura máis complexa.            |

Nas aplicacións interpretadas abonda con preparar o contorno e iniciar a
versión identificada. Non se esixe un binario. O despregamento pode ser local
e debe vincularse ao código entregado. Unha URL ou un binario sen procedencia
comprobable non abondan.

Podes descargar dependencias antes, declarándoo. Non é necesario reinstalar
todo o contorno durante a demo.

**Sen demo avaliable: cero en D1.** Ante un fallo, rexístrase o comprobado
e valórase cos seus límites, sen cero automático nin descontos adicionais.
As comprobacións adicionais tramítanse polo procedemento do centro e nos
prazos da convocatoria. Non se garante unha segunda demo.

## 5. Aplicación común e revisión automatizada

<a id="que-ten-que-existir-para-poder-avaliar"></a>

### Evidencias para avaliar

Resumo do previsto nos indicadores, non mínimos independentes de aprobado:

- Unha versión identificable do repositorio (etiqueta ou commit),
  accesible para a corrección.
- Os documentos de `docs/01` a `docs/08` e `proyecto/README.md` da versión
  entregada.
- Unha aplicación que se poida preparar e arrancar, aínda que sexa en
  local.
- A síntese de dúas páxinas e a copia impresa, cando a convocatoria a
  esixa.
- Presenza na franxa asignada para a exposición e a demo.

### Regras comúns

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

| Caso                                                          | Repositorio | Síntese | Exposición | Demo |    Total |
| ------------------------------------------------------------- | ----------: | ------: | ---------: | ---: | -------: |
| Básico en todos os indicadores                                |           3 |    0,25 |       0,75 |    1 |    **5** |
| Adecuado en todos                                             |         4,5 |   0,375 |      1,125 |  1,5 |  **7,5** |
| Repositorio e presentación adecuados, sen demo                |         4,5 |   0,375 |      1,125 |    0 |    **6** |
| Repositorio avanzado, síntese básica, sen exposición nin demo |           6 |    0,25 |          0 |    0 | **6,25** |

Os exemplos supoñen que os tres membros coinciden e mostran totais internos.
As notas oficiais serían 5, 8, 6 e 6, respectivamente. O último caso ilustra
o aprobado global sen mínimos. Un texto ben presentado non acredita por
si só o nivel avanzado.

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

Os criterios, os pesos e a escala non cambian con esta revisión. A versión
aplicable comunícase pola aula virtual e non introduce esixencias
retroactivas.
