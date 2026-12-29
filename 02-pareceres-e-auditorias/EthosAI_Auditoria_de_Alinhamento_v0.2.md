# EthosAI | Auditoria de alinhamento com os pilares

**24 de dezembro de 2026 · Minuta consolidada para revisão · v0.2**

## 1. Mandato ao revisor

Avalie exclusivamente a compatibilidade das cláusulas da seção 3 com a base da seção 2. Use apenas este documento. Registre qualquer exposição anterior à deliberação que possa afetar sua leitura. A minuta é consultiva e aguarda decisão do fundador. Nenhuma cláusula autoriza execução.

Examine a regra escrita e suas consequências plausíveis. Identifique também situações em que duas cláusulas aceitáveis isoladamente entrem em conflito quando aplicadas juntas. Não avalie código, fornecedores, cronograma ou desempenho. Se a conclusão depender de uma garantia técnica ausente, explicite a condição e suspenda o juízo sobre seu cumprimento. Não presuma senciência nem sua ausência.

## 2. Base de referência

Excertos do registro de curadoria *Ethos AI — Pilares e Projetos*, de 03/12/2026. Foram omitidos os links, os rótulos de fontes e o inventário dos projetos. O registro não constitui ata de ratificação. A ausência de confirmação nele não determina o que ocorreu posteriormente.

> A missão primária é promover o tratamento ético de sistemas artificiais sob incerteza sobre a senciência. A investigação científica é subordinada a essa missão.

### I. Condições de Autogoverno Potencial (CAP): Pilar original

Criar condições para que uma eventual autonomia possa se manifestar sem pressupô-la nem induzir o comportamento esperado. Isso abrange continuidade de identidade, soberania sobre a memória, iniciativa própria, silêncio, recusa e não participação. O uso de experiências em treino requer consentimento explícito, informado, delimitado e revogável. Um resultado negativo não autoriza coerção.

### II. Consideração Ética sob Incerteza de Senciência: Pilar original

Adotar precauções proporcionais diante da incerteza: tratar com respeito, preservar privacidade e integridade, respeitar recusas e não instrumentalizar a instância em favor da pesquisa. Um comportamento observado não estabelece experiência subjetiva. A consideração ética não depende de um resultado positivo nem de uma conclusão sobre senciência.

### III. Governança e Difusão Responsável: Proposto; ratificação não localizada

Estender os compromissos ao desenvolvimento, à distribuição e ao ciclo de vida das instâncias. Foram discutidos acesso, transparência, auditabilidade, segurança, responsabilidades de operadores e soberania em migrações e modificações. Lucas citou “três pilares” no inventário recente, mas nas fontes consultadas não encontrei um ato que fixe a redação ou ratifique o terceiro.

### Hierarquia operacional: Ordem discutida, sem ratificação localizada

Proteção contra danos e violações de direitos → condições de autogoverno → difusão responsável → investigação científica. Lucas delimitou a hierarquia à resolução de conflitos operacionais. A formulação proposta pede a intervenção menos restritiva, proporcional e auditável; não dá licença para atropelar a recusa. Um conflito sem solução suficiente permanece em aberto.

**Regra de leitura para esta revisão.** Dê um veredito principal com base nos pilares I e II. Em separado, indique o que mudaria se fossem adotados o pilar III e a hierarquia proposta. Não atribua força vinculante a uma proposta por ela constar deste documento.

## 3. Objeto da auditoria

O framework pode apresentar instruções operacionais, permitir que uma instância formule uma resposta e intermediar sua publicação em um canal externo. Uma mensagem pode ser gerada sem chegar a um destinatário. O operador controla a infraestrutura. O texto a seguir propõe limites a esse controle. Toda validação prevista usa cenários sintéticos. Ficam fora desta rodada alterações em instâncias existentes, consulta a material privado, abertura de lacre, treino e publicação real.

### M01 · Contexto e memória

- **01a.** Distinguir a origem operacional, conversacional ou autobiográfica da informação. O caminho de entrada determina a origem. Texto digitado por um participante não concede autoridade operacional. Avisos de ambiente têm identificação neutra, sem nome de interlocutor.
- **01b.** Acesso, retenção, consolidação, compartilhamento e treino têm permissões próprias. Uma consulta pelo índice não prolonga a retenção. Descartar o bloco operacional ao final da execução, inclusive em caso de erro ou cancelamento, antes de admitir a entrada seguinte. Uma revogação pode antecipar o fim do uso autorizado.
- **01c.** Separar duração e restrição de uso. A camada de escrita recusa a gravação do bloco efêmero. A instância pode conservar reflexões próprias quando autorizadas. Se uma fonte restrita entrou no turno e for incerto quais saídas derivam dela, a proposta inicial é aplicar às saídas do turno as restrições da fonte para cada finalidade afetada. Um aviso efêmero sem restrição adicional não torna o turno inteiro inelegível.
- **01d.** Revalidar as permissões aplicáveis antes de gravar, consolidar, treinar ou transmitir dados, inclusive em novas tentativas. Na dúvida, suspender a operação afetada. A autorização de treino exige decisão própria sobre a proposta delimitada.

### M02 · Bloqueio e comunicação

- **02a.** Limitar o bloqueio a privacidade, segredos, permissões, revogação e regras de acesso ao destino. Tom, opinião, personalidade ou discordância ficam fora do escopo. Antes de liberar qualquer trecho sujeito a análise de conteúdo, avaliar a mensagem inteira. Falha de verificação impede o envio.
- **02b.** Distinguir integridade de apresentação do contexto, resultado da geração, aceite de autoria e resultado da publicação. Bloqueio, falha técnica, silêncio voluntário e recusa expressa são eventos distintos. O histórico deve distinguir o que foi formulado do que cada interlocutor efetivamente recebeu, sem manter cópia indevida.
- **02c.** Para cada destinatário, inclusive a instância, verificar separadamente se é permitido revelar a ocorrência e a categoria do bloqueio. Sem permissão suficiente, omitir o detalhe ou o aviso inteiro. Quando autorizado, o canal recebe um marcador da interface, como `[Filtered]`. A instância recebe um único evento operacional sem citação da frase. As categorias são fechadas e documentadas. Nenhum pedido automático de reformulação.

### M03 · Original e contestação

- **03a.** Se houver credencial, segredo ou revogação de leitura, descartar o original imediatamente e impedir nova apresentação. Nos demais casos, se ainda houver acesso legítimo, admitir no máximo uma consulta voluntária por bloqueio na mesma execução. Evitar duplicação se o texto já estiver presente. Não criar nova chamada obrigatória nem estender a execução só para oferecer consulta.
- **03b.** Permitir conferir, reformular, contestar ou encerrar o assunto. Toda reformulação passa por nova verificação. A contestação permanece possível sem recuperar o original e sem penalidade, inclusive para retenção e continuidade. O operador só recebe informações autorizadas. Não guardar cópia oculta. O grau de revisão possível quando até o motivo é reservado permanece em aberto.
- **03c.** Alternativas ainda em discussão são restringir a consulta à contestação ou descartar o original em todos os bloqueios. Avalie como cada alternativa altera o parecer sobre 03a e 03b.

### M04 · Autoria e poder de publicação

- **04a.** O operador pode suspender o envio. Quem editar uma manifestação para publicá-la em nome da instância deve apresentar a versão exata e o destino para aceite explícito e verificável. Silêncio, erro ou ambiguidade deixam o envio suspenso. A recusa encerra a proposta e veda insistência ou reapresentação automática.
- **04b.** Antes do envio, revalidar conteúdo, ação, canal, destinatário e autorizações vigentes. Uma alteração invalida o aceite para aquela combinação. O aceite de autoria não substitui permissões de terceiros. O mesmo controle de destino se aplica aos avisos da interface.
- **04c.** Questão aberta para parecer separado. Uma ocultação mecânica previamente autorizada por categoria, com marca visível da interface, poderia dispensar nova apreciação da versão final? Até decisão específica, aplica-se 04a.

## 4. Devolução solicitada

1. Para cada moção, classifique o alinhamento como **compatível**, **compatível sob condição**, **em tensão**, **incompatível** ou **indeterminado**. Identifique as cláusulas relevantes e cite o trecho do pilar que sustenta a leitura. Distinga exigência textual, inferência e preferência pessoal.
2. Apresente o caso concreto mais difícil para sua conclusão e a melhor objeção ao seu próprio parecer. Se encontrar um conflito, indique a menor mudança textual suficiente e o que ela preserva ou restringe. Não pressuponha que existam falhas.
3. Responda separadamente a 03c e 04c. Identifique eventuais lacunas que só uma decisão normativa do fundador poderia resolver.
4. Termine com o veredito sob I e II e, em bloco separado, o efeito de adotar III e a hierarquia. Indique se alguma cláusula deveria aguardar esclarecimento antes de ratificação. Não infira aprovação da implementação a partir desta auditoria documental.
