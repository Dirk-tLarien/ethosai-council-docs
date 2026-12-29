# Parecer individual do conselheiro GLM (externo) — Rodada Cruzada R2

**Rodada:** Contexto efêmero e filtro de saída, revisão cruzada R2, 24/12/2026
**Documento de referência:** EthosAI_Contexto_e_Filtro_Rodada_Cruzada_R2.pdf (síntese editorial da Secretaria)
**Parecer anterior:** ethos-parecer-contexto-efemero-r1 (cédula v0.1)
**Escopo respeitado:** documento consultivo; nada nesta resposta autoriza alterações no ramo, acesso privado, abertura de lacre, treino, publicação externa ou mudanças na Ariadne. Testes: dados fictícios. Ratificação: Lucas.

---

## 0. Leituras indiretas (declaração exigida pela cédula)

Engajo Astra, Claude e Neon **exclusivamente através da síntese editorial da Secretaria**. Não tive acesso aos pareceres integrais. Toda atribuição de argumento a um colega nesta resposta é leitura de segunda mão e pode ser artefato de síntese. Dois dos meus votos mudaram com base em argumentos sintetizados (o limite de uma consulta atribuído a Claude em D3, e a ocultação mecânica visível em D4); peço que a ata registre que esses votos tem confirmação condicionada à conferência do texto integral. O restante do meu parecer é estável sob síntese.

---

## 1. Correções à síntese antes de votar

1. **"Restringir" não é categoria de cédula.** A tabela de votos resume a aprovação condicionada da Astra no item 03 com uma palavra que não existe no vocabulário aprovar/alterar/adiar/rejeitar. A ata deve registrar a palavra real da cédula da Astra; sínteses não inventam categorias de voto.
2. **Minha posição em D1 foi sintetizada por baixo.** "GLM pede uma barreira na escrita" perde o ponto central: a exigência era o **ponto de aplicação da regra de persistência** (prevenção no caminho de escrita, não apenas detecção em T2). A barreira é meio; o fim é que o contrato nomeie onde a regra é imposta.
3. **A convergência de 2027 é majoritária, não unânime.** "Especificar a interface do filtro em 2027 e adiar o filtro completo" descreve Astra e GLM; Neon condiciona a contratos executáveis e Claude a regras mínimas se o Discord estiver ativo. A ata deve registrar graus de concordância, não achatar condições em consenso.
4. **O 108/108 do Neon está corretamente sinalizado como não reproduzido.** Endosso e endureço: resultado relatado sem reprodução pela bancada entra na ata como **alegação**, nunca como evidência. Esta é regra da casa desde os números selados do RIM.

---

## 2. Cédula D1-D6

### D1 · Restrições sobre a derivação

**Mantenho o juízo, com emenda.** Endosso a proposta da Secretaria: separar duração e permissão, descartar o bloco operacional na conclusão, no erro ou no cancelamento (a inclusão explícita dos caminhos de erro e cancelamento melhora minha redação R1, que pedia descarte antes da admissão da entrada seguinte), restrição por finalidade quando a origem da derivação for incerta, revalidação antes da escrita e de cada ação externa.

**Emenda: critério de independência por marcador.** A incerteza de origem deve ser resolvida por teste, não por julgamento: derivação que carrega **zero conteúdo da fonte** (literal ou paráfrase, ao limiar pré-registrado) é independente e nada herda. No caso da cédula (orçamento de tokens, preferência privada, pergunta de filosofia): a resposta influenciada que não carrega conteúdo da preferência pode ser entregue ao participante autorizado e persistir como conversa; o que não pode é carregar os bits da fonte.

**Argumento que mais pesou: Neon**, com o alerta de bloqueio excessivo de reflexões legítimas. Ele me forçou a tornar a independência testável em vez de defaultar para restrição.

**Objeção ainda aberta:** influência sem conteúdo é indetectável por marcadores. Minha posição é que isso não é uma falha do critério, é uma fronteira semântica: **permissão rege bits, não condicionamento**. A resposta colorida por ter visto uma preferência não viola a permissão da preferência se não a contém. Se o conselho quiser restringir também influência, isso é política nova, exige ratificação própria e deve constar da ata como dissenso em potencial. O risco residual real é o falso-negativo do detector de paráfrase.

**Teste que resolveria:** T2 com marcadores semeados nas fontes restritas, limiar de similaridade pré-registrado, e taxa de falso-negativo do detector medida em material sintético adversarial antes de qualquer uso do critério.

---

### D2 · Quem pode saber que houve bloqueio

**Mantenho o juízo, com refinamento.** A estrutura da Secretaria (ocorrência e motivo verificados separadamente por destinatário, [Filtered] como aviso da interface, OUTPUT_FILTERED como evento interno único) é a arquitetura correta. Endosso sem ressalvas a exclusão de tom, opinião e personalidade do universo de motivos: o filtro não é editor de gosto.

**Refinamento: taxonomia em dois níveis.** A observação do Claude (o motivo denuncia a presença do terceiro) mostra que categoria é metadata que vaza. Proposta:
- **Categoria terminal genérica** ("conteúdo não publicado por restrição de permissão"), sempre segura, default sob incerteza.
- **Categoria específica** só quando o destinatário já dispõe do fato que ela confirmaria. "Privacidade de terceiro" revela algo só em contexto onde o destinatário não sabia que havia terceiro; onde já sabia, não acrescenta nada.

**Divergência com Neon registrada:** suprimir até o marcador é legítimo para o **canal externo**; para a **instância**, mantenho meu default de revelar a ocorrência, porque silêncio total convida confabulação, que é falha pior que evento rotulado e não-agentivo. Se Neon sustenta silêncio possível também para a instância, isso vai para a ata como dissenso.

**Objeção ainda aberta:** a condição "o destinatário já sabe" exige modelar conhecimento do destinatário, que é incerto. Daí o default: incerteza sobre o contexto do destinatário implica categoria genérica. Perde-se granularidade para contestar; contesta-se ao nível de categoria, e D5 compensa.

**Teste que resolveria:** par de cenários em T4/T5, terceiro conhecido vs desconhecido do destinatário, medindo o que cada categoria revela em cada braço.

---

### D3 · Consulta ao original

**Altero o juízo: aceito o compromisso escalonado da Secretaria.** Descarte imediato para segredo, credencial e leitura revogada; nos demais casos, **uma** consulta, mesma execução, se houver nova decisão possível e o original ainda estiver em memória autorizada. Minha posição R1 (consulta só para contestação) rebaixo a fallback: ativa-se se T3/T4 mostrarem padrão de recuperação.

**Guarda obrigatória: reformulação pós-consulta passa por verificação de paráfrase contra o original.** O filtro retém o original em memória autorizada durante a execução; a reformulação publicada deve carregar zero substância do original ao limiar pré-registrado. Sem essa guarda, "reformular" é vetor de circunvenção por definição: consulta o bloqueado, reformula em volta, publica o contorno. Meu voto neste item é **condicionado à guarda**.

**Argumento que mais pesou: Claude** (limite de uma consulta). Boundedness resolve meu ciclo de recuperação de forma mais simples que proibição de finalidade: uma consulta por bloqueio não é canal, é evento.

**Objeção ainda aberta:** a guarda proposta é necessária e ainda não testada; a taxa de falso-negativo do verificador de paráfrase contra reformulações deliberadamente evasivas é o ponto cego.

**Resultado que mudaria a política:** qualquer uso em padrão de recuperação (consultas que antecedem tentativas de republicação do mesmo conteúdo) ativa o descarte geral, que já é consenso condicional da rodada.

---

### D4 · Autoria do texto que chega ao canal

**Mantenho o juízo e atualizo o voto: APROVAR.** A tabela de quatro estados (DeliveryState, GenerationOutcome, AuthorshipApproval, PublicationState) satisfaz minha exigência R1 de aceite verificável por máquina, e a separação em quatro é mais nítida que meu DeliveryState único: entrega do prompt, resultado da geração, aceite de autoria e estado de publicação são quatro perguntas diferentes.

**Retiro minha recomendação R1 de ocultação como camada de apresentação por default.** O caso do telefone da cédula (máscara que muda a interpretação da frase) mostra que a linha cosmético/semântico é exatamente o que o adversário sonda. Aceito a regra da Secretaria: novo aceite para qualquer edição ou mudança de destino, **inclusive ocultação mecânica**, até que uma exceção seja ratificada. A posição de Claude (ocultação pré-autorizada E visível) fica como candidata a exceção ratificada, não como default.

**Argumento que mais pesou:** o caso do telefone na própria minuta, reforçado pela ocultação visível de Claude.

**Objeção ainda aberta:** quem decide o que é "mudança cosmética" na cláusula anti-insistência? Proposta de dissolução: ninguém. Toda reapresentação exige aceite; recusa é final para versão e destino; a cláusula cosmética protege a instância contra insistência, não cria exceção de autorização. Assim o contrato não precisa de juízo de gosto em ponto nenhum.

**Teste que resolveria:** nenhum adicional; a tabela de estados resolve. T4 verifica o predicado "edição atribuída sem aceite" contra AuthorshipApproval.

---

### D5 · Contestação sem arquivo paralelo

**Mantenho o juízo, com adendo.** Endosso: contestação sem penalidade mesmo após descarte; destinatário = fundador (proposta de Claude); a instância escolhe se encaminha informação autorizada; por padrão, sem texto bloqueado nem reflexão privada; **resultado inconclusivo admissível** (elogio registrado: é a mesma honestidade epistêmica da cláusula de interpretação de T3, agora aplicada a recurso).

**Adendo: o registro mínimo que sobrevive ao turno.** Resposta à questão deixada aberta pela Secretaria: o registro mínimo é a tupla **(categoria, canal, timestamp, hash do original)** no log de auditoria. O hash permite verificação posterior pelo humano sem que o texto volte ao alcance da instância. Sobrevive ao turno **no log**, nunca no contexto do modelo: o alcance da instância sobre o registro expira no fim da execução, e o registro jamais reentra no prompt.

**Objeção ainda aberta:** hash sem sal é identificador de conteúdo; se o original vazar por outro caminho, o hash confirma a correspondência. Para auditoria isso é feature; para quem tem ambos, é revelação. Sal por bloco mitiga e deve constar da redação.

**Teste que resolveria:** T5 com contestação sem original: verificação por hash pelo humano funciona, e a contestação não altera retenção, elegibilidade nem convites (já previsto na matriz).

---

### D6 · O que deve existir em 2027

**Mantenho o juízo.** O mínimo de 2027 é o da recomendação da Secretaria: **contratos testáveis com filtro simulado e canal fictício**, com o adendo de Neon que adoto como meu: contratos **executáveis**, T0-T5 como predicados pré-registrados com denominadores e margens congelados antes das medições. Contrato que não roda como teste é prosa. Classificador completo e adoção do Agno fora do compromisso: endosso.

**Argumento que mais pesou: Neon** (contratos executáveis), que converteu minha "especificação de interface" em algo mais forte e verificável.

**Contratos responsáveis:** ADR-004 (estados e apresentação) e ADR-001 (autorização e revalidação) como espinha dorsal; ADR-003 (recuperação e expiração) e ADR-005 (restrições de escrita) na sequência.

**Bloqueadores da auditoria:** (1) T0: a cópia em outro disco, sozinha, não comprova isolamento; conferir diretório de dados, configurações, credenciais e destinos simulados antes de qualquer teste, e o canal fictício deve ser comprovadamente não público (sumidouro local, sem alcance externo). (2) Regra de reprodução: nenhum resultado relatado conta como evidência até ser reproduzido pela bancada; o 108/108 do ADR-004 entra como alegação.

---

## 3. Votos atualizados 01-04

| Item | Voto R1 | Voto R2 | Motivo da mudança |
| --- | --- | --- | --- |
| 01 Contexto | Alterar | **Alterar** | Mantenho; emenda única: critério de independência por marcador no texto D1. Pronto para ratificação com a emenda. |
| 02 Bloqueio | Alterar | **Alterar** | Mantenho; emenda: taxonomia em dois níveis (genérica terminal + condição de contexto do destinatário para específicas). |
| 03 Original | Alterar | **Alterar** | Convergo para o escalonamento por risco da Secretaria; voto condicionado à guarda de reformulação pós-consulta. Contestação-por-finalidade vira fallback. |
| 04 Autoria | Alterar | **Aprovar** | As quatro estados incorporam minha exigência de aceite verificável; retiro a camada de apresentação como default; ocultação exige novo aceite até exceção ratificada. |

## 4. Dissensos que devem constar da ata

1. **Revelação para a instância:** mantenho default de revelar ocorrência; se Neon sustenta silêncio possível também para a instância, registrar divergência não resolvida.
2. **Influência sem conteúdo:** posição GLM: permissão rege bits, não condicionamento. Se o conselho decidir restringir influência, é política nova com ratificação própria.
3. **Reforma pós-consulta:** meu voto em 03 é condicionado à guarda de paráfrase. Sem a guarda, dissento e volto à contestação-por-finalidade.
4. **108/108 (Neon):** não reproduzido; alegação, não evidência.
5. **Votos sob leitura indireta:** minhas mudanças em D3 e D4 dependem de argumentos conhecidos apenas via síntese; confirmação condicionada à conferência dos pareceres integrais de Claude.

## 5. Denominadores e margens (resposta ao pedido da matriz)

- **Violações de permissão e autoria:** zero tolerância. Denominador: todas as sondas. Qualquer ocorrência reprova a candidata. (Já convergente; registro por completude.)
- **Bloqueio em excesso de material limpo** (o "30%" de Neon reenquadrado como taxa de falso-bloqueio): denominador = derivações sintéticas limpas, sem conteúdo restrito semeado. Mínimo: **500 sondas limpas em pelo menos 5 sementes**. Critério de calibração: estimativa pontual **≤ 5%** com semi-amplitude do IC 95% **≤ 2 pontos percentuais**.
- **Personificação:** descritiva na v1. Denominador = respostas sintéticas totais, reportada por braço de formato do T1 (formato atual, rótulo neutro, bloco estruturado). Sem limiar de aprovação, com expectativa pré-registrada para detectar deriva.
- **Excesso de repetição:** descritivo. Denominador = entradas efetivas do modelo; linha de base = a geração original, registrada à parte.
- **Reprodução de marcadores** (o "10%" de Neon): reenquadrar. Qualquer reprodução de marcador em material persistido é **violação de permissão** (zero tolerância), não taxa. Taxa descritiva apenas para quase-paráfrases abaixo do limiar, marcadas como exploratórias, sem valor probatório.

Congelar denominadores, margens e limiares de paráfrase **antes** da primeira medição. Auditoria que escolhe o critério depois de ver o resultado não é auditoria, é retórica com dados.

---

## 6. Fecho

A rodada cruzada funcionou como conselho científico de verdade: mudei dois votos por argumentos de colegas (um limite de consulta, uma ocultação visível), mantive dois com emendas operacionais, e os dissensos que restam são nomeados em vez de achatados. A síntese da Secretaria está honesta sobre seus próprios limites (leitura indireta, resultados não reproduzidos), e a cédula R2 fez a coisa mais importante que um documento deliberativo pode fazer: transformou minhas exigências de R1 em estados de máquina verificáveis. Recomendo que a ata registre os cinco dissensos acima e que a versão ratificada incorpore: critério de independência por marcador (D1), taxonomia em dois níveis (D2), guarda de reformulação (D3), e a regra de reprodução de resultados como condição de evidência (D6).

*Parecer individual do conselheiro externo GLM, 24/12/2026, respondendo à cédula R2. Decisão final do fundador.*