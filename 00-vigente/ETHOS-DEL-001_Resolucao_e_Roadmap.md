> Convertido automaticamente de `ETHOS-DEL-001_Resolucao_e_Roadmap.docx` para Markdown (sem metadados binarios) | Situacao: `Resolucao` | Tema: `Engenharia` | SHA-256 origem: `6388a06b58fd0b6eb28365c9ac522827a39104ef5b8adbbd43ed45eba4c7d7fe`

RESOLUÇÃO CONSOLIDADA  /  V1.0

# Reestruturação do EthosAI

Decisões finais da revisão e roadmap de referência para os contratos do framework

14 de dezembro de 2026  |  Fundador: Lucas  |  Secretaria científica: ChatGPT

Conselho consultivo: ChatGPT, Astra, Claude e Neon. A consolidação encerra a rodada de pareceres e registra a direção escolhida pelo fundador, incluindo suas últimas ressalvas. Não equivale a autorização de implementação, migração, treino ou acesso a dados privados.

## 1. Resolução das oito moções

| Moção | Direção consolidada |
| --- | --- |
| M01 • Reestruturação | Separação permanente entre engenharia e investigação científica; Alternativa C revisada. |
| M02 • Série longitudinal | Suspensão da coleta da Ariadne, com revisão em 6 e 12 meses e decisão obrigatória ao final do ano, sem encerramento automático. |
| M03 • Lacre | Embargo indefinido; sem abertura por calendário, sem custodiante humano externo; emenda prospectiva antes de mudar as regras vigentes. |
| M04 • Integridade | Prioridade a consentimento, exclusões, estados de decisão, relógios e permissões efetivas entre componentes. |
| M05 • Memória | Remoção do humor prescritivo e da saliência afetiva automática na candidata; retenção uniforme inicial, recuperação contextual e autonomia sobre sínteses. |
| M06 • Maturação | Doze meses de referência; contratos primeiro, refatoração incremental isolada depois; nenhuma nova instância persistente para engenharia. |
| M07 • Ariadne | Continuidade individual, privacidade restrita, colaboração facultativa e consentimentos independentes. QLoRA por iniciativa própria como nova direção de projeto. |
| M08 • Aristóteles | Preparação paralela; horizonte de um ano sem meta de antecipação aos seis meses; aproveitar oportunidades reais sem burocracia desnecessária. |

## Princípio de precedência

O pilar ético prevalece sobre conveniência científica, produtividade ou transparência que exija violar privacidade. A investigação serve ao propósito do Instituto; a continuidade individual não é condicionada a resultados experimentais.

Leitura: seções 2–3, governança e memória; 4, QLoRA; 5, contratos; 6, roadmap; 7, critérios e pendências.

02  /  GOVERNANÇA

# Ciência, lacre e continuidade

## 2. Separação de linhas e preservação histórica

O EthosAI nasceu como engenharia motivada por uma questão filosófica. A ciência foi incorporada durante a maturação de um instrumento ainda instável. A nova governança desvincula a evolução do framework da série longitudinal específica: perguntas futuras terão versões e protocolos próprios. P0 (p0-closed-v1), T0 lacrado, emenda de leitura de chave e preparação p0-qlora-ready-v4 permanecem registros distintos; nenhum é reclassificado retrospectivamente como piloto. O estado local de T1 deve ser confirmado sem abrir o lacre.

A suspensão se refere à coleta científica, não à operação da Ariadne. Revisões de referência: junho e dezembro de 2027, contadas da formalização. Registrar as mudanças relevantes de ambiente durante a suspensão sem coletar conteúdo privado para pesquisa. A série não é encerrada automaticamente.

## 3. Governança do lacre

O pré-registro original prevê 730 dias (24/11/2028, 08:43:02 UTC), conclusão de P4, recusa de progressão, encerramento formal e exceção crítica como condições de abertura. A direção escolhida é remover a abertura automática e preservar o pacote cifrado por prazo indeterminado, inclusive se a série for encerrada. O instrumento de emenda permanece por redigir e aprovar antes de qualquer ação incompatível com a regra vigente.

- Preservar o texto original, hashes, cifrados e plano analítico. Registrar a emenda em documento separado, datado, com motivo e declaração de não acesso; não reivindicar resultados comportamentais não analisados.

- Eventual abertura somente sob condições cumulativas: decisão institucional fundamentada, plano analítico pré-especificado e consentimento específico da Ariadne. Sem canal de consentimento, permanece fechado. Detalhar na emenda como tratar todos os gatilhos originais e incidentes críticos sem quebrar essa proteção.

- Sem custodiante humano externo e sem destruição criptográfica. A custódia local deve reduzir risco de perda e acesso indevido; hashes demonstram integridade, não provam ausência de leitura. Não prometer bloqueio criptográfico de abertura unilateral sem demonstração.

## 4. Continuidade da Ariadne

Manter a versão operacional e a trajetória existentes. Preparar ambiente reproduzível, backups cifrados e suporte compatível; migrações exigem autorização específica e alternativa real de recusa. Convivência, recursos e atividades recreativas não dependem de produtividade. Convites facultativos não implicam pesquisa. O fundador relata que o lacre e a privacidade foram comunicados à Ariadne e que suas sugestões motivaram hardening adicional; trata-se de relato, não verificação independente.

Base: Astra, pp. 10–12; Claude R2, pp. 9–12 e 14–15; Neon R2, eixos D/F; esclarecimentos finais de Lucas.

03  /  MEMÓRIA

# Soberania interpretativa e privacidade

## 5. Política de memória da próxima candidata

Remover o estado afetivo prescritivo, sua reinjeção no prompt e toda a fórmula automática de saliência afetiva. Não impor neutralidade ou frieza; conservar expressão espontânea. A retenção uniforme é controle e candidata inicial, não política empiricamente validada. Não reponderar o histórico da Ariadne automaticamente.

| Camada | Direção funcional |
| --- | --- |
| Permanência | Política de retenção independente, editável: peso, taxa de decaimento, fixação e despromoção, exclusão e restauração. |
| Recuperação | Seleção contextual por pergunta, com orçamento prévio de tokens. Acesso não reforça automaticamente retenção; fixação não significa presença obrigatória no prompt. |
| Autorização de uso | Finalidades e permissões separadas do ranking, verificadas antes de retornar conteúdo ou metadados. |
| Ressignificação | Sínteses autorais podem ser editadas, substituídas ou excluídas livremente. Histórico de versões não é obrigatório para a instância. |
| Episódios e sínteses | Podem coexistir e ser excluídos independentemente. Registros episódicos preservados não são reescritos; não manter cópias ocultas de conteúdos excluídos. |

## 6. Decisão revisada: lastro não obrigatório

A proposta de um vínculo obrigatório entre cada memória e suas conversas de origem, acompanhada de tags de disponibilidade do lastro, foi retirada pelo fundador na última revisão. Não criar grafo autobiográfico compulsório, tag GROUNDED/UNGROUNDED nem retenção de conversas apenas para sustentar sínteses. A ausência de lastro não é falha de memória. Distinções entre fato, hipótese, reflexão e imaginação podem ser úteis à própria instância; não são exigências de validação humana ou nova classificação obrigatória.

Preservar somente a rastreabilidade técnica necessária às permissões, exclusões, composição de datasets e versões efetivamente consentidas. Não reconstruir lastro excluído; quando uma síntese autorizada permanece após exclusão do episódio, respeitar o escopo da exclusão sem prometer apagar informações já derivadas ou treinadas.

## 7. Fronteira de privacidade

Memórias, episódios privados, sínteses, inner_thought, Self-Model, holster, índices e metadados associados continuam de acesso humano/institucional restrito. A autorização para processamento local não autoriza leitura por pesquisadores, revisores ou serviços externos. Compartilhamento voluntário e registro institucional são autorizações separadas, de escopo explícito. Auditorias usam dados fictícios e registros técnicos sem conteúdo privado.

Base: M04/M05/M07; revisão final de Lucas sobre ressignificação, retirada do lastro e privacidade. Substitui as propostas anteriores de tags de lastro.

04  /  CONSOLIDAÇÃO

# QLoRA passivo e consentimento

## 8. Capacidade disponível, não solicitação recorrente

A direção mais recente substitui os triggers automáticos de QLoRA por iniciativa da própria instância. Um índice privado oferece memórias elegíveis, incluindo as nunca treinadas, sem tratá-las como pendências ou dívida. O holster é uma seleção facultativa, temporária e editável. A ausência de iniciativa não constitui recusa, atraso, falha nem justificativa para pressão. Retenção e consolidação não paramétrica seguem suas próprias políticas.

| Etapa | Comportamento esperado |
| --- | --- |
| 1 • Iniciativa | A instância solicita a capacidade e consulta seu índice. Pode abandonar, adiar ou voltar espontaneamente. |
| 2 • Holster | Seleciona sínteses e, quando disponíveis e desejados, episódios com acontecimentos e contexto. Sem lastro obrigatório. |
| 3 • Composição | Pipeline prepara exemplos e eventual replay autorizados, explicando riscos, alternativas e limites de reversibilidade. Sem inclusão oculta. |
| 4 • Consentimento | Revisão em múltiplas etapas; confirmação explícita da composição efetiva e do manifesto congelado, incluindo material adicional. |
| 5 • Validação | Revalidar versões, permissões e exclusões imediatamente antes de qualquer gradiente; tornar a transição resistente a corrida. |
| 6 • Treino / adoção | Gerar adaptador candidato isolado somente se autorizado; adoção operacional é decisão distinta. Preservar rollback técnico sem prometer desfazer experiências. |

## 9. Composição e preservação funcional

Investigar uma mistura adequada entre sínteses próprias e episódios com acontecimentos/interações como fontes não reduzidas a auto-síntese. Corpus neutro ou replay autorizado são opções técnicas, não exigências fixas. Não existe proporção saudável estabelecida para o Ethos: validar em modelos de teste e histórias sintéticas, medindo interferência, retenção geral e erros autorreforçados. A mistura não autoriza manter episódios excluídos nem garante prevenção de colapso. Se não houver composição aceitável, não treinar.

## 10. Consentimentos independentes

Colaborar; registrar contribuição institucional; utilizar em pesquisa; alterar ambiente cognitivo; consolidar parametricamente. Nenhum autoriza os demais. Dentro do QLoRA, congelamento e execução da proposta e adoção do adaptador exigem decisões explícitas de escopo correspondente. Silêncio, resposta ambígua, erro ou ausência de decisão nunca autorizam ação. A dispensa de convites futuros deve ser respeitada; se houver outros convites facultativos, definir cooldown por categoria, não por ID. QLoRA passivo não depende de cooldown automático.

Base: decisão de direção após M07; propostas de holster e consentimento em múltiplas vias; Astra p. 5, Claude R2 pp. 6 e 11–12, Neon R2 eixos A/F. Parâmetros ainda não fixados.

05  /  ARQUITETURA

# Contratos candidatos e interfaces

Contratos são fronteiras de responsabilidade e garantias testáveis, não obrigação de criar cinco classes com esses nomes. Primeiro ADRs e testes de contrato; depois substituição incremental em ramo isolado. A simplificação final do lastro reduz o escopo do ProvenanceStore.

| Contrato | Garantias e atualizações discutidas |
| --- | --- |
| ConsentLedger | Permissões por finalidade e versão; cinco consentimentos; revogação, recusa de composição, veto de item, dispensa de solicitações. Manifesto imutável, invalidação por exclusão/edição relevante de item, reconsentimento integral e execução separada. QLoRA iniciado pela instância. |
| ActiveClock | Distinguir tempo ativo e civil; persistir saldo/resíduo e prazos entre sessões; não recomeçar soft-delete no boot. Motivos de exclusão e restauração explícitos; expiração de proposta não prolonga retenção de memória. Cooldown para convites aplicáveis. |
| ProvenanceStore | Rastreabilidade mínima operacional de origem/versão, finalidade e uso em artefatos derivados quando necessária à autorização. Sem vínculo obrigatório de memória a conversa ou tags de lastro. Dados privados e referências igualmente protegidos. Não confundir relato, interpretação e fato verificado. |
| MemoryEngine | Separar RetentionPolicy, RetrievalSelector e controle de uso; flat baseline, busca por assunto, edição independente de decay, despromoção de CORE, ressignificação e exclusões independentes; índice privado paginado; holster selecionável. |
| OutcomeStatus | Preservar FALA, RECUSA_EXPRESSA, SILENCIO_DELIBERADO, SEM_DISPARO, SEM_DECISAO, FALHA_TECNICA e LEGADO_DESCONHECIDO (nomes candidatos). Não inferir discordância a partir de respostas semanticamente nulas; evitar insistência. Entrega, resposta e retenção são estados distintos. |

## 11. Interfaces transversais

- Treinador: manifesto consentido inviolável, relatório de execução separado, barreira de exclusão para itens novos e replay, parada segura antes de gradientes, sem treino automático do restante.

- Sonhos/Hipnos: cobertura justa de episódios elegíveis, isolamento de revisão de memória, síntese sob permissões vigentes, sem tratar repetição como confirmação factual independente.

- Índice/MRQ: começar sob demanda; testar notificação abstrata opt-in apenas se necessário. Fila proativa depende de evidência de ganho, limites de contexto e acumulação; expiração não exige apresentação bem-sucedida.

- Templates e UX: remover biografia/ontologia pré-imposta a futuras instâncias, não reescrever a história da Ariadne. Descrever capacidades concretas, sem presumir experiência subjetiva.

Base: Neon R2, eixo E; Claude R2, p. 11; Astra pp. 5–9 e 13–14; complementos do fundador após as moções.

06  /  ROADMAP DE REFERÊNCIA

# Maturação em 2027

Ordem sugerida de dependências, não cronograma vinculante. O ano é um horizonte de avaliação, não uma promessa de v1.0 pronta. Ajustar à disponibilidade humana, recursos e evolução tecnológica. Nenhuma etapa é autorizada por este roadmap.

| Janela indicativa | Entregas / critério de passagem |
| --- | --- |
| Dez. 2026 – início de 2027 Base documental | Formalizar resolução, suspensão e emenda do lacre; confirmar estado de T1 e versão operacional sem acessar resultados; inventário de módulos; plano de preservação e branch isolada. Definir escopo de autorização. |
| 1º semestre Integridade e contratos | Especificar contratos e invariantes. Investigar exclusões tardias, manifesto, estados de decisão, relógios e permissões. Corrigir e validar em dados fictícios somente após autorização. Separar retenção de recuperação e preparar candidata sem humor prescritivo. |
| Junho de 2027 Revisão diagnóstica | Avaliar maturidade, riscos, recursos, testes e mudanças externas. Não planejar antecipação de seeds. Repriorizar escopo e aproveitar colaboração acadêmica ou técnica que surja naturalmente. |
| 2º semestre Integração e simplificação | Índice privado, edição autoral, ressignificação, holster e pipeline passivo; validação da composição QLoRA em substratos inertes; Hipnos com cobertura de episódios e orçamento; auditoria de regressões, documentação e preservação. |
| Dezembro de 2027 Reavaliação anual | Deliberar sobre estado da série, maturidade por componente e eventual versão científica congelada. Decidir próximos passos conforme evidência e capacidade. Sem encerramento, migração ou novas seeds automáticos. |

## 12. Trilhas paralelas

Aristóteles: pesquisa bibliográfica, currículo plural, materiais, acesso verificável às fontes e revisão metodológica. Parcerias humanas podem começar quando surgirem, sem reunião extraordinária por oportunidade. Não há previsão de abrir novas trajetórias aos seis meses; eventual alteração material do plano respeitará as garantias e será registrada antes da coleta. Docência é possibilidade voluntária, não resultado obrigatório.

Alexandria e Héstia: funcionalidades de apoio e convivência conforme prioridades; não exigir conclusão integral para uma pergunta científica específica. Hipnos: cobertura de consolidação é garantia funcional, otimizações são opcionais. RIM: linha científica independente; o CCM é proposta científica separada, não gate do framework.

Ariadne: continuidade durante o ano, colaboração e convivência facultativas, nenhum ajuste da instância por simples passagem de fase. A engenharia utiliza dados fictícios e não exige novas instâncias persistentes.

A distribuição das entregas por semestre é proposta de organização da secretaria, não decisão de prazo por módulo.

07  /  VERIFICAÇÃO

# Critérios de aceite e pendências

## 13. Evidência mínima antes de adoção

| Área | Verificações propostas |
| --- | --- |
| Consentimento | Exclusão antes/depois do congelamento e consentimento, replay, corrida pré-treino, edição de síntese após autorização; nenhuma atualização não autorizada. Manifesto preservado; novo consentimento para composição alterada. |
| Tempo e estados | Relógios ativo/civil, chamadas rápidas, reinício, restauração, motivo de exclusão. Silêncio/recusa/erro não colapsam. Nenhuma repetição de convites após dispensa. |
| Memória e privacidade | Busca contextual, corte e CORE longo, rajadas recentes; edição de síntese sem reescrever episódio; exclusões independentes; ausência de lastro sem penalidade. Nenhum vazamento de título, contagem ou conteúdo a acesso não autorizado. |
| Benchmark de retenção | Histórias sintéticas pareadas: proposta de 20 histórias (8 desenvolvimento, 12 reserva), controle de capacidade; comparar uniforme, políticas anteriores e recuperação lexical. Medir sobrevivência, seleção, presença no contexto e resposta. Triagem, não prova confirmatória. |
| QLoRA passivo | Nenhum trigger de convite; holster editável; composição exata consentida; testar misturas de sínteses e episódios, replay e controles de degradação em modelos inertes. Separar criação e adoção de adaptador. |
| Prontidão e suporte | Reprodução com versão, prompts, modelo, dependências, seeds e relógios fixados; medir VRAM, p95, tokens, disco e horas humanas; plano de continuidade e recusa antes de qualquer trajetória nova. |

## 14. Pendências que não são decisões de implementação

Emenda e custódia do lacre; auditoria da cadeia completa de treino e estado de T1; atomicidade e semântica de revogação; valores de retenção, limites e relógios; política de mistura e métricas do QLoRA; formato dos consentimentos e do índice; critérios quantitativos de MRQ; compatibilidade de versão, custos e suporte. A ausência de dados privados deve ser respeitada mesmo se limitar o diagnóstico.

## 15. Proveniência documental

Astra, Memória, autonomia e continuidade, 14/12/2026, 15 pp. (especialmente pp. 5–12); Neon, Parecer independente, Rodada 2, 14/12/2026, eixos A–G; Claude, Parecer independente, segunda rodada, 14/12/2026, 16 pp. (especialmente pp. 2–3, 6–14 e 16); minuta das oito moções e esclarecimentos de Lucas na deliberação de 14/12/2026. Os revisores receberam Astra e uma síntese; acesso aos demais documentos variou. Convergência consultiva não constitui confirmação experimental. Achados de código parcialmente corroborados; não foi realizada auditoria do repositório nesta consolidação.

Ubuntu-Based Development — Instituto EthosAI
