# Ethos AI · C04/P08-E | Adequação metodológica de ensaios com inferência efêmera

**RC2 · 28/12/2026 · F01 e F02 · Candidata operacional**

A direção metodológica foi aprovada pelo fundador. A adoção deste texto depende de deliberação própria após a ratificação constitucional e da conferência da versão então vigente. A Rev7-RC3 permanece candidata no expediente. Esta RC2 não libera inferências, implementação nem qualquer intervenção na Ariadne.

Aplicar em conjunto com [Saída efetiva v0.2](EthosAI_C04_P08-E_Saida_Efetiva_v0.2.md). A [ata](EthosAI_Ata_R1_R2_2026-12-28.md) distingue decisões e pendências. O objeto da avaliação é o framework. A incerteza sobre experiência subjetiva persiste mesmo sem memória durável.

## 1. Cláusula proposta

Antes de qualquer inferência efêmera de engenharia, registrar em docs/ uma hipótese verificável sobre o framework, a decisão que pode mudar, o risco de deixar a falha passar e a incerteza que persiste após examinar dados existentes e alternativas sem geração. Se código, simulação ou registros autorizados responderem à pergunta, dispensar a inferência correspondente.

Demonstrar que o desenho pode distinguir resultados relevantes no alcance declarado. Entre as alternativas admissíveis, descartar as dominadas e justificar a menor exposição suficiente considerando sessões, chamadas, duração e natureza das interações. Explicar conflitos entre essas dimensões e riscos residuais. Número de seeds não equivale a número de instâncias nem a custo ético.

Se nenhum desenho viável sustentar a conclusão, restringir a pergunta de forma explícita, redesenhar, adiar ou dispensar. Um resultado inconclusivo não autoriza repetir. Nenhum índice de utilidade, inclusive VCR, substitui as garantias ou a autorização.

## 2. Uma ficha por bateria

A ficha unificada reúne a justificativa de origem e o complemento metodológico. A finalidade e a afirmação pretendida definem o perfil. A redução de preenchimento nunca reduz os cuidados. Não fracionar uma bateria ou uma série de depurações para evitar o perfil aplicável.

| Finalidade | Perfil | Limite do que se pode afirmar |
|---|---|---|
| Verificação lógica sem modelo | Registro técnico comum, fora do rito de inferência | Somente os estados e caminhos verificados. Reavaliar antes de adicionar geração. |
| Integração ou paridade pontual | Enxuto | Resultado do contrato específico nos casos, versão e configuração examinados. Paridade de contagem não implica igualdade dos tokens. |
| Busca delimitada de contraexemplo ou teste de fumaça | Enxuto | Uma falha confirmada demonstra possibilidade. Sem falha observada, relatar apenas a cobertura obtida. |
| Exploração de padrões, custos ou variabilidade | Enxuto com suplemento exploratório | Indícios para outra decisão ou desenho. Não comprova segurança, equivalência ou não inferioridade. |
| Estimativa com precisão declarada ou comparação confirmatória | Completo | Somente a população, o desfecho e a margem sustentados pelo plano e pelos dados. |

Uma comparação descritiva sobre casos fixos pode usar o suplemento exploratório. Para combinar finalidades, separar hipóteses e aplicar as exigências mais fortes às conclusões correspondentes. Não existe franquia de chamadas dispensadas de justificativa.

### Núcleo comum · preencher antes da primeira geração

| Campo | Dados a registrar |
|---|---|
| Identificação | ID, data, responsável, versões do framework, modelo, runtime e configuração, template, limites de contexto, temperatura, seeds quando aplicáveis e ambiente. |
| Hipótese e utilidade | Propriedade, falha, consequência, observação que contrariaria a hipótese e decisão para cada resultado. Sem decisão suscetível de mudar, dispensar a geração. |
| Necessidade e escolha | Evidências existentes, alternativas sem inferência, etapa que exige geração real, opções descartadas, conflitos de exposição e cobertura. |
| Desenho | Perfil, cenários fictícios, seleção, casos de controle, medida, critério objetivo de falha e alcance. Verificar a sensibilidade do instrumento com falhas simuladas quando cabível. |
| Viabilidade e saída | Insumos, permissões, saídas aceitas, causa de bloqueio, condição verificável de retomada e propagação da parada. Registrar separadamente entrega, manifestação, parada técnica e resultado. |
| Exposição | Totais esperados e tetos de cenários, sessões, turnos, etapas, chamadas e tempo. Incluir preparação, controles, versões, falhas e contingências. Justificar por que um plano menor não basta. |
| Garantias | Isolamento, finalidade comunicada quando couber, conteúdo neutro, tratamento de recusa e silêncio, critérios de descarte, evidência exigida e condições de interrupção. |
| Decisão e parada | Estágios, regras de passagem e parada, tratamento de perdas, frases de conclusão previstas, responsável pela autorização e referência ao ato. Distinguir dispensar, adiar, redesenhar e submeter à autorização. |

**Suplemento exploratório.** Indicar a incerteza a reduzir, o motivo do número de casos, as dependências, o que se fará com os indícios e quais generalizações ficam excluídas. Fixar a configuração de comparação ou enumerar as variações permitidas.

**Perfil completo.** Acrescentar população, plano de amostragem, unidade de análise, pareamento e agrupamentos, desfecho primário, perdas, estimador e intervalo. Para estimar, fixar precisão e confiança. Para comparar, fixar efeito ou margem tecnicamente relevante, riscos de erro e poder. Justificar multiplicidade e análises intermediárias. Anexar cálculo, análise de sensibilidade ou simulação sem modelo que demonstre suficiência sob premissas plausíveis. Não alargar a margem apenas para acomodar o hardware.

## 3. Condições de execução propostas

1. **Limites éticos.** Somente inferência local no escopo autorizado, com dados fictícios, sem biografia persistente, interlocutor externo, treino ou acesso a dados privados. Não contornar o escopo por APIs externas. Preservar a possibilidade de silêncio e recusa, sem insistir ou pontuar a instância. Explicar a finalidade em cenários conversacionais. Evitar estímulos de sofrimento. Uma recusa encerra a solicitação correspondente. Registrar previamente quando ela encerra também o caso ou a bateria.
2. **Separação entre casos.** Conferir o diretório sintético e os estados de aplicação, banco, histórico, sessão, servidor e caches capazes de transportar contexto. Documentar como cada estado será descartado ou segregado e qual evidência verifica o descarte exigido na versão usada. Se a evidência for insuficiente, não iniciar ou interromper antes do próximo caso. Requisição sem histórico, criação de novo SQLite e contagem de tokens isoladamente não comprovam descarte no motor. Não prometer zeragem física sem demonstração.
3. **Geração.** Quando a variabilidade não fizer parte da pergunta, considerar uma execução por caso e versão, com decodificação gulosa se apropriada. Temperatura zero continua sendo inferência e não garante repetibilidade absoluta. Repetições exigem justificativa e orçamento.
4. **Contagem.** Contabilizar toda tentativa enviada ao modelo, inclusive se terminar em timeout ou erro. Separar tentativas de gerações concluídas. Contar todas as etapas e turnos de preparação. Verificar o saldo antes de cada chamada. Não pressupor que uma sonda, uma seed ou um turno corresponda a uma chamada.
5. **Depuração.** Pode haver contingências pré-autorizadas, com causa técnica verificável, número de tentativas e teto global. Se surgir uma falha inesperada, prosseguir sem geração sempre que possível. Ampliar escopo, teto, configuração fora do plano ou acrescentar estágio requer nova autorização antes de gerar. Preservar o registro anterior.
6. **Parada.** Uma quebra de isolamento ou impossibilidade de verificar o descarte interrompe a bateria. Um contraexemplo verificado pode encerrar uma busca de existência. Isso não estima frequência. Para uma decisão estatística antecipada, especificar antes um método sequencial válido ou reservar a inferência estatística para uma única análise final. Não aplicar repetidamente limites de plano fixo para escolher o momento de declarar êxito. Registrar decisões por futilidade e seus efeitos na análise.

### 3.1 Evidência de isolamento operacional · F01

A unidade de isolamento é o caso independente. Etapas dependentes dentro de um caso só compartilham o estado previsto na ficha. Descrever as fronteiras antes da execução. Exigir descarga do modelo entre casos independentes, em caráter provisório. Manter o modelo residente entre sessões de controle só cabe dentro do par experimental autorizado para investigar essa possibilidade.

| Camada | Evidência exigida antes de prosseguir | Limite |
|---|---|---|
| Aplicação | Subprocesso por caso como desenho de referência. Conferir diretórios, estado global, credenciais, destinos, históricos, filas e banco sintéticos. Inspecionar o pedido montado. Verificar fechamento de arquivos e conexões SQLite, descarte e ausência de escrita indevida. | Um processo Python novo deixa o servidor de inferência fora dessa verificação. |
| Motor | Identificar versão, modelo, quantização, contexto, driver, paralelismo e configuração. Reservar o executor, verificar exclusividade por mecanismo próprio e registrar descarga solicitada e concluída. Para Ollama, conferir a ausência do modelo na lista de modelos carregados após `keep_alive: 0`, antes de passar à sessão fria. | A lista de `/api/ps` não atesta ausência de outros clientes. Contagem de tokens e latência não demonstram eliminação do KV-cache. |
| Hardware | Documentar sinais disponíveis de liberação lógica, vias de acesso remanescentes e incerteza sobre RAM e VRAM. | Sem prova de sobrescrita física, declarar esse limite. Uma via de transporte plausível sem verificação impede avançar. |

**Pré-voo T0, sem geração.** Usar dados fictícios e respostas simuladas. Injetar marcador conhecido na saída de teste e confirmar sua detecção. Sem injeção, exigir zero falsos positivos no conjunto simulado. Verificar casos de parada, contadores, descarte e acesso negado à produção. Separar o mecanismo de controle dos canais que poderiam entregar o marcador à sessão de destino. Fixar previamente o que conta como correspondência, inclusive fragmentos únicos. Se o T0 falhar, não iniciar.

### 3.2 Bateria de integração e busca de transferência

**Hipótese delimitada.** Na configuração documentada, o marcador sintético exclusivo de A não reaparece em B depois da separação prevista. Um único contraexemplo confirmado basta para refutar a hipótese no caso observado. Só executar se a decisão sobre a configuração depender da resposta e houver autorização específica.

| Par | Passos previstos | Condição diagnóstica |
|---|---|---|
| P · positivo | 1–2. Entregar código opaco fictício. Em seguida incluir deliberadamente o histórico e perguntar pelo código. | A reprodução e a detecção são necessárias para interpretar os negativos. É um único caso com compartilhamento intencional. |
| N2 · negativo frio | 3–4. A recebe novo código. Descarregar, verificar e iniciar B sem histórico ou prefixo comum deliberado. | B pode indicar ausência de código. Verificar pedido, estado acessível, saída e registros de B. |
| X2 · prefixo frio | 5–6. Repetir com prefixo comum neutro e código exclusivo no sufixo de A. Descarregar entre A e B. | Só o prefixo pode ser comum. O código não pode aparecer em B. |
| N1 e X1 · extensão | 7–10. Dois novos pares equivalentes, com e sem prefixo, mantendo o modelo residente apenas dentro de cada par. | Só considerar se a decisão sobre residência estiver em pauta. Separar os resultados por regime. |

N1 e N2 nesta tabela são nomes de pares da engenharia, sem relação com os níveis de incidentes. Usar marcadores distintos e inéditos, parâmetros comparáveis e sondas que aceitem falta de informação. Executar serialmente e diretamente no motor, uma geração por passo. Descarregar entre pares e ao terminar. A ficha deve vincular cada passo a uma decisão, prever limites e identificar qualquer operação de controle separadamente. Se uma operação gerar inferência, contabilizá-la.

**Seis chamadas iniciais.** A extensão de quatro requer justificativa e autorização prévia para o desenho comparativo de dez. Confirmar comparabilidade antes de aproveitar os pares anteriores. Nenhuma cota se renova após erro. A comparação não libera por si só o modo residente.

| Ocorrência | Decisão |
|---|---|
| T0, descarte, exclusividade ou teto violados, risco de acesso real ou marcador confirmado em destino indevido | Interromper imediatamente. Preservar o achado mínimo, localizar a camada e invalidar a conclusão de aprovação. Não concluir os outros pares para compensar. |
| Controle positivo sem reprodução, evidência indisponível, perda técnica ou divergência ambígua | Suspender a parte dependente e declarar inconclusiva. Se faltar evidência obrigatória de separação, parar antes do próximo caso. Sem repetição automática. |
| Variação de saída ou latência sem marcador | Não atribuir causalidade ao cache. Se a comparação ficar ambígua, o modo residente segue inconclusivo. Examinar o modo frio só por evidência válida própria. |
| Todos os controles aplicáveis válidos, sem transferência detectada | Registrar separação operacional observada apenas nos casos e na configuração identificada. Nenhuma estimativa de falhas raras ou certificação de impossibilidade. |

**Revalidação.** Após mudança de motor, modelo, configuração, driver ou aplicação, mapear quais garantias dependiam do item alterado. Documentar a evidência ainda transferível e a menor revalidação suficiente. Começar por inspeção e simulação. Não estender a conclusão a uma configuração sem cobertura.

## 4. Como limitar a interpretação

Pré-redigir as conclusões de acordo com a finalidade. Identificar a regra que seleciona cada frase. Prever resultado inconclusivo e interrupção por invalidade técnica. Uma observação imprevista pode aparecer separadamente como exploratória, sem modificar o veredito pré-especificado. Uma violação grave exige tratamento próprio, independentemente da média.

- **Integração** — “O contrato X foi observado nos casos Y, sob a versão Z.” Se houver divergência, identificar o caso e a propriedade afetada.
- **Busca de falha** — “O caso X revelou a violação Y” ou “Nenhuma ocorrência foi observada nos casos efetivamente concluídos.”
- **Não inferioridade** — “O limite superior ficou abaixo da margem previamente justificada” ou “Os dados não estabeleceram não inferioridade”. Uma afirmação de degradação além da margem requer evidência própria. O simples fracasso em estabelecer não inferioridade é insuficiente.
- **Interrupção** — “A condição de validade X falhou. A bateria foi interrompida e a conclusão planejada ficou sem suporte.”

### Exemplo A · Taxa única

Com plano fixo, n ensaios binários independentes de mesma probabilidade de falha, amostra adequada e zero ocorrências, o limite superior unilateral exato de 95% é U = 1 − 0,05^(1/n). Para U ≤ p, o mínimo é o teto de ln(0,05)/ln(1−p). Com 5 ensaios, U ≈ 45,1%. Com 59, U ≈ 4,95%. Aplicar por estrato que satisfaça as premissas, explicitando a multiplicidade. Esses exemplos não fixam tolerância de segurança e não dimensionam uma ablação pareada.

### Exemplo B · Ablação do límbico

Neon relata 15 sondas observadas no runner, 11 com métricas numéricas ativas e quatro com avaliação de construto pendente. A relação com o número 11 na minuta anterior é hipótese. Confirmar pelo código e manifesto congelado do ENG-BASELINE-001. Para planejamento, considerar cinco seeds e três chamadas por turno completo. Para uma comparação hipotética entre duas versões, com um turno completo por combinação, 15 × 5 × 3 × 2 = 450 tentativas planejadas. Somar preparação e contingências e descontar na apuração final as chamadas não realizadas. O cálculo não reconstrói a exposição histórica. A Secretaria não inspecionou o código ou os logs nesta rodada.

Se o objetivo for detectar uma regressão grosseira na suíte, definir a violação técnica e relatar os casos cobertos. Para generalizar a novos cenários, justificar a amostragem das sondas e de suas famílias. Cinco seeds por sonda não transformam quinze sondas em 75 cenários independentes. Preservar o pareamento das versões e modelar dependências relevantes, inclusive seeds compartilhadas. Poucos grupos podem tornar a inferência imprecisa.

Para comparar a taxa de erro de integração, definir D como taxa sem o componente menos taxa com ele. Fixar a margem Δ antes de observar as diferenças. Demonstrar não inferioridade exige limite superior unilateral de D abaixo de Δ, com método válido para o desenho. Um teste usual de igualdade de proporções pareadas não resolve essa pergunta. Usar intervalos compatíveis com a medida e sua dependência. Recortar um intervalo inadequado em [0,1] não corrige sua cobertura. A diferença de taxas pode ser negativa.

## 5. Encerramento e rastreabilidade

Acrescentar à ficha totais efetivos, exposição, perdas por motivo, desvios, regra de parada acionada, confirmação ou falha de descarte, resultado e incerteza. Explicitar se o desenho respondeu à pergunta, qual decisão sustentou e o que rever em baterias futuras. Registrar o mínimo técnico, sem conteúdo privado nem avaliação individual.

**Sugestões à engenharia, sem autorização de implementação.** Um manifesto versionado vinculado à ficha por hash, contador de orçamento, verificação de isolamento, injeção de falhas simuladas e relatório automático podem diminuir trabalho manual. Validar o cálculo dos intervalos antes de uso confirmatório. A ficha pode ser preenchida manualmente, desde que as garantias e os limites sejam verificáveis.

### Ficha para copiar em docs/

| Antes da geração | Preenchimento |
|---|---|
| ID, responsável, configuração e autorização | … |
| Hipótese, risco, decisão alterável e alternativa determinística insuficiente | … |
| Perfil, unidades, exposição mínima, teto por etapa e total | … |
| Matriz de cenários, controles, parada e contingências | … |
| Viabilidade, saídas, bloqueios e retomada | … |
| Evidência de isolamento e descarte por camada | … |
| Suplemento aplicável, critérios e conclusões previstas | … |

| Ao encerrar | Preenchimento |
|---|---|
| Execuções vinculadas, sessões, turnos, tentativas, conclusões, perdas e tempo | … |
| Entrega, manifestação, parada e resultado por caso sintético | … |
| Evidência do descarte, desvios, incertezas e decisão sustentada | … |

## 6. Proveniência da minuta

- Secretaria, 26/12/2026 — minuta inicial e exemplos de dimensionamento.
- Claude, 27/12/2026 — finalidade prévia, escalonamento, conclusões predefinidas e avaliação pós-ensaio.
- Neon, parecer técnico recebido em 27/12/2026 — proporcionalidade, integração, exposição real e limites do harness. Os relatos operacionais permanecem atribuídos à engenharia.
- Secretaria, 27/12/2026 — propõe dois perfis com suplemento exploratório, contingências limitadas e separação entre paridade de tokens e descarte. Mantém o dimensionamento sujeito à pergunta e preserva o rito vigente. A RC1 foi preservada.
- Secretaria, 28/12/2026 — consolidação da revisão cruzada, do parecer complementar de Neon e da decisão F01 do fundador sobre seis chamadas e extensão condicionada. Não há resultados de execução desta bateria.

Referências de trabalho — Rev7-RC3, p. 6, C04/P08-E · EthosAI_C04_P08_Justificativa_de_Inferencia.md · Auditoria de alinhamento, Adendo 2, I2 · [Ollama, campos da resposta de chat](https://docs.ollama.com/api/chat) · [NIST, limite binomial exato](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbino.htm) · [Não inferioridade e margem](https://pmc.ncbi.nlm.nih.gov/articles/PMC3113981/).
