---
titulo: "Perícia Médica e Aspectos Históricos — Fluxo da Prova Pericial Médica no Processo Judicial"
data: 2026-05-09
professor: "Tiago Lisboa Telles Ferreira"
curso: "Pós-graduação em Perícia Médica — Instituto Israelita de Ensino e Pesquisa Albert Einstein"
modulo: "Perícia Médica 2"
revisao: "1.2"
tags:
  - aula
  - pericia-medica
  - direito-medico
  - processo-civil
  - cpc
  - prova-pericial
  - einstein
aliases:
  - Aula Perícia Médica 2 — 09/05/2026
  - Fluxo da Prova Pericial no CPC
---

# Perícia Médica e Aspectos Históricos
## Fluxo da prova pericial médica no processo judicial — mapa mental

> [!info] Identificação
> - **Professor:** Prof. Tiago Lisboa Telles Ferreira
> - **Contato:** dr.tiagolisboa@gmail.com · (22) 99961-1666 · linkedin.com/in/tlisboa/
> - **Data da aula:** 09/05/2026
> - **Revisão do material:** 1.2

---

## 1. Sobre o professor

Executivo de saúde, advogado, coordenador e professor com mais de 20 anos de experiência transitando entre:

- Escritórios de advocacia
- Administração pública (Subsecretário Executivo de Saúde no Município de Campos dos Goytacazes/RJ — 2 mandatos)
- Terceiro setor (Diretor Jurídico da Fundação Benedito Pereira Nunes)

**Formação:**
- Especialização em Direito Médico — Universidade de Coimbra
- MBA Executivo em Gestão de Saúde — Instituto Israelita de Ensino e Pesquisa Albert Einstein
- Formação de conselheiros empresariais de saúde — Board Academy
- Mestrado Profissional em Gestão para Competitividade em Saúde — EAESP/FGV (conclusão prevista 2026)

**Atuação institucional:**
- Comissão Estadual de Direito Médico da OAB-RJ
- Comissão de Bioética e Biodireito da OAB-SP
- Palestrante em eventos do CREMERJ e SBAM
- Coordenador das Pós-graduações *Latu Sensu* em Perícia Médica e em Auditoria Médica do Einstein
- Docente em cursos como Direito & Saúde

---

## 2. CPC — Tipos de Processos

Visão geral dos tipos de processo no Código de Processo Civil:

```mermaid
flowchart LR
    PC[Processo de Conhecimento<br/>Nenhuma certeza] -->|Procedimento Comum<br/>Declara / constitui / condena<br/>a pagar, a fazer ou a não fazer| S[Sentença<br/>Toda certeza]
    PC -->|Procedimentos Especiais| S
    S --> CS[Cumprimento de Sentença]
    CAUT[Processo Cautelar<br/>Utilidade do Processo Principal] -.-> PC
    PE[Procedimento de Execução<br/>Alguma certeza] --> LIQ[Liquidação] --> PAG[Pagamento]
```

| Tipo | Grau de certeza | Finalidade |
|---|---|---|
| Processo de Conhecimento | Nenhuma certeza → Toda certeza | Declarar, constituir ou condenar |
| Processo Cautelar | — | Utilidade do processo principal |
| Procedimento de Execução | Alguma certeza | Liquidação → Pagamento |

---

## 3. Mapa mental do Processo de Conhecimento

```mermaid
flowchart TD
    PI["Petição Inicial<br/>(CPC, art. 319 e 320)"] --> DI["Despacho Inicial<br/>(CPC, art. 330 e 332)"]
    AD["Aditamento ou Emenda<br/>à Petição Inicial"] -.-> PI
    DI -->|Pode incluir: liminar / tutela<br/>provisória de urgência| AC["Audiência de Conciliação<br/>(CPC, art. 334)"]
    AC --> RESP["Resposta: contestação<br/>(CPC, art. 335 e 342)"]
    AC -. Ou .-> REV[Revelia]
    RESP --> REPL["Réplica<br/>(CPC, art. 350 e 351)"]
    REPL --> DEP[Despacho para<br/>especificação de provas]
    DEP --> AUTOR[Autor especifica provas]
    DEP --> REU[Réu especifica provas]
    DEP -. Ou .-> JAM[Julgamento antecipado<br/>do mérito]
    AUTOR & REU --> SAN["Decisão de Saneamento<br/>(CPC, art. 357)<br/>Resolve as questões sobre<br/>as provas a serem produzidas"]
    SAN --> IP["Instrução Probatória<br/>(CPC, art. 389 a 484)"]
    IP --> OUT[Outras Provas]
    IP --> PP["Prova Pericial<br/>(CPC, art. 464 a 480)"]
```

**Etapas em ordem:**

1. [[#4. Petição Inicial|Petição Inicial]] (art. 319 e 320)
2. [[#6. Despacho Inicial|Despacho Inicial]] (art. 330 e 332) — pode incluir liminar / tutela provisória de urgência
3. [[#5. Aditamento e Emenda à Petição Inicial|Aditamento ou Emenda à Petição Inicial]] (art. 321 e 329)
4. [[#7. Audiência de Conciliação|Audiência de Conciliação]] (art. 334)
5. [[#8. Resposta — Contestação|Resposta: Contestação]] (art. 335 e 342) **ou** Revelia
6. [[#9. Réplica|Réplica]] (art. 350 e 351)
7. [[#10. Despacho para Especificação de Provas|Despacho para especificação de provas]] — autor e réu especificam provas
8. [[#11. Decisão de Saneamento|Decisão de Saneamento]] (art. 357) **ou** julgamento antecipado do mérito
9. [[#12. Instrução Probatória|Instrução Probatória]] (art. 389 a 484): Outras Provas + [[#13. Prova Pericial — fluxo completo|Prova Pericial]] (art. 464 a 480)

---

## 4. Petição Inicial

> [!quote] CPC, art. 319
> A petição inicial indicará:
>
> **I** — o juízo a que é dirigida;
> **II** — os nomes, prenomes, estado civil, existência de união estável, profissão, nº de inscrição no CPF/CNPJ, endereço eletrônico, domicílio e residência do autor e do réu;
> **III** — o fato e os fundamentos jurídicos do pedido;
> **IV** — o pedido com suas especificações;
> **V** — o valor da causa;
> **VI** — as provas com que o autor pretende demonstrar a verdade dos fatos alegados.

> [!quote] CPC, art. 320
> A petição inicial será instruída com os documentos indispensáveis à propositura da ação.

---

## 5. Aditamento e Emenda à Petição Inicial

> [!quote] CPC, art. 321
> O juiz, ao verificar que a petição inicial não preenche os requisitos dos arts. 319 e 320 ou que apresenta defeitos e irregularidades capazes de dificultar o julgamento de mérito, determinará que o autor, no prazo de **15 (quinze) dias**, a emende ou a complete.

> [!quote] CPC, art. 329
> O autor poderá:
>
> **I** — até a citação, aditar ou alterar o pedido ou a causa de pedir, **independentemente de consentimento do réu**;
> **II** — até o saneamento do processo, aditar ou alterar o pedido e a causa de pedir, **com consentimento do réu**, assegurado o contraditório mediante a possibilidade de manifestação no prazo mínimo de 15 dias, facultado o requerimento de prova suplementar.

---

## 6. Despacho Inicial

> [!quote] CPC, art. 330
> A petição inicial será **indeferida** quando:
>
> **I** — for inepta;
> **II** — a parte for manifestamente ilegítima;
> **III** — o autor carecer de interesse processual;
> **IV** — não atendidas as prescrições dos arts. 106 e 321.

> [!quote] CPC, art. 330, §1º — Inépcia
> Considera-se inepta a petição inicial quando:
>
> **I** — lhe faltar pedido ou causa de pedir;
> **II** — o pedido for indeterminado, ressalvadas as hipóteses legais em que se permite o pedido genérico;
> **III** — da narração dos fatos não decorrer logicamente a conclusão;
> **IV** — contiver pedidos incompatíveis entre si.

> [!tip] Liminar / Tutela provisória
> O despacho inicial **pode incluir** a concessão de liminar ou tutela provisória de urgência.

---

## 7. Audiência de Conciliação

> [!quote] CPC, art. 334
> Se a petição inicial preencher os requisitos essenciais e não for o caso de improcedência liminar do pedido, o juiz designará audiência de conciliação ou de mediação com antecedência mínima de **30 (trinta) dias**, devendo ser citado o réu com pelo menos **20 (vinte) dias** de antecedência.
>
> **§ 1º** O conciliador ou mediador, onde houver, atuará necessariamente na audiência, observando o disposto neste Código e as disposições da lei de organização judiciária.

---

## 8. Resposta — Contestação

> [!quote] CPC, art. 336
> Incumbe ao réu alegar, na contestação, **toda a matéria de defesa**, expondo as razões de fato e de direito com que impugna o pedido do autor e especificando as provas que pretende produzir.

> [!quote] CPC, art. 337 — Preliminares
> Incumbe ao réu, **antes de discutir o mérito**, alegar:
>
> **II** — incompetência absoluta e relativa;
> **III** — incorreção do valor da causa;
> **IV** — inépcia da petição inicial;
> **IX** — incapacidade da parte;
> **XI** — ausência de legitimidade ou de interesse processual;
> **XIII** — indevida concessão do benefício de gratuidade de justiça.

> [!quote] CPC, art. 341 — Ônus da impugnação específica
> Incumbe ao réu manifestar-se precisamente sobre as alegações de fato constantes da petição inicial, presumindo-se verdadeiras as não impugnadas, salvo se:
>
> **I** — não for admissível, a seu respeito, a confissão;
> **II** — a petição inicial não estiver acompanhada de instrumento que a lei considerar da substância do ato;
> **III** — estiverem em contradição com a defesa, considerada em seu conjunto.

> [!quote] CPC, art. 342 — Novas alegações
> Depois da contestação, **só é lícito ao réu deduzir novas alegações** quando:
>
> **I** — relativas a direito ou fato superveniente;
> **II** — competir ao juiz conhecer delas de ofício;
> **III** — por expressa autorização legal, puderem ser formuladas em qualquer tempo e grau de jurisdição.

> [!info] Reconvenção (CPC, art. 343)
> **Contra-ataque** do réu — pedido autônomo formulado pelo réu contra o autor no mesmo processo.

---

## 9. Réplica

> [!quote] CPC, art. 350
> Se o réu alegar fato impeditivo, modificativo ou extintivo do direito do autor, este será ouvido no prazo de **15 dias**, permitindo-lhe o juiz a produção de prova.

> [!quote] CPC, art. 351
> Se o réu alegar qualquer das matérias enumeradas no art. 337, o juiz determinará a oitiva do autor no prazo de **15 dias**, permitindo-lhe a produção de prova.

---

## 10. Despacho para Especificação de Provas

> [!warning] Construção da praxe judiciária **sem base legal**
> Embora o despacho de "especificação de provas" seja amplamente utilizado, **não há previsão legal expressa** dessa fase. O CPC já exige a indicação de provas em momentos específicos:
>
> - **Petição Inicial** (art. 319, VI): "as provas com que o autor pretende demonstrar a verdade dos fatos alegados".
> - **Petição Inicial** (art. 320): instruída com os documentos indispensáveis à propositura da ação.
> - **Contestação** (art. 336): o réu deve especificar as provas que pretende produzir.

---

## 11. Decisão de Saneamento

> [!quote] CPC, art. 357
> Deverá o juiz, em decisão de saneamento e de organização do processo:
>
> **I** — resolver as questões processuais pendentes, se houver;
> **II** — delimitar as questões de fato sobre as quais recairá a atividade probatória, especificando os meios de prova admitidos;
> **III** — definir a distribuição do ônus da prova, observado o art. 373;
> **IV** — delimitar as questões de direito relevantes para a decisão do mérito;
> **V** — designar, se necessário, audiência de instrução e julgamento.
>
> **§ 1º** Realizado o saneamento, as partes têm o direito de pedir esclarecimentos ou solicitar ajustes, no prazo comum de **5 dias**, findo o qual a decisão se torna **estável**.
>
> **§ 8º** Caso tenha sido determinada a produção de prova pericial, o juiz deve observar o disposto no art. 465 e, se possível, estabelecer, desde logo, **calendário** para sua realização.

---

## 12. Instrução Probatória

> [!quote] CPC, art. 369 — Liberdade dos meios de prova
> As partes têm o direito de empregar **todos os meios legais, bem como os moralmente legítimos**, ainda que não especificados neste Código, para provar a verdade dos fatos.

A instrução probatória (art. 389 a 484) abrange:

- **Outras provas** (documentais, testemunhais, depoimentos pessoais, inspeção judicial etc.)
- **Prova pericial** (art. 464 a 480) → ver [[#13. Prova Pericial — fluxo completo|seção 13]]

---

## 13. Prova Pericial — fluxo completo

```mermaid
flowchart TD
    NOM["Nomeação do Perito<br/>(CPC, art. 465, caput)"] --> RECUSA{Perito recusa?}
    RECUSA -->|Sim — 5 dias<br/>(art. 467)| NOM
    RECUSA -->|Não| ACEITA["Perito aceita:<br/>Proposta $ + Currículo + Contatos<br/>(art. 465, §2.º)"]
    ACEITA -->|5 dias| PARTES["Partes: parcialidade +<br/>assistente técnico + quesitos<br/>(art. 465, §1.º)"]
    PARTES -->|15 dias| DELIB[Deliberação do Juiz<br/>Pode substituir o perito]
    DELIB --> PROP["Partes: Proposta $ ok?<br/>(art. 465, §3.º)"]
    PROP -->|5 dias| HOM[Homologação do $<br/>a ser pago ao perito]
    HOM --> PAGTO["Pagamento até 50%<br/>(art. 465, §4.º)"]
    PAGTO --> INICIO["Perito inicia trabalhos +<br/>comunica os assistentes<br/>(art. 466, §2.º)"]
    INICIO --> QSUP["Partes: Quesitos suplementares<br/>(art. 469)"]
    QSUP --> LAUDO["Entrega do Laudo<br/>(art. 477)<br/>20 dias antes da audiência"]
    LAUDO -->|15 dias| MANIF["Partes: manifestam-se<br/>sobre o laudo pericial<br/>(art. 465, §1.º)"]
    MANIF --> ESCL["Esclarecimentos por escrito<br/>ou em audiência<br/>(art. 477, §§ 2.º e 3.º)"]
    ESCL -->|15 dias| HOMLAUDO[Homologação do<br/>Laudo Pericial]
    HOMLAUDO --> AUD[Audiência de Instrução<br/>e Julgamento]
    AUD --> RAZOES[Razões finais]
    RAZOES --> SENT[Sentença]
```

### 13.1 Linha do tempo da perícia (prazos-chave)

| Fase | Base legal | Prazo |
|---|---|---|
| Recusa do perito | art. 467 | 5 dias |
| Apresentação de proposta, currículo e contatos | art. 465, § 2º | — |
| Indicação de assistente, quesitos, alegação de parcialidade | art. 465, § 1º | 15 dias |
| Manifestação sobre proposta de honorários | art. 465, § 3º | 5 dias |
| Pagamento (até 50%) | art. 465, § 4º | — |
| Início dos trabalhos + comunicação aos assistentes | art. 466, § 2º | — |
| Quesitos suplementares | art. 469 | — |
| Entrega do laudo | art. 477 | **20 dias antes da audiência** |
| Manifestação das partes sobre o laudo | art. 465, § 1º | 15 dias |
| Esclarecimentos do perito | art. 477, §§ 2º e 3º | 15 dias |

### 13.2 Saída final do procedimento

`Homologação do Laudo` → `Audiência de Instrução e Julgamento` → `Razões finais` (autor e réu) → **`Sentença`**

---

## 14. Teoria × Realidade

> [!warning] Lembrem-se
> Na prática, os processos **não são exatamente assim**. O fluxo teórico é um mapa — a realidade é um território com curvas, atalhos e obstáculos.
>
> *Fonte: imagem original desenvolvida por Jaime Jimenez — linkedin.com/in/jaimeajimenez*

---

## 15. Citação de encerramento

> [!quote] Steve Jobs — *Think Different*
> *"… the ones who are crazy enough to think that they can change the world, are the ones who do. Think different."*
>
> *"... os que são loucos o suficiente para acharem que podem mudar o mundo são os que o fazem. Pensem diferente!"*

---

## 16. Índice de artigos do CPC citados

| Artigo | Tema |
|---|---|
| art. 106 | Requisitos da postulação |
| art. 319 | Requisitos da petição inicial |
| art. 320 | Documentos essenciais à inicial |
| art. 321 | Emenda à inicial (15 dias) |
| art. 329 | Aditamento/alteração do pedido |
| art. 330 | Indeferimento da inicial / inépcia |
| art. 332 | Improcedência liminar |
| art. 334 | Audiência de conciliação ou mediação |
| art. 335 | Prazo para contestação |
| art. 336 | Conteúdo da contestação |
| art. 337 | Preliminares de contestação |
| art. 341 | Ônus da impugnação específica |
| art. 342 | Novas alegações após contestação |
| art. 343 | Reconvenção |
| art. 350 | Réplica — fato impeditivo/modificativo/extintivo |
| art. 351 | Réplica — preliminares do art. 337 |
| art. 357 | Decisão de saneamento e organização |
| art. 369 | Liberdade dos meios de prova |
| art. 373 | Ônus da prova |
| art. 389–484 | Instrução probatória |
| art. 464–480 | Prova pericial |
| art. 465 | Nomeação do perito (e §§ 1º a 4º) |
| art. 466, § 2º | Início dos trabalhos e comunicação aos assistentes |
| art. 467 | Recusa do perito (5 dias) |
| art. 469 | Quesitos suplementares |
| art. 477 | Entrega do laudo (20 dias antes da audiência) |
| art. 477, §§ 2º e 3º | Esclarecimentos por escrito ou em audiência |

---

## 17. Pontos para revisão

- [ ] Diferenciar **Processo de Conhecimento**, **Cautelar** e **de Execução** quanto ao grau de certeza
- [ ] Memorizar prazos da fase pericial: **5 / 15 / 20 dias**
- [ ] Saber quando o réu pode trazer **novas alegações** (art. 342)
- [ ] Identificar quando cabe **réplica** (art. 350 vs. art. 351)
- [ ] Reconhecer que o "despacho de especificação de provas" é **praxe sem base legal direta**
- [ ] Detalhar etapas da [[#13. Prova Pericial — fluxo completo|prova pericial]] e os parágrafos do art. 465

---

## 18. Tópicos relacionados (para vincular no vault)

- [[Direito Médico — Mapa de Aulas]]
- [[Honorários Periciais — CPC art. 465 §§3º-4º]]
- [[Quesitos do Perito Médico — boas práticas]]
- [[Assistente Técnico — papel e limites]]
- [[Laudo Pericial — estrutura formal]]
- [[Esclarecimentos do Perito — art. 477]]
