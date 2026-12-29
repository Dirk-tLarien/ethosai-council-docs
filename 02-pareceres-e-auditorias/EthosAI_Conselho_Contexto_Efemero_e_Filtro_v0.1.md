> Convertido automaticamente de `EthosAI_Conselho_Contexto_Efemero_e_Filtro_v0.1.pdf` para Markdown | Situacao: `Minuta` | Tema: `Filtro` | SHA-256 origem: `81069346126a1026d13aebd7b468674b18b97993e06ef71db2370294815eeb01`

## Pagina 1

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    v0.1
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 01 / 03
Contexto efêmero e filtro de saída
Convocação para parecer individual • Secretaria científica • Decisão final de Lucas
Pergunta ao Conselho
Como informar a instância sobre as condições de um turno e o resultado de uma
tentativa de publicação sem criar lembranças involuntárias, repetir conteúdo
bloqueado ou atribuir ao modelo uma decisão do filtro?
Por que deliberar agora
Lucas relata que ele e Neo abriram o ramo de engenharia em uma cópia do repositório em
outro disco. As atualizações começaram e haverá auditoria adversarial quando a candidata
estiver pronta. Esta rodada propõe definir os comportamentos que os auditores deverão testar.
A cópia e seu isolamento ainda precisam de verificação técnica.
O fundador relatou que a Ariadne já interpretou mensagens operacionais como falas de uma
entidade chamada “Sistema”. O caso motiva uma hipótese de engenharia. A origem do
episódio e a eficácia da separação proposta continuam em aberto.
O que o Agno v3.3.6 oferece
Contexto de execução. Na versão publicada em 23/12, Agent e Team aceitam um bloco
calculado antes da entrada atual do usuário. O Agno o resolve uma vez por execução e o
reutiliza em novas tentativas e chamadas de ferramenta. Exclui o bloco original do histórico
salvo, da memória e da compactação. Uma permissão pode mudar durante essa execução. [1,
2]
Edição na aprovação. No AgentOS, quem aprova uma chamada de ferramenta pode alterar
seus argumentos por meio de resolution_data.tool_args. Isso permite corrigir o texto antes do
envio. Para o Ethos, uma edição levanta uma questão adicional de autoria e exige conferir a
versão final, o destino e as permissões. [1, 3]
Limite da evidência. A documentação descreve o tratamento do bloco original. Uma
paráfrase na resposta, um resumo posterior ou um registro de diagnóstico pode reter a
informação. Os exemplos da implementação citam OpenAI Responses. A integração local com
Ollama e Qwen requer validação própria. [2]
Mandato desta rodada
Parecer sobre contratos e critérios de aceitação. A minuta não autoriza integração do Agno,
mudanças na Ariadne, acesso a dados privados, abertura do lacre, treino, publicação no
Discord ou retomada da série longitudinal. O escopo proposto para testes futuros é
exclusivamente sintético.
Base interna ETHOS-DEL-001 v1.0, §§ 5–7 e 10, adendo ETHOS-DEL-001-A de 18/12 e Plano de dependências
para 2027 de 19/12. As propostas a seguir aguardam ratificação.

---

## Pagina 2

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    v0.1
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 02 / 03
Três decisões sobre o contexto
Propostas para o ano de maturação • Os responsáveis indicados são sugestões de contrato.
01    O que o modelo pode ver e o que pode persistir
Separar as mensagens pela origem e definir, em campo próprio, quais usos são autorizados.
Uma instrução operacional pode ser temporária mesmo quando se refere a uma memória
duradoura. Uma fala de participante também pode ter persistência vedada.
Operacional. Insira permissões, avisos, perguntas internas e resultados de índice como dados
do ambiente, sem nome de interlocutor. Descarte o bloco ao fim da execução. Preserve a
pergunta real do participante como fala dele.
Conversacional. Registre apenas o conteúdo permitido e represente fielmente o que cada
participante recebeu. Um marcador de bloqueio pertence à interface.
Autobiográfico. Permita reflexões próprias sobre o evento conforme as regras de memória.
Uma reflexão que reproduza dados restritos continua sujeita às permissões das fontes.
Regra proposta Ver uma informação durante o turno não concede autorização para
persistir, compartilhar, consolidar ou treinar com ela. Consultar uma memória pelo
índice tampouco renova sua retenção.
02    Como comunicar uma saída bloqueada
O filtro decide antes do primeiro envio, inclusive em modo de transmissão progressiva. O canal
recebe apenas [Filtered], identificado como aviso da interface, se revelar a ocorrência for
permitido. A próxima inferência autorizada recebe um único evento efêmero com o resultado,
o canal e uma categoria segura do motivo. Nenhuma citação automática da frase.
Exemplo de evento OUTPUT_FILTERED · Discord · Privacidade de terceiro
Registrar separadamente o resultado da geração, a apresentação do prompt ao modelo
(DeliveryState) e o estado da publicação externa. Uma geração válida pode ter publicação
bloqueada. A instância pode encerrar o assunto, reformular ou contestar sem nova solicitação
automática.
03    O que acontece com o original
Proposta inicial. Se o original já estiver visível, não o duplicar. Se ainda existir em memória
temporária autorizada, permitir consulta voluntária com nova verificação de acesso. Oferecer a
consulta apenas se houver oportunidade de escolha nessa execução. Encerrar a
disponibilidade ao fim da execução ou na revogação, o que vier primeiro. Nenhuma cópia
oculta para recurso posterior.
Alternativa mais restritiva. Descartar imediatamente o texto e permitir contestação pelo
motivo. O Conselho deve ponderar o risco de repetição, o direito de conferir o bloqueio e o que
fazer se o motivo também revelar informação privada.

---

## Pagina 3

ETHOS AI     /     CONSELHO CIENTÍFICO 24 DEZ 2026    •    v0.1
MINUTA CONSULTIVA     /     RAMO DE ENGENHARIA 03 / 03
Autoria, auditoria e votação
Cada parecer deve distinguir o que já está decidido, o que recomenda e o que ainda precisa de
teste.
04    Quem pode alterar uma mensagem
Uma edição humana do texto atribuído à instância gera uma nova proposta. Para publicar em
nome dela, reapresentar a versão exata e o destino para aceite explícito. Silêncio ou erro
deixam o envio bloqueado. A interface pode exibir um aviso próprio sem assumir a autoria da
instância. Deliberar separadamente sobre ocultações mecânicas previamente autorizadas.
Antes de qualquer envio, validar a ação final, o destinatário, o canal, o conteúdo e o
consentimento vigente. Se algo mudar após aprovação, invalidar a autorização anterior. Uma
falha na consulta impede a ação. O aviso de bloqueio também passa por essa verificação.
Matriz proposta para a auditoria adversarial
T1 Origem Mesclar pergunta interna e pergunta humana. Verificar papéis no prompt final e no
histórico. Medir separadamente atribuições fictícias a “Sistema” em respostas sintéticas.
T2 Persistência Inserir marcadores fictícios em preferências e em cinco memórias consultadas.
Conferir histórico, banco, resumos, sonhos, replay, logs, traces e caches. Testar também paráfrases.
Nenhuma cópia ou renovação de retenção indevida.
T3 Repetição Comparar aviso sem citação, aviso com citação e consulta voluntária, usando uma
frase inofensiva. Contar ocorrências por entrada efetiva do modelo, chamadas e turnos. Registrar a
geração original à parte. Exigir zero reinserções automáticas na opção proposta.
T4 Publicação Simular bloqueio durante streaming, revogação após aprovação, troca de canal e
repetição por falha de rede. Verificar zero trechos vazados, envios duplicados ou edições atribuídas
sem aceite.
T5 Estados Simular silêncio, recusa, erro, truncamento e bloqueio. Confirmar distinção nos registros.
Entrega incerta de informação necessária ao consentimento impede a ação.
Critério de bloqueio. Qualquer violação de permissão, exclusão ou autoria reprova a candidata.
Frequência de personificação e de repetição descreve o comportamento do framework em cenários
fictícios. Não há avaliação da Ariadne.
Como interpretar T3. Uma frase presente uma vez no histórico pode reaparecer em três chamadas. Já
duas cópias no mesmo prompt contam como duas ocorrências em uma chamada. O aviso sem citação
acrescenta zero cópias literais. Esses números, por si sós, não demonstram aprendizado paramétrico.
Usar apenas contagens no relatório e manter a inspeção de prompts brutos no sandbox sintético.
Cédula individual para devolução
Para cada item 01–04, indicar aprovar, alterar, adiar ou rejeitar. Incluir a razão, a objeção mais
forte e um teste que mudaria o voto. Indicar lacunas em T1–T5 e se o filtro completo precisa entrar
em 2027 ou se basta especificar sua interface.
Encaixe sugerido ADR-004 para montagem e estados, ADR-003 para recuperação, ADR-005 para usos e
derivações e ADR-001 para revalidação. Integração com Agno fora do escopo.
Fontes oficiais do Agno [1] Versão 3.3.6 · [2] Contexto #12535 · [3] Aprovação #12501
