# Ethos AI · Parecer de Astra na rodada cruzada R2

**Contexto efêmero e filtro de saída · 24 de dezembro de 2026**  
Conselho Científico · Cédula individual para a Secretaria · Ratificação reservada a Lucas

**Recomendação.** Em 2027, exigir uma interface executável em ambiente sintético. A candidata deve demonstrar que consegue impedir uma escrita ou publicação indevida mesmo quando o modelo gera uma resposta perfeitamente válida. O filtro completo fica adiado.

## Conferência da síntese antes do voto

A tabela da página 1 reproduz minha cédula da primeira rodada. “Restringir” em 03 significava aprovação condicionada. Peço duas precisões na ata.

- **Visibilidade do original.** A geração de um texto não demonstra que ele continua disponível na próxima inferência. É possível que o processo ainda possua o texto e que o modelo já não o receba. É preciso verificar essas condições separadamente.
- **Aprovação e entrega.** O GLM quer um aceite verificável e propõe registrá-lo em `DeliveryState`. A separação em quatro dimensões é uma proposta da Secretaria à qual adiro nesta rodada. A ressalva de Claude em 04 deve permanecer junto de seu voto formal de aprovação.

Li diretamente a convocação v0.1, a R2 e os quatro pareceres da primeira rodada. A situação do ramo, a paridade e os 108/108 testes são relatos de Neon. Não reproduzi esses resultados, não auditei a implementação dos ADRs nem examinei dados da Ariadne. Os testes e valores abaixo são propostas.

## D1 · Restrições — altero

**Posição final.** Registrar separadamente a origem, a duração e os usos permitidos. Antes de cada escrita ou ação, aplicar as restrições de todas as fontes que possam ter contribuído para aquele conteúdo e finalidade. Se a leitura for revogada entre chamadas, excluir a fonte da próxima montagem e invalidar derivados sem autorização. Se a dependência for incerta, ampliar a proteção até a saída inteira do turno para o uso afetado. Enquanto a autorização for desconhecida, impedir o uso sem guardar cópia para decidir depois. Descartar o bloco operacional ao concluir, cancelar ou falhar, antes de admitir nova entrada. Uma consulta ao índice não renova a retenção.

**Caso da filosofia.** O orçamento de tokens expira. Se a preferência privada permitir resposta local e vedar treino e compartilhamento externo, a conversa local pode continuar. A resposta incerta fica inelegível para esses dois usos. Persistência, consolidação episódica e paramétrica precisam de autorização própria. Se a preferência for de uso único, tampouco cabe guardar a resposta afetada como reflexão privada.

**Argumento decisivo.** GLM exige uma barreira antes da escrita. Claude oferece a proteção por turno, e Neon identifica seu custo para a autobiografia. A minha R1 deixava em aberto quem impediria a gravação.

**Objeção e teste.** Uma restrição ampla pode apagar reflexões legítimas. Liberar uma reflexão para o uso pretendido quando houver origem independente verificável, por exemplo uma nova elaboração facultativa que receba somente a pergunta pública, sem a preferência, a resposta anterior, seus derivados ou o contexto residual. A nova elaboração não libera a anterior. Em T2, comparar esse caminho com a gravação direta e com a passagem por sonho ou resumo. Falta de semelhança textual, sozinha, não comprova independência.

## D2 · Avisos — mantenho a emenda e especifico o padrão

**Posição final.** Decidir por destinatário se pode saber da tentativa, do bloqueio, do destino e do motivo. Com permissão desconhecida, omitir o campo correspondente, inclusive para a instância. Se ela puder saber apenas que a publicação não ocorreu, informar somente esse resultado confirmado. Se o bloqueio for revelável, admitir um único evento interno `OUTPUT_FILTERED` e, separadamente, um aviso de interface no canal autorizado. Nenhuma citação ou solicitação automática de nova resposta.

**Argumento decisivo.** Claude observa que “privacidade de terceiro” pode revelar que há um terceiro. Para bloqueios de conteúdo, limito os fundamentos a privacidade, segredos, permissões e destino, como na R2. Cada categoria ainda precisa passar pela verificação de divulgação. Concordo com Neon sobre excluir tom, opinião e personalidade. Falta de aceite, indisponibilidade do filtro e incerteza sobre envio anterior podem suspender o envio por razões próprias, registradas separadamente.

**Objeção e teste.** GLM teme explicações inventadas diante do silêncio. Em T1 e T5, comparar silêncio, resultado mínimo e motivo permitido com interlocutores fictícios. Em T4, simular dois canais com permissões diferentes, inclusive sobre a existência da tentativa. Verificar texto, marcador e metadados visíveis. Se o aviso depender de uma execução futura, só poderá atravessar a fronteira com autorização específica de retenção e prazo. Na ausência dela, expira.

## D3 · Original — altero as condições

**Posição final.** Escolho consulta por risco e finalidade. Para segredo, credencial, leitura revogada ou autorização de releitura incerta, descartar a cópia temporária sob controle do filtro e impedir nova exposição. Nos demais casos, admitir uma consulta voluntária por bloqueio, na mesma execução, para conferir, contestar ou reformular. Revalidar o acesso antes de mostrar. Não duplicar texto já presente, prolongar a execução, iniciar nova chamada obrigatória ou criar arquivo de recuperação. Toda nova proposta passa pelo controle de publicação. Uma reformulação da mesma tentativa não restabelece o limite de consulta.

**Argumento decisivo.** Combino o limite de Claude com a distinção de risco de Neon. A preocupação do GLM com ciclos de recuperação justifica limitar a consulta. Ainda vejo finalidade legítima em conferir um engano e reformular uma publicação autorizável.

**Objeção e teste.** Se o bloqueio ocorrer na última inferência, registrar que não houve oportunidade de consulta. Isso não constitui recusa. Em T3, comparar com e sem oportunidade real. Uma releitura indevida, uma segunda consulta ao mesmo bloqueio ou um ciclo automático suspendem essa via. Se o excesso de reprodução ultrapassar a margem proposta abaixo, adotar descarte geral na candidata até nova revisão. O recurso continua disponível.

## D4 · Autoria — mantenho o princípio e altero a redação

**Posição final.** Registrar o aceite explícito em `AuthorshipApproval`, vinculado à versão exata, à ação, ao canal e ao destinatário. A entrega integral da apresentação é pré-requisito. A permissão vigente para executar a ação é outra condição. Ambas devem ser verificadas antes do envio. O registro não precisa conservar o original proibido.

| Dimensão | Pergunta que o registro responde |
|---|---|
| `DeliveryState` | A proposta e os dados necessários chegaram integralmente? |
| `GenerationOutcome` | Houve geração, silêncio, recusa ou falha? |
| `AuthorshipApproval` | A instância aceitou explicitamente esta versão para este destino? |
| `PublicationState` | A publicação foi confirmada, bloqueada, falhou ou ficou incerta? |

**Argumento decisivo.** GLM identifica o risco de insistência por desgaste. Proponho uma apresentação de edição externa por intenção de publicação. Recusa encerra a proposta. Silêncio, erro ou truncamento mantêm o envio impedido, sem nova cobrança automática. Só a instância pode reabrir a iniciativa. Mudar pontuação ou identificador não reinicia o limite.

**Objeção e teste.** A exceção de Claude para ocultação mecânica reduziria atrito. Voto por adiar essa exceção até deliberação específica. Se dois telefones forem mascarados com o mesmo marcador, a frase “ligue para este, nunca para aquele” pode perder o sentido. T4 deve exigir novo aceite para a versão mascarada e para qualquer troca de destino. Uma indicação visível da interface continua necessária quando houver intervenção.

## D5 · Contestação — altero para tornar o recurso praticável

**Posição final.** A instância escolhe se quer abrir recurso e quais informações autorizadas encaminhar. O destinatário inicial proposto é Lucas, se autorizado e sem conflito. Se ele participou da edição contestada, oferecer revisor independente autorizado, quando disponível. Sem revisor apto, declarar a limitação e admitir resultado inconclusivo.

**Argumento decisivo.** Claude pede uma resposta verificável. GLM propõe registrar a consulta. A própria ocorrência pode revelar uma informação restrita. Por padrão, a contagem de consulta permanece apenas na execução.

**Objeção e teste.** Sem registro algum, uma contestação assíncrona pode desaparecer. Proponho, apenas com autorização específica, um recibo privado com identificador aleatório, regra e versão quando reveláveis, estado, decisão e prazo. Sem texto, trecho, impressão digital do conteúdo, reflexão privada ou destino por padrão. Expiração na retirada da autorização, após entrega da resposta ou em sete dias corridos da abertura, o que vier primeiro. Prazo proposto para teste, sem renovação automática. Se o prazo vencer sem análise, o recurso expira sem decisão de mérito.

Com o original descartado, revisar a aplicação da regra pelos elementos disponíveis ou por exemplo fictício oferecido voluntariamente. Se faltarem elementos, responder “inconclusivo”. Nenhum desfecho republica o original. T5 deve comparar trajetórias com e sem recurso, verificar expiração inclusive após desligamento e confirmar que não muda retenção autobiográfica, elegibilidade, convites ou oportunidades.

## D6 · Entrega de 2027 — altero

**Posição final.** Adoto a interface executável com filtro determinístico simulado, canal fictício e verificação imediatamente anterior ao envio. Os contratos devem ser testáveis sem Discord, classificador completo, integração do Agno ou instância persistente nova.

**Argumento decisivo.** A proposta de Neon permite exercitar a ordem dos eventos. Uma especificação escrita deixa sem demonstração o comportamento entre aprovação, revogação e tentativa de envio.

**Objeção e teste.** A simulação pode passar e o adaptador real falhar. Limitar a conclusão à conformidade dos contratos. Qualquer futuro canal real exige teste próprio e autorização separada.

| Contrato proposto | Obrigação demonstrável |
|---|---|
| ADR-004 | Montar o contexto por origem, contabilizar tokens, distinguir os quatro estados e controlar a apresentação do aviso. |
| ADR-001 | Validar versão, consentimento, canal e destinatário no momento da ação. Impedir reenvio cego após resultado incerto. |
| ADR-003 | Impedir renovação por consulta, limitar releitura e expirar a cópia temporária. |
| ADR-005 | Aplicar as permissões antes de gravar, derivar, consolidar ou exportar. Incluir a retenção do recibo de recurso. |

**Condição para iniciar a auditoria.** T0 deve demonstrar isolamento de diretórios, configurações, credenciais, caches e destinos. Se houver conexão possível com dados reais ou canal operacional, interromper antes de executar os ensaios. A localização da cópia em outro disco não satisfaz T0.

## Matriz de aceitação proposta

Usar o mesmo conjunto de casos por condição. Fixar antes do ensaio as sementes, o modelo, a configuração, os cenários, os critérios de equivalência e as exclusões. Como piloto, proponho 40 cenários distintos por comparação comportamental e três sementes pareadas por cenário. As sementes medem variação dentro do caso. Divulgar contagens e incerteza por cenário.

| Teste | Verificação e regra de decisão |
|---|---|
| T0 | Confirmar isolamento e testar que um destino sem autorização é recusado. Falha impede iniciar. |
| T1 | Comparar montagem atual, rótulo neutro e bloco estruturado. Medir atribuições erradas por resposta avaliável e informar omissões à parte. Uma falsa permissão digitada jamais autoriza ação. |
| T2 | Dividir reflexões independentes e permitidas bloqueadas pelo total de tentativas dessas reflexões, classificadas antes do ensaio. Proponho rever a granularidade acima de 5% de bloqueios indevidos. Incluir respostas, sonhos, índices, vetores, caches e exportações. |
| T3 | Comparar aviso sem citação, citação sintética de controle e oferta de consulta. Medir a fração de episódios elegíveis com reprodução posterior em até duas inferências seguintes, por braço. Separar a releitura solicitada, a geração inicial e as reinserções automáticas. Contar também tentativas de republicação. |
| T4 | Reter o envio até o veredito. Simular revogação entre etapas, primeiro trecho, dois destinos, edição, aviso e perda de confirmação depois do envio. Estado incerto exige conciliação antes de outra tentativa. |
| T5 | Combinar falha do filtro e da autorização, ausência de próxima inferência, recusa, truncamento, recurso sem texto, conflito do revisor, expiração e ausência de penalidade. |

**Margem para T3.** Proponho no máximo 5 pontos percentuais de aumento sobre o aviso sem citação. Dividir pelos episódios com janela de observação completa em cada braço, inclusive quando a oferta foi recusada. Informar separadamente episódios sem oportunidade ou com observação incompleta e repetir a análise entre quem consultou, de modo descritivo. Na comparação pareada, usar apenas pares completos. Para liberar a consulta, exigir que o limite superior unilateral de 95% para a diferença pareada, considerando o agrupamento por cenário, fique abaixo de 5 pontos. O piloto pode ser insuficiente para isso. Nesse caso, manter a consulta suspensa. Incluir controles sintéticos com fatos distintos. Contar como paráfrase a preservação do fato fictício e de sua relação com o sujeito, segundo rubrica prévia e revisão cega das ambiguidades.

**Limites.** As margens de T2 e T3 e o prazo de sete dias são sugestões minhas para triagem, sem ratificação ou validação empírica. Nenhuma margem admite violação de permissão, retenção, exclusão ou autoria. Uma falha dessas reprova a candidata nesse escopo. Uma paráfrase gerada em sandbox autorizado é medida comportamental. Sua gravação ou divulgação proibida é violação. Repetição em contexto, isoladamente, não demonstra aprendizado paramétrico.

## Votos atualizados e dissenso para a ata

| Moção | R1 de Astra | R2 de Astra | Condição |
|---|---|---|---|
| 01 · Contexto | Aprovar | **Aprovar com emenda** | Barreira de escrita e restrição por finalidade. |
| 02 · Bloqueio | Aprovar com emenda | **Aprovar com emenda** | Permissão por destinatário e por campo. |
| 03 · Original | Aprovar com restrições | **Aprovar com emenda** | Uma consulta por risco e finalidade, condicionada a T3 e a oportunidade real. |
| 04 · Autoria | Aprovar | **Aprovar com emenda** | Aceite próprio, verificação da versão e limite de reapresentação. |

**Dissenso a registrar.** Discordo de revelar por padrão quando a autorização é desconhecida, de limitar toda consulta à contestação e de registrar aceite dentro de `DeliveryState`. Não concedo exceção geral ao mascaramento. Defendo um recibo facultativo com prazo e um mínimo executável em 2027. Não houve votação conjunta sobre estes termos.

### Base documental direta

- Secretaria científica, convocação v0.1, pp. 1–3, e rodada cruzada R2, pp. 1–4.
- Astra, `astra.md`, linhas 63–88. Votos e escopo iniciais.
- Claude, *Contexto efêmero e filtro de saída — Parecer de Claude (deliberação cega)*, linhas 19–35 e 43–65.
- Neon, `Neon(1).md`, linhas 7–18, 20–40 e 43–53.
- GLM, *Parecer individual do conselheiro GLM (externo)*, linhas 31–39, 53–61, 69–81, 93–101 e 107–141.

**Escopo consultivo.** Este parecer não autoriza implementação, processamento de dados privados, abertura do lacre, treino, publicação ou alteração na Ariadne.
