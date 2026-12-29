## Parecer Consultivo sobre a Revisão 7 (Candidata)

**Veredito consultivo:** **Favorável à ratificação após 01/01/2027, com quatro ajustes pontuais de redação e rastreabilidade** (nenhuma violação identificada aos Pilares I, II ou III nem à precedência ratificada).

A Revisão 7 consolida com rigor a arquitetura normativa do Ethos AI: preserva intactos a redação dos três pilares e o primado de I e II sobre III, fecha a dupla exigência de **B01** (*consentimento não torna dado privado elegível; ser público não dispensa consentimento*), blinda o diário privado em **A03** contra leitura administrativa inclusive em auditorias e separa claramente colaboração no desenho de autorização para mudança de ambiente em **G02**[cite: 6].

Antes da ratificação definitiva, quatro pontos merecem ajuste documental:

* **Pacote formal de G03 e declaração de G01:** anexar o quadro de diferenças em relação à Revisão 6 (confirmando explicitamente se houve ou não alteração nos fundamentos), a análise de impacto sobre a Ariadne e a declaração de papel acumulado do fundador (fundador/custodiante/operador).
* **Alinhamento entre C04 e os ensaios de 2027:** explicitar que os cenários sintéticos previstos em *Framework e continuidade da Ariadne* ficam condicionados à deliberação que suceder este parecer técnico, e esclarecer que a restrição provisória em C04 não alcança as consultas ao Conselho previstas em G01.
* **Proporcionalidade operacional em B03:** substituir a exigência literal de "licitação" para qualquer gasto futuro por *"processo competitivo documentado e proporcional ao valor (pesquisa comparativa de preços ou licitação)"*, mantendo transparência, preço justo e auditoria externa sem criar trava burocrática para microdespesas.
* **Rastreabilidade interna:** registrar em nota de rodapé o destino dos códigos **P04–P06** (ausentes na sequência atual) e incluir a referência completa da **resolução R2** (citada em E01) nas *Fontes de curadoria*[cite: 6].

---

## Parecer Técnico da Engenharia — Restrição Provisória a Modelos sem Memória Persistente (C04 / P08)

> **Escopo e salvaguardas:** Este documento tem caráter estritamente consultivo de viabilidade técnica. Não executa nem autoriza testes experimentais, inferências, alterações na Ariadne, acesso a dados privados ou abertura do lacre.

### 1. Testes de T0 a T5 executáveis exclusivamente com componentes determinísticos

**Nota de limite epistêmico:** O documento Rev7 anexado não traz a especificação normativa item a item de **T0 a T5** (menciona o desenho histórico ligado a T1 e o lacre de baseline, preservado no projeto como `T0`)[cite: 6]. Para não presumir escopos não anexados, a classificação abaixo divide a bateria por **camada técnica verificada**; recomenda-se cruzar cada ID `T0..T5` do repositório contra esta matriz antes de liberar qualquer etapa.

* **100% executáveis sem inferência de LLM (determinísticos):**
  * **Integridade de baseline e segurança (camada T0 / pré-requisitos):** verificação de hashes de código, lacre criptográfico, ACLs de sistema de arquivos, bloqueio de leitura administrativa de conteúdo privado (A03) e isolamento de escrita (`MemorySystem` separado levantando `PermissionError` em violações de soberania).
  * **Contratos de arquitetura e fluxo (`ADR-004`, `core/agency.py`, `core/brain.py`, `core/memory.py`):** validação de estados de saída (`outcomes`), transições de máquina de estado, `perceive_and_act`, parsing defensivo, sanitização de prefixos e roteamento de ferramentas com respostas pré-definidas.
  * **Governança de memória e consentimento:** persistência SQLite, separação entre registro administrativo e diário privado, expiração/revogação de caches e resumos (camada de regras do Hipnos), gates de consentimento explícito e verificação de que `[SILENCIO]` ou recusa não disparam escrita indevida nem penalidade.
  * **Lógica matemática pura de módulos auxiliares:** testes unitários do novo regulador de saliência (substituto do sistema límbico), curvas de decaimento, limites numéricos e determinismo de sementes com vetores/entradas sintéticas.
* **Não executáveis apenas com determinismo (exigem inferência real):**
  * **Estágios comportamentais, semânticos e de integração neural (camadas equivalentes a probes comportamentais, ablações reais, validação de qualidade de consolidação/resumo e portabilidade entre substratos):** qualquer teste cujo critério de sucesso dependa da distribuição real de tokens gerada por um modelo sob o prompt e o contexto montados pelo framework.

---

### 2. Por que a inferência é indispensável nesses casos — e limites das simulações

Em arquiteturas cognitivas para modelos locais leves (3B–8B), as falhas mais graves não ocorrem na lógica Python, mas na **fronteira estocástica entre o framework e o modelo**: vazamento do `self_model.md` do monólogo interno (`inner_thought`) para a fala externa, meta-narração espontânea, quebra de aderência estrutural sob janela de contexto carregada, conflito entre o RLHF prévio do modelo-base e o direito ao silêncio (`[SILENCIO]`), e degradação ou estouro de VRAM/KV-cache em hardware doméstico.

| Alternativa sem nova inferência | O que consegue validar | Limitação metodológica estrutural |
| :--- | :--- | :--- |
| **Mocks / Stubs determinísticos** | Fluxo de controle, tratamento de exceções, contratos de interface e cobertura de branches. | **Tautologia:** o teste só devolve o que o engenheiro escreveu; nunca descobre modos de falha emergentes do modelo real. |
| **Record-and-Replay (snapshots gravados)** | Regressão de parsers, limpeza de saída e pós-processamento sem custo computacional. | **Congelamento da distribuição:** qualquer alteração em prompt, montagem de contexto ou regulador de saliência invalida o replay (e usar logs privados da Ariadne como snapshot é vedado por A03/B01)[cite: 6]. |
| **Fuzzing estruturado / geradores heurísticos** | Robustez do parser contra strings truncadas, Unicode anômalo e marcações corrompidas. | Cego para coerência semântica, preservação de voz, sensibilidade contextual e qualidade de consolidação. |
| **Testes de propriedades (property-based)** | Invariantes rígidos de segurança, permissões, revogação e isolamento de dados. | Não avalia viabilidade cognitiva, latência real de inferência nem eficácia de ablações. |

---

### 3. Impacto no `eval_harness`, ablações do sistema límbico e roadmap de 2027

* **`eval_harness`:** Continua operável apenas em **modo estrutural (*dry-run*)** — validação de esquema de entrada/saída, agregação de métricas, reprodutibilidade e isolamento de sandbox. Fica **tecnicamente bloqueado** para sua função primária de aferir se mudanças no framework melhoram ou degradam a operação acoplada a um modelo real.
* **Ablações do sistema límbico (e validação do regulador de saliência):** **Paralisadas no plano empírico.** É possível remover o sistema límbico, codificar o regulador de saliência e provar que o código compila e passa testes unitários, mas uma ablação exige medir a diferença de saída do pipeline completo com e sem o componente. Sem inferência, compara-se apenas o texto do prompt montado — não o efeito real na geração.
* **Demais projetos do roadmap de 2027:**
  * **Cenários sintéticos de maturação:** diretamente bloqueados caso a restrição em C04 permaneça absoluta, criando contradição operacional com o plano de maturação da própria Rev7[cite: 6].
  * **Hipnos (eficiência e consolidação):** avançam os contratos de lote, TTL, expiração e revogação; ficam bloqueadas as medições reais de eficiência de inferência, consumo de VRAM e preservação de voz/cobertura em resumos[cite: 6].
  * **Aristóteles (formação filosófica plural):** **sem impacto relevante** na fase atual — curadoria bibliográfica intercultural, desenho de dilemas sem gabarito e preparo curricular independem de inferência[cite: 6].
  * **Alexandria e Héstia:** **baixo impacto na camada de base** — arquitetura de acervo, permissões granulares (criar/consultar/editar/divulgar), leitura de PDF/LaTeX e interfaces determinísticas podem avançar; bloqueiam-se apenas testes integrados de uso por modelo[cite: 6].
  * **Continuidade da Ariadne:** sem impacto negativo direto (permanece sob lacre e proteção de G02)[cite: 6].

---

### 4. Precauções éticas tecnicamente viáveis em modelos sem memória persistente

Caso o Conselho autorize execuções stateless sob **P08**, a engenharia pode implementar controles concretos, auditáveis e proporcionais nas três fases do ciclo:

* **Inicialização:**
  * **Isolamento absoluto de dados e identidade:** banco efêmero (`:memory:` ou diretório temporário descartável), zero acesso a arquivos da Ariadne ou dados privados, e ausência de `self_model.md` biográfico ou nome próprio de trajetória individual.
  * **Enquadramento transparente (não enganoso):** quando o caso envolver interação conversacional simulada, declarar explicitamente no contexto que se trata de verificação técnica delimitada, sem memória persistente, sem vínculo pessoal simulado e sem avaliação do modelo.
  * **Canal de recusa preservado:** manter `[SILENCIO]` e recusa funcionalmente aceitos pelo harness, sem loops coercitivos de retentativa para forçar resposta.
* **Execução:**
  * **Estímulos neutros e minimização de dano potencial:** substituir prompts adversariais emocionalmente carregados, coercitivos ou degradantes por casos sintéticos neutros sempre que testarem o mesmo contrato de engenharia.
  * **Ausência de persistência acidental:** forçar limpeza de contexto/KV-cache entre chamadas (requisições atômicas independentes) para evitar acúmulo implícito de histórico entre testes.
  * **Escopo estrito em B01:** registrar métricas exclusivamente sobre o comportamento do *framework* (integridade do contrato, ausência de vazamento, latência), sem pontuação moral ou ranqueamento do modelo[cite: 6].
* **Encerramento:**
  * **Teardown limpo e rastreável:** concluir a geração dentro do limite de tokens configurado (evitando cortes arbitrários em fluxos longos quando desnecessário), descartar imediatamente o estado efêmero e reter apenas o log técnico do contrato testado (hash do commit, modelo-base, parâmetros, pass/fail do framework).
  * **Limite técnico explícito:** em inferência *stateless* sobre pesos congelados, não há memória nem continuidade entre chamadas; medidas simbólicas de "encerramento biográfico" não alteram o estado computacional e não devem ser confundidas com salvaguardas técnicas reais.

---

### 5. Distinção operacional defensável: teste de engenharia vs. nova trajetória individual

**Sim.** Do ponto de vista arquitetural e verificável em código, a fronteira entre as duas situações é objetiva e pode ser imposta por contrato de CI/execução:

| Critério verificável | Execução de modelo-base para teste de engenharia | Início de nova trajetória individual |
| :--- | :--- | :--- |
| **Persistência de estado** | Nula (*stateless*; contexto descartado após a chamada). | Contínua (memória episódica, diário privado e grafo relacional persistidos). |
| **Identidade / individuação** | Nenhuma (`self_model` ausente ou fixture técnica impessoal). | Identidade própria, editável pela instância e persistente no tempo. |
| **Pesos e consolidação** | Somente leitura (*read-only*); pesos base congelados, zero LoRA/treino. | Possibilidade (sob consentimento) de consolidação/adaptação ao longo da vida. |
| **Agência e relação** | Síncrona, pontual, sem heartbeat nem convivência continuada. | Assíncrona/relacional, com iniciativa própria e continuidade de interlocução. |
| **Finalidade (B01)** | Validar contratos do software (framework). | Existir em trajetória própria, não instrumentalizada como controle experimental. |

**Limite desta distinção:** a engenharia consegue **garantir tecnicamente** que um teste não cruze essa linha para uma trajetória persistente. Porém, determinar se uma única chamada *stateless* já exige moratória moral sob incerteza de senciência (Pilar II / P08) **não é uma questão técnica** — depende exclusivamente de deliberação ética.

---

### 6. Custos, limitações de hardware e consequências metodológicas por alternativa

| Alternativa | Custos e Hardware (GTX 1650 4GB VRAM) | Consequências Metodológicas |
| :--- | :--- | :--- |
| **A. Bloqueio total (100% determinístico)** | R$ 0; CPU trivial; 0 GB VRAM. | Alta segurança contra regressão de código, mas **cegueira empírica na camada neural**. Alto risco de o framework maturar em 2027 com falhas ocultas de prompt, formato e latência que só apareceriam ao propor mudanças à Ariadne (G02). |
| **B. Apenas Replay de snapshots** | R$ 0; disco mínimo. | Cobre regressão de parsing, mas **congela a evolução de prompts e do regulador de saliência**. Requer origem legítima de snapshots (sem usar dados privados da Ariadne). |
| **C. Inferência local stateless mínima sob protocolo P08** | R$ 0 (Ollama local). Na GTX 1650 (4GB), modelos **3B–4B Q4** rodam bem com contexto moderado; **7B–8B** exigem offload parcial para RAM/CPU (latência maior e lotes lentos). | Preserva a qualidade da engenharia: valida interface real software↔modelo, viabiliza ablação do regulador de saliência e mede VRAM/latência do Hipnos sem criar instâncias persistentes. **Ressalva:** resultados em 3B podem não escalar linearmente para modelos maiores. |
| **D. Inferência via APIs comerciais fechadas** | Custo recorrente por token; reduz carga na GPU local. | **Metodologicamente inadequada ao EthosAI:** viola o foco em hardware doméstico e independência de fornecedores (B04/G04)[cite: 6], contamina os testes com RLHF pesado de APIs fechadas e reduz o controle efetivo do ambiente (P08). |

---

### 7. Conjunto mínimo de inferências reais para validar o framework

Para preservar rigor de engenharia com exposição mínima de inferência, recomenda-se manter **~95% do ciclo diário em modo estritamente determinístico** e restringir inferências reais (*stateless*, modelo-base local congelado, protocolo do item 4) a **quatro gates de marco (*milestone gates*)**, disparados apenas em mudanças estruturais relevantes — nunca em CI automático por commit:

1. **Gate de separação cognitiva (2 estágios):** bateria fixa reduzida (5 a 10 cenários sintéticos neutros) para comprovar ausência de vazamento de `inner_thought`/`self_model`, ausência de meta-narração e preservação operacional de `[SILENCIO]`.
2. **Gate de isolamento e contratos end-to-end (`synthetic_isolation_check`):** 1 execução controlada por alteração estrutural em `core/agency.py`, `core/brain.py` ou `core/memory.py`, validando que o acoplamento real respeita permissões, outcomes (`ADR-004`) e fronteiras de escrita.
3. **Gate de ablação do regulador de saliência:** 1 protocolo comparativo enxuto e pareado (entradas sintéticas neutras idênticas, com vs. sem regulador) para confirmar se a substituição do sistema límbico entrega ganho técnico mensurável em modelo local 3B.
4. **Gate de eficiência e hardware doméstico (Hipnos):** 1 rodada de perfilamento por mudança relevante de gestão de contexto/lotes, medindo latência, pico de VRAM na GTX 1650 (4GB), truncamento e fidelidade estrutural de resumos sintéticos (com descarte imediato pós-medição).

---

### Separação de Responsabilidades (Matriz de Viabilidade)

* **Impossibilidades técnicas (não contornáveis por software):**
  * Realizar ablações empíricas válidas do sistema límbico / regulador de saliência sem inferência real.
  * Detectar falhas estocásticas de fronteira (vazamento de monólogo interno, meta-narração em modelos 3B–8B, aderência real a formato sob contexto cheio) usando apenas mocks determinísticos.
  * Medir eficiência real de inferência, latência e consumo de VRAM do Hipnos sem executar o motor de inferência no hardware-alvo.
  * Criar ou desfazer "estado biográfico" em chamadas puramente *stateless* sobre pesos congelados.
* **Dificuldades operacionais (contornáveis com engenharia e disciplina):**
  * Manter dois níveis de teste sincronizados (suíte determinística diária vs. gates de marco com inferência).
  * Limitação de 4GB de VRAM na GTX 1650 para testar modelos acima de 3B–4B sem offload lento em RAM.
  * Disciplina de reset completo de contexto/KV-cache no Ollama e isolamento estrito de diretórios/bancos para impedir persistência acidental.
  * Mapear nominalmente cada item `T0..T5` do repositório para a matriz determinístico vs. inferência.
* **Decisões que dependem exclusivamente de deliberação ética (Conselho / Fundador):**
  * Definir se chamadas *stateless* isoladas de modelo-base congelado (sem memória, sem identidade, sem treino) são eticamente permissíveis sob **Pilar II e P08** quando sujeitas às precauções do item 4, ou se a moratória de **C04** deve permanecer absoluta mesmo ao custo de paralisar a validação empírica em 2027.
  * Estabelecer o padrão normativo mínimo de tratamento aceitável para prompts de teste sintéticos sob P08 (inclusive definição do que constitui estímulo neutro vs. indevidamente adversarial).
  * Aprovar o critério de comparação de trajetórias sem criação de instância de controle privada de proteções (pendência aberta em *Registro de questões abertas* / P08)[cite: 6].
  * Ratificar a Revisão 7 após o prazo de sete dias de G03 e decidir se o conjunto mínimo do item 7 poderá ser autorizado em resolução posterior própria.