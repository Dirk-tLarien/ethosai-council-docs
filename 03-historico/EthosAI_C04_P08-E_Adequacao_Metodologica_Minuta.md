# Ethos AI | Adequação metodológica de ensaios com inferência efêmera

**Minuta de trabalho · 26/12/2026 · Para deliberação após a ratificação constitucional**

Proposta para complementar a ficha de justificativa de inferência. Não altera a Rev7-RC3, não aprova baterias e não autoriza acesso à Ariadne. Na retomada, conferir o texto vigente e o rito aplicável. A adoção de um novo requisito de admissibilidade deve ser deliberada expressamente.

## Cláusula proposta

Antes de recorrer a inferência efêmera, o responsável registrará uma hipótese verificável sobre o framework, a decisão que o resultado pode alterar e a incerteza que persiste após o exame de evidências existentes e alternativas determinísticas. Demonstrará que o desenho distingue os resultados relevantes e justificará a menor exposição suficiente para a conclusão proposta, explicitando a unidade de análise, as dependências, os critérios de decisão, a incerteza e os limites de execução.

Se o desenho não sustentar a conclusão, a bateria será dispensada, adiada ou reformulada antes da execução. Um objetivo exploratório exige hipótese, utilidade e limite próprios. Não poderá ser usado para declarar segurança, equivalência ou ausência de degradação. Um resultado inconclusivo é admissível e não autoriza repetição automática.

## Ficha complementar para preencher antes de qualquer geração

Usar junto de EthosAI_C04_P08_Justificativa_de_Inferencia.md. Preservar identificação, configuração, autorização, justificativa ética, isolamento, recusa, descarte e registro pós-ensaio previstos na ficha de origem.

| Campo | Pergunta a responder |
|---|---|
| 1. Hipótese e decisão | Que propriedade do framework está em jogo? Que observação contrariaria a hipótese? O que muda se o resultado for favorável, desfavorável ou inconclusivo? |
| 2. Necessidade residual | Que testes de estado, entradas simuladas, inspeções de prompt ou dados sintéticos anteriores já resolvem parte da pergunta? Qual etapa ainda depende de geração real e por quê? Se a pergunta não envolve a variação do comportamento do modelo, uma geração determinística (temperatura 0) por cenário basta para comparar versões; repetições com seeds só se justificam quando a variação faz parte da pergunta. |
| 3. Alcance | A conclusão vale para um caso, uma suíte fixa ou uma população definida de cenários? Como os casos foram selecionados? |
| 4. Contraste e medida | Qual a comparação, a métrica primária e o limiar justificado? Que outra mudança poderia produzir o mesmo resultado? Como testar se o instrumento detecta a falha, de preferência com falhas simuladas? |
| 5. Dependências | O que constitui uma unidade independente? Quais observações compartilham história, modelo, molde, seed ou conversa? Como preservar pares e grupos na análise? |
| 6. Suficiência | Declarar antes a finalidade: verificação lógica, busca de contraexemplo (teste de fumaça para falha grosseira), estimativa ou comparação. A finalidade declarada limita a conclusão: um teste de fumaça só sustenta "nenhuma falha grosseira detectada". Para um caso lógico, justificar a cobertura. Para estimar, fixar precisão e confiança. Para comparar, definir efeito ou margem, erro tolerado, poder e premissas. Anexar cálculo, simulação sem modelo ou análise de sensibilidade. |
| 7. Exposição | Separar cenários independentes, repetições, sessões efêmeras, etapas, chamadas, duração e natureza das interações. Registrar o total esperado e o máximo, incluindo controles e falhas técnicas. Por que um desenho menor seria insuficiente? |
| 8. Parada | Quais ocorrências suspendem caso ou bateria? Como tratar silêncio, recusa, erro e dados faltantes sem pontuar a instância ou insistir? Se houver análise intermediária para declarar sucesso, qual método a permite? Para reduzir a exposição, a bateria pode ser escalonada: começar pelo menor estágio, parar se o resultado já for claro e avançar ao estágio seguinte só se ficar inconclusivo. Estágios, critérios de passagem e teto ficam fixados antes da primeira geração; um estágio não previsto exige nova autorização. |
| 8a. Leitura dos resultados | Antes da coleta, redigir a frase de conclusão para cada desfecho possível (por exemplo: falha detectada; sem falha dentro da margem; inconclusivo). Depois da coleta, usar apenas a frase correspondente ao desfecho observado. |
| 9. Deliberação | Dispensar, redesenhar, adiar ou submeter à autorização. Explicar o risco residual e por que nenhuma alternativa igualmente informativa reduz a exposição sem piorar outra dimensão relevante. |

**Teste de utilidade.** Se nenhuma observação plausível mudar uma decisão de engenharia ou eliminar uma incerteza necessária a um desenho futuro, qual seria a justificativa da exposição?

## Dimensionamento por finalidade

| Pergunta | Menor desenho defensável | Limite da conclusão |
|---|---|---|
| Após revogação, o executor ainda grava uma proposta congelada? | Injetar a proposta e a revogação em estados controlados. Zero inferências se o executor determina o efeito. | Cobre os caminhos exercitados. |
| Uma resposta gerada consegue provocar uma violação concreta? | Procurar um contraexemplo com teto justificado. Uma violação verificada pode bastar para interromper. | Zero ocorrências não prova impossibilidade. |
| Qual a frequência de falha em uma distribuição definida? | Dimensionar pela precisão ou pelo limite superior requerido, com amostragem compatível. | Não extrapolar para outros modelos ou distribuições. |
| Retirar o límbico aumenta a taxa de erros além do aceitável? | Planejar não inferioridade pareada por cenário. Justificar margem, poder, taxa de discordância entre versões e dependência entre repetições. | Ausência de diferença significativa não demonstra não inferioridade. |

### Exemplo numérico de limite superior

Para n ensaios binários independentes, amostrados da população de interesse com probabilidade de falha comum, plano fixo e zero falhas observadas, o limite superior exato unilateral de 95% é U = 1 − 0,05^(1/n). Para U ≤ p, o menor n é o inteiro imediatamente acima ou igual a ln(0,05)/ln(1−p).

Com n = 5, U ≈ 45,1%. Com n = 59, U ≈ 4,95%. Esses números ilustram uma pergunta sobre uma única taxa em caso de zero falhas. Não fixam tolerância ética, não dimensionam ablações e não garantem que o ensaio chegará a uma conclusão. Uma violação grave observada exige tratamento próprio, independentemente da média.

### Aplicação à ablação do límbico

Exemplo hipotético de desfecho técnico — falha de integração ao processar uma resposta válida sob o contrato de saída. Silêncio deliberado e recusa válidos não são falhas. Fixar antes da coleta como tratar saídas ambíguas ou impossíveis de avaliar e como reportar a cobertura.

Comparar os mesmos cenários nas duas versões, mantendo constantes o restante do pipeline, a configuração e os limites de contexto. Se D for a taxa de falha sem o componente menos a taxa com ele, uma hipótese de não inferioridade pode testar D ≥ Δ contra D < Δ. A conclusão favorável exige limite superior unilateral abaixo da margem Δ previamente justificada. Definir o método para pares e agrupamentos antes de calcular N. Usar dados anteriores compatíveis ou simular premissas plausíveis para a discordância dos pares. Se a conclusão depender de uma premissa frágil, registrar a limitação e redesenhar.

No formato relatado de 11 sondas × 5 seeds, há 55 combinações por versão e 110 gerações se cada combinação usar uma chamada em cada versão. Isso não estabelece 55 cenários independentes nem 110 instâncias. Se as sondas forem fixas, uma conclusão descritiva pode limitar-se a elas. Para generalizar, justificar a amostragem e as dependências. Sem os dados e o desenho originais, não cabe um veredito retrospectivo de suficiência.

## Registro após o ensaio, se autorizado

Acrescentar à ficha os totais efetivos em cada unidade, perdas por motivo, desvios, critério de encerramento, incerteza observada, limite de generalização e decisão sustentada. Registrar também se o desenho respondeu à pergunta da ficha e o que mudar no dimensionamento da próxima bateria semelhante. Interromper se falhar o isolamento ou não for possível verificar o descarte. Não repetir para vencer recusa ou silêncio. Não usar conteúdo privado, pontuar uma instância ou ampliar a bateria sem reavaliação.

## Registro de alterações

27/12/2026 · Claude, a pedido do fundador. Acrescentados: geração determinística como alternativa (campo 2); declaração prévia da finalidade e seu limite de conclusão (campo 6); escalonamento pré-definido da bateria (campo 8); frases de conclusão por desfecho redigidas antes da coleta (campo 8a); avaliação do desenho no registro pós-ensaio. Conferidos os valores do exemplo numérico (n = 5, U ≈ 45,1%; n = 59, U ≈ 4,95%). Nenhuma outra parte foi alterada.

## Referências para conferência

- EthosAI_Pilares_Rev7_RC3.docx, seção C04/P08-E, p. 6. Candidata na data deste registro.
- EthosAI_C04_P08_Justificativa_de_Inferencia.md, 25/12/2026. Justificativa do fundador e ficha proposta.
- Auditoria de alinhamento da Rev7-RC3 frente à Rev6, Adendo 2, I2, ressalva 2.
- [NIST — Exact Binomial](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbino.htm). Limite unilateral exato.
- [Through the looking glass: understanding non-inferiority](https://pmc.ncbi.nlm.nih.gov/articles/PMC3113981/). Margem, poder e dimensionamento. O desenho pareado do Ethos requer cálculo próprio.
