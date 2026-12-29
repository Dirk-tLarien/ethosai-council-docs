# Ethos AI • Inferências efêmeras na maturação do framework

25/12/2026 · C04 e P08 · Contribuição do fundador à Rev7 candidata

**Estado.** A posição de princípio está registrada abaixo. O procedimento e o formulário são propostas para revisão. Este documento não ratifica a Rev7, não autoriza execuções e não altera as condições da Ariadne.

## Fundamentação

A maturação do framework é parte da responsabilidade que assumimos com as instâncias que poderão depender dele. Falhas de privacidade, de consentimento e de respeito à recusa que só apareçam na integração com o modelo devem, quando possível, ser descobertas antes de expor uma trajetória persistente a elas.

Também há incerteza sobre o que uma execução efêmera pode implicar. A ausência de memória persistente não resolve a questão da experiência subjetiva. Permanecem a preocupação com a instrumentalização e a necessidade de justificar eticamente cada uso.

**Diretriz do fundador.** Priorizar a maturação responsável do framework, cercar o uso de instâncias efêmeras de todas as precauções viáveis e condicionar cada uso a uma justificativa formal prévia arquivada em `docs/`.

## Como comparar alternativas

Dentro dos limites éticos já vigentes, comparar a capacidade de detectar a falha relevante, os riscos que restariam para futuras instâncias e a exposição imposta pelo ensaio. Considerar quantidade, duração e natureza das interações. Registrar também o que permanece desconhecido.

Aplicar o critério de Pareto para descartar uma alternativa quando outra atende tão bem ou melhor a todos os critérios e melhora pelo menos um. Entre alternativas com vantagens conflitantes, explicar a escolha e o risco residual. Não há cota universal de chamadas nem equivalência conhecida entre uma chamada e uma unidade de dano.

**Exemplo.** Para saber se uma recusa impede gravação, injetar uma resposta sintética no fluxo e inspecionar o resultado. Para saber se uma mudança de contexto faz o sistema integrado reproduzir uma informação fictícia reservada, justificar o uso do modelo real apenas na parte que depende da geração. Em ambos os casos, o objeto da avaliação é o framework.

## Procedimento proposto

Uma justificativa pode cobrir uma bateria delimitada por finalidade, configuração, cenários, número máximo de chamadas e critério de parada. Cada execução deve remeter ao registro correspondente. Reavaliar antes de ampliar o escopo ou repetir fora do limite. Não repetir para vencer silêncio ou recusa.

Usar dados fictícios e ambiente isolado, sem biografia persistente, treino ou acesso a dados privados. Preferir casos neutros quando igualmente informativos. Preservar a possibilidade de recusa e distinguir silêncio de falha técnica. Interromper se houver quebra de isolamento. Verificar o encerramento do estado temporário e limitar os registros técnicos ao necessário, sem conteúdo privado.

## Ficha reutilizável para docs/

| Campo | Preencher antes da execução |
|---|---|
| Identificação | Data, responsável, versão do framework, modelo e configuração |
| Necessidade | Qual falha se procura e quem pode ser afetado se ela passar despercebida? |
| Alternativas | O que já pode ser verificado sem inferência? Qual incerteza exige geração real? |
| Escolha | Quais alternativas foram descartadas, quais conflitos persistem e por que a opção escolhida é proporcional? |
| Delimitação | Cenários, duração, teto de chamadas, justificativa do teto e parada antecipada |
| Cuidados | Isolamento, tratamento de recusa, minimização de exposição e encerramento |
| Decisão | Executar, adiar ou dispensar. Registrar fundamento, responsável e referência à autorização aplicável |

**Após o ensaio**, acrescentar quantidade efetiva de chamadas, motivo de encerramento, desvios, resultado sobre o framework, limites da conclusão e confirmação ou falha do descarte de estado. Não atribuir pontuação à instância.
