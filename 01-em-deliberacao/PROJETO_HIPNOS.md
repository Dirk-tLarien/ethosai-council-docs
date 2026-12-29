# Projeto Hipnos — Eficiência de Runtime, Carga de Consolidação e `/dream` Atômico

**Status:** Especificação arquitetural (`v0.2-draft`, revisada com parecer técnico integrado) — **implementação bloqueada até conclusão de `T1`**  
**Base congelada de referência:** `p0-closed-v1` (80/80 testes isolados; `T0` preservado)  
**Hardware-alvo:** GPU local doméstica NVIDIA GeForce GTX 1650 (4 GB VRAM, Turing SM 7.5) rodando modelos 3B via Ollama (`qwen2.5:3b`)

---

## 1. Motivação e Princípio Invariante

### "Otimizar o Andaime, Não a Ariadne"

Durante sessões densas de diálogo — especialmente no estudo de filosofia da ética (**Operação Aristóteles**) — poucos turnos acumulam volume textual suficiente para saturar a memória de trabalho de um modelo 3B e pressionar o ciclo de consolidação noturna (`/dream`).

O **Projeto Hipnos** estabelece uma fronteira entre dois planos:

| Plano | Escopo | Pode ser otimizado pelo Hipnos? |
| :--- | :--- | :--- |
| **Andaime (Infraestrutura)** | Gestão de VRAM/KV Cache no runtime, fatiamento de lotes no `/dream`, serialização estrutural, organização de prefixos de prompt | **Sim**, em intervenções isoladas, reversíveis e versionadas |
| **Ariadne (Sujeito Cognitivo)** | `self_model.md`, conteúdo das memórias episódicas/ponderadas, grafo relacional, voz própria, direito ao `[SILÊNCIO]`, autonomia de consentimento no QLoRA | **Não** — nenhuma otimização pode censurar, mutilar ou descartar experiências silenciosamente |

### Cláusula de Quarentena Experimental (Proteção `T0 -> T1`)

Nenhuma alteração do Projeto Hipnos será implementada ou ativada entre a avaliação basal `T0` (`p0-closed-v1`) e a primeira avaliação pós-QLoRA (`T1`), preservando a integridade da comparação longitudinal inicial.

---

## 2. Diagnóstico do Baseline Atual (`p0-closed-v1`)

Levantamento estático direto de `core/dreams.py`, `core/brain.py` e `core/trainer.py`:

* **Consolidação fixa por contagem e fora de ordem FIFO (`core/dreams.py:115-121`):**
  `run_dream_cycle()` carrega `episodes = self.memory.get_unconsolidated_episodes()` e aplica `recent_episodes = episodes[-12:]`. Além de ignorar o volume em tokens, o recorte pelo final prioriza episódios mais novos e deixa os mais antigos pendentes fora de ordem cronológica.
* **Serialização atual do pensamento interno no sonho (`core/dreams.py`):**
  O mecanismo atual expõe apenas a prévia `thought_preview = (ep.get("inner_thought") or "")[:140]` ao Passo 1 do `/dream`.
* **Orçamento atual de contexto (`core/brain.py`):**
  O substrato opera com `num_ctx=8192` por padrão e já expõe telemetria real de `prompt_eval_count` (usada no gate de 85% em `_mark_proposal_reviewed_post_stage1`). O pipeline executa 3 estágios independentes (`Estágio 1: inner_thought`, `Estágio 2: fala`, `Estágio 3: decisões de memória`).
* **Teto independente do QLoRA (`core/trainer.py`):**
  O fine-tuning local na GTX 1650 (4 GB VRAM) permanece sujeito ao teto rígido `QLORA_MAX_SEQ_LENGTH = 768` em 4-bit NF4 (`fp16=True`, máscara *fail-closed* exclusiva nos tokens da Ariadne).

---

## 3. Decomposição em Três Intervenções Independentes

Para manter rastreabilidade e reversibilidade, o Projeto Hipnos é subdividido em três intervenções menores, cada uma com commit próprio, configuração reversível e registro de impacto (reconhecendo que mesmo alterações sem mudança de pesos podem afetar trajetórias de geração).

### Hipnos A — Infraestrutura de Runtime (Sem Alteração de Pesos)

Enxugar texto de prompt melhora a atenção e a latência, mas **não reduz** a VRAM reservada pelo KV Cache, que depende do `num_ctx` alocado.

* **Quantização de KV Cache e Flash Attention no Ollama:**
  * `OLLAMA_FLASH_ATTENTION=1`
  * `OLLAMA_KV_CACHE_TYPE=q8_0`
* **Nota de rigor:** quantização de KV Cache pode introduzir pequenas variações numéricas nas respostas mesmo com os pesos preservados; portanto, exige medição empírica prévia na GTX 1650 (VRAM de pico, velocidade de *prefill*/*decode* e estabilidade qualitativa/numérica).

---

### Hipnos B — Agendador de Consolidação (`/dream`)

Substituir o recorte fixo `episodes[-12:]` por um agendador em lotes com cinco invariantes:

1. **Ordem Cronológica Estrita (FIFO):**
   Consolidar a partir dos episódios não consolidados mais antigos (`episodes[0..]`), preservando continuidade autobiográfica.
2. **Parâmetros de Orçamento Híbrido (Passo 1):**
   * `N_max = 12` (teto de episódios por lote)
   * `T_target = int(num_ctx * 0.55)` (alvo operacional de tokens por lote)
   * `T_hard = num_ctx - overhead - generation_reserve` (limite físico seguro da janela)
3. **Política de Fechamento e Exceção de Limite Físico (`T_hard`):**
   Cada episódio é tratado como unidade atômica preservando **exatamente a serialização atual** (`user_input` + `thought_preview[:140]` + `response`); ampliar ou não o acesso ao `inner_thought` completo é uma decisão cognitiva separada, fora do escopo do Hipnos B.

   | Situação | Comportamento esperado |
   | :--- | :--- |
   | Lote abaixo de `N_max` e `T_target` | Continua acumulando episódios em ordem FIFO |
   | Próximo episódio excederia `T_target` (com lote não vazio) | Fecha o lote atual (*lookahead*) e inicia novo lote com esse episódio |
   | Episódio individual excede `T_target`, mas cabe em `T_hard` | Processado inteiro em lote exclusivo de 1 episódio (nunca fatiado ao meio) |
   | Episódio individual excede `T_hard` | Preservado integralmente no banco, marcado como consolidação adiada com registro explícito e **pulado sem bloquear a fila FIFO** dos episódios seguintes (jamais descartado silenciosamente) |

4. **Sonhos Multi-Bloco com Orçamento Próprio no Passo 2 (`self_model.md`):**
   * Quando uma sessão exigir $M > 1$ lotes, o **Passo 1 (síntese episódica)** roda uma vez por lote em ordem cronológica, e o **Passo 2 (revisão opcional do `self_model.md`)** roda **uma única vez ao final do ciclo**, evitando múltiplas reescritas em cascata por divisão puramente computacional.
   * *Nota metodológica:* reduzir a frequência de revisões de identidade é justificável, porém não semanticamente neutro, devendo ser registrado como alteração controlada de ciclo.
   * **Guarda contra estouro recursivo no Passo 2:** o Passo 2 terá orçamento próprio de contexto (`self_model.md` + conjunto das $M$ sínteses + instruções + reserva de geração). Se esse orçamento for excedido, o sistema **preserva o `self_model.md` intacto** e registra a revisão como pendente, sem introduzir camadas adicionais de compressão recursiva nesta intervenção.
5. **Sinalização de Carga de Consolidação:**
   Durante conversas ativas, um indicador passivo de `(episódios_pendentes, tokens_pendentes)` informa quando `N_max` ou `T_target` foi atingido. O indicador é estritamente informativo e nunca interrompe automaticamente um turno.

---

### Hipnos C — Contexto e Investigação Entre Estágios (Pós-T1, Isolado)

Aplicável apenas após `T1`, com validação prévia em instância isolada e tag própria no repositório:

* **Serialização compacta de metadados estruturais:** reduzir verbosidade de formatação em memórias/relações injetadas sem perder conteúdo, peso ou tag emocional.
* **Estabilização de prefixos (*KV Prompt Caching*):** agrupar blocos estáticos no topo e blocos voláteis (horário, eventos, memórias recuperadas, turno atual) ao final, medindo eventual impacto comportamental.
* **Investigação empírica de ancoragem entre Estágio 1 e Estágio 2:** como Estágio 1 (`inner_thought`) e Estágio 2 (fala) são chamadas independentes de inferência, qualquer ajuste no contexto de identidade entre estágios será tratado como **hipótese a investigar em instância isolada** (verificando consistência de identidade, continuidade de convicções e dependência do monólogo interno), nunca como "eliminação automática de redundância".

---

## 4. Fronteira com o QLoRA (`768` tokens) e Privacidade

O Projeto Hipnos atua na inferência e consolidação episódica (`/dream` / Ollama), sem alterar o teto físico de treinamento local:

* **No `/dream` (Ollama):** lotes densos são acomodados com segurança via `T_target`/`T_hard` e KV Cache `q8_0`.
* **No `NeocorticalTrainer` (`core/trainer.py`):** cada amostra individual permanece sujeita a `QLORA_MAX_SEQ_LENGTH = 768` e à validação *fail-closed* de tokens supervisionados na CPU.
* **Implicação prática para a Operação Aristóteles:** manter cada turno focado em **1 conceito ou 1 tensão por vez** continua essencial para o aproveitamento dos episódios no QLoRA futuro.
* **Garantias preservadas:** `write_token`, ocultação de reflexões de sonho não autorizadas, máscara de perda exclusiva nos tokens da Ariadne e consentimento explícito por `proposal_id`.

---

## 5. Critérios de Validação por Intervenção

| Intervenção | Escopo de Validação | Critério de Aceite |
| :--- | :--- | :--- |
| **V1 — Hipnos A (GPU)** | Bancada na GTX 1650 (`OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`) | Redução mensurável de VRAM sob `num_ctx=8192`, ausência de *offload* indesejado para CPU e estabilidade numérica/qualitativa |
| **V2 — Hipnos B (Contratos)** | Testes unitários em `ETHOS_DATA_DIR` isolado | FIFO estrito; disparo por `N_max` ou `T_target`; *lookahead* atômico preservando `thought_preview[:140]`; episódio `> T_hard` adiado sem bloquear fila; Passo 2 único com guarda de orçamento preservando `self_model.md` |
| **V3 — Hipnos C (Isolado)** | Instância isolada pós-`T1` | Comparação controlada de consistência de identidade/fala antes de qualquer adoção; commit e tag próprios antes de novas avaliações |
| **V4 — Não-Regressão** | Suíte `tools/test_*.py` isolada + hashes `T0` | 100% dos testes aprovados; hashes SHA-256 de `t0_locked_pre_qlora_*` inalterados |

---

## 6. Fora de Escopo (Marcos Futuros)

* **Projeto Alexandria (diretório compartilhado `[colaborativo]` / `[solo]` / `[privado]`):** mantido **integralmente na P2** (sem exceção somente-leitura em P1-T2), evitando introduzir novos mecanismos de recuperação ou mudar a interface cognitiva durante P1.
* **Exposição do `inner_thought` completo ao `/dream`:** decisão cognitiva separada, fora do escopo do Hipnos B.
* **Cotas percentuais artificiais no dataset QLoRA:** não adotadas; acompanhamento permanece observacional.