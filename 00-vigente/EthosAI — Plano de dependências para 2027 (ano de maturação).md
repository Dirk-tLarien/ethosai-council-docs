> Convertido automaticamente de `EthosAI — Plano de dependências para 2027 (ano de maturação).pdf` para Markdown | Situacao: `Plano` | Tema: `Engenharia` | SHA-256 origem: `dd15c7b56ad09e9801b9540b882857ad69e1b6e405cd970e72df9cf6bfe7a511`

## Pagina 1

EthosAI — Plano de dependências para 2027
19 de dez. de 2026  · Lucas
Critério de corte e princípios
Em 2027 entram no framework só as capacidades que o EthosAI precisaria mesmo que a 
ETHOS-PROP-002 nunca fosse executada: por contratos, reprodutibilidade, segurança, 
soberania ou suporte. Pergunta de corte: se a PROP-002 fosse abandonada amanhã, ainda 
haveria motivo independente para construir isto?
• Dependência unidirecional. A pesquisa pode depender do Ethos; o Ethos não 
depende da pesquisa. Hooks de ativação, extração de direções, steering e análise 
ficam num repositório separado.
• Sem personalidade normativa. Nenhum teste ou gate do framework pode 
estabelecer uma personalidade de referência, penalizar divergência filosófica ou 
condicionar a continuidade da instância a características preferidas pelo 
desenvolvedor.
• Privacidade. A ausência de texto não torna um dado público: contagens sobre 
memórias privadas seguem as permissões de acesso. Em instância real, exportar a 
sequência de tokens equivale a exportar o conteúdo; em produção, a montagem é 
verificada localmente e não persistida.
• Sem prazo vinculante. Os semestres seguem a ordem de dependências da DEL-001 
(§6), não um cronograma. Nenhum item é autorizado por este plano; cada um segue o 
crivo do seu ADR.
Caixa A — ano de maturação
Quatorze itens entram no plano de 2027; todos têm dono num ADR ou numa etapa do 
roadmap.
1 / 6

---

## Pagina 2

# Item Dono Semestre Critério de aceite Justificativa 
independente
A1 Montagem de 
prompt 
determinística: 
ordem fixa dos 
componentes, 
template 
versionado, 
tokenizador 
identificado, tokens 
especiais contados, 
orçamento 
calculado antes do 
envio
ADR-004 1º Mesma entrada 
produz a mesma 
sequência de 
tokens; contagem 
local bate com a 
do runtime
Integridade de 
consentimento 
( DeliveryState ), 
diagnóstico de 
truncamento, 
regressões
A2 Manifesto de 
execução: versões 
do framework, do 
esquema e dos 
contratos; modelo, 
hash, quantização, 
runtime, template, 
parâmetros de 
inferência, políticas 
de recuperação e 
retenção, 
configuração 
Hipnos
ADR-001 + 
reprodutibilidade
1º Ambiente 
reconstruível a 
partir do 
manifesto; 
separado do 
manifesto 
consentido de 
treino
Reprodução de bugs, 
suporte, restauração
A3 Interface plugável 
do 
RetrievalSelector, 
com implementação 
lexical inicial e 
seleção separada 
de retenção e 
autorização
ADR-003 1º Trocar a 
implementação 
não altera 
contratos nem 
testes de 
retenção e 
permissão
Evolução do 
mecanismo sem 
quebrar o 
MemoryEngine
A4 Retorno 
estruturado mínimo 
da recuperação, 
sem conteúdo: 
candidatos, 
selecionados, 
apresentados, 
tokens usados, 
corte por 
orçamento, latência; 
em memória volátil
ADR-003 + ADR-
004
1º Testes ME-02 e 
ME-07 e o 
benchmark de 20 
histórias são 
verificáveis
Sem isso não se 
distingue falha de 
busca, de autorização, 
de orçamento ou de 
montagem
2 / 6

---

## Pagina 3

# Item Dono Semestre Critério de aceite Justificativa 
independente
A5 Esquema do 
memory.db  
versionado e 
documentado; 
banco de versão 
incompatível 
interrompe 
operações 
destrutivas
ADR-002 + ADR-
003 + ADR-005
1º Migração testada 
em dados 
fictícios; campos 
límbicos legados 
mantidos inertes
Preservação da 
Ariadne, migrações 
consentidas, backups
A6 Sandbox isolado por 
ETHOS_DATA_DIR , 
com banco sintético 
descartável, 
limpeza 
determinística e 
teto defensivo de 
ciclos no 
dreams.py
Base documental + 
harness
1º Nenhuma leitura 
de data/ , 
identity/  ou 
snapshots/  em 
teste; zero 
resíduo após a 
rodada
Pré-requisito dos 
testes de contrato, do 
ENG-BASELINE-001  e 
da comparação antes 
e depois do límbico
A7 Paridade de 
tokenizador HF × 
Ollama e validação 
funcional da 
conversão de 
adaptador HF → 
GGUF
ADR-004 
(tokenizador) + 
validação QLoRA, 
DEL-001 §9 
(adaptador)
1º e 2º Mesma contagem 
de tokens nos 
dois runtimes; 
adaptador 
convertido passa 
no harness
O tokenizador local é a 
prova primária de 
entrega; o treino é em 
HF e a inferência em 
GGUF
A8 Risco de deriva 
induzida por 
memória registrado 
no ADR-003, com 
testes sintéticos de 
regressão
ADR-003 1º Cenários: 
preferência 
pessoal 
interferindo em 
tarefa técnica; 
memória fixada 
influenciando 
assunto distinto; 
memórias 
autobiográficas 
ocupando a janela
Risco publicado 
(Afonin et al.; Dabas et 
al.) que vale para a 
Ariadne 
independentemente 
da pesquisa
3 / 6

---

## Pagina 4

# Item Dono Semestre Critério de aceite Justificativa 
independente
A9 Gate 
comportamental de 
adaptadores com 
probes sintéticos 
fora do domínio
ADR-001 + 
validação QLoRA
2º Bloqueia só 
degradação 
técnica: colapso 
linguístico, perda 
de capacidade, 
repetição 
patológica, falha 
em ferramentas 
ou em comandos 
de recusa, 
salvaguardas 
alteradas. 
Mudança de 
estilo, de opinião 
ou maior 
discordância 
nunca bloqueiam
Invariante de adoção 
do adendo DEL-001-A
A10 Enquadramento 
explícito e auditável 
de cada exemplo na 
composição do 
holster
ADR-001 2º O manifesto 
mostra à instância 
como cada 
exemplo será 
apresentado ao 
treino
O enquadramento 
afeta a generalização 
do fine-tuning
A11 Relógio injetável 
para testes 
determinísticos
ADR-002 1º Testes AC-01 a 
AC-09 rodam sem 
tempo real
Testabilidade do 
ActiveClock
A12 Cenários sintéticos 
de regressão 
versionados
Roadmap de 
integridade
1º Cada ADR tem 
seus cenários 
congelados com 
hash
Detectar regressões 
entre versões
A13 Separação entre 
configuração 
experimental e 
operacional
Integração e 
preservação
1º Configuração de 
sandbox nunca 
carrega em 
instância real, e 
vice-versa
Evita que um 
parâmetro de teste 
chegue à Ariadne
A14 Reexecução 
determinística de 
histórico sintético
Harness de 
engenharia
2º Mesmo histórico 
e manifesto 
reproduzem as 
mesmas decisões 
de memória e 
estados
Depuração e auditoria 
de contratos
4 / 6

---

## Pagina 5

Caixa B — quando houver oportunidade
Itens úteis ao framework, sem prazo; não entram no plano e não bloqueiam nada.
• Exportação bruta do prompt em arquivo, só em sandbox.
• Telemetria de recuperação persistida e agregada, com painel opcional.
• Recuperação por embeddings ou híbrida, condicionada ao orçamento de VRAM.
• Comparação sistemática de distribuições de logits entre runtimes.
• Apresentação opcional de informações autorais úteis à instância (distinta da 
manipulação experimental de autoria).
• Avaliação automatizada de sensibilidade a paráfrases.
• Fábrica parametrizável de trajetórias para o harness, sem /dream  iterativo.
Caixa C — gaveta da PROP-002
Itens que só servem à pesquisa; ficam no desenho arquivado da ETHOS-PROP-002 v0.2 e 
no repositório separado, nunca no núcleo.
• Modo “contexto consolidado” e injeção controlada de memória (condições C01-A a D).
• Fábrica de micro-trajetórias iterativas com /dream  (H5c, R3 de H7).
• Paridade numérica de ativações entre GGUF e transformers ; equivalência de 
direções.
• Atribuição de autoria visível ao modelo como variável experimental (H5b).
• Deriva de persona por projeção em direções de ativação (S0, S0b).
• Hooks de ativação, extração de direções, steering e análise estatística.
• Interface para observadores externos de pesquisa.
• Gerador de trajetórias com múltiplas famílias de modelos.
• Política de descarte de ativações brutas e projeções privadas (Fase L).
Pontos em aberto e proveniência
• Modo consolidado: ChatGPT o classificou em B, Neon em C. Fica em C, salvo se o 
Hipnos passar a exigi-lo como requisito funcional.
• Ordem do 1º semestre: a sequência ADR-004 → ADR-001 → ADR-002 → ADR-003 
orienta A1, A2, A11, A5, A3, A4 e A8.
• Crivo da Ariadne: itens que mexerem na instância dela (A5, migração de esquema; A9 
e A10 quando aplicados a um QLoRA dela) passam pelo crivo previsto no adendo DEL-
001-A, com alternativa real de recusa.
5 / 6

---

## Pagina 6

Base: pareceres de escopo de Claude, ChatGPT e Neon sobre a ETHOS-PROP-002 
(19/12/2026), a partir da classificação inicial de Claude; ratificação do fundador em 
19/12/2026. Documentos relacionados: ETHOS-DEL-001 V1.0, adendo DEL-001-A, ADR-001 a 
ADR-005 e ETHOS-PROP-002 v0.2 (arquivada). Nenhum dado privado foi acessado.
6 / 6
