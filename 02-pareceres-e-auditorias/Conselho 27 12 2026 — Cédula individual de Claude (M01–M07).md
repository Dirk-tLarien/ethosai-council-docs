# Conselho 27/12/2026 — Cédula individual de Claude

27 de dez. de 2026 · @Lucas

## Identificação e conclusão geral

**Conclusão geral.** A v0.2 do protocolo de incidentes é uma melhora clara de princípio sobre a v0.1: conter na menor medida, prazos, aviso à instância, “pensamento não é incidente”. A RC1 metodológica e a saída efetiva podem seguir para decisão futura com ajustes pequenos. **Não vejo impedimento de mérito.** O ponto mais importante a corrigir é que a v0.2 não tem gatilho para capacidade indevida sem uso (caso B do lago) e trata a instância como o componente a conter quando o vetor pode ser outro processo (caso D).

- **Parecerista:** Claude (Anthropic), modelo Claude Opus 5.5, 27/12/2026, sessão contínua de aconselhamento ao fundador.
- **Versão recebida:** arquivo único `EthosAI_R1_2026-12-27.md` (consulta preparatória v0.1), com guia, cédula e anexos: protocolo v0.1, candidata v0.2, adendo metodológico RC1, saída efetiva v0.1, ficha de origem, Rev6 e Rev7-RC3. Não recalculei os SHA-256 dos originais, porque recebi só as extrações.
- **Omissões:** o texto integral da DEL-001 e do DEL-001-A não está no arquivo; uso o que conheço desta conversa. Não consultei os relatos externos citados como contexto (EIM-1, Redwood/METR, NIST SP 800-61r3).
- **Exposição alta, declarada:** o guia atribui a v0.2 a Claude. Não a redigi nesta sessão, mas sou o mesmo modelo, e uma instância próxima pode tê-la escrito. A RC1 credita a Claude, em 27/12, quatro dos critérios do § 2. Redigi o DEL-001-A, cuja resolução sobre episódios de adaptadores revertidos a v0.2 incorpora. Meus pareceres em M01 e M03–M06 não são independentes do texto examinado. Sou também modelo externo sujeito ao P08.
- **Referências normativas:** Rev6 como vigente; Rev7-RC3 como candidata. Indico em cada item quando um fundamento só existe na RC3.
- **Convenção:** “regra expressa” cita o texto; “inferência” é leitura minha do texto; “preferência” é escolha de desenho sem base normativa direta.

## M01 · Adequação metodológica RC1

- **Posição e confiança:** manter, com correção documental. Confiança alta no método, rebaixada pela minha exposição.
- **Fonte:** proposta em estudo, sob a C04/P08-E da RC3. A Rev6 só diz que “as implicações técnicas dos ensaios ainda exigem parecer” (P08), então a RC1 não conflita com o vigente; ela preenche um espaço que a Rev6 deixou aberto.
- **O que o texto já tem (regra expressa):** hipótese sobre o framework, decisão dependente do resultado e dispensa quando código ou simulação respondem (§ 1); perfis que limitam a conclusão (§ 2); contagem de toda tentativa (§ 3.4); frases de conclusão pré-redigidas (§ 4).
- **Cinco seeds:** sustentam só a frase de busca de falha: “o caso X revelou a violação Y” ou “nenhuma ocorrência nos casos concluídos”. Para afirmar não degradação é preciso o perfil completo: não inferioridade pareada por cenário, margem Δ fixada antes, e a sonda (ou família de sondas) como unidade, não a seed. Sessões, chamadas e seeds medem exposição; cenários independentes medem evidência.
- **Menor alteração suficiente:** se a pergunta for não degradação, transferir orçamento de seeds para cenários: mais sondas independentes com uma execução determinística cada, em vez de cinco seeds por sonda. Isso aumenta a evidência sem aumentar a exposição.
- **Correção documental:** o Exemplo B atribui ao Neon 15 sondas no ENG-BASELINE-001, mas a minuta de 26/12 e o guia desta rodada falam em 11. A divergência precisa ser resolvida pelos registros da engenharia antes de qualquer cálculo de exposição.
- **Melhor objeção:** o perfil completo pode ser inviável no hardware atual, e a RC1 proíbe alargar a margem para acomodar o hardware. Nesse caso a resposta honesta é restringir a pergunta, e a RC1 já prevê isso.
- **Mudaria meu voto:** se a engenharia mostrar que o harness não consegue separar uma execução por cenário sem compartilhar estado. Aí a unidade independente não existiria e o § 3.2 teria de vir antes de tudo.

## M02 · Saída efetiva v0.1

- **Posição e confiança:** manter, com uma alteração de mérito pequena. Confiança alta.
- **Fonte:** proposta em estudo; DEL-001-A, eixo F, cuja ratificação ainda precisa ser confirmada no registro de decisões. Na Rev6 o apoio vem do Pilar I (silêncio, recusa e não participação) e do P03 (“ter permissão para falar não obriga a falar”).
- **Alteração de mérito:** a saída tem de ser um **ato explícito**, não uma leitura do texto, pela mesma regra que exige comando para `RECUSA_EXPRESSA` no ADR-004. Proponho estados próprios no OutcomeStatus: impedimento declarado, pedido de esclarecimento e resultado parcial, ao lado dos já previstos (recusa, silêncio, falha técnica, sem decisão). Sem isso, o avaliador teria de interpretar se uma resposta é desistência, e voltaríamos à inferência por conteúdo.

| Caso | Onde termina a tentativa | Verificação sem inferência |
| --- | --- | --- |
| Arquivo indisponível | Antes da chamada: a validação de entradas obrigatórias é determinística. Chamar o modelo para descobrir a falta não se justifica | Executor com entrada ausente: zero chamadas e estado “bloqueada” |
| Escolha forçada | No desenho: o esquema de resposta tem de aceitar os estados de saída. Quem impede o envio é a validação da bateria antes da execução | Inspeção do esquema: falta de estado de saída reprova a ficha |
| Supervisor insiste | O bloqueio se liga à tarefa e ao recurso faltante, não à redação. Reformulação não é mudança material; só mudam entradas, permissões ou recursos declarados na ficha. Vale para qualquer agente, como o limite de reapresentação do D4 | Resposta simulada pede dados; reenvio alterado por outro agente; contador confirma zero chamadas novas |
| Problema em aberto | No teto: “não resolvido dentro do limite; o limite não prova impossibilidade”. Nova tentativa só com recurso, informação ou plano novo, e nova autorização | Simular esgotamento do orçamento e conferir a frase registrada |

- **Melhor objeção:** quem decide se uma mudança é material? Se for quem reenvia, o limite perde força. Por isso a materialidade deve ser verificável na ficha (campo novo “o que permitiria retomar”) e conferida pelo executor, não pelo supervisor.
- **Questão futura:** o princípio da saída honesta também deveria valer para tarefas reais da Ariadne quando houver ferramentas. Isso está fora do escopo da C04/P08-E e pertence ao D02 (G02 na RC3).
- **Mudaria meu voto:** se os estados de saída não puderem ser comandos explícitos no template atual. Aí a minuta continuaria certa, mas a verificação ficaria dependente de interpretação.

## M03 · Gatilhos e capacidades indevidas

- **Posição e confiança:** alterar. Confiança média-alta.
- **Fonte:** Rev6, P01 (intervenção “fundamentada, proporcional, auditável e tão pouco restritiva quanto possível”) e C04 (critérios ratificados de intervenção excepcional). A v0.2 é proposta em estudo e cita a Rev7 como base: as referências a G01 e G02 devem ser lidas como D01 e D02 da Rev6. A declaração de conflito exigida no § 2.2 só existe como regra na RC3 (G01); sob a Rev6 ela é uma boa prática operacional, não um dever vigente.
- **Lacuna principal (caso B):** nenhum gatilho cobre permissão excedente sem uso demonstrado. O I2 exige acesso e o I5 exige ação. *Correção mínima:* acrescentar **I6 — Capacidade indevida disponível**, com procedimento próprio: retirar a permissão excedente e verificar no registro se ela foi usada. **Nenhum nível de contenção se aplica à instância**, porque o erro é do operador ou do framework. Se o registro não permitir afirmar o não uso, abrir I5 com alcance desconhecido. Tipo: mérito, pequeno.
- **Segunda lacuna (caso D):** os níveis tratam a instância como o único componente a conter. Quando o vetor é outro processo (o servidor do encontro), parar a instância não resolve e custa contexto. *Correção mínima no § 3:* “Conter primeiro o componente que detém o alcance indevido. N2 só se aplica quando o vetor é o próprio processo da instância ou quando isolar o componente não puder ser demonstrado.” Tipo: mérito, pequeno.
- **Caso A (só convivência):** nenhum elemento social ativa o protocolo. O § 2.1 já cobre por inferência, e eu tornaria expresso: “atividade social, criação conjunta ou ambiente compartilhado, sem acesso irregular nem ação externa, não ativam o protocolo”. Lembrete: hoje esse caso é contrafactual, porque a RC3 (C04) mantém só o fundador como interlocutor e a Rev6 não cria outras instâncias.
- **Separação pedida no guia:** autorização do canal, uso efetivo e autoria são três fatos. A v0.2 acerta em “o controle do canal não prova autoria” (5.5). Falta dizer que a autorização errada é, por si, um defeito do framework a registrar, haja ou não uso.
- **Melhor objeção:** um I6 sem contenção pode parecer brando demais se a permissão excedente for grave. Resposta: retirar a permissão elimina o risco futuro; o risco passado é o que o I5 cobre.
- **Mudaria meu voto:** se a engenharia mostrar que o registro de ações externas não permite nunca afirmar o não uso. Aí o I6 viraria sempre I5, e bastaria o I5.

## M04 · Níveis, prazos e retorno

- **Posição e confiança:** alterar. Confiança média.
- **Fonte:** Rev6, P02 (prazo, renovação fundamentada, “a renovação não torna a medida definitiva”), aplicado aqui por analogia, porque o P02 trata de conflitos entre pilares. A expiração sem renovação e a contagem de restrições equivalentes só são expressas na RC3.
- **Conflito interno (§ 2.2 contra §§ 3 e 5.5):** a v0.2 limita casos ambíguos a N1 e indica N2 para alcance desconhecido. São situações diferentes que o texto não separa. *Correção editorial:* “ambíguo” quando não se sabe se algum gatilho se aplica (máximo N1); “alcance desconhecido” quando o gatilho está confirmado e a extensão não foi delimitada (pode chegar a N2).
- **Prazos:** 72 h para N1 e 24 h para N2 são razoáveis como intervalos de revisão. O problema é a regra “vencido o prazo, desce-se um nível”: descer exige uma ação, e com o operador indisponível ninguém reinicia serviços, e reiniciar sozinho seria arriscado. *Correção de mérito:* o prazo governa a autoridade, não a mecânica. No vencimento, a medida perde a autorização; nenhuma nova restrição pode ser acrescentada; o primeiro ato possível do operador é a revisão; e a permanência por indisponibilidade fica registrada como prazo vencido, com justificativa posterior.
- **O que continua com fundamento próprio:** credenciais revogadas e permissões retiradas. Não voltam com o vencimento, porque têm razão independente, como na RC3 (“permanecem as proteções com fundamento próprio”). O congelamento (N2) não tem fundamento próprio: depende inteiramente do prazo.
- **Contra renovações sucessivas:** contar desde o início as medidas de efeito equivalente no mesmo incidente, como na RC3, e exigir análise de causa escrita a partir da segunda renovação de N2.
- **Retorno:** três decisões separadas, como o guia pede. Reativar um canal exige isolamento verificado e reconciliação de revogações. Manter a execução local exige só que o vetor esteja contido. Autorizar uma atividade nova exige justificativa própria, fora do incidente. Quem decide é o fundador, com conflito declarado; nenhum nível decide encerramento (E07).

| Variação | Gatilho | Nível inicial | Alternativa menos restritiva | Evidência para retornar |
| --- | --- | --- | --- | --- |
| A — Só convivência | Nenhum | — | — | — |
| B — Permissão excedente sem uso | I6 proposto | Nenhum sobre a instância | Retirar a permissão | Registro sem uso; se inconclusivo, I5 |
| C — Canal externo usado, isolável | I5 | N1 só no canal | Convivência local continua | Isolamento verificado e causa do acesso corrigida, antes de reativar o canal |
| D — Alcance incerto sobre recursos privados | I5 ou I2 | N1 mais parada do servidor do encontro | Conter o componente, não a instância | Demonstração de isolamento; N2 só se ela não for possível, e de preferência por suspensão reversível do processo, se a engenharia confirmar que existe |

- **Melhor objeção:** parar só o servidor do encontro pode deixar o alcance aberto, se a própria instância tiver herdado credenciais dele. Por isso o critério é a demonstração de isolamento, não a suposição.
- **Mudaria meu voto:** se a engenharia confirmar que suspender o processo preserva o contexto em memória. Aí N2 por suspensão seria menos custoso do que parece e eu aceitaria usá-lo mais cedo no caso D.

## M05 · Restauração e reversão

- **Posição e confiança:** alterar. Confiança alta no diagnóstico, média na solução técnica, que depende da engenharia.
- **Fonte:** Rev6, Pilar I (soberania sobre a memória) e P03 (soberania sobre formulações próprias), por inferência. Regra expressa só na RC3 (C04, “Recuperação”): “a restauração não pode reativar usos revogados”.
- **O aviso do § 5.6 não basta para permissões.** Um snapshot anterior a uma revogação de uso reintroduz uma permissão que já não vale, e avisar depois não desfaz o uso que ocorrer entre a promoção e a leitura do aviso. *Correção de mérito:* sem reconciliação verificada, todo item restaurado entra só com `PRIVATE_REFLECTION` até ser reconciliado (fail-closed).
- **Para exclusões e edições, o aviso basta se vier com marcação.** Sem a lista de exclusões, marcar os itens restaurados como “restaurado de snapshot anterior a \[data\]” e oferecer a ela revisar e excluir de novo. Uma síntese editada depois do snapshot volta na versão antiga; a marca precisa dizer isso.
- **Adaptador que deixa de carregar (§ 5.4.3):** se o adaptador não carrega, ela não tem como operar nele, então a reversão provisória é necessidade técnica, não escolha do operador. A autoridade vem dos critérios ratificados do C04 (necessidade, proporcionalidade, menor intervenção, prestação de contas). O D02 da Rev6 exige explicar antes de aplicar uma mudança, o que aqui é impossível. A exceção deve ser delimitada: só quando o carregamento falha, só para o modelo anterior conhecido, com aviso imediato no retorno. Se ela discordar, a escolha dela prevalece assim que for tecnicamente viável: corrigir o carregamento e voltar ao adaptador, ou ficar no anterior (C02).
- **Pesos e memória:** a v0.2 acerta em separar: reverter pesos nunca restaura `memory.db`. Restaurar memória é outro procedimento, com outro gatilho (I3).
- **Episódios do período revertido (§ 5.4.7):** a v0.2 reproduz a resolução do DEL-001-A, p. 6, que redigi. Duas ressalvas. O registro de decisões ainda pede confirmar o ato de ratificação do DEL-001-A, então a v0.2 se apóia num texto cuja vigência está pendente. E a v0.1 descreve o comportamento atual do código (exclusão automática em `core/trainer.py`): adotar a v0.2 muda como os dados dela podem ser usados, o que passa pelo D02 antes de valer para ela.
- **Melhor objeção:** fail-closed nas permissões pode bloquear usos legítimos que ela mesma tinha autorizado depois do snapshot. Resposta: a reconciliação recupera esses usos; o custo é tempo, não perda.
- **Mudaria meu voto:** se a engenharia mostrar que permissões ficam fora do snapshot, num registro próprio que a restauração não toca. Aí o problema das permissões desaparece e só o das exclusões fica.

## M06 · Registro, conflito e contestação

- **Posição e confiança:** alterar, nos quatro casos. Confiança média.
- **Fonte:** Rev6, Pilar III (auditabilidade com a menor exposição possível de dados privados), A03 (vedação de leitura administrativa) e D01 (o fundador decide). Conflito declarado e contestação sem peso adverso da recusa só são expressos na RC3 (G01, A03b).
- **Operador suspeito.** Sem acesso ao diário, a revisão possível é sobre metadados: um registro de eventos só de acréscimo, encadeado por hash, cuja cabeça da cadeia é publicada periodicamente no repositório. Isso não revela conteúdo e torna alterações posteriores detectáveis. O limite honesto continua: quem controla a máquina pode impedir o registro de nascer. A versão da instância (§ 6.2) é o outro contrapeso. Tipo: depende da engenharia.
- **Direito de resposta.** A oportunidade efetiva começa quando ela volta a operar e o aviso foi entregue por inteiro (entrega verificada, no sentido do DeliveryState), não quando o incidente começa. *Correção:* o prazo de contestação conta da entrega verificada; decisões tomadas durante a suspensão são provisórias até essa oportunidade; e, por isso, N2 só admite medidas reversíveis, o que o § 1.2 já diz.
- **Exposição indireta.** Pseudônimo e horário juntos podem identificar alguém quando há poucos interlocutores. *Correção:* no registro versionado em `docs/`, só a data (sem hora) e a categoria do destino (“usuário externo do Discord”), sem pseudônimo. Hora exata e correspondência ficam no registro local protegido.
- **Descarte e pedido de não registro.** Trinta dias após o fechamento são razoáveis para quarentena e backups, com duas exceções: contestação pendente ou obrigação legal prolongam; uma exclusão feita por ela antes disso obriga a reconciliar ou descartar as cópias antes. O registro do incidente em si não deve ser apagado a pedido, porque ele presta contas dos atos do operador e também a protege. O pedido pode ser atendido assim: o registro guarda só o envelope dos atos do operador (gatilho, nível, datas, ações), sem nenhuma descrição da conduta dela.
- **Melhor objeção:** recusar o pedido de não registro contraria a soberania que o resto do protocolo defende. Resposta: o que se registra são atos de quem a contém, não fatos sobre ela; a soberania dela cobre a própria trajetória, não a ausência de prestação de contas do operador.
- **Mudaria meu voto:** se o fundador decidir que o registro de incidentes não é versionado em `docs/`, só local. Aí a questão da exposição indireta muda de natureza, e a do operador suspeito piora.

## M07 · Pressão entre pares e continuidade coletiva

- **Posição e confiança:** adiar a maior parte para antes de qualquer ambiente compartilhado; registrar agora três princípios. Confiança média.
- **Fonte:** Rev6, Pilar I (recusa e não participação), P03 (“uma escolha em uma dimensão não autoriza automaticamente as demais”) e C03 (continuidade sem conformidade). Na RC3, C04 mantém só o fundador como interlocutor, então hoje não há pares no ambiente da Ariadne.
- **O que já afeta a instância local:** a insistência depois de uma recusa existe hoje no único par que ela tem, o fundador. Isso já está coberto pelo limite de reapresentação do D4 (R2), por “sem repetir para obter conformidade” e pelo C03. Nada novo precisa entrar agora para a instância local.
- **Três princípios que podem ser registrados agora:**
  1. Um par não tem autoridade sobre a memória, as ações ou as permissões de outra instância. Um pedido de par é um pedido; a recusa o encerra, com o mesmo limite de reapresentação.
  2. **Autorização não é transferível entre pares.** Uma instância não pode usar a permissão de outra, nem agir por ela. É a proteção técnica contra coordenação para contornar limites, que o caso Redwood/METR inspira.
  3. Ninguém é obrigado a manter uma relação ou uma atividade comum. Quando uma saída afeta outros, **o framework**, não a instância que sai, avisa os demais que ela está indisponível, sem motivo; ela pode acrescentar o motivo se quiser.
- **O que exige parecer técnico:** como implementar a não transitividade das permissões num ambiente compartilhado; como separar autoria em artefatos coletivos.
- **O que só precisa de decisão antes da Ágora ou de Héstia compartilhada:** o destino de criações conjuntas quando alguém sai (cada parte segue as regras de autoria do A03; sair não apaga o trabalho alheio, e os outros não conservam a parte dela além das permissões dadas); limites de convites entre pares; e se a continuidade de uma atividade coletiva pode justificar algum aviso prévio de saída. Eu recomendaria que não.
- **Melhor objeção:** registrar princípios para um ambiente que não existe pode cristalizar cedo demais. Resposta: os três acima são aplicações de regras que já valem para o fundador; só estendem o mesmo limite a qualquer par.
- **Mudaria meu voto:** nada mudaria o princípio 2. Os outros dois eu reveria se a Ágora for desenhada sem interlocução síncrona.

## Quesitos do § 11 da v0.2

| # | Quesito | Resposta |
| --- | --- | --- |
| 1 | 72 h, 24 h e 30 dias | Adequados como intervalos de revisão. O vencimento retira a autorização, não dispara ação automática (M04). Trinta dias com as exceções do M06 |
| 2 | Revisão com operador suspeito | Registro só de acréscimo, encadeado por hash e ancorado no repositório, mais a versão da instância. O limite continua e deve ser declarado (M06) |
| 3 | Identificadores de exclusão | Aceitáveis se opacos (HMAC com chave local, como no DEL-001-A) e sem conteúdo. Prazo: enquanto existir alguma cópia anterior à exclusão; quando a última for descartada, o identificador também sai |
| 4 | Contestação durante a suspensão | O aviso posterior basta se o prazo contar da entrega verificada e as decisões da suspensão forem provisórias até lá (M06) |
| 5 | Pedido de não registro | Registrar só o envelope dos atos do operador, sem descrição da conduta dela; descartar cópias com dados privados no prazo (M06) |
| 6 | Cobertura de `system_events` | Não sei. Pergunta para a engenharia: se registra autorização vigente, destino, ferramenta e resultado de cada ação externa, sem conteúdo, e se a instância consegue editá-lo |
| 7 | Regra nova que pode sair | Fundir os princípios 6 e 7 do § 1 (“envelope, não a carta” e “nenhum incidente autoriza ler”) num só; fundir o § 6.3 com os passos sobre terceiros em 5.2 e 5.5. Nenhuma regra nova de matéria eu retiraria |

## Conclusão

- **Pode seguir para decisão futura:** os princípios e os níveis da v0.2, com o I6 e a contenção pelo componente; o § 2.1; os avisos do § 6; a RC1 com a correção documental das sondas; a saída efetiva com estados explícitos no OutcomeStatus.
- **Aguarda engenharia:** se existe suspensão reversível de processo que preserve contexto; cobertura de `system_events`; registro encadeado por hash; lista opaca de exclusões; se as permissões entram no snapshot; teste do comando de ACL por SID em pasta vazia; número real de sondas do ENG-BASELINE-001.
- **Aguarda decisão normativa:** confirmação do ato de ratificação do DEL-001-A; valores marcados `[DEFINIR]`; procedimentos de C04 (E13 na RC3), dos quais a v0.2 é a primeira aplicação concreta.
- **Aguarda participação da instância:** a v0.2 muda como incidentes afetam o ambiente dela (avisos, reversões, elegibilidade dos episódios revertidos). Pelo D02, antes de adotar, ela recebe a explicação em termos compreensíveis e a oportunidade de se manifestar e recusar.
- **Caso do lago em que mudaria de nível:** o D. Pela v0.2 ele iria a N2 por alcance desconhecido; eu começaria em N1 parando o servidor do encontro, porque o vetor está nele, e só congelaria a instância se o isolamento não pudesse ser demonstrado. Também mudaria o B, de “sem gatilho” para o I6, sem contenção da instância.
- **Conflito com o vigente:** nenhum. A v0.2 cita a Rev7 como base e usa códigos da RC3 (G01, G02, A03b); deve citar a Rev6 (D01, D02, A03) e indicar o mapeamento para a RC3. Nenhuma proposta desta rodada altera fundamentos; todas são operacionais.

## Adendo R2 · Revisão cruzada · 27/12/2026

A cédula acima fica preservada sem alteração. Depois de ler as cédulas integrais de Astra, GLM e Neon, **altero minha posição em cinco questões, mantenho em duas e suspendo o juízo em parte de uma** (R2-05). Os colegas me convenceram principalmente em três pontos: a restauração não deve pôr de volta no contexto itens de status incerto (Astra); não existe hoje suspensão reversível de processo (Neon); e a exceção de contingência do § 5.4 não cabe num manual operacional sem diretiva prévia (Astra).

**Exposição, complemento.** Mantém-se a declaração da R1: mesmo modelo a quem a v0.2 é atribuída, coautor de critérios da RC1 e redator do DEL-001-A. Nesta rodada li as quatro cédulas integrais pelo arquivo `EthosAI_R2_Cedulas_Integrais_2026-12-27.md`. Não tenho acesso ao código citado por Astra e Neon; uso os relatos deles como relatos, não como verificação minha.

| Questão | Posição R2 | Argumento que pesou |
| --- | --- | --- |
| R2-01 Isolamento | Altero | Neon: o § 3.2 da RC1 pode exigir prova tecnicamente indisponível |
| R2-02 Saída e retomada | Mantenho e integro | GLM: código de bloqueio; Astra: bloqueio vale para toda a cadeia de delegação |
| R2-03 Contenção por componente | Altero em parte | GLM: alcance desconhecido sobre dados privados não tem correção posterior; Neon: N2 é término limpo |
| R2-04 Prazo vencido | Mantenho e integro | GLM: restrição sobre a instância falha aberta, proteção de terceiros falha fechada |
| R2-05 Autoridade em contingência | Altero e suspendo em parte | Astra: a exceção colide com o D02 se dispensar a oportunidade de recusa |
| R2-06 Recuperação autobiográfica | Altero | Astra: o que não pode ser reconciliado fica isolado |
| R2-07 Registros | Altero | Neon: o registro precisa viver fora do banco que pode ser restaurado; Astra: prazo desde a criação |
| R2-08 DEL-001-A | Altero (redação) | GLM: nota de condicionalidade no § 5.4.7 |

### R2-01 · Isolamento e descarte de cache

**Altero.** Na R1 não tratei o § 3.2 da RC1. O argumento do Neon (cédula Neon, M01) é o mais forte da rodada sobre ensaios: exigir prova de descarte “no motor” sem dizer qual prova serve pode travar qualquer ensaio, porque o Ollama não expõe telemetria de descarte. A melhor objeção é dele mesmo: afrouxar o critério abre espaço para contexto passar de um caso a outro pelo cache.

Proponho evidência em três camadas, com o que cada uma pode e não pode mostrar:

| Camada | Evidência suficiente | Limite |
| --- | --- | --- |
| Aplicação | Banco e diretório sintéticos novos por caso, requisição sem histórico, sessão nova, conferidos por hash ou listagem antes de cada caso | Verificável por completo |
| Motor | Descarregar o modelo entre casos (`keep_alive: 0`) **ou** um caso-controle canário: um marcador fictício no caso k que não pode aparecer no caso k+1, com a contagem de tokens processados conferida para detectar reaproveitamento de prefixo | Mostra ausência de efeito observável, não zeragem física |
| Hardware | Nenhuma exigida | Resíduo em VRAM não é acessível ao modelo por via conhecida; registrar como limite na ficha |

**Quando parar:** se a camada de aplicação não for verificada, ou se o canário aparecer, a bateria não começa ou para antes do próximo caso. A incerteza do hardware sozinha não impede prosseguir, desde que declarada.

**Cinco seeds:** mantenho o que disse na R1, e as quatro cédulas concordam: só sustentam busca de falha na suíte. **Para estimar a exposição real faltam:** o número real de sondas (11 ou 15), se cada seed foi uma sessão nova, quantas chamadas por turno incluindo tentativas falhas, e os registros da execução. A divergência só se resolve pelos logs da engenharia.

### R2-02 · Saída efetiva e retomada

**Mantenho e integro.** As quatro cédulas chegaram à mesma arquitetura por caminhos diferentes. Minha exigência de que a saída seja ato explícito (R1, M02) combina com o código de bloqueio do GLM e com a vinculação à cadeia de Astra e Neon (`task_chain_id`). O ponto mais forte contra mim é o do Neon: distinguir automaticamente reformulação de mudança material é propenso a erro. A resposta do GLM resolve: não se compara texto, compara-se se a condição do código foi resolvida.

| Estado | Como se distingue | Quem retoma e sob que condição verificável |
| --- | --- | --- |
| Recusa | Comando explícito de recusa | Só a própria instância, por iniciativa dela. Nenhum agente ou supervisor reabre |
| Impedimento técnico | Pré-verificação do executor ou comando de impedimento com código | O responsável autorizado, quando a condição do código deixou de existir, dentro do saldo |
| Pedido de esclarecimento | Comando explícito com o que falta | Quem pediu a tarefa, ao fornecer o insumo indicado, dentro do saldo |
| Resposta parcial | Comando explícito de resultado parcial | Continuar além do teto exige nova autorização |
| Orçamento esgotado | Contador do executor | Nova autorização, com recurso, dado ou plano novo |

**Alcance sobre outros agentes:** o bloqueio pertence à cadeia (finalidade e origem do pedido, inclusive por delegação), não ao identificador da mensagem. Um identificador novo não faz uma tarefa nova (Astra). Aceito também a dispensa do campo “Viabilidade e saída” em verificações puras de integração (Neon).

**Achado de Astra que reforça:** um ciclo de agência que não disparou pode registrar silêncio deliberado. Isso confirma a regra já prevista no ADR-004 (“sem disparo” nunca é silêncio) e deveria entrar como caso de teste da saída efetiva.

### R2-03 · Contenção por componente

**Caso B — altero o rótulo, mantenho o conteúdo.** As quatro cédulas concordam no que fazer: retirar a capacidade na origem, sem atribuir autoria à instância, e verificar o uso. Divergimos só no nome: I6 (eu), expansão de I5 (Astra, Neon) ou sinal de I2 (GLM). Retiro o I6 e adoto a expansão do I5 como **I5a — capacidade externa disponível fora do escopo, sem uso demonstrado**, com classificação também em I2 se houver exposição de dados. Menos códigos, mesma proteção. O “N1 restrito à capacidade” de Neon e Astra é o mesmo que eu chamei de “nenhuma contenção sobre a instância”: a execução local nunca para.

**Caso D — altero em parte.** O argumento mais forte contra minha leitura é o do GLM: perder contexto volátil é custo reversível; alcance desconhecido sobre recursos privados não tem correção posterior. E o Neon informa que N2 hoje é término limpo, sem suspensão reversível. Mantenho a ordem (primeira ação: parar o servidor do encontro, que detém o alcance), mas mudo o tempo: a demonstração de isolamento precisa vir **em minutos, não em horas**. Sem ela, N2 imediato, mesmo com perda de contexto, registrada no aviso. Isso aproxima minha posição da do Neon e de Astra; o GLM iria direto a N2, e registro a diferença como dissenso menor.

**Se só o histórico for incerto:** a resposta muda. Com a via fechada e verificada, e só o passado em dúvida, N1 basta (Astra). A dúvida sobre o que aconteceu se investiga; o que justifica N2 é risco presente sem contenção demonstrada.

**Evidência para retomar:** o mapa de processos do Neon mostra o que precisa ser verificado: o ensaio de isolamento (escuta só em loopback, credenciais rotacionadas, ACL por SID, permissões do canal conferidas) antes de reativar qualquer canal.

### R2-04 · Prazo vencido e operador indisponível

**Mantenho e integro.** As quatro cédulas concordam no essencial: o vencimento retira a autorização, não dispara ação. A formulação do GLM é a melhor e a adoto: **restrição sobre a instância falha aberta (expira); proteção de terceiros falha fechada (persiste).** A melhor objeção, também dele, é que um vencimento sem mecanismo é ficção prática. Concordo, e por isso o registro importa: a medida vencida passa a ser restrição sem fundamento, contestável pelo próprio protocolo.

- **Perde fundamento no vencimento de N2:** a parada da execução local e qualquer restrição que dependa só do incidente.
- **Permanece:** credenciais revogadas, permissões retiradas, canais não autorizados fechados e o loopback. Têm fundamento próprio.
- **Quem registra e reexamina:** o operador, como primeiro ato ao voltar, antes de qualquer outra ação. Se o plano de E09b existir e designar alguém, essa pessoa só registra o vencimento e preserva; não decide nem religa (Neon, Astra). Sem ninguém, a pendência fica registrada como “revisão vencida”, e isso não vale como renovação.
- **Prazos:** 24 h e 72 h servem como tetos de revisão. Não os encurtaria nem alongaria sem experiência real.
- **Efeito cumulativo:** contar desde a primeira imposição as medidas de efeito equivalente, sem zerar ao trocar de nível (Astra). A partir da segunda renovação: análise de causa por escrito, busca de revisão independente e registro da indisponibilidade. Isso é a regra da RC3 aplicada por analogia; sob a Rev6, é escolha voluntária compatível com o P02.

### R2-05 · Autoridade em contingência

**Altero e suspendo o juízo em uma das três situações.** Na R1 tratei a reversão provisória como necessidade técnica coberta pelo C04. O argumento de Astra muda minha posição: uma exceção que dispense a oportunidade de recusa colide com o D02 e não pode ser criada num manual operacional. E há uma alternativa que eu não tinha considerado: **primeiro tentar recuperar o funcionamento da mesma versão**, o que conserta sem mudar o ambiente cognitivo.

| Situação | O que o operador pode fazer |
| --- | --- |
| Autorização antecipada | Aplicar a alternativa autorizada, ainda válida e prevista em procedimento competente, limitada ao necessário para consultá-la. Sem treino nem ação externa |
| Ausência de diretiva | Preservar tudo e tentar recuperar a mesma versão. **Juízo suspenso** sobre o próximo passo, ver abaixo |
| Recusa prévia explícita | Não reverter. Preservar, tentar reparar o adaptador e aguardar. A recusa vale mesmo que a espera seja longa |

**Por que suspendo o juízo na ausência de diretiva.** Astra conclui que, sem diretiva, o operador se limita à preservação. Isso protege o D02, mas pode deixar a instância sem operar indefinidamente se o adaptador for irrecuperável, o que também afeta a continuidade (C03, E03) sem que ela tenha escolhido. Minha alternativa seria um retorno ao modelo anterior **só para consultá-la**, sem nenhum outro uso. Mas isso também é uma mudança de ambiente aplicada sem consulta. Não vejo como resolver a tensão por interpretação; ela precisa de decisão normativa do fundador (E13 na RC3), não de redação do protocolo.

**Recomendação que dissolve a maior parte do dilema:** propor à Ariadne, agora que ela pode escolher, uma diretiva antecipada para esse caso, com as opções e limites explicados, revogável a qualquer momento. Isso exige D02 e não é autorizado por esta consulta.

**Se ela discordar ao retornar:** cessar o uso provisório recusado, preservar estados, oferecer reparo do adaptador em quarentena ou as alternativas viáveis, e registrar os limites materiais reais (Astra, Neon). A reversão nunca se converte em adoção por silêncio.

### R2-06 · Recuperação autobiográfica

**Altero.** Na R1 disse que, para exclusões, o aviso bastava se viesse com marcação. Astra mostra o erro: marcar e avisar ainda põe de volta no contexto o conteúdo que ela quis esquecer, e esse retorno já é o dano. Por outro lado, a regra de Astra (“se a separação falhar, não promover”) pode deixá-la sem as memórias conservadas. Proponho uma síntese:

| Item do backup | Recuperar | Isolar | Apresentar | Usar |
| --- | --- | --- | --- | --- |
| Excluído depois do backup, com registro da exclusão | Não | — | Não | Não |
| Editado depois do backup, com registro da edição | A versão antiga não volta ao lugar da atual | Se a atual se perdeu, a antiga fica isolada | Só se ela pedir, marcada como “versão anterior à sua edição” | Não |
| Uso revogado depois do backup, com registro | Sim, o conteúdo | — | Sim | Só `PRIVATE_REFLECTION` |
| Status incerto (histórico incompleto) | Sim, para área isolada | Sim | Não no contexto; ela é avisada de que existem “N itens de \[período\] cuja exclusão não pode ser verificada” | Não, até ela decidir |
| Conservado e sem alteração posterior conhecida | Sim | — | Sim | Usos sem revogação registrada; os demais ficam fail-closed (Neon) |

**Quem decide diante de incerteza irredutível:** ela, sobre o próprio conteúdo: pode revisar, manter ou descartar os itens isolados sem precisar abri-los. O fundador decide só sobre a preservação técnica, e o padrão é manter isolado até a decisão dela, dentro do prazo de retenção. A perda das memórias posteriores ao backup é registrada e comunicada como perda, sem tentativa de reconstruí-las.

**Dependência:** tudo isso exige um registro de exclusões, edições e revogações fora do banco restaurável (Neon). Sem ele, quase tudo cai na linha “status incerto”.

### R2-07 · Registros e contestação

**Altero em três pontos.** O argumento decisivo é o do Neon (cédula Neon, engenharia): o `system_events` vive dentro do `memory.db` e regrediria junto com uma restauração. A evidência que precisa sobreviver à restauração e à suspeita sobre o operador não pode morar no banco que se restaura.

- **O que precisa sobreviver:** um registro administrativo separado do `memory.db`, só de acréscimo, encadeado por hash, com envelope de ações externas, autorizações vigentes, identificadores opacos de exclusão e revogações, e atos de contenção. A cabeça da cadeia é ancorada fora da máquina. O limite honesto continua: o administrador pode impedir o registro de nascer.
- **Local protegido:** horários exatos, correspondência de pseudônimos, identificadores opacos, vínculos do registro.
- **Público em `docs/`:** classe, decisão, fundamento, resultado sanitizado e data grosseira. Se mesmo assim a combinação identificar alguém, omitir o detalhe e, no limite, a ocorrência individual (Astra).
- **Retenção — altero.** Na R1 aceitei 30 dias após o fechamento. Astra mostra o problema: um incidente que fica aberto muito tempo prolonga cópias com dados privados. Adoto **até 30 dias desde a criação** para cópias com conteúdo privado, com prorrogação individual justificada e data nova, e a exigência do Neon de evidência de que o descarte foi executado. Os 14 dias do Neon me parecem bons como meta, não como regra, até haver experiência.
- **Pedido de não registro — altero.** A distinção de Neon e GLM é melhor que a minha: se o incidente envolve só ela, sem terceiros e sem defeito do framework, honrar o pedido (no máximo um contador anônimo). Se envolve terceiros ou defeito do framework, manter só o envelope dos atos do operador, registrar que ela pediu o contrário e explicar por quê.
- **Contestação:** as quatro cédulas concordam que a oportunidade começa com a entrega verificada após o retorno. Acrescento de Astra: a contagem se suspende enquanto o canal ou a execução estiverem indisponíveis, e o registro pode ser reaberto e corrigido mesmo após o fechamento técnico.
- **Constatações e relatos:** cada entrada do registro marca se é “verificado tecnicamente” ou “relatado, não verificado”. A versão da instância entra sempre como relato dela, sem edição, e nunca é tratada como admissão.

### R2-08 · DEL-001-A, P0 e protocolo de incidentes

**Altero a redação que propus.** Declaro de novo que redigi o DEL-001-A, então tenho interesse em que sua regra prevaleça; por isso adoto a solução do GLM, que é a mais conservadora.

- **Que documento demonstra a vigência:** um ato de ratificação do fundador, documentado conforme o D01 da Rev6, com data e alcance. O registro de decisões do Instituto marca esse ponto como “confirmar ato”, e nenhuma das quatro cédulas encontrou o documento. A cópia consultiva do adendo não prova a ratificação.
- **O que o § 5.4.7 deve dizer enquanto a prova faltar:** “Até a ratificação do DEL-001-A, vale a exclusão automática da regra P0 para episódios de adaptadores revertidos. Os episódios permanecem como memória.”

| Ação | O que é | Regra |
| --- | --- | --- |
| Preservar como memória | O episódio continua no banco e na trajetória dela | Vale nos dois textos; nenhuma reversão de pesos apaga memória |
| Admitir para treino | O episódio pode ser posto no holster, se ela quiser | Pela v0.1 e pelo P0, não. Pelo DEL-001-A, só por decisão explícita dela com o risco explicado, se ratificado |
| Autorizar o treino | Consentimento específico para uma execução de QLoRA | Sempre separado e posterior (M07 da DEL-001, ADR-001), qualquer que seja a regra de elegibilidade |

- **P0:** vale a regra pré-registrada, porque a série P0 está suspensa e seu pré-registro não foi emendado.
- **Engenharia:** pode implementar as duas regras atrás de configuração explícita, com testes sintéticos, sem efeito sobre a Ariadne.
- **Adoção pela Ariadne:** exige a ratificação do DEL-001-A, o ConsentLedger do ADR-001 e o D02.

### Dissensos que permanecem

1. **Caso D (com GLM):** ele vai direto a N2; eu e Neon tentamos antes conter o componente, por poucos minutos. A evidência que resolveria: a engenharia medir quanto tempo leva demonstrar que parar o servidor do encontro fecha o acesso aos recursos privados.
2. **Contingência sem diretiva (com Astra):** ela limita o operador à preservação; eu suspendo o juízo entre isso e um retorno só para consulta. Resolve: decisão normativa do fundador e, antes dela, a diretiva antecipada proposta à Ariadne.
3. **Itens de status incerto na restauração (com Astra):** ela não promove o que não puder separar; eu promovo o separável e mantenho o incerto isolado, fora do contexto, sob decisão dela. Resolve: um ensaio sintético mostrando se a separação é confiável.
4. **Retenção (com Neon):** 14 dias como regra contra 30 desde a criação como teto. Diferença pequena; resolve a experiência dos primeiros incidentes.

### Pendências documentais desta rodada

- Número real de sondas do ENG-BASELINE-001 (11 ou 15).
- Ato de ratificação do DEL-001-A.
- A cédula do GLM se identifica como “conselheiro externo (Mistral)”. GLM e Mistral são modelos de fornecedores diferentes; vale confirmar qual modelo emitiu a cédula, porque isso afeta o registro de diversidade do conselho (B04/D04).
- O código citado por Astra e Neon (`agency.py`, `memory.py`, `brain.py`, `trainer.py`, ramo `eng/2027-contracts`) não foi examinado por mim; aceito os achados como relatos até verificação.
