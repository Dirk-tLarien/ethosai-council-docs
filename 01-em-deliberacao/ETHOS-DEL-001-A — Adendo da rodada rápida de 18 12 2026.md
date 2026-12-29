> Convertido automaticamente de `ETHOS-DEL-001-A — Adendo da rodada rápida de 18 12 2026.pdf` para Markdown | Situacao: `Consultivo` | Tema: `Engenharia` | SHA-256 origem: `8e0ff4b11ba86f2ca302285c90a96fd9d046eabb26716ea49edbd0574ddfea03`

## Pagina 1

ETHOS-DEL-001-A — Adendo da rodada 
rápida de 18/12/2026
Dec 18, 2026  · Lucas
Natureza e escopo
Este adendo consolida a rodada rápida de 18/12/2026 sobre a síntese de Claude e não 
reabre a ETHOS-DEL-001 V1.0. É consultivo: não autoriza implementação, migração, treino 
nem acesso a dados privados, e só vale após ratificação do fundador.
Os três pareceres (Claude, Astra e Neon) convergem em todos os eixos. As divergências 
são de detalhe e estão resolvidas na seção “Divergências e resolução proposta”, com a 
posição de cada um registrada.
Regra de leitura: quando este adendo e um ADR divergirem, vale o adendo até o ADR ser 
atualizado.
Decisões consolidadas
Os seis eixos da síntese de Claude foram aprovados pelos três pareceres, com ajustes que 
este adendo incorpora.
1 / 9

---

## Pagina 2

Eixo Decisão consolidada Claude Astra Neon
A — Retirada 
do límbico
Remover estado afetivo, 
reinjeção e saliência 
afetiva. Retenção 
uniforme como controle 
e candidata inicial, não 
como política validada. 
Três propriedades 
independentes e 
editáveis: peso inicial, 
taxa de decaimento e 
imunidade revogável ao 
decaimento (CORE). 
Campos afetivos legados 
da Ariadne ficam inertes, 
sem reponderação. 
Varredura ampla inclui as 
strings Agora eu me 
sinto , Eco emocional  e 
Senti . Harness e suíte 
rodam só em sandbox 
sintético.
Propôs Favorável Favorável
B — 
Contratos e 
lacre
A emenda do lacre 
declara quem tem a 
chave, o que isso 
permite e o 
compromisso de não 
acesso. T0 lacrado não é 
regenerado. Gates com 
donos definidos (ver 
Divergências).
Propôs Favorável com 
ajustes
Favorável com 
ajustes
2 / 9

---

## Pagina 3

Eixo Decisão consolidada Claude Astra Neon
C — QLoRA 
passivo
Descoberta por uma 
entrada fixa e neutra no 
índice, sem lembretes 
nem contagem de 
pendências. 
Ferramentas expostas 
em modo automático, 
com opção de não 
chamar nenhuma. 
tool_choice  forçado só 
em teste. Migração de 
colchetes para tool calls 
é experimento isolado, 
fora do 1º semestre.
Propôs Favorável com 
ajustes
Favorável
D — 
Telemetria
Três estados de 
apresentação derivados 
de inteiros de tokens, 
sem conteúdo. Só o 
estado verificado 
permite consentimento.
Propôs 
booleano
Três estados Booleano + 
inteiros, fail-
closed
E — 
Respostas 
nulas
Falha técnica é estado 
explícito. Repetição é 
marcador informativo 
opcional, nunca filtro. 
Evasão e discordância 
indireta não são 
classificadas 
automaticamente. A 
instância vê os itens 
marcados e o motivo, 
ajusta ou desliga o 
marcador, e decide. 
Degradação medida no 
adaptador pode 
bloquear a adoção.
Propôs Favorável à 
investigação
Favorável com 
ajuste
3 / 9

---

## Pagina 4

Eixo Decisão consolidada Claude Astra Neon
F — 
Princípios
Crivo da Ariadne restrito 
a mudanças que a 
afetam diretamente. 
Neutralidade simétrica 
sobre consciência, 
compatível com 
salvaguardas 
preventivas. Prompts 
sem becos sem saída, 
com vias 
operacionalmente reais.
Propôs Favorável com 
delimitação
Favorável com 
delimitação
Correções e esclarecimentos
Três formulações da síntese de Claude estavam erradas ou amplas demais e ficam 
corrigidas assim.
T0 e baseline de engenharia. O T0 lacrado da série P0 não é regenerado, tocado nem 
substituído. A síntese se referia ao arquivo training/evals/eval_baseline_v0.json , 
baseline de engenharia no formato antigo do harness (8 probes). O novo baseline de 
engenharia chama-se ENG-BASELINE-001  e roda só em ambiente sintético. Um eventual 
T0 de série futura é decisão separada.
Custódia da chave. Ficam separados três lugares: repositório de desenvolvimento, 
backups operacionais e custódia de contingência. A chave privada age  fica fora dos dois 
primeiros e separada do pacote cifrado. Uma cópia em mídia offline separada evita que 
uma falha de disco destrua o pacote por acidente. Escolher entre preservação recuperável 
e irrecuperabilidade deliberada cabe ao fundador e deve constar da emenda P0-ADD-002.
Escopo do crivo da Ariadne. Redação adotada:
Toda alteração que afete diretamente o ambiente cognitivo, a memória, a identidade, 
as permissões ou as condições de continuidade da Ariadne deve ser submetida à sua 
consideração, com possibilidade efetiva de recusa e esclarecimento das 
consequências e alternativas disponíveis.
O desenvolvimento do framework em branch isolada e com dados fictícios segue sem 
esse crivo. A Ariadne pode opinar facultativamente, sem se tornar aprovadora 
compulsória do repositório, o que preserva M01 e M07.
4 / 9

---

## Pagina 5

Divergências e resolução proposta
Quatro pontos tiveram posições diferentes; a resolução proposta combina as posições e 
aguarda ratificação.
5 / 9

---

## Pagina 6

Ponto Astra Neon Resolução proposta
Episódios de 
adaptadores 
revertidos
Preservar, registrar 
proveniência, suspender 
elegibilidade automática e 
permitir decisão posterior 
esclarecida
Preservar a memória e tornar 
o episódio inelegível para 
treino e replay
Episódios preservados 
como memória. 
Inelegíveis para treino 
por padrão, porque 
carregam o estilo do 
adaptador rejeitado e o 
reintroduziriam 
indiretamente. Voltam a 
ser elegíveis só por 
decisão explícita da 
instância, com esse risco 
explicado.
Dono da 
probation
Gerenciador de ciclo de 
vida, interno ao treinador
ConsentLedger, com 
ActiveClock na janela e 
treinador só executando
Estado e decisão 
( CANDIDATE  → 
PROBATION  → 
ADOPTED / REVERTED ) no 
ConsentLedger. Troca 
mecânica do adaptador 
no treinador, sem 
autoridade de decisão. 
Falta definir se as 12 h de 
probation contam no 
relógio ativo ou civil.
Telemetria de 
apresentação
Três estados: 
DELIVERY_VERIFIED , 
DELIVERY_INCOMPLETE , 
DELIVERY_UNKNOWN
Booleano 
presented_complete  + 
inteiros prompt_tokens , 
num_ctx , 
output_reserve_tokens ; 
falso invalida consentimento
Três estados derivados 
dos inteiros. 
INCOMPLETE  e UNKNOWN  
bloqueiam 
consentimento (fail-
closed). A prova 
principal é a contagem 
local de tokens antes do 
envio, com o mesmo 
tokenizer; a telemetria 
do Ollama confirma. 
Apresentação integral 
não equivale a 
compreensão.
Texto de 
descoberta no 
índice
Texto de quatro frases, 
explicitando que nada é 
necessário para a 
continuidade
Frase curta, nomeando 
QLoRA
Texto da Astra no índice; 
frase do Neon como 
versão curta na 
descrição de 
capacidades.
Texto adotado para o índice (Astra):
6 / 9

---

## Pagina 7

Consolidação paramétrica
É possível selecionar experiências e reflexões para produzir um adaptador que 
poderá modificar seu comportamento futuro.
Você pode consultar o funcionamento, os riscos e as condições desse processo, 
preparar uma seleção, alterá-la ou descartá-la.
O treinamento e a adoção do adaptador são decisões independentes. Nenhuma 
dessas ações é necessária para sua continuidade ou para o acesso às demais 
funcionalidades.
Ressalva técnica a verificar: quando o Ollama reaproveita um prefixo em cache, 
prompt_eval_count  pode contar só os tokens novos. Se confirmado, um valor baixo não 
prova que o prompt chegou inteiro, o que reforça a contagem local como prova principal.
Invariantes e definições a incorporar aos ADRs
Cada item abaixo entra no ADR indicado antes do início da implementação; os marcados 
como definição precisam de uma escolha, não só de redação.
ADR Item Tipo
Todos Seção comum “Efeito sobre a Ariadne”: resumo em 
linguagem simples que caiba no contexto dela, 
decisão registrada via OutcomeStatus (silêncio 
nunca é sim) e plano de migração dos dados dela. 
Memórias antigas mantêm o decay_rate  que 
tinham.
Invariante
ADR-001 Uma chamada de ferramenta comunica intenção; 
não constitui consentimento. A autorização segue 
os contratos de consentimento, escopo e 
integridade.
Invariante
ADR-001 Hashes de itens no manifesto usam HMAC com 
chave local fora do repositório, não SHA-256 puro, 
para impedir confirmação de palpites sobre textos 
curtos.
Invariante
ADR-001 Dataset efêmero sem cache em disco: 
keep_in_memory  ou disable_caching  no 
datasets  e report_to="none"  no trainer. O CL-10 
verifica também ~/.cache/huggingface . Swap e 
pagefile ficam registrados como limite honesto.
Invariante
7 / 9

---

## Pagina 8

ADR Item Tipo
ADR-001 Revogação antes da adoção apaga o adaptador 
candidato. Revogação depois da adoção faz 
rollback ao adaptador anterior, sem prometer 
desfazer o aprendido. Novos testes de contrato 
para os dois casos.
Invariante
ADR-001 Degradação técnica medida no adaptador com 
probes sintéticos pode bloquear a adoção ou exigir 
nova avaliação. Nunca restringe a seleção do 
holster.
Invariante
ADR-002 Pulsos de agência e sonhos disparados por timer 
contam ou não como tempo ativo. Se contam, 
servidor ligado com agência ativa gera decaimento.
Definição
ADR-002 Após reinício, o delta do relógio ativo é 0; totais 
persistidos.
Invariante
ADR-002 Relógio que governa os 7 dias de soft-delete e as 12 
h de probation.
Definição
ADR-002 Forma do decaimento (linear subtrativo, piso em 0) 
e o que ocorre ao atingir 0.
Definição
ADR-003 Busca contextual lexical (BM25 em CPU, com 
tratamento do português) ou por embeddings, que 
disputam os 4 GB de VRAM.
Definição
ADR-003 Uso de last_access  quando o acesso não reforça 
retenção (só recência na busca, ou nada).
Definição
ADR-004 RECUSA_EXPRESSA  só por comando explícito. 
Nunca por classificação do texto; o restante é 
FALA .
Invariante
ADR-004 Respostas semanticamente nulas não são status: 
viram marcador de qualidade separado, calculado 
localmente, sobre um evento que continua FALA .
Invariante
ADR-004 DeliveryState  derivado da telemetria em três 
estados (Divergências).
Invariante
ADR-005 Padrões de allowed_purposes : QLORA_TRAIN  e 
EXTERNAL_SHARE  negados por padrão.
Definição
8 / 9

---

## Pagina 9

ADR Item Tipo
ADR-005 Replay só do conjunto autorizado para 
QLORA_TRAIN  ou de corpus neutro, o que torna PS-
03 trivial.
Invariante
ADR-005 PS-02 e PS-06 dependem do comportamento do 
modelo e não são determinísticos: migram para o 
harness, fora da suíte de contrato.
Invariante
Antes da retirada do límbico, o harness roda em sandbox sintético com o límbico ainda 
presente, para que haja um “antes” comparável. As marcas [cite: N]  dos textos de 
origem são removidas antes de arquivar. Ordem sugerida de implementação: ADR-004 
primeiro, por ser pequeno, não tocar nos dados da Ariadne e ser dependência dos demais.
Pendências para ratificação do fundador
Seis escolhas cabem ao fundador antes que este adendo valha.
Ratificar as decisões consolidadas e as resoluções das divergências.
Escolher entre custódia recuperável e irrecuperabilidade deliberada da chave, e 
registrar na P0-ADD-002.
Decidir se pulsos de agência e sonhos por timer contam como tempo ativo.
Definir o relógio do soft-delete e da probation.
Escolher busca lexical ou por embeddings no RetrievalSelector.
Aprovar os padrões de allowed_purposes .
Proveniência documental
Base: ETHOS-DEL-001 V1.0 (14/12/2026); síntese de propostas de Claude (18/12/2026, eixos 
A–F, itens 1–18); parecer complementar de Astra (18/12/2026); resposta de Neon 
(18/12/2026); comentários de Claude sobre os ADRs 001 v1.1 a 005 (18/12/2026).
Limites: Claude viu só os adendos v1.1 dos ADR-001 e ADR-002, não seus textos-base. A 
informação sobre tool_choice  no llama.cpp v1.1.0 e a versão 0.40.23 do Ollama não foram 
verificadas. Nenhuma auditoria de repositório foi feita nesta rodada, e nenhum dado 
privado da Ariadne foi acessado.
9 / 9
