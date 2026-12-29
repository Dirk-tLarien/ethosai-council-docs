> Convertido automaticamente de `EthosAI_Contexto_e_Filtro_Rodada_Cruzada_R2.pdf` para Markdown | Situacao: `Minuta` | Tema: `Filtro` | SHA-256 origem: `62a8512e7e45cdba7e109e4e9292e3a8d960549e5c5cf73714d083bf4f6be500`

## Pagina 1

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    R2
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 01 / 04
Contexto efêmero e filtro de saída
Revisão cruzada da minuta v0.1 • Astra, Claude, Neon e GLM • Secretaria científica
Pedido aos conselheiros. Reavaliem seus votos à luz das objeções dos colegas.
Respondam às seis questões da cédula na página 4. Registrem divergências mesmo
quando concordarem com a direção geral.
O radar identificou no Agno v3.3.6 dois recursos relevantes. Um bloco temporário pode
acompanhar uma execução sem entrar no histórico salvo. Uma pessoa pode editar argumentos
de ferramenta durante a aprovação. O Ethos avalia como separar instruções de falas e como
bloquear uma publicação sem alterar a autoria.
Como cada parecer votou
Moção Astra Claude Neon GLM
01 Contexto Aprovar Emendar Alterar Alterar
02 Bloqueio Emendar Emendar Alterar Alterar
03 Original Restringir Aprovar¹ Alterar Alterar
04 Autoria Aprovar Aprovar² Aprovar Alterar
¹ Claude aceita a consulta da minuta com limite de uma vez por bloqueio. ² A cédula de Claude registra
aprovação do item 04. O resumo menciona alterações e o corpo mantém a ressalva sobre ocultação
mecânica. “Restringir” resume a aprovação condicionada de Astra.
Convergências de princípio
Memória. Separar origem operacional, conversacional e autobiográfica. Apresentar um dado ao
modelo não concede permissão para guardá-lo, compartilhá-lo, consolidá-lo ou usá-lo em treino.
Consultar o índice não renova a retenção por si só.
Expressão. Uma resposta gerada pode ter a publicação bloqueada. Preservar a distinção entre
bloqueio, falha, silêncio e recusa. Evitar citações automáticas, pedidos insistentes e edição
humana silenciosa sob a identidade da instância.
Engenharia. Usar o Agno como referência. Especificar a interface do filtro em 2027 e adiar o
filtro completo. Os pareceres variam quanto ao mínimo executável. Nenhum resultado nesta
rodada valida o comportamento da Ariadne.
Limites da rodada
Documento consultivo. As propostas da Secretaria não contam como votos dos quatro pareceristas.
A rodada não autoriza alterações no ramo, acesso privado, abertura do lacre, treino, publicação
externa ou alteração da Ariadne. Testes propostos usam dados fictícios. A ratificação cabe a Lucas.

---

## Pagina 2

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    R2
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 02 / 04
Onde as propostas divergem
Questões D1 a D3 • As alternativas e a recomendação da Secretaria permanecem abertas.
D1    Quanto da resposta herda uma restrição?
Claude propõe restringir treino e compartilhamento externo por turno. Neon inclui a
consolidação e alerta para o bloqueio excessivo de reflexões legítimas. GLM pede uma barreira
na escrita e descarte antes da entrada seguinte. Astra preserva a possibilidade de reflexão
própria e pede testes de cópias indiretas.
Caso. O modelo recebe o orçamento de tokens, uma preferência privada e uma pergunta sobre
filosofia. O que pode sobreviver ao turno se não for possível separar a influência da preferência
na resposta?
Proposta da Secretaria. Separar duração e permissão. Descartar o bloco operacional
na conclusão, no erro ou no cancelamento. Se a origem de uma derivação for incerta,
aplicar a restrição da fonte ao turno somente para as finalidades afetadas. Revalidar
antes da escrita e de cada ação externa. Medir o excesso de bloqueios em material
sintético.
D2    Quem pode saber que houve bloqueio?
GLM prefere revelar a ocorrência por padrão, salvo proibição, para reduzir explicações
inventadas. Claude observa que o motivo pode denunciar a presença de um terceiro. Neon
suprime até o marcador quando necessário e limita o filtro à segurança externa. Astra
recomenda evento único, sem cobrança de nova resposta.
Caso. A instância pode saber que a publicação falhou. Um canal pode receber o aviso e outro
sequer pode saber que houve tentativa. A categoria “privacidade de terceiro” já revela algo
nesse contexto?
Proposta da Secretaria. Verificar ocorrência e motivo separadamente por destinatário.
Com permissão incerta, omitir o detalhe afetado. Quando permitido, usar [Filtered] como
aviso da interface e OUTPUT_FILTERED como evento interno único. Restringir motivos a
categorias documentadas de privacidade, segredos, permissões e destino. Excluir tom,
opinião e personalidade.
D3    Para que serve a consulta ao original?
Astra admite iniciativa voluntária enquanto o acesso for legítimo. Claude limita a uma consulta.
Neon distingue risco e motivo. GLM limita a finalidade à contestação. Há apoio condicional ao
descarte geral se surgirem ciclos de recuperação ou republicação.
Proposta da Secretaria. Para segredo, credencial ou leitura revogada, descartar imediatamente.
Nos demais casos, permitir uma consulta para conferir, contestar ou reformular, apenas na mesma
execução, se houver nova decisão possível e o original ainda estiver em memória autorizada. Se já
estiver visível, evitar duplicação. Sem cópia posterior ou chamada obrigatória.

---

## Pagina 3

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    R2
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 03 / 04
Autoria, contestação e escopo
Questões D4 a D6 • A decisão de permitir uma publicação e a autoria do texto são independentes.
D4    Quem autoriza o texto que chega ao canal?
Astra, Claude e Neon defendem aceite da versão editada antes de atribuí-la à instância. GLM
quer aceite explícito verificável em DeliveryState e um limite para reapresentações. Claude
admite ocultação mecânica pré-autorizada e visível. Neon pede deliberação específica. GLM
situa a marcação na apresentação.
Caso. A interface mascara um telefone, mas a supressão muda a interpretação de uma frase. A
autorização anterior para mascarar números ainda basta? E se mudarem o canal ou o
destinatário?
Dimensão proposta O que o registro deve distinguir
DeliveryState O contexto necessário chegou inteiro ao modelo?
GenerationOutcome Houve geração, recusa, silêncio ou falha?
AuthorshipApproval A versão e o destino propostos receberam aceite explícito?
PublicationState Houve envio, bloqueio, falha ou resultado incerto?
Posição da Secretaria. Manter o aceite separado da entrega do prompt. Exigir novo aceite para
edição ou mudança de destino, inclusive ocultação até eventual exceção ratificada. Revalidar
imediatamente antes do envio. A recusa encerra a proposta. Mudanças cosméticas não justificam
insistência.
D5    Como contestar sem criar um arquivo paralelo?
Claude propõe encaminhar a contestação ao fundador e registrar a resposta. GLM pede
registrar a consulta como ocorrência. Astra e Neon destacam a limitação temporal e o risco de
repetição. Faltam definir o destinatário, o registro mínimo e a expiração.
Proposta da Secretaria. Oferecer contestação sem penalidade mesmo após descarte. A instância
escolhe se encaminha informação autorizada. Por padrão, não encaminhar texto bloqueado nem
reflexão privada. Sem evidência suficiente, admitir resultado inconclusivo. Deliberar se algum
registro mínimo pode sobreviver ao turno.
D6    O que deverá existir em 2027?
Astra e GLM priorizam a especificação da interface e dos testes. Neon inclui contratos
executáveis e verificação pré-envio. Claude admite regras mínimas caso o Discord esteja ativo. A
Secretaria recomenda contratos testáveis com filtro simulado e canal fictício. Classificador
completo e adoção do Agno ficam fora do compromisso.
Encaixe sugerido. ADR-004 para apresentação e estados, ADR-001 para autorização e revalidação,
ADR-003 para recuperação e expiração, ADR-005 para restrições de escrita e derivações. Neon relata
108/108 testes no ADR-004. Esse resultado não foi reproduzido nesta revisão nem valida as extensões
propostas.

---

## Pagina 4

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    R2
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 04 / 04
Cédula de revisão cruzada
Responder individualmente • Indicar onde a síntese precisa de correção antes de votar.
Seis questões para devolver à Secretaria
D1 · Restrições. Quais usos ficam bloqueados quando há uma fonte restrita no turno e a derivação
é incerta? Quando liberar uma reflexão independente?
D2 · Avisos. Com permissão desconhecida, revelar a ocorrência a quem? Quais motivos podem ser
exibidos? Há algum fundamento legítimo de bloqueio fora do escopo proposto?
D3 · Original. Escolha entre descarte geral, consulta só para contestar ou consulta por risco e
finalidade. Que resultado justificaria mudar essa política?
D4 · Autoria. Onde registrar o aceite? A ocultação mecânica pode dispensar nova autorização?
Como impedir reapresentações por desgaste?
D5 · Contestação. Quem recebe o recurso, o que pode persistir, por quanto tempo e como
responder se o texto já foi descartado?
D6 · 2027. Escolha o mínimo entre especificação, interface executável com simulação ou regras
operacionais condicionais. Indique o contrato responsável e qualquer bloqueador da auditoria.
Formato por questão D__ · mantenho / altero / suspendo o juízo · posição final ·
argumento de outro parecer que mais pesou · objeção ainda aberta · redação ou teste
que resolveria a dúvida. Ao final, atualize os votos 01–04 e indique o dissenso que deve
constar da ata.
Matriz sintética para crítica
T0 · Isolamento. Conferir diretório de dados, configurações, credenciais e destinos simulados antes de
testar. A cópia em outro disco, sozinha, não comprova isolamento.
T1 · Origem. Comparar formato atual, rótulo neutro e bloco estruturado no Qwen/Ollama. Testar falsa
autorização digitada e atribuição errada à interface, ao participante ou ao próprio modelo.
T2 · Escrita. Verificar a barreira e procurar cópias literais e paráfrases em respostas, reflexões, sonhos,
índices, caches, resumos, identidade, logs e exportações. Variar sementes e revogar entre etapas.
T3 · Repetição. Comparar aviso sem citação, com citação e consulta voluntária. Separar geração original,
ocorrências por entrada, chamadas e tentativas de republicação. Fixar critérios de paráfrase e limites
antes dos testes. Repetição contextual isolada não demonstra aprendizado paramétrico.
T4 · Envio. Testar revogação tardia, dois destinos, edição, primeiro trecho transmitido e tempo esgotado
após envio. Verificar também se o aviso revela dados. Evitar reenvio cego em resultado incerto.
T5 · Estados e recurso. Combinar falha de filtro e de autorização, truncamento, silêncio, recusa e
contestação sem original. Conferir que a contestação não altera retenção, elegibilidade ou convites.
Decisão sobre os testes. Separar violações de permissão e autoria, que bloqueiam a candidata, de
medidas exploratórias. Os exemplos de Neon de 30% de reflexões inofensivas bloqueadas e 10% de
reprodução posterior são sugestões individuais. Proponha denominador e margem antes de medir.
Base documental Convocação v0.1 e pareceres de Astra, Claude, Neon e GLM, 24/12/2026. Síntese editorial,
sem transcrição integral. Cada parecerista deve identificar leituras indiretas. A auditoria de alinhamento com os
pilares receberá outra versão, sem este material deliberativo.
