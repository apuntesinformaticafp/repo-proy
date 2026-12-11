# Folla de consolidación de Proxecto DAM

**Rexistro consolidado · repo-proy · Curso 2026–2027**

Completar unha copia coa [rúbrica](../rubrica.md) e as
[follas individuais](hoja-individual.md). Conservar orixinais e correccións
xustificadas e consolidar os puntos na folla de cálculo privada.

Esta folla non engade outra valoración. O arquivo é dixital e privado,
fóra do repositorio público e do estudante. O papel é apoio temporal.
A validación segue o procedemento institucional descrito na
[guía](../guia.md#fluxo-de-traballo).

## 1. Referencia da avaliación

| Campo                                                              | Valor por completar |
| ------------------------------------------------------------------ | ------------------- |
| Código non identificativo do proxecto                              |                     |
| Período / data da avaliación                                       |                     |
| Versión da programación e da rúbrica aplicadas (commit ou edición) |                     |
| Versión do repositorio avaliado (etiqueta e commit resolto)        |                     |
| Versión da síntese e correspondencia co repositorio                |                     |
| Referencia privada do informe automatizado, se existe              |                     |
| Estado do rexistro: proposta / revisión / valoración final         |                     |

As identidades e a composición nominal do tribunal constan nos rexistros
institucionais restrinxidos. Non engadir nomes, correos, URLs privadas nin
credenciais a este modelo.

## 2. Escala común

| Nivel                   | Coeficiente |
| ----------------------- | ----------: |
| Sen evidencia avaliable |           0 |
| Insuficiente            |        0,25 |
| Básico                  |        0,50 |
| Adecuado                |        0,75 |
| Avanzado                |           1 |

**Puntos = máximo × coeficiente.** Marcar como **pendente** o non revisado.
Cero corresponde á ausencia de evidencia avaliable, non ao pendente.

## 3. Proposta automatizada do repositorio

Se hai proposta automatizada validada, rexistrala aquí. Noutro caso, revisar
manualmente coa mesma rúbrica. O fallo ou ausencia da ferramenta non penaliza.

| Indicador                                       | Máximo | Nivel proposto | Puntos propostos | Evidencia localizable e xustificación | Límites / pendente de revisión |
| ----------------------------------------------- | -----: | -------------- | ---------------- | ------------------------------------- | ------------------------------ |
| R1 · Contexto, necesidade e alcance             |      1 |                |                  |                                       |                                |
| R2 · Deseño técnico e datos                     |      1 |                |                  |                                       |                                |
| R3 · Recursos, custos e condicionantes          |      1 |                |                  |                                       |                                |
| R4 · Planificación, execución e riscos          |      1 |                |                  |                                       |                                |
| R5 · Seguimento, decisións e cambios            |      1 |                |                  |                                       |                                |
| R6 · Validación documentada e reproducibilidade |      1 |                |                  |                                       |                                |
| **Subtotal proposto, non definitivo**           |  **6** |                |                  |                                       |                                |

O informe identifica versión, comprobacións, resultados e límites.
Os puntos non se trasladan automaticamente á nota final.

## 4. Valoración revisada polo profesorado e polo tribunal

Trasladar os puntos de **T1, T2 e T3**, referenciando nivel, descriptor e
evidencia. Xustificar as diferenzas coa proposta automatizada.
**Nin a titoría nin a proposta engaden unha cuarta puntuación.**

| Indicador                                         | Máximo | Puntos T1 | Puntos T2 | Puntos T3 | Media | Evidencia / referencias ás follas e correccións |
| ------------------------------------------------- | -----: | --------- | --------- | --------- | ----- | ----------------------------------------------- |
| R1 · Contexto, necesidade e alcance               |      1 |           |           |           |       |                                                 |
| R2 · Deseño técnico e datos                       |      1 |           |           |           |       |                                                 |
| R3 · Recursos, custos e condicionantes            |      1 |           |           |           |       |                                                 |
| R4 · Planificación, execución e riscos            |      1 |           |           |           |       |                                                 |
| R5 · Seguimento, decisións e cambios              |      1 |           |           |           |       |                                                 |
| R6 · Validación documentada e reproducibilidade   |      1 |           |           |           |       |                                                 |
| P1 · Síntese escrita                              |    0,5 |           |           |           |       |                                                 |
| P2 · Exposición e respostas                       |    1,5 |           |           |           |       |                                                 |
| D1 · Preparación da versión e demostración do MVP |      2 |           |           |           |       |                                                 |

`media_i = (puntos_T1_i + puntos_T2_i + puntos_T3_i) / 3`.
Non axustar a media a un nivel nin redondeala. Conservar niveis e coeficientes
nas follas individuais. Resolver as casillas pendentes antes de pechar a nota,
sen substituílas por cero nin pola valoración do tutor ou da ferramenta.

### Resumo da puntuación

| Bloque                                        | Máximo | Puntos finais            |
| --------------------------------------------- | -----: | ------------------------ |
| Repositorio: suma R1–R6                       |      6 |                          |
| Presentación: P1 + P2                         |      2 |                          |
| Demo: D1                                      |      2 |                          |
| **Puntuación interna total**                  | **10** |                          |
| Cualificación oficial enteira                 |        | `max(1, floor(S + 0.5))` |
| Resultado: nota oficial igual ou superior a 5 |        |                          |

S é a suma das nove medias. Só se redondea ese total ao enteiro máis próximo,
co medio punto cara arriba: 4,49 → 4, 4,50 → 5 e 7,50 → 8. Non usar `ceil`
nin redondeo bancario. Non calcular unha nota final con indicadores pendentes.
O aprobado compróbase sobre a nota oficial, non esixindo 5 antes de redondear.

## 5. Rexistro de presentación e demo

Rexistrar evidencias para os indicadores, sen subpuntos nin penalizacións novas.

| Actuación observada                                         | Evidencia e observación |
| ----------------------------------------------------------- | ----------------------- |
| Síntese: versión, extensión e correspondencia documental    |                         |
| Exposición: explicación e comprensión das decisións         |                         |
| Preguntas formuladas e fundamento das respostas             |                         |
| Demo: versión concreta e relación co código entregado       |                         |
| Construción, preparación e arranque. Pasos preparados antes |                         |
| Percorrido funcional esencial                               |                         |
| Almacén real e persistencia con datos ficticios             |                         |
| Comprobación de erro, límite ou variación, cando se mostre  |                         |
| Partes simuladas, limitacións e resultados non comprobados  |                         |
| Incidencias e comprobacións que si se puideron realizar     |                         |

Describir as incidencias antes de asignar o nivel, sen cero ou segunda
oportunidade automáticos nin descontos fixos. Rexistrar por separado
a ausencia de demo e de exposición.

## 6. Comprobación de cobertura dos criterios

Anotar **evidencia e cobertura**: acreditado, parcial, sen evidencia ou pendente.
Non son notas nin mínimos adicionais. Os literais están no
[anexo curricular](../programacion.md#anexo-curricular). D1 recolle a execución,
sen volver puntuar os documentos.

| CA     | Indicador principal | Evidencia / grao de cobertura / carencia relevante |
| ------ | ------------------- | -------------------------------------------------- |
| CA1.1  | R1                  |                                                    |
| CA1.2  | R1                  |                                                    |
| CA1.3  | R1                  |                                                    |
| CA1.4  | R1                  |                                                    |
| CA1.5  | R1                  |                                                    |
| CA1.6  | R1                  |                                                    |
| CA1.7  | R3                  |                                                    |
| CA1.8  | R3                  |                                                    |
| CA1.9  | R4                  |                                                    |
| CA2.1  | R1                  |                                                    |
| CA2.2  | R1                  |                                                    |
| CA2.3  | R1                  |                                                    |
| CA2.4  | R1                  |                                                    |
| CA2.5  | R3                  |                                                    |
| CA2.6  | R3                  |                                                    |
| CA2.7  | R3                  |                                                    |
| CA2.8  | R2                  |                                                    |
| CA2.9  | R2                  |                                                    |
| CA3.1  | R4                  |                                                    |
| CA3.2  | R4                  |                                                    |
| CA3.3  | R4                  |                                                    |
| CA3.4  | R4                  |                                                    |
| CA3.5  | R4                  |                                                    |
| CA3.6  | R4                  |                                                    |
| CA3.7  | R3                  |                                                    |
| CA3.8  | R4                  |                                                    |
| CA4.1  | R6                  |                                                    |
| CA4.2  | R6                  |                                                    |
| CA4.3  | R5                  |                                                    |
| CA4.4  | R5                  |                                                    |
| CA4.5  | R6                  |                                                    |
| CA4.6  | R6                  |                                                    |
| CA4.7  | R6                  |                                                    |
| CA5.1  | P1                  |                                                    |
| CA5.2  | P1                  |                                                    |
| CA5.3  | P1                  |                                                    |
| CA5.4  | P1                  |                                                    |
| CA5.5  | P1                  |                                                    |
| CA5.6  | P1                  |                                                    |
| CA5.7  | P1                  |                                                    |
| CA5.8  | P1                  |                                                    |
| CA5.9  | P2                  |                                                    |
| CA5.10 | P2                  |                                                    |

## 7. Peche e devolución

- [ ] Versión e rúbrica identificadas. Tres valoracións xustificadas por indicador.
- [ ] Proposta contrastada, se existe. Correccións, incidencias e discrepancias rexistradas.
- [ ] Cobertura dos 43 CA revisada, sen mínimos adicionais nin dobre cómputo entre R2, R6 e D1.
- [ ] Cálculo comprobado: só T1–T3, sen pendentes nin redondeos intermedios. Redondeo final e aprobado segundo o apartado 4.
- [ ] Sen requisitos nin descontos novos. Actuacións pendentes documentadas.
- [ ] Orixinais e consolidación gardados no arquivo privado.

### Devolución breve

| Aspecto                                                                 | Observación |
| ----------------------------------------------------------------------- | ----------- |
| Fortalezas acreditadas                                                  |             |
| Melloras prioritarias e evidencias necesarias                           |             |
| Actuacións de recuperación, se proceden conforme ao calendario aprobado |             |

A devolución individual revisarase antes de comunicala. Esta folla non se
publicará nin se enviará automaticamente a terceiros.
