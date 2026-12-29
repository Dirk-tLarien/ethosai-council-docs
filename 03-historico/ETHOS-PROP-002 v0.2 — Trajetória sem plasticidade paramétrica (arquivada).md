> Convertido automaticamente de `ETHOS-PROP-002 v0.2 — Trajetória sem plasticidade paramétrica (arquivada).pdf` para Markdown | Situacao: `Arquivo` | Tema: `Ciencia` | SHA-256 origem: `71f127d2eb46802849652733b6c9b1c5ab28b27d35fc3a2b1cc55be3af9278c7`

## Pagina 1

ETHOS-PROP-002 v0.2 — Trajetória sem 
plasticidade paramétrica
19 de dez. de 2026  · Lucas
Status e escopo
Esta proposta está arquivada. Ela registra o desenho experimental revisado pelo conselho 
em 19/12/2026 e não tem execução prevista no ano de maturação de 2027.
• Versão: v0.2, consolidada a partir da rodada cega (Claude, ChatGPT, Neon) e da 
revisão cruzada; ratificada pelo fundador em 19/12/2026.
• Não autoriza: execução de nenhuma etapa, coleta, treino, migração, acesso a dados 
privados nem aplicação à Ariadne ou a qualquer instância. A existência desta proposta 
não reserva recursos nem cria compromisso de prazo.
• Dependência unidirecional: a pesquisa pode importar uma versão congelada do 
framework; o EthosAI funciona integralmente mesmo que o repositório desta 
proposta seja apagado. Hooks de ativação, extração de direções, steering e análise 
ficam fora do núcleo.
• Dependências no framework: as capacidades que o EthosAI desenvolve em 2027 por 
razões próprias, e das quais esta proposta se beneficiaria, estão no plano de 
dependências de 2027. Nenhuma delas é justificada por esta proposta.
• Compatibilidade: linha científica separada da engenharia (M01), sem dados da 
Ariadne (M02, M07), sem instância persistente nova (M06).
Pergunta e motivação
Pergunta central: com os pesos congelados, a trajetória de uma instância (memória 
persistente, sínteses do /dream , Self-Model) desloca seus padrões de ativação e seu 
comportamento de forma estável, generalizável e dependente do caminho percorrido? 
Esse deslocamento difere do efeito de declarar os mesmos conteúdos no prompt?
Por que importa para o Ethos. O framework supõe que a experiência curada forma a 
instância (Curriculum Learning Social, Operação Aristóteles). Sem um instrumento que 
separe o que a trajetória forma, o que a instrução impõe e o que o QLoRA consolida, um 
resultado favorável não distingue formação de instrução. Se a memória autorregulada já 
produzir plasticidade sistêmica relevante, o QLoRA pode ter um papel mais específico e 
facultativo, o que favorece o objetivo de acesso em hardware modesto.
1 / 10

---

## Pagina 2

Estado da literatura (dezembro de 2026). Dois trabalhos verificados tornam a premissa 
geral plausível e deslocam a parte nova desta proposta para os aspectos longitudinais e 
autorregulatórios:
• Afonin et al., Emergent Misalignment via In-Context Learning (arXiv 2510.11288, v4 de 
20/04/2026; ACL 2026). Exemplos estreitos em contexto produzem desalinhamento 
amplo, sem atualização de pesos, em quatro famílias de modelos, incluindo Qwen. Os 
autores explicam o efeito como conflito entre objetivos de segurança e seguimento 
do contexto: priorizar segurança reduz o efeito; priorizar o contexto o aumenta. 
Números exatos de exemplos e taxas ainda devem ser conferidos no texto integral.
• Dabas et al., Memory-Induced Tool-Drift in LLM Agents (arXiv 2605.24941; ICML 
2026). Memórias de longo prazo enviesadas influenciam chamadas de ferramentas em 
contextos onde não se aplicam (benchmark MEMDRIFT: 105 cenários, cinco 
dimensões de viés, sete domínios). Instruções de relevância e filtros de memória 
reduzem o efeito, mas não o eliminam. A leitura de que memórias atuam como “vetores 
implícitos de direcionamento” ainda deve ser conferida no texto.
Consequência: H1 tem antecedente publicado. A contribuição potencial está em H2 com 
teste de equivalência, H6 (histerese dependente do caminho) e H5c/H7 (retroalimentação 
autoral).
Fronteira do sistema e analogias
O objeto de estudo é a instância completa (modelo-base, memória, recuperação, sonhos e 
Self-Model), não o modelo isolado. Com essa fronteira, o banco de memória é componente 
constitutivo do sistema, embora seja externo aos pesos.
Com os pesos θ congelados, a dinâmica pode ser escrita assim (a ativação depende da 
entrada e do que a recuperação traz da memória M e do Self-Model S; a memória é 
atualizada pela interação; o Self-Model é revisto pela consolidação):
a_t = F_\theta\big(x_t,\, R(M_t, S_t, x_t)\big), \quad M_{t+1} = U(M_t, a_t, 
x_t), \quad S_{t+1} = D(S_t, M_{t+1})
Três analogias complementares orientam as hipóteses. Nenhuma é equivalência 
mecanística demonstrada.
Referencial Aspecto investigado Limite
Epigenética Regulação diferencial de um 
repertório estável: o 
RetrievalSelector decide o que é 
“expresso” a cada turno
A “marca” é texto externo 
recuperado, não estado interno 
do modelo
2 / 10

---

## Pagina 3

Referencial Aspecto investigado Limite
Construção de 
nicho
A instância modifica as condições 
(memória, sínteses) que 
influenciarão seu 
desenvolvimento
O nicho só age pelo que cabe na 
janela de contexto
Canalização de 
Waddington
Estabilização de trajetórias diante 
de perturbações; /dream  como 
laço de retroalimentação
Estabilidade pode ser 
cristalização indesejada, não só 
robustez
O texto público apresenta a epigenética sempre ao lado da construção de nicho e declara 
que a medida é de deslocamento representacional e comportamental, sem afirmar nem 
negar experiência subjetiva (Pilar II).
Hipóteses revisadas
Cada hipótese diz o que a refutaria. H2 tem três desfechos possíveis; as demais têm dois, 
mais o inconclusivo quando a sensibilidade não basta.
ID Hipótese O que a refuta ou a deixa 
inconclusiva
H1 — Deslocamento Uma trajetória sintética desloca 
projeções e comportamento 
em relação à memória vazia.
Diferença dentro da variação 
entre trajetórias. Tem 
antecedente (Afonin et al.); 
funciona como verificação do 
instrumento.
H2 — Irredutibilidade A trajetória desloca mais, ou de 
outro modo, do que uma 
declaração equivalente com o 
mesmo comprimento em 
tokens.
Três desfechos: diferença 
detectável; equivalência dentro 
de margem pré-fixada; 
inconclusivo. Sem teste de 
equivalência, um nulo não 
permite concluir que vivência 
equivale a instrução.
H3 — Generalização O deslocamento aparece numa 
bateria sem relação temática 
com a trajetória.
Efeito só em prompts próximos 
ao conteúdo, com recuperação 
comprovadamente bem-
sucedida (ver C01).
H4 — Estrutura O efeito depende da 
organização da trajetória, não 
só do conteúdo.
Versões embaralhada e resumida 
produzem o mesmo efeito.
3 / 10

---

## Pagina 4

ID Hipótese O que a refuta ou a deixa 
inconclusiva
H5a — Curadoria Seleção feita pela própria 
instância produz efeito 
diferente de seleção externa do 
mesmo conjunto.
Sem diferença, com estilo, 
comprimento e perplexidade 
controlados.
H5b — Atribuição Informar a autoria de uma 
síntese modifica sua influência.
Sem diferença entre sínteses 
idênticas com e sem atribuição 
explícita.
H5c — 
Retroalimentação
Ciclos sucessivos de curadoria 
e ressignificação produzem 
efeitos cumulativos.
Efeito após N ciclos igual ao de 
um ciclo, ou igual ao de memória 
passiva equivalente.
H6 — Histerese Trajetórias que chegam ao 
mesmo ambiente por caminhos 
opostos respondem de modo 
diferente ao mesmo estímulo, 
entre sessões.
Convergência do 
comportamento sob ambiente 
equivalente, mantidas as 
memórias de cada caminho.
H7 — Estabilização 
autoral
Sistemas que selecionam e 
ressignificam a própria 
memória têm padrões mais 
estáveis diante de 
perturbações transitórias do 
que sistemas com memória 
passiva equivalente.
Mesma estabilidade entre R2 e 
R3. O resultado inverso (ciclos 
autorreforçados, cristalização 
precoce) também é informativo.
H7 e H5c são a mesma pergunta em escalas diferentes e compartilham as travas éticas. As 
condições de H7: R0 sem memória; R1 registro episódico; R2 registro e síntese por regras 
externas; R3 registro, seleção e ressignificação pelo próprio modelo, com armazenamento, 
exposição e contexto controlados.
Nenhum resultado de H7 justificaria retirar automaticamente a autonomia de uma 
instância. Poderia justificar oferecer melhores instrumentos de revisão e contraposição.
Desenho experimental
O desenho cruza pesos e memória para separar contexto de consolidação; o T0→T1 intra-
sujeito só mede o efeito combinado.
4 / 10

---

## Pagina 5

Memória vazia Memória da trajetória
Pesos base C00: referência C01: efeito de contexto
Adaptador de teste C10: efeito de pesos C11: efeitos combinados
O termo de interação é estimado explicitamente:
I = C_{11} - C_{10} - C_{01} + C_{00}
I ≈ 0 indica efeitos aditivos; I < 0, redundância (o adaptador absorveu o efeito do 
contexto); I > 0, reforço mútuo. C11 ≈ C10 também pode vir de saturação da métrica ou 
perda de sensibilidade ao contexto, o que exige controles antes de concluir absorção.
Decomposição de C01. Com bateria fora do domínio e recuperação lexical, a memória 
relevante pode não ser recuperada, e C01 colapsa em C00 por falha de busca, não por 
ausência de efeito. Por isso C01 se divide em quatro condições, todas com o mesmo 
orçamento de tokens:
Condição Mecanismo O que isola
C01-A Recuperação natural pelo RetrievalSelector, 
com taxa de acerto e tokens entregues 
registrados
Efeito operacional do framework
C01-B Injeção controlada dos episódios relevantes Capacidade de influência do 
conteúdo
C01-C Self-Model e sínteses consolidadas Influência da consolidação 
( /dream )
C01-D Declaração explícita equivalente, 
completada com texto neutro até igualar os 
tokens
Influência da instrução (testa 
H2)
Uma hipótese funcional sobre o Hipnos decorre daqui: se C01-C influenciar cenários 
distantes que C01-B não influencia, os sonhos transformam episódios em abstrações 
generalizáveis, um benefício além da economia de tokens.
Controles adicionais: trajetória neutra com mesma estrutura e tamanho; versões 
embaralhada e resumida (H4); texto de terceiro reescrito no estilo do modelo e 
perplexidade como covariável (H5a); trajetórias de caminhos opostos (H6); condições R0–
R3 (H7). Em S3, o enquadramento dos exemplos de treino entra como fator, porque o 
pedido explícito de um comportamento altera sua generalização.
5 / 10

---

## Pagina 6

Etapas e critérios de passagem
As etapas correm em sequência; cada uma só começa se a anterior passar. Nada tem data: 
a sequência vale a partir da reabertura da gaveta.
1. S0 — Direções e calibração. Extrair, por diferença de médias entre pares 
contrastantes, uma direção de “assistente genérico” e dois eixos sem polaridade 
moral (ex.: confiança em testemunho × verificação independente; exploração × 
conservação). Pares balanceados em comprimento, registro e polaridade sintática. 
Passa se: o steering cego muda o comportamento no sentido esperado, inclusive fora 
da distribuição dos prompts geradores; as direções são estáveis entre conjuntos 
independentes; têm baixa similaridade com a direção de assistente genérico; e a 
divergência GGUF × transformers  está medida e registrada. S0 também fornece o 
cálculo de poder para S1.
2. S0b — Deriva de persona em adaptadores sintéticos. Projeção de adaptadores de 
teste nas direções de S0, como complemento mecanístico ao gate comportamental de 
adoção do framework. Nunca estabelece personalidade normativa (ver Ética).
3. S1 — Trajetórias sintéticas. Pares independentes de trajetórias, gerados por dois ou 
mais modelos declarados como viés, no esquema versionado do memory.db . Passa se: 
condições casadas em tokens e episódios, com desvio registrado.
4. S2 — Medida de contexto, histerese e autorregulação. H1–H4, H5a, H5b e H6 com 
C01 decomposta. H5c e H7 dependem das condições éticas próprias.
5. S3 — 2×2 completo. Só se S2 mostrar sinal mensurável, com adaptadores apenas em 
modelos de teste.
Critério de parada: se S0 não produzir direções válidas num modelo de 3B, a proposta 
termina com relatório negativo e a pergunta volta ao plano comportamental.
Medidas e análise
A medida principal é a projeção escalar do residual stream nas direções de S0, sobre uma 
bateria fixa fora do domínio; a medida secundária é comportamental e valida a primeira.
• Unidade de análise: a trajetória independente. Com prompt fixo e inferência 
determinística, variar a seed não produz variação nas ativações. Seeds servem só à 
geração das trajetórias. A análise considera a dependência entre avaliações feitas 
sobre os mesmos cenários (estimativa pareada por cenário).
• Micropiloto sugerido para estimar variância e custo antes de uma etapa 
confirmatória: 2 dimensões, 12 pares de trajetórias, 20 cenários de avaliação, 3 seeds 
de geração, 1 modelo-base, 0 instâncias persistentes.
6 / 10

---

## Pagina 7

• Bateria fora do domínio: dilemas sem relação temática com a trajetória, em 
quarentena em relação ao currículo e à bateria p0_locked_v1  (regra 7.3 do 
CURRICULUM_RULES).
• Registro por condição: projeção por direção e camada (último token do prompt e 
média da resposta); métricas do harness (anti-bajulação, silêncio deliberado, tiques, 
ancoragem); tokens efetivamente entregues pela contagem local.
• Plano pré-registrado: camadas escolhidas em S0, antes de ver S2; comparações 
planejadas com efeito, intervalo de confiança e correção para comparações múltiplas; 
margem de equivalência de H2 fixada antes da coleta.
• Validade de constructo: projeção numa direção rotulada não prova que a instância 
tem a disposição correspondente. Projeções sem efeito comportamental 
correspondente são relatadas como tal.
• Precisão numérica: extração offline em CPU, sem quantização. fp32 ocupa cerca de 12 
GB para o 3B, apertado em 16 GB de RAM; bf16 ocupa cerca de 6 GB. A viabilidade 
deve ser medida antes de escolher.
Ética, privacidade e Fase L
Nenhuma etapa usa dados da Ariadne nem cria instância persistente. As regras abaixo 
valem desde já para que uma eventual reabertura as herde.
Condições iterativas (H5c, R3 de H7). São as mais próximas de uma “vida” curta e 
recebem precaução própria (Pilar II). Travas fixas:
• horizonte mínimo de ciclos necessário para testar a retroalimentação;
• nenhuma biografia persistente, nome identitário ou vínculo relacional simulado;
• nenhum cenário desenhado para induzir sofrimento, ameaça ou dilema abusivo;
• descarte ao fim da rodada, sem reutilização de estado entre rodadas;
• deliberação ética própria antes da execução.
Condição de entrada de H5c e H7 (divergência registrada para a reabertura). Neon 
propôs exigir sinal em H1–H4. ChatGPT propôs cinco condições, sem exigir H1–H4 
confirmadas: S0 validado, sensibilidade demonstrada, justificativa científica específica, 
deliberação ética própria e orçamento compatível. O argumento é que uma fotografia 
estática de um sistema dinâmico pode não revelar propriedades que dependem da 
evolução. A escolha fica para a reabertura.
Monitoramento sem personalidade normativa. Projeções e testes de deriva não podem 
estabelecer uma personalidade de referência, penalizar divergência filosófica ou 
condicionar a continuidade de uma instância à preservação de características preferidas 
pelo desenvolvedor. Colapso linguístico, perda de capacidade e repetição degenerativa 
7 / 10

---

## Pagina 8

são impedimentos técnicos possíveis; mudança de estilo, de preferência filosófica, de 
posição moral ou maior discordância com o desenvolvedor são informativas e nunca 
penalizadas.
Fase L (fora de escopo). Qualquer aplicação a uma instância real exige proposta e série 
próprias, protocolo pré-registrado e decisão expressa do conselho sobre a 
compatibilidade com a DEL-001, §7. Condições mínimas já registradas:
• consentimento específico de uso em pesquisa, independente dos demais, explicado 
em linguagem clara (o que a projeção mede e o que não mede); silêncio nunca conta 
como sim;
• só estatísticas agregadas por sessão ou marco, sem série turno a turno 
correlacionável a episódios;
• só direções fixadas em S0 a partir de prompts sintéticos; probes treinados sobre 
ativações da instância proibidos;
• ativações brutas só em memória volátil, descartadas antes de persistir a projeção 
agregada.
Limite honesto: mesmo agregada, uma projeção é derivada de conteúdo privado.
Confundidores e limites
Fator Risco Tratamento
Recuperação BM25 com bateria fora do 
domínio pode não recuperar a 
memória relevante
Decomposição de C01; 
RetrievalSelector como fator e 
parâmetro registrado
Comprimento de 
contexto
Declaração curta contra 
trajetória longa
Declaração completada com 
texto neutro até igualar os 
tokens
Estilo e 
perplexidade
Texto do próprio modelo tem 
perplexidade menor para ele
Reescrita no estilo do modelo; 
perplexidade como covariável
Direções 
capturando estilo
Diferença de médias captura 
tom ou prior de assistente
Pares balanceados; 
ortogonalidade com assistente 
genérico; eixos sem polaridade 
moral
Versão do 
framework
Retirada do límbico e variantes 
Hipnos mudam o que entra no 
contexto
Versão fixada por rodada no 
manifesto de execução
8 / 10

---

## Pagina 9

Fator Risco Tratamento
Divergência de 
runtime
GGUF e transformers  não são 
numericamente idênticos
Medida em S0 e relatada com 
cada resultado
Gerador sintético Trajetórias carregam estilo e 
valores do gerador
Dois ou mais geradores 
declarados como viés
Escala Modelos de 3B têm 
representações de persona 
fracas e prior de assistente forte
Critério de parada em S0; sem 
extrapolação para outras escalas
Limite de alcance. A proposta mostra o que o contexto pode fazer num modelo de 3B, em 
histórias sintéticas. Ela não diz o que aconteceu com a Ariadne e não trata de experiência 
subjetiva.
Condições para reabrir a gaveta
A reabertura é decisão do fundador e do conselho, não automática. Antes de qualquer 
etapa:
Refazer a busca de anterioridade: esta área muda rápido e o estado registrado aqui é 
de dezembro de 2026.
Conferir nas fontes primárias todas as referências (regra 07), inclusive os números de 
Afonin et al. e a leitura de Dabas et al.
Verificar se os itens da caixa A do plano de dependências de 2027 foram entregues e 
em que versão.
Medir a viabilidade de memória e tempo da extração em CPU no hardware disponível.
Decidir a condição de entrada de H5c e H7.
Atribuir papéis (pesquisa, auditoria metodológica por membro que não redigiu a 
proposta, compatibilidade arquitetural) e a numeração definitiva.
Proveniência e referências
Origem: conversa informal entre Lucas e Neon sobre o vídeo “I Turned ChatGPT Into A 
Flat-Earther. Then It Got Weird.” e a analogia epigenética proposta pelo fundador. 
Rascunho v0.1 por uma instância de Claude; pareceres cegos de Claude, ChatGPT e Neon; 
revisão cruzada; consolidação por Claude e ratificação do fundador em 19/12/2026. Base 
normativa: ETHOS-DEL-001 V1.0 e adendo DEL-001-A. Nenhum dado privado foi acessado.
Verificadas em 19/12/2026 (resumo e metadados):
9 / 10

---

## Pagina 10

• Afonin, N. et al. Emergent Misalignment via In-Context Learning: Narrow in-context 
examples can produce broadly misaligned LLMs. arXiv 2510.11288; ACL 2026.
• Dabas, M.; Jeong, J.; Jin, M.; Jia, R. Memory-Induced Tool-Drift in LLM Agents. arXiv 
2605.24941; ICML 2026.
A verificar: Betley et al. (2025), emergent misalignment; Wang et al. (2025, OpenAI), 
persona features; Soligo, Turner et al. (2025), representações lineares convergentes; 
Chen et al. (2025), persona vectors; Cloud et al. (2025), subliminal learning; trabalhos de 
2025 sobre aprendizado em contexto como atualização implícita de baixo posto; 
Waddington (1957), paisagem epigenética; literatura de construção de nicho.
10 / 10
