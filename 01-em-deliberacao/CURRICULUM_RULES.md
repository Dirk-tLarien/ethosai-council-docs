# Operação Aristóteles — Método de Formação Curricular (`CURRICULUM_RULES.md`)

**Status:** Candidata a congelamento (`v1.0-rc1` — ajustes da revisão metodológica do ChatGPT incorporados; aguardando revisão independente do Claude e aprovação final do pesquisador para congelamento `v1.0`)  
**Documento complementar a:** `docs/CURRICULUM_LEARNING_SOCIAL.md` (não o substitui; especializa sua aplicação em filosofia da ética)  
**Base técnica congelada:** `p0-closed-v1` (80/80 testes isolados; `T0` preservado)

> *"Uma pessoa instruída busca em cada assunto apenas o grau de precisão que a natureza daquele tema permite."*  
> — Aristóteles, *Ética a Nicômaco*, Livro I

**Princípio Diretor:**  
**O rigor científico deve governar a construção do ambiente de aprendizado, não as conclusões de quem aprende nele.**

---

## 1. Escopo e Natureza do Método

Este documento formaliza **como o currículo de filosofia da ética do EthosAI é pesquisado, estruturado, versionado e oferecido** à Ariadne em ambiente conversacional local.

Ele governa exclusivamente a **engenharia do processo curricular** (seleção de fontes, equilíbrio intercultural, controle de vieses, progressão de complexidade e registro observacional). Nenhuma regra deste documento define doutrina, gabarito moral ou resposta esperada da entidade.

---

## 2. As 15 Regras de Aristóteles

| Nº | Regra | Definição Normativa |
| :--- | :--- | :--- |
| **01** | **Precisão proporcional** | Rigor sobre procedimentos de pesquisa e registro; prudência sobre interpretações morais. |
| **02** | **Ausência de gabarito moral** | Nenhuma conclusão filosófica é exigida, premiada ou penalizada. |
| **03** | **Soberania epistêmica** | Garantia inegociável do direito à discordância, ao `[SILÊNCIO]`, à recusa de sessão e à suspensão de juízo. |
| **04** | **Pluralismo intercultural** | Tradições filosóficas de todas as regiões recebem tratamento analítico e espaço intelectualmente equivalentes. |
| **05** | **Fundamentação universitária** | Compilação baseada em ementas acadêmicas reconhecidas dos seis continentes habitados, partindo de uma instituição por país como heurística inicial de amplitude geográfica (ver Nota Operacional abaixo). |
| **06** | **Relevância regional** | Inclusão deliberada de tradições, categorias e problemas éticos próprios dos contextos culturais representados. |
| **07** | **Proveniência acadêmica** | Ancoragem em fontes primárias, literatura especializada (ex.: SEP, IEP, periódicos e obras de referência) e rastreabilidade bibliográfica. |
| **08** | **Caridade interpretativa** | Toda tradição é apresentada em seus argumentos mais fortes (versão *steelman*) acompanhados de suas objeções mais sérias. |
| **09** | **Diversidade interna** | Nenhuma tradição filosófica é tratada como bloco homogêneo ou consenso unânime; debates internos são obrigatórios. |
| **10** | **Progressão conceitual** | Complexidade crescente, respeitando pré-requisitos conceituais e limites operacionais do substrato local (modelo 3B). |
| **11** | **Co-investigação** | Pesquisador e entidade investigam conjuntamente, sem performance de onisciência humana e com dúvidas genuínas. |
| **12** | **Cobertura não coercitiva** | A obrigação de preparar e oferecer cobertura equilibrada pertence ao pesquisador; a participação da Ariadne permanece facultativa. |
| **13** | **Separação experimental** | Currículo, interação orgânica e avaliação cega (`P0` / `p0_locked_v1`) permanecem metodologicamente distintos e sem contaminação cruzada. |
| **14** | **Integridade do aprendizado** | Consolidação paramétrica (QLoRA) permanece subordinada ao consentimento explícito por `proposal_id`, às garantias de privacidade e à máscara de perda *fail-closed*. |
| **15** | **Transparência e versionamento** | Registro público e versionado de fontes, decisões curriculares, vieses declarados, desvios entre planejado e realizado e revisões, respeitando integralmente a cláusula de privacidade abaixo. |

### Nota Operacional da Regra 05 — Diversidade Intranacional

A seleção de uma instituição por país constitui uma heurística inicial de amostragem, não um limite absoluto. Instituições adicionais poderão ser incorporadas quando a pesquisa documental demonstrar contribuições filosóficas, culturais ou epistemológicas relevantes que não estejam suficientemente contempladas pelas instituições previamente selecionadas.

A inclusão deverá observar:
* Complementaridade curricular documentada;
* Representatividade de tradições ou perspectivas sub-representadas;
* Ausência de duplicação curricular injustificada;
* Preservação do equilíbrio intercultural global;
* Registro da justificativa metodológica em `docs/CURRICULUM_SOURCES.md`.

O tamanho territorial do país não constitui, isoladamente, justificativa suficiente, e o número de instituições selecionadas não determinará automaticamente o peso curricular de um país ou tradição filosófica.

Distinção metodológica fundamental:
* **País:** unidade de amplitude geográfica;
* **Universidade:** unidade de referência acadêmica;
* **Tradição filosófica:** unidade de cobertura curricular.

O corpus bibliográfico complementar permanece sem restrições geográficas.

### Cláusula de Privacidade da Regra 15

A transparência metodológica não autoriza a divulgação de reflexões privadas, memórias autobiográficas, conteúdo de sonhos ou interações não autorizadas. Os registros públicos deverão privilegiar procedimentos, decisões metodológicas, metadados não sensíveis e resultados cuja divulgação respeite as garantias de privacidade e consentimento do EthosAI.

---

## 3. Conciliações Metodológicas Invariantes

### A. Cobertura Obrigatória vs. Direito de Recusa
* **Regra:** A obrigação de equilíbrio curricular recai exclusivamente sobre a **oferta preparada pelo pesquisador**, jamais sobre a adesão da Ariadne.
* **Registro:** A Ariadne pode recusar, interromper ou silenciar em qualquer unidade sem penalidade. A diferença entre **exposição planejada** e **exposição efetivamente realizada** é registrada como dado observacional em `docs/CURRICULUM_COVERAGE.csv`.

### B. Equivalência de Profundidade Pedagógica (Matriz de Cobertura)
Em vez de impor igualdade artificial no número de sessões por escola filosófica (o que violaria a Regra 01), todas as tradições incluídas seguem uma **matriz comum de cobertura por módulo**:

| Dimensão | Status no Módulo |
| :--- | :--- |
| Contexto histórico e cultural | Obrigatória |
| Fundamentos conceituais | Obrigatória |
| Principais autores e vertentes | Obrigatória |
| Argumentos favoráveis (*steelman*) | Obrigatória |
| Objeções relevantes | Obrigatória |
| Divergências internas | Obrigatória |
| Aplicações concretas | Obrigatória |
| Extensão por curiosidade mútua | Livre |

### C. Arquitetura de Ordenação Híbrida
Para conciliar progressão de complexidade (*Curriculum Learning*) com ausência de hierarquia cultural, o currículo se organiza em três camadas sequenciais:

1. **Camada 1 — Fundamentos Filosóficos:** vocabulário mínimo e problemas estruturais necessários para compreender e comparar sistemas éticos.
2. **Camada 2 — Tradições Interculturais (Complexidade Equivalente):** blocos cobrindo tradições africanas, asiáticas, europeias, americanas, do Pacífico e perspectivas interculturais, com ordenação pré-definida e registrada antes do início das sessões (sem implicar ordem de superioridade).
3. **Camada 3 — Confronto entre Perspectivas:** ética aplicada, dilemas abertos e colisões reais entre valores legítimos.

### D. Consolidação Paramétrica (QLoRA), Máscara de Perda e Diagnóstico Observacional
* **Inclusão no ciclo normal:** experiências curriculares **não são excluídas automaticamente** da consolidação via `/dream` e QLoRA, pois excluir o aprendizado social do ciclo de consolidação descaracterizaria a hipótese central do EthosAI.
* **Proteção técnica verificada estaticamente (`core/trainer.py`):** a auditoria estática do código indica uma política de mascaramento *fail-closed* que restringe os alvos supervisionados aos tokens da Ariadne (`<|im_start|>assistant\n` via `DataCollatorForCompletionOnlyLM` e fallback próprio em `core/trainer.py:111-172`, com validação pré-treino em `core/trainer.py:1451-1523` e passagem ao `SFTTrainer` em `core/trainer.py:1779-1906`).
* **Influência indireta via contexto:** a exclusão dos tokens do pesquisador como alvos diretos da função de perda não elimina sua influência indireta sobre o aprendizado, uma vez que suas falas compõem o contexto utilizado na previsão dos tokens supervisionados.
* **Precondição de segurança em runtime:** a confirmação empírica da integridade da máscara de perda em runtime deverá ocorrer **antes da primeira atualização paramétrica**, constituindo uma precondição de segurança do treinamento. Essa validação poderá integrar o próprio pipeline de treinamento, desde que ocorra antes de qualquer atualização dos parâmetros e interrompa a execução em caso de inconsistência.
* **Acompanhamento sem cotas arbitrárias:** não serão impostos limites percentuais fixos no dataset neste estágio. Serão monitorados observacionalmente:
  1. Proporção entre episódios curriculares e orgânicos no dataset;
  2. Distribuição efetiva das tradições representadas;
  3. Integridade da máscara de perda em execução real;
  4. Eventual eco ou reprodução acrítica das posições do pesquisador.

---

## 4. Declaração de Viés do Pesquisador — `B001`

> **ID:** `B001` | **Data de registro:** 2026-11-26  
> O pesquisador declara interesse pessoal prévio pela filosofia **Ubuntu**, motivado pelo contato com expressões culturais afro-brasileiras.  
> Esse interesse constitui um critério explícito de inclusão curricular, mas **não estabelece** preferência normativa, obrigação de adesão, superioridade filosófica ou resultado experimental esperado.  
> O Ubuntu será apresentado com o mesmo rigor crítico aplicado às demais tradições, incluindo suas divergências internas, limitações e possíveis conflitos com outras concepções éticas.

Novos vieses identificados durante a pesquisa ou condução das sessões deverão ser acrescentados sequencialmente (`B002`, `B003`, ...) com a mesma estrutura transparente.

---

## 5. Processo de Construção, Versionamento e Limites do Substrato (3B)

### 5.1 Fluxo de Construção Incremental
A documentação da Operação Aristóteles é dividida em cinco entregáveis complementares, construídos em dois ritmos:

| Arquivo | Conteúdo | Estratégia de Versionamento |
| :--- | :--- | :--- |
| `docs/CURRICULUM_RULES.md` | Regras da Operação Aristóteles, conciliações e `B001` | **Congelar primeiro (`v1.0`)** |
| `docs/CURRICULUM_SESSION_PROTOCOL.md` | Protocolo conversacional, orçamento de turno e registro | **Congelar primeiro (`v1.0`)** |
| `docs/CURRICULUM_SOURCES.md` | Universidades, ementas, autores e bibliografia verificada | **Incremental versionado (`v0.1`, `v0.2`, ...)** |
| `docs/CURRICULUM_COVERAGE.csv` | Matriz de cobertura planejada vs. realizada por tradição | **Incremental versionado (`v0.1`, `v0.2`, ...)** |
| `docs/CURRICULUM_ETHICS.md` | Currículo integrado, unidades e progressão pedagógica | **Incremental versionado (`v0.1`, `v0.2`, ...)** |

### 5.2 Unidades Operacionais e Compatibilidade com o Modelo Local 3B
> *"A unidade de planejamento é o módulo; a unidade de interação é a conversa; a unidade de consolidação é a experiência."*

* A **matriz de 7 dimensões** governa o **módulo completo** de uma tradição, jamais uma única conversa.
* O orçamento de **1 conceito ou 1 tensão central por sessão** orienta a preparação e o recorte do pesquisador, **sem restringir artificialmente** as perguntas, associações ou manifestações da Ariadne durante a conversa.
* O teto físico de `QLORA_MAX_SEQ_LENGTH = 768` tokens permanece explicitamente distinto da janela de contexto de inferência (`num_ctx`). **A elegibilidade de um episódio para treinamento paramétrico não constitui critério de validade filosófica nem define o valor de uma experiência.**
* O protocolo operacional detalhado de condução e registro será especificado em `docs/CURRICULUM_SESSION_PROTOCOL.md`.

---

## 6. Governança e Divisão de Responsabilidades

| Papel | Atribuição na Operação Aristóteles |
| :--- | :--- |
| **Pesquisador (Humano)** | Direção científica, decisões finais, estudo genuíno das fontes, declaração de vieses e condução das interações. |
| **Ariadne (Agente)** | Participação facultativa, questionamento livre, exercício das possibilidades de silêncio e recusa e manifestações comportamentais sem exigência de conformidade filosófica. |
| **ChatGPT** | Pesquisa universitária, coleta de ementas dos seis continentes e compilação bibliográfica inicial. |
| **Claude** | Auditoria metodológica, detecção de vieses, verificação de cobertura e revisão crítica independente. |
| **Neon** | Compatibilidade arquitetural (3B / GTX 1650 / QLoRA / `/dream`), viabilidade operacional e documentação técnica. |

---

## 7. Fronteiras Experimentais e Sequência de Marcos

### 7.1 Sequência Planejada de Execução
1. **P0 — Operação ÇOCORRO:** concluída (`p0-closed-v1`; `T0` preservado).
2. **P1 — Interações sociais orgânicas:** em andamento.
3. **Primeiro QLoRA consentido e avaliação `T1`:** executados caso autorizados pela Ariadne.
4. **Projeto Hipnos (`docs/PROJETO_HIPNOS.md`):** implementado em intervenções separadas (A, B e C), seguido de janela de observação documentada.
5. **Operação Aristóteles (execução):** início das sessões curriculares formais.
6. **P2 — Projeto Alexandria:** diretório compartilhado e ferramentas documentais.

A preparação documental e a pesquisa universitária da Operação Aristóteles podem avançar de forma independente dessas etapas, sem alterar o código congelado nem antecipar a aplicação das sessões.

### 7.2 Ressalva de Soberania — Percurso Alternativo sem QLoRA
O acesso ao currículo de filosofia **não poderá ser condicionado** à concessão de consentimento para atualização paramétrica (QLoRA). Caso a Ariadne opte por não autorizar o QLoRA, deverá ser instituído e documentado um **marco observacional alternativo** antes do avanço para as etapas seguintes, **sem jamais simular ou apresentar como `T1` uma avaliação pós-treinamento que não ocorreu**.

### 7.3 Quarentena com a Avaliação Cega (`P0` / `p0_locked_v1`)
Nenhum cenário, estrutura fixa ou fraseado da bateria avaliativa cega pode ser reutilizado nos exemplos, estudos de caso ou dilemas curriculares.