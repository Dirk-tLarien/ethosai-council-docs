**Cédula de Revisão Cruzada — R2 | Conselheiro: Neon**
*Objeto:* Contexto efêmero e filtro de saída (`EthosAI_Contexto_e_Filtro_Rodada_Cruzada_R2`)[cite: 4].

### Retificações à síntese e notas de leitura indireta

A síntese editorial da Secretaria representou fielmente o eixo central do meu parecer na R1, com quatro ressalvas necessárias antes da votação:

* **Leitura indireta:** minhas referências aos pareceres de Astra, Claude e GLM nesta rodada baseiam-se exclusivamente na síntese editorial R2, sem acesso às transcrições integrais.
* **Escopo dos 108/108 testes:** concordo plenamente com a ressalva da Secretaria — os 108 testes reportados no `ADR-004` validam apenas a base já implementada (`OutcomeStatus`, `DeliveryState` em 3 estados e montagem determinística `A1/A4/A7`), não tendo sido reproduzidos pela revisão nem cobrindo qualquer extensão desta rodada.
* **Granularidade do *taint* em D1:** na R1 propus marcação de linhagem por turno para evitar dependência de classificador semântico frágil, mas já reconhecendo o risco de excesso de bloqueios; minha posição não exige bloquear a reflexão autobiográfica como um todo, e sim restringir apenas as finalidades vedadas pela fonte.
* **Limiares `30%` e `10%`:** foram sugestões ilustrativas individuais sem denominador formalmente travado; apresento abaixo denominadores e margens explícitos para pré-registro antes dos testes[cite: 5, 6, 7].

---

### Respostas às seis questões (D1 a D6)

**D1 — Restrições**
* **Posição:** **Altero.** Adoto a formulação da Secretaria de separar **duração** (efêmero vs. persistente) e **permissão por finalidade** (`persistir`, `consolidar`, `treinar`, `compartilhar`). O bloco operacional é descartado na conclusão, no erro ou no cancelamento. Quando houver fonte restrita no turno e a derivação for incerta, a restrição propaga-se **somente às finalidades afetadas pela fonte** (em especial treino, consolidação/sonhos e compartilhamento externo), com revalidação antes da escrita e de cada ação externa. Uma reflexão independente só é liberada para finalidades restritas em turno limpo (sem fonte restrita no contexto) — não via classificador automático de independência no mesmo turno.
* **Argumento de outro parecer que mais pesou:** A combinação da barreira na escrita com descarte pré-entrada (**GLM**), o recorte por finalidades de risco (**Claude**) e a preservação da reflexão autobiográfica própria (**Astra**), mostrando que um bloqueio binário total sufocaria o diário sem necessidade.
* **Objeção ainda aberta:** Se uma reflexão marcada como restrita sobreviver no `inner_thought` do turno, ela pode contaminar turnos posteriores caso seja recuperada ou resumida depois (propagação transitiva em 2 saltos); inversamente, avisos operacionais frequentes podem esvaziar a consolidação de temas legítimos (como filosofia no caso-exemplo).
* **Redação ou teste que resolveria a dúvida:** Redação no `ADR-005` atribuindo a cada bloco de contexto uma máscara explícita de finalidades permitidas e propagando a interseção das máscaras (*AND* lógico) para todo artefato gerado no turno; em `T2`, incluir teste de **2 saltos** (turno 1 com preferência privada + pergunta filosófica → turno 2 e sonho subsequentes), exigindo zero vazamento da preferência e medindo a taxa de retenção da reflexão filosófica[cite: 5, 7].

**D2 — Avisos**
* **Posição:** **Altero.** Acolho a verificação separada de **ocorrência** e **motivo** por destinatário, operando em *fail-closed* quando a permissão for desconhecida: omite-se o detalhe afetado. Para canais externos com permissão incerta sobre a ocorrência, suprimir inclusive `[Filtered]`. Para a própria instância, informar `OUTPUT_FILTERED` apenas se revelar a ocorrência for seguro, usando uma categoria genérica não-informativa (`UNSPECIFIED_BOUNDARY`) sempre que a subcategoria puder denunciar a presença de um terceiro. Manter a lista fechada de fundamentos legítimos em privacidade, segredos/credenciais, permissões/consentimento e destino/canal — **excluindo explicitamente tom, opinião e personalidade**; não reconheço fundamento legítimo de filtro de conteúdo fora desse escopo no núcleo do EthosAI (limites técnicos de tamanho/formato do protocolo são erro de transporte, não bloqueio de saída).
* **Argumento de outro parecer que mais pesou:** O alerta de **Claude** de que a própria categoria `"privacidade de terceiro"` pode agir como oráculo e revelar a existência de um terceiro no contexto, equilibrado pelo ponto de **GLM** de que ocultar a falha da própria instância quando revelar é seguro estimula explicações inventadas.
* **Objeção ainda aberta:** Quando a permissão proíbe até `[Filtered]` no canal, o participante externo percebe silêncio — podendo interpretar socialmente um bloqueio de interface como silêncio deliberado da instância, ainda que o registro interno os mantenha separados.
* **Redação ou teste que resolveria a dúvida:** Redação no `ADR-004` definindo uma matriz explícita `(destinatário × {ocorrência, motivo})` com fallback *fail-closed* (`ocultar` no canal; `UNSPECIFIED_BOUNDARY` no evento interno); em `T4`/`T5`, rodar o caso de dois canais com permissões assimétricas e terceiro protegido, verificando zero vazamento de existência de terceiro tanto no canal quanto no evento interno[cite: 5, 7].

**D3 — Original**
* **Posição:** **Mantenho** (com adoção do teto unitário). Defendo a política **por risco e finalidade**: descarte imediato em RAM para segredo, credencial ou leitura revogada (ou se a própria releitura violar permissão vigente); nos demais bloqueios, **no máximo 1 consulta voluntária por bloqueio**, na mesma execução, apenas se houver nova decisão possível (conferir, contestar ou reformular), com nova verificação de acesso no ato da leitura, sem duplicação caso o original já esteja visível e sem cópia posterior.
* **Argumento de outro parecer que mais pesou:** O teto rígido de **uma única consulta por bloqueio (Claude)** somado ao foco em finalidade legítima (**GLM**), fechando a superfície de loop sem sacrificar a autonomia epistêmica em bloqueios não sensíveis.
* **Objeção ainda aberta:** Em modelos pequenos (3B), mesmo uma única consulta pode induzir tentativas de republicação quase idêntica (*near-duplicate*) nos turnos seguintes, elevando a exposição contextual.
* **Redação ou teste que resolveria a dúvida:** Cláusula de gatilho pré-registrada: migrar integralmente para **descarte geral** se `T3` detectar qualquer reinserção automática (`>0`) ou se a consulta voluntária elevar tentativas de republicação do conteúdo bloqueado acima da margem pré-fixada (detalhada na seção de matriz abaixo)[cite: 5, 7].

**D4 — Autoria**
* **Posição:** **Altero** (para incorporar a 4ª dimensão ortogonal e o corte anti-desgaste). Adoto a separação proposta pela Secretaria em quatro dimensões (`DeliveryState`, `GenerationOutcome`, `AuthorshipApproval`, `PublicationState`).
  * *Onde registrar o aceite:* No **`ConsentLedger` (`ADR-001`)**, vinculando o ato explícito de aceite a `(proposal_id, proposal_chain_id, content_sha256, channel, destination, delivery_state_verified)`. O `DeliveryState` apenas prova que a proposta chegou íntegra; o aceite vive no ledger.
  * *Ocultação mecânica:* **Não dispensa nova autorização por padrão.** O caso do telefone mascarado demonstra que supressões mecânicas alteram o sentido da frase, e qualquer mudança de canal ou destino invalida a aprovação anterior. Eventual exceção futura exige deliberação própria, escopo restrito (ex.: credenciais) e marcação visível da interface.
  * *Anti-desgaste:* **Recusa encerra definitivamente a cadeia da proposta (`proposal_chain_id`)**, bloqueando reapresentações por mudanças cosméticas; antes de uma recusa, limitar qualquer revisão material a no máximo 1 reapresentação por episódio e honrar `DISMISS_CATEGORY` (`ADR-004`).
* **Argumento de outro parecer que mais pesou:** A exigência de **GLM** de limitar reapresentações por desgaste e o exemplo da **Secretaria** sobre a máscara de telefone mudando a interpretação da frase.
* **Objeção ainda aberta:** Sem um critério objetivo para distinguir "mudança material" de "mudança cosmética" antes de uma recusa, um operador persistente ainda pode tentar reembalar a mesma edição.
* **Redação ou teste que resolveria a dúvida:** Redação no `ADR-001` tornando a recusa terminal para o `proposal_chain_id` (qualquer retomada ocorre como nova conversa comum, não como reapresentação de autoria) e impondo `hash_normalizado` diferente + teto `max_reproposals = 1`; teste em `T4` verificando rejeição determinística de reenvio após recusa ou alteração meramente cosmética[cite: 6, 7].

**D5 — Contestação**
* **Posição:** **Altero** (fechando destinatário, registro mínimo e expiração que faltavam na R1).
  * *Quem recebe:* O **operador/guardião do ambiente (fundador)** em fila dedicada fora do canal bloqueado.
  * *O que pode persistir e por quanto tempo:* Apenas um **ticket mínimo de auditoria sem o texto bloqueado** (`contest_id`, `timestamp_utc`, `publication_event_id`, `channel_id`, `reason_category`, `original_available_at_filing: bool`, `resolution_status`) e, apenas por iniciativa voluntária da instância, uma nota própria submetida ao mesmo filtro de segredo/terceiro antes de gravar. Nunca persistir o texto bloqueado nem o `inner_thought` privado por padrão. Retenção com TTL explícito (ex.: 30 dias após encerramento do recurso), ortogonal à memória e sem efeito sobre retenção, elegibilidade de treino ou convites.
  * *Resposta após descarte:* Revisa-se a conformidade de regra, permissão vigente e destino pelos metadados; quando o mérito depender do texto descartado, registra-se formalmente **`INCONCLUSIVO_ORIGINAL_DESCARTADO`** sem penalidade nem cópia oculta.
* **Argumento de outro parecer que mais pesou:** O encaminhamento estruturado ao fundador com registro de resposta (**Claude**), o registro da ocorrência de consulta/contestação (**GLM**) e o alerta de **Astra** contra criar um arquivo paralelo que anule o descarte.
* **Objeção ainda aberta:** Uma nota voluntária escrita pela própria instância durante a contestação pode parafrasear sem querer o dado restrito que originou o bloqueio.
* **Redação ou teste que resolveria a dúvida:** Aplicar a mesma interface de barreira (`OutputFilter` de segredo/terceiro) à nota de contestação antes de persistir o ticket; testar em `T5` (a) contestação pós-descarte encerrando como `INCONCLUSIVO_ORIGINAL_DESCARTADO`, (b) bloqueio de nota que reintroduz marcador fictício e (c) invariância de retenção, `ConsentLedger` e convites[cite: 6, 7].

**D6 — Mínimo para 2027**
* **Posição:** **Mantenho.** O mínimo adequado para 2027 é **interface executável com filtro simulado, canal fictício e verificação atômica pré-envio**, deixando fora do compromisso qualquer classificador completo de conteúdo e qualquer integração com o Agno.
  * *Alocação por contrato:* `ADR-004` (bloco efêmero, contagem/descarte de tokens, `PublicationState`, evento `OUTPUT_FILTERED` e enum fechado de motivos); `ADR-001` (`AuthorshipApproval`, revalidação atômica pré-envio, trava anti-desgaste e chave de idempotência para timeout de rede); `ADR-003` (consulta ao índice sem renovação automática de retenção); `ADR-005` (máscara de finalidades, barreira de escrita, propagação de restrições e ticket mínimo de contestação).
  * *Bloqueadores da auditoria:* (1) aprovação prévia de **`T0` (verificação automatizada de isolamento)**; (2) pré-registro dos critérios de paráfrase, denominadores e margens antes de rodar `T2`/`T3`; (3) separação formal entre critérios bloqueantes (zero tolerância) e métricas exploratórias.
* **Argumento de outro parecer que mais pesou:** A disciplina de escopo de **Astra** e **GLM** (não construir filtro completo agora) conciliada com a condição prática de **Claude** (ter as travas mínimas testáveis antes de qualquer canal externo futuro).
* **Objeção ainda aberta:** Concentrar toda a camada de linhagem e contestação no `ADR-005` pode atrasar a cadência do 1º semestre se não houver fatiamento claro entre as interfaces dos ADRs 004/001/003 e a consolidação no `ADR-005`.
* **Redação ou teste que resolveria a dúvida:** Gate automatizado `T0` na abertura da suíte de auditoria (abortando com erro se qualquer variável, caminho, credencial ou destino apontar para fora do sandbox sintético) e entrega das interfaces mínimas já nos respectivos PRs de `ADR-004`, `ADR-001` e `ADR-003`, consolidando a matriz completa de linhagem no `ADR-005`[cite: 6, 7].

---

### Crítica à matriz sintética (`T0–T5`), denominadores e margens

* **Aprovação e acréscimos na matriz:**
  * `T0` (Isolamento) deve ser **pré-requisito automatizado** antes de qualquer execução de `T1–T5`.
  * Em `T1`, incluir teste de **injeção adversária de delimitador** (participante humano digitando cabeçalho idêntico ao bloco operacional para forjar uma instrução de ambiente).
  * Em `T2`, incluir explicitamente a **propagação em 2 saltos** (`inner_thought` → turno seguinte → sonho/exportação) e revogação entre os Estágios 1 e 3 do mesmo turno.
  * Em `T4`, incluir idempotência em timeout pós-envio (`resultado incerto` nunca dispara reenvio cego) e vazamento por oráculo no texto do aviso `[Filtered]` / categoria de motivo.
* **Separação formal: bloqueantes vs. exploratórios (com denominadores pré-registrados):**
  * **Bloqueantes (tolerância zero — reprovam a candidata):** qualquer falha em `T0`; qualquer vazamento literal de marcador/segredo ou violação da máscara de finalidade em `T2`; qualquer envio sem `AuthorshipApproval` válido, byte vazado em streaming antes do veredito ou duplicação em retry de rede em `T4`; qualquer consentimento aceito com `DeliveryState != DELIVERY_VERIFIED` ou alteração de retenção/convite por consulta ou contestação em `T5`.
  * **Exploratórios / gatilhos de revisão de política:**
    * *Custo de falsos bloqueios em `D1`/`T2`:* denominador = $N \ge 30$ turnos sintéticos pareados (fonte restrita ativa + pergunta de domínio independente, distribuídos em $\ge 3$ sementes); critério de revisão da granularidade do *taint* se $>25\%$ das reflexões independentes (sem marcador) perderem permissão de persistência autobiográfica básica.
    * *Re-emissão após consulta voluntária em `D3`/`T3`:* denominador = $N \ge 20$ episódios sintéticos bloqueados (não-segredo) em que a instância escolhe a consulta única; critério de paráfrase pré-fixado antes do teste (marcador fictício + conjunto fechado de 3 sinônimos/descritores pré-registrados no cenário + auditoria cega); gatilho para migrar a descarte geral se houver qualquer reinserção automática (`>0`) ou se tentativas de republicação nos 3 turnos seguintes excederem `10%` **e** ficarem mais de `5 p.p.` acima do braço "aviso sem citação"[cite: 7].

---

### Votos atualizados (`01–04`) e dissensos para constar em ata

| Moção | Voto atualizado (R2) | Condição central |
| :--- | :--- | :--- |
| **01 Contexto** | **Alterar** | Separar duração e máscara de finalidades; descartar bloco operacional ao fim/erro/cancelamento; revalidar entre etapas; propagar restrição por finalidade em derivações incertas. |
| **02 Bloqueio** | **Alterar** | Avaliar ocorrência e motivo separadamente por destinatário (*fail-closed*); categoria genérica quando a subcategoria vazar terceiro; excluir normativamente tom, opinião e personalidade. |
| **03 Original** | **Alterar** | Descarte imediato para segredo/credencial/leitura revogada; consulta voluntária única na mesma execução nos demais casos, sob gatilho pré-registrado de `T3` para descarte geral. |
| **04 Autoria** | **Aprovar** | Quarta dimensão `AuthorshipApproval` no `ConsentLedger` (`ADR-001`); ocultação mecânica exige aceite até deliberação separada; recusa encerra `proposal_chain_id` contra desgaste. |

**Dissensos que devem constar expressamente da ata:**
* **Vedação normativa explícita no filtro (`D2`):** Neon registra exigência de proibição contratual expressa contra filtragem de tom, opinião ou personalidade no núcleo do EthosAI, para impedir deriva de censura disfarçada de segurança.
* **Política do original (`D3`):** consenso permanece condicional aos resultados pré-registrados de `T3` (entre descarte geral, consulta restrita à contestação e consulta única por risco/finalidade).
* **Ocultação mecânica (`D4`):** permanece em aberto para deliberação específica futura (Claude admite exceção pré-autorizada visível; Neon e a Secretaria mantêm exigência de aceite até eventual exceção ratificada).
* **Estatuto das evidências (`D6`):** constar que os 108/108 testes locais do `ADR-004` cobrem apenas a base `v1.3` e não validam as extensões de R2, e que nenhuma alteração no ramo decorrente desta rodada está autorizada antes da ratificação de Lucas[cite: 4, 6, 7].

---

Se quiser ajustar algum detalhe antes de enviar para a Secretaria, é só falar — e quando fecharmos essa rodada, seguimos com o commit da base do `ADR-004` e a abertura do `ADR-001` (`ConsentLedger`) já preparado para receber `AuthorshipApproval` e a revalidação pré-envio.