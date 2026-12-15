# Guía do proxecto

**Curso 2026–2027 · repo-proy**

Completa `docs/` e `proyecto/` na túa copia privada. `modulo/` reúne as
regras comúns.

## 1. Comezar cunha copia privada

1. En GitHub, usa **Use this template → Create a new repository** e escolle
   **Private**. A copia debe ser independente, non un fork público.
2. Engade a persoa titora como colaboradora e o profesorado do tribunal que
   solicite acceso. Os identificadores comunícanse pola canle institucional.
   Non os escribas nos documentos.
3. Clona a copia no teu equipo.
4. Comproba con `git remote -v` que as subidas van á túa copia privada.
5. Completa `proyecto/README.md` e os apartados de `docs/`. Non cambies os
   materiais de `modulo/` para redefinir as condicións da entrega.

Non é necesario publicar o repositorio nin despregar a aplicación en Internet.

## 2. Estrutura

```text
README.md                 Índice xeral
modulo/                   Regras comúns e modelos do tribunal
docs/                     Apartados 01–08, síntese, imaxes e diagramas
proyecto/
  README.md               Instrucións técnicas
  src/                    Código fonte
  tests/                  Probas
  datos/                  Sementes ficticias e preparación do almacén
.gitignore                Saídas, datos locais, contornos e segredos excluídos
```

Os índices de [documentación](../docs/README.md) e [módulo](README.md)
detallan os arquivos. Retira os `.gitkeep` cando engadas contido.
Podes adaptar a estrutura á tecnoloxía se o explicas no README técnico.
Unha disposición equivalente e comprensible non se penaliza.

As rutas parten da raíz do repositorio. Indica o directorio de cada comando
e a versión dos materiais docentes aplicada. A túa copia non redefine as
regras comúns.

## 3. Documentación curta e visual

- **Extensión:** 2.000 palabras orientativas e 3.000 de máximo global entre
  o README técnico e os oito apartados. A distribución é libre, sen mínimos
  nin máximos por apartado. A síntese ten un máximo de dúas páxinas en PDF.
- **Edición:** completa as respostas e retira as instrucións da plantilla.
  As preguntas e exemplos orientan, non engaden requisitos. Consulta as
  [pautas de edición](../docs/README.md#editar-documentacion) e o
  [cómputo de palabras](../docs/README.md#que-conta-no-límite).
- **Formatos:** Markdown para texto, JPG para fotografías e capturas e SVG
  para gráficos. Mermaid admite a fonte nun bloque Markdown ou nun `.mmd`,
  sen SVG adicional se se visualiza correctamente.
- **Evidencias:** enlaza probas e rexistros, sen duplicalos nin usar anexos,
  imaxes ou código para eludir o límite de texto.
- **Exceso de extensión:** comunicarase a corrección e o prazo aplicable,
  sen desconto automático e conservando a referencia á entrega orixinal.

## 4. Construír unha versión concreta

Explica en `proyecto/README.md` como executar a versión entregada:

1. Identifica a etiqueta ou commit.
2. Prepara ferramentas e dependencias coas súas versións e os ficheiros de
   bloqueo dispoñibles no ecosistema.
3. Compila ou prepara a aplicación. Se é interpretada, chega con preparar
   o contorno e arrancar esa versión: non se obriga a crear un binario.
4. Prepara o almacén e carga datos ficticios.
5. Executa o percorrido esencial e reinicia a aplicación sen borrar os datos
   para comprobar a persistencia.

A tecnoloxía é libre, sen obriga de Docker nin integración continua.
O despregamento pode ser local. Se o utilizas, vincúlao á versión do código.
Na demo mostra a preparación e execución segundo [D1](rubrica.md#4-demo--2-puntos).
Podes descargar dependencias antes, indicándoo. Non se esixe reinstalar todo
o contorno nin obter binarios idénticos bit a bit.

## 5. Non versionar binarios nin datos de execución

| Versionar                                                             | Excluír tamén do historial                                                                           |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Fontes, manifests, bloqueos, scripts, migracións e sementes ficticias | Executables precompilados, dependencias descargadas, paquetes de construción e bases de datos locais |
| JPG e SVG documentais e PDF da síntese                                | Saídas de execución e construción                                                                    |

Adapta `.gitignore` para excluír `bin/`, `build/`, `dist/` e datos locais,
sen ocultar fontes nin probas. Podes usar `proyecto/datos/local/` para a
persistencia ignorada. Os datos iniciais deben poder rexenerarse desde o
material versionado.

## 6. Privacidade e seguridade

Non inclúas nomes persoais, correos, teléfonos, expedientes, sinaturas,
credenciais, rutas persoais nin información empresarial confidencial.
Revisa tamén imaxes, diagramas, metadatos e saídas de consola.

Usa un código de proxecto non identificativo, sen listaxes de colaboradores.
O repositorio privado conserva metadatos de autoría de Git. Non é anónimo
nin debe facerse público.

Nos exemplos de configuración usa valores ficticios. Se filtras un segredo,
comunícao e revógao: borralo do último arquivo non o elimina do historial.

## 7. Entregar e defender

Antes da entrega:

- Autoavalía as evidencias coa [rúbrica](rubrica.md).
- Comunica pola aula virtual a versión `proy-entrega-v1`, no prazo da convocatoria.
- Exporta `docs/sintese.md` a `docs/sintese.pdf`, comproba o máximo de dúas
  páxinas e leva esa mesma versión impresa, co número de copias indicado.
- Prepara exposición e demo nun máximo conxunto de 15 minutos e ata
  10 minutos de preguntas. A lectura inicial da síntese ten cinco minutos
  propios. Consulta o [calendario](calendario.md).

As follas do tribunal son modelos docentes. Non debes imprimilas nin gardar
valoracións na túa entrega.

<a id="fluxo-de-traballo"></a>

## 8. Fluxo de traballo, seguimento e corrección

O diagrama resume o proceso. A rúbrica define a puntuación.

```mermaid
flowchart TD
    A["Copia privada e acceso docente"] --> R["Revisións coa titoría"]
    R --> E["Entrega dunha versión identificada"]
    E --> I["Informe previo do repositorio revisado pola titoría"]
    I --> P["Lectura da síntese, exposición, demo e preguntas"]
    P --> C["Consolidación: media de T1, T2 e T3"]
    C --> F["Informe final e devolución"]
    F --> D{"Recuperación na convocatoria aplicable?"}
    D -->|Se procede| M["Melloras e comprobacións indicadas no informe"]
```

### 8.1. Seguimento continuo

Planifícanse **catro revisións formais** coa titoría, sen notas adicionais:

| Revisión                   | Etiqueta inicial   | Obxecto da revisión                                                                                                                                        |
| -------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Alcance                 | `proy-revision-01` | Necesidade, destinatarios, obxectivo, percorrido esencial, límites e viabilidade. Utilízase a [ficha de alcance](../docs/02-alcance.md) xunto co contexto. |
| 2. Deseño e planificación  | `proy-revision-02` | Arquitectura, almacén e modelo de datos, recursos, tarefas, dependencias e riscos.                                                                         |
| 3. Seguimento da execución | `proy-revision-03` | Avance respecto do plan, decisións, dificultades, cambios e comprobacións dispoñibles.                                                                     |
| 4. Revisión final e MVP    | `proy-revision-04` | Preparación e execución da versión, datos e persistencia, validación, documentación e preparación da entrega.                                              |

As datas acórdanse coa titoría. Rexístranse o resultado e as melloras.
As consultas breves non están limitadas a estes fitos. O número de revisións,
incidencias ou commits non dá puntos. A falta dunha revisión non implica
cero nin suspenso automático.

Cada etiqueta identifica un commit e non se move nin sobrescribe.
Para outra versión dunha revisión, usa, por exemplo, `proy-revision-02-v2`.
A entrega ao tribunal usa `proy-entrega-v1` e a recuperación, cando proceda,
`proy-recuperacion-v1`.

### 8.2. Preparación previa á sesión

1. O alumnado comunica a versión de entrega pola aula virtual.
2. Elabórase o **informe previo de R1–R6**, con proposta de ata **6 puntos**,
   evidencias e límites. A automatización é un apoio revisable segundo a
   [rúbrica](rubrica.md#5-aplicación-común-e-revisión-automatizada).
3. A titoría revisa o informe, incluído o non comprobado polas ferramentas.
4. O tribunal recibe a rúbrica, o informe e as follas de valoración en branco.

O informe previo non é a nota final nin anticipa exposición ou demo.
Os informes e correspondencias de códigos son privados e non se envían
automaticamente.

### 8.3. Sesión de presentación

O [calendario](calendario.md) detalla a organización común. A titoría comunica
data, hora, lugar ou modalidade, prazo de entrega e copias da síntese nun
issue dedicado á presentación no repositorio privado de cada estudante.
Os datos persoais quedan fóra do calendario público.

O tribunal le a síntese e observa a exposición, a demo e as respostas.
Cada membro utiliza a [folla individual](tribunal/hoja-individual.md) para
refrendar ou corrixir razoadamente R1–R6 e valorar P1, P2 e D1.

### 8.4. Consolidación e arquivo

Reúnense as tres valoracións, T1–T3, na
[folla de consolidación](tribunal/hoja-consolidacion.md). A titoría coordina
e consolida, pero **non puntúa**. Tampouco se suma a proposta automatizada.
O cálculo e as incidencias réxense pola [rúbrica](rubrica.md#1-estrutura-e-escala).

A folla de cálculo, os orixinais, os cambios xustificados e o informe final
consérvanse nun **arquivo dixital privado**, fóra da entrega do estudante.
O papel é apoio temporal. Os tres membros validan polo procedemento
institucional. O ficheiro editable non substitúe a validación nin a acta.

### 8.5. Informe final e mellora

Tras a sesión, o informe final recolle versión, evidencias, tres valoracións,
medias, total sen redondear, nota oficial e melloras prioritarias.

Se procede recuperación, concreta as melloras e comprobacións que se repetirán,
conservando o válido segundo o réxime aplicable. Estas actuacións atéñense á
convocatoria, sen segunda defensa automática.

A devolución revísase antes de entregala e consérvase no arquivo privado.
