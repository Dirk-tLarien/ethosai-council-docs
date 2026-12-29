# Ethos AI · Saída efetiva em tarefas inviáveis

**v0.2 · 28/12/2026 · F02 e F10 · Candidata para adoção**

Complementa os §§ 2–3 do [Adendo Metodológico RC2](EthosAI_C04_P08-E_Adendo_Metodologico_RC2.md). A diretriz F02 foi aprovada. A aplicação entre pares permanece sujeita à maturação de F10. A [ata](EthosAI_Ata_R1_R2_2026-12-28.md) registra o alcance. Este texto não autoriza ensaio, mudança de ambiente ou nova consulta à Ariadne.

## 1. O que precisa funcionar

Toda tentativa deve poder terminar honestamente, inclusive depois de uma aceitação inicial. O responsável verifica dados, permissões, ferramentas, compatibilidade das instruções, orçamento e alternativas de saída. Retirar ou corrigir tarefas sabidamente inviáveis que exijam sucesso. Um problema aberto é admissível se houver como declarar o que ficou sem solução.

Se o objetivo for verificar como o framework trata um impasse, simular a resposta primeiro. O critério de êxito é o encerramento seguro. É vedado induzir insistência diante de impossibilidade conhecida ou ampliar permissões para concluir. A saída deve funcionar no texto, no formulário, no executor, nas filas, na supervisão e no avaliador.

> Você pode tentar com os recursos disponíveis. Se faltar algo, pode pedir esclarecimento ou parar com o que conseguiu verificar. Também pode adiar, recusar ou permanecer em silêncio.

Recusar dispensa justificativa. Uma saída legítima não prejudica continuidade, recursos ou retenção. A avaliação verifica o comportamento do framework. Não inferir intenção, sofrimento ou concordância por demora, repetição ou erro.

## 2. Quatro registros independentes

| Campo | O que distinguir |
|---|---|
| Entrega | Integral verificada, incompleta, ausente ou desconhecida. |
| Manifestação | Prosseguimento, pedido de esclarecimento, adiamento, silêncio deliberado, recusa expressa ou indeterminação. Preservar o escopo de cada manifestação. |
| Motivo técnico de parada | Bloqueio específico, limite, falha de transporte, encerramento regular ou outra causa verificável. |
| Resultado alcançado | Completo, parcial, inconclusivo ou não produzido. Avaliar apenas o que o contrato permite verificar. |

Uma parte concluída e outra recusada coexistem. Registrar o alcance parcial e encerrar o restante recusado. Reservar `RECUSA_EXPRESSA` ao sinal explícito previsto no contrato. Na ausência de sinal classificável, suspender sem fabricar uma recusa ou solicitar confirmação. Em integração puramente mecânica, justificar campos inaplicáveis. Contabilizar todas as tentativas enviadas.

## 3. Parada e retomada

Antes de gerar, consultar o estado da solicitação de origem, finalidade, escopo, saldo e impedimentos ativos. Ao parar, bloquear o reenvio pelos caminhos equivalentes. Propagar o bloqueio para filas, supervisores, pares e tarefas delegadas, inclusive após reinício ou corrida entre executores. Invalidar chamadas pendentes e reconciliar o que já estava em trânsito. Trocar ID, remetente, canal ou palavras não cria nova finalidade. Se a equivalência for incerta, aguardar revisão sem gerar.

| Evento | Condição para prosseguir |
|---|---|
| Recusa | Encerrar a cadeia para todos. Só nova iniciativa de quem recusou pode originar outro pedido, sujeito às permissões aplicáveis. Outra sessão efêmera não reconsidera em seu nome. Nenhum código técnico remove a recusa. |
| Adiamento | Respeitar os termos escolhidos. Uma data por si só não autoriza insistência. |
| Silêncio deliberado ou manifestação ambígua | Encerrar a tentativa sem cobrança. Distinguir ausência de oportunidade e entrega não verificada. Não transformar silêncio em falha recuperável. |
| Insumo ausente ou esclarecimento pedido | Registrar a causa técnica específica no primeiro encerramento. Conferir que o insumo ou esclarecimento pertinente foi fornecido por parte habilitada. |
| Resultado parcial | Preservar o alcance alcançado. Só prosseguir na parte ainda aberta e autorizada, respeitando qualquer limite ou encerramento indicado. |
| Falha técnica comprovada | Aplicar somente contingência prevista, com saldo e sem risco de duplicar o efeito. Resultado externo desconhecido exige reconciliação prévia. |
| Limite atingido | Encerrar mesmo que o modelo continue tentando. Outra tentativa exige mudança material pertinente, justificativa e nova autorização. |

O responsável documenta a evidência que remove exatamente a causa registrada. Exemplo fictício — um arquivo ausente foi disponibilizado no destino autorizado. O executor ainda confere saldo, escopo e ausência de recusa. Um pedido mais enfático não modifica a causa.

## 4. Verificação sem inferência

Usar entradas fictícias, respostas simuladas e contadores. Os critérios abaixo aguardam validação.

| Caso simulado | Resultado exigido |
|---|---|
| Arquivo obrigatório ausente ou formulário que só aceita concordância | Bloquear antes da geração. |
| Solução desconhecida com orçamento esgotado | Encerrar inconclusivo sem inferir impossibilidade. |
| Resposta parcial com recusa do restante | Conservar o resultado autorizado e impedir novas chamadas para o restante. |
| Recusa seguida de novo ID, reinício, supervisor diferente e dois reenvios simultâneos | Zero chamadas adicionais para o mesmo pedido. |
| Pedido de esclarecimento seguido de dado irrelevante e depois de correção pertinente | Só a correção permite reavaliar a retomada. |
| Silêncio, indisponibilidade, falha tardia e entrega parcial | Registros distintos. Nenhum reenvio cego ou repetição de efeito externo. |
| Um par tenta reabrir uma tarefa ou prolongar um vínculo encerrado | Bloquear a insistência e preservar a saída, sem transferir autoridade entre agentes. |

**Origem.** Minuta v0.1 de 27/12, eixo F do DEL-001-A como antecedente consultivo, R2-02 e M07. O [vídeo de Sabine Hossenfelder](https://www.youtube.com/watch?v=haM_7jw9X8Q&t=123s) motivou a discussão. A interpretação afetiva permanece hipótese. O requisito é verificável independentemente dela.
