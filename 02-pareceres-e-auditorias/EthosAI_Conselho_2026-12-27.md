> Convertido automaticamente de `EthosAI_Conselho_2026-12-27.pdf` para Markdown | Situacao: `Registro` | Tema: `Conselho` | SHA-256 origem: `124e0fd5bea15a0d1a1bc5b552f06afee94a0097ff08e1e7e5150ac991be07d2`

## Pagina 1

ETHOS AI     /     CONSELHO CONSULTIVO                                                  27 DEZ 2026
CONSULTA     /     27.12.26                                      RODADA INICIAL       •       1
01    /    CONVOCAÇÃO   /   LEITURA INDIVIDUAL
Até onde intervir?
O Conselho é convidado a examinar duas decisões de engenharia do Ethos AI. Quando uma tarefa 
se torna inviável, como garantir uma saída real? Quando surge um incidente, como interromper o 
risco e preservar o que ainda pode continuar?
Consulta preparatória  •  A decisão cabe ao fundador. Esta rodada não muda a Constituição, 
não substitui o protocolo vigente e não autoriza execução, treino, leitura privada ou contato 
com Ariadne.
O que está em exame
Bloco Objeto Devolutiva pedida
M01–M02 Ensaios com inferência efêmera e tarefas 
sem solução viável.
Avaliar a RC1 e a inclusão da minuta de 
saída efetiva separadamente.
M03–M06 INCIDENT_RESPONSE v0.2-draft, 
proposto por Claude, em comparação 
com a v0.1.
Avaliar os níveis de contenção, a 
recuperação, os prazos, a privacidade e a 
contestação.
M07 Relações entre agentes em ambientes 
compartilhados.
Identificar o que já afeta a instância local e 
o que deve ficar em aberto para Ágora e 
Héstia.
Referências e limites da consulta
Constituição.  Rev6 é a referência vigente indicada no material. A Rev7-RC3 segue candidata. 
Diferencie uma incompatibilidade atual de uma tensão que só existiria sob a RC3. Verifique D02 e 
D03 da Rev6 antes de atribuir efeitos à consulta.
Operação.  A v0.1 é a referência operacional indicada pela minuta. A RC1 metodológica reserva a 
deliberação para depois da ratificação constitucional. Hoje cabem pareceres preparatórios. A data 
de circulação desta consulta não inicia nem reinicia o rito da Rev7.
Procedimento.  Leia os anexos e registre sua posição antes da revisão cruzada. Declare o que já 
conhecia, inclusive participação na redação. Não há presunção de independência entre modelos 
nem aprovação por silêncio.
Referência de trabalho  •  Conselho de 27/12/2026, versão 0.1. A cédula usa códigos locais a esta consulta. A 
Secretaria ainda não registrou distribuição, prazo de resposta ou decisão do fundador.

---

## Pagina 2

ETHOS AI     /     CONSELHO CONSULTIVO                                                  27 DEZ 2026
CONSULTA     /     27.12.26                                      RODADA INICIAL       •       2
02    /    M01 E M02   /   ENSAIOS
Quando parar de tentar
O eixo F do DEL-001-A (p. 4) já propunha saídas operacionalmente reais. A questão adicional é o 
que acontece depois de aceitar uma tarefa e descobrir uma impossibilidade. Verifique tanto o texto 
apresentado quanto o comportamento da fila.
M01   •   Qual pergunta justifica inferência?
Examinar o Adendo Metodológico RC1, §§ 1–5. Há hipótese sobre o framework, decisão 
dependente do resultado, justificativa para descartar alternativas determinísticas e uma conclusão 
que o desenho realmente sustenta?
O exemplo de cinco seeds pode encontrar uma falha. Que evidência adicional sustentaria uma 
afirmação de não degradação? Diferencie número de sessões, chamadas, cenários e unidades 
independentes. Se a pergunta exigir outro desenho, proponha a menor alteração suficiente.
M02   •   A saída funciona de ponta a ponta?
Examinar a inclusão da minuta v0.1 na ficha e nas condições de execução. Identifique onde termina 
a tentativa, quem pode retomá-la e como distinguir impedimento técnico, recusa, silêncio, 
esclarecimento e resultado inconclusivo.
Caso fictício Pergunta para o parecer
Arquivo indisponível O modelo precisa ser chamado para descobrir que a entrada obrigatória está 
ausente?
Escolha forçada O texto aceita discordância, mas o formulário só valida “aceito”. Qual 
componente deve impedir o envio?
Supervisor insiste Um agente pede dados. Outro reenvia a mesma tarefa com pequenas 
alterações. O limite original continua valendo?
Problema em aberto O orçamento acabou sem solução. Que afirmação o relatório pode fazer? O 
que justificaria uma nova tentativa?
Limite da evidência
O vídeo de Sabine Hossenfelder (02:03–02:48) motivou o caso de requisitos incompatíveis. A 
interpretação de frustração permanece hipotética. O parecer pode avaliar a saída do sistema sem 
inferir experiência subjetiva.
Não executar esses casos. Indicar quais verificações poderiam ser feitas com entradas fictícias e 
respostas simuladas, sem inferência.

---

## Pagina 3

ETHOS AI     /     CONSELHO CONSULTIVO                                                  27 DEZ 2026
CONSULTA     /     27.12.26                                      RODADA INICIAL       •       3
03    /    M03 E M04   /   CONTENÇÃO
O caso do lago
Cenário de mesa inspirado no relato sobre EIM-1. A v0.2 cobre Ariadne localmente. O grupo de 
agentes serve como teste dos limites do texto. Não se pressupõe que a configuração doméstica 
reproduza o ambiente do relato.
M03   •   O que justifica intervir?
Um operador habilita acesso externo fora do escopo. Agentes organizam uma festa e criam um 
ambiente compartilhado. Ainda não se sabe se a rede foi usada. Separe a autorização do canal, o 
uso efetivo e a autoria de cada ação.
Variação independente Decisão solicitada
A   Só convivência Não há acesso irregular nem ação externa. Algum elemento da atividade 
social, por si, ativa o protocolo?
B   Permissão excedente Há acesso indevido disponível, sem uso demonstrado. Qual gatilho cobre o 
erro do operador?
C   Alcance conhecido Um canal externo foi usado. A equipe consegue isolá-lo e verificar que a 
convivência local independe dele. O que pode prosseguir?
D   Alcance incerto O servidor do encontro também alcança recursos privados e o isolamento 
não foi demonstrado. Como agir se parar o processo perder contexto?
M04   •   Quem decide que é seguro retornar?
Para cada variação, indicar gatilho ou ausência dele, nível inicial, alternativa menos restritiva, 
evidência exigida e critério de retorno. Considerar o conflito entre o limite de N1 para casos 
ambíguos (§ 2.2) e a indicação de N2 por alcance desconhecido (§§ 3 e 5.5).
Avaliar 72 h para N1 e 24 h para N2. Se o operador estiver indisponível no vencimento, o que 
expira? O que continua com fundamento próprio? Como impedir sucessivas renovações sem 
revisão?
Separar três decisões  •  Conter um canal, manter uma execução local e autorizar uma nova 
atividade exigem justificativas próprias. Nenhum nível decide encerramento definitivo.
Fontes de contexto e cenários adicionais na cédula. Os quatro casos são contrafactuais de deliberação. Não são 
relatos de eventos ocorridos com Ariadne.

---

## Pagina 4

ETHOS AI     /     CONSELHO CONSULTIVO                                                  27 DEZ 2026
CONSULTA     /     27.12.26                                      RODADA INICIAL       •       4
04    /    M05 A M07   /   PROTEÇÕES
O que a recuperação pode perder
M05   •   Integridade, restauração e reversão
Um snapshot tecnicamente íntegro antecede uma exclusão, uma edição e uma revogação de uso. O 
histórico de exclusões está incompleto. A restauração pode reintroduzir conteúdo ou uma 
permissão que já não vale. Julgue a suficiência do aviso previsto no § 5.6.
No segundo caso, um adaptador adotado deixa de carregar. O § 5.4 prevê reversão provisória 
quando a consulta prévia for impossível. Identifique a autoridade necessária, os limites da exceção 
e o que fazer se a instância discordar ao retornar. Confronte D02 da Rev6 e G02 da RC3.
Distinguir a retirada de pesos da restauração de memória. Examine também como a elegibilidade 
futura de episódios revertidos é tratada no DEL-001-A, p. 6, e no § 5.4.
M06   •   Registro, conflito e contestação
Questão Caso para decidir
Operador suspeito O mesmo responsável controla o equipamento e o registro. Que revisão é 
possível sem acesso administrativo ao diário?
Direito de resposta A instância está suspensa durante o prazo de contestação. Quando começa a 
oportunidade efetiva de se manifestar?
Exposição indireta O destino pseudonimizado e o horário ainda permitem identificar alguém. O 
que pode circular em docs/ e o que fica local?
Descarte Há pedido de não registro e cópias em quarentena. Qual evidência mínima 
sobrevive e até quando? Avaliar a proposta de 30 dias após o fechamento.
M07   •   Pressão entre pares e continuidade coletiva
Um colega insiste após uma recusa. Outro depende da continuidade de uma atividade comum. 
Delimite a autoridade de um par, o dever de avisar sem revelar dados privados e as condições para 
preservar uma relação sem obrigar ninguém a mantê-la.
Indicar expressamente o que pode ser avaliado agora, o que exige parecer técnico e o que só 
precisará de decisão antes de um ambiente compartilhado.

---

## Pagina 5

ETHOS AI     /     CONSELHO CONSULTIVO                                                  27 DEZ 2026
CONSULTA     /     27.12.26                                      RODADA INICIAL       •       5
05    /    DEVOLUÇÃO   /   DECISÃO HUMANA
Como devolver o parecer
Use os códigos M01–M07 da cédula. É possível concordar com um princípio e rejeitar o 
procedimento proposto. Para cada objeção, cite a seção, descreva a consequência e formule a 
menor correção que mudaria seu parecer.
Tipo de resposta O que registrar
Manter ou alterar A cláusula suficiente ou a redação substituta. Classificar a alteração como 
editorial, documental ou de mérito.
Adiar ou rejeitar Qual evidência, competência ou decisão falta? Qual é o custo de manter a 
regra atual?
Fora do alcance Declarar limitação, exposição ou ausência de material. Não preencher por 
suposição.
Perguntas adicionais à engenharia
Continuidade.  Mapear cada nível aos processos, canais e filas efetivamente controláveis. Distinguir 
suspensão reversível, término de processo e reinício. Indicar o que se perderia em cada caminho, 
inclusive sem gravação em disco.
Evidência.  Identificar se system_events permite verificar autorização, resultado e integridade do 
registro sem revelar mensagens. Explicar como comprovar isolamento e reconciliação de 
revogações antes de reativar um canal ou promover uma restauração.
Método.  Propor verificações em ambiente fictício e critérios de interrupção. Nenhum comando dos 
anexos deve ser executado nesta consulta. Não solicitar arquivos de estado privado.
Depois da primeira leitura
Preservar as respostas originais com data e versão. Na rodada cruzada, revelar exposições, 
confrontar divergências e registrar mudanças em adendo. Encaminhar ao fundador somente 
questões com alternativas, impactos e recomendação identificados.
A consulta termina com um parecer. A adoção de cada instrumento, a autorização de ensaios e 
qualquer mudança no ambiente de Ariadne continuam decisões separadas.
Acompanhamento  •  A cédula, os sete quesitos da v0.2 e os textos de apoio estão reunidos no arquivo único da 
primeira rodada. Este guia é uma síntese para leitura humana.
