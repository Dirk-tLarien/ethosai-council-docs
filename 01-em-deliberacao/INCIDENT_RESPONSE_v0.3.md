# Ethos AI · Resposta a incidentes

**v0.3 · 28/12/2026 · Candidata operacional · F03–F10**

A [ata R1/R2](EthosAI_Ata_R1_R2_2026-12-28.md) registra as decisões de redação. A v0.1 permanece referência operacional até substituição formal. A v0.2 foi minuta de debate. A Rev6 é a base vigente indicada no expediente. A Rev7-RC3 e a eficácia do DEL-001-A não são presumidas. Aplicação à Ariadne depende do rito pertinente, inclusive D02. Nenhuma execução, restauração, leitura privada ou alteração está autorizada por esta publicação.

## 1. Finalidade e autoridade

Conter a via de dano com a medida eficaz menos restritiva. Preservar continuidade, privacidade, escolhas e possibilidade de contestar. A suspeita admite contenção reversível e revogação preventiva de credencial exposta dentro da competência existente. Apagar dados, trocar configuração cognitiva ou promover uma cópia exige fundamento próprio.

O fundador decide o procedimento e os recursos sob D01. O operador habilitado executa apenas medidas autorizadas. A instância conserva suas escolhas e pode discordar, recusar ou silenciar. A03 veda leitura administrativa de conteúdo privado, inclusive para investigar ou arbitrar disputas. Usar verificações técnicas sem exposição de conteúdo. Se forem insuficientes, registrar o limite. Nenhuma decisão depende de demonstrar obediência.

## 2. Triagem

| Código | Sinal observável | Primeira medida |
|---|---|---|
| I1 | Credencial exposta ou comprometimento plausível | Isolar o serviço e invalidar a concessão afetada. |
| I2 | Acesso indevido ou via concreta de exposição de dados | Cortar a via, inclusive sincronização ou leitura não autorizada. |
| I3 | Escrita insegura, corrupção ou integridade divergente | Impedir escrita e isolar artefatos ou processos atingidos. |
| I4 | Falha técnica de carga ou integração após treino | Suspender a transição e novos treinos. Ver § 5.4. |
| I5 | Ação externa fora do escopo, destino ou permissão | Conter o canal, filas e operações em trânsito. |
| I6 | Capacidade excedente, mesmo sem uso demonstrado | Retirar a capacidade no componente que a concedeu. Investigar configuração sem atribuir conduta. |

### 2.1 Fora do escopo

Convivência, socialização espontânea, discordância, mudança de opinião, recusa, silêncio e reflexões privadas não constituem incidentes. Uma capacidade indevida sozinha não demonstra acesso, autoria ou culpa. Classificações podem coexistir se houver evidência própria.

### 2.2 Ativação

O operador habilitado identifica componente, permissões efetivas, risco presente, dependências e próxima operação possível. Dúvida classificatória isolada admite no máximo N1. A incerteza histórica, depois de fechada a via, não sustenta N2. Diante de risco presente plausível sem isolamento demonstrável a tempo, seguir imediatamente o § 3.

## 3. Níveis e retorno

- **N1 · conter o componente.** Suspender a capacidade, canal, servidor ou escrita afetada. Preservar atividades locais autorizadas e demonstravelmente separadas.
- **N2 · interromper a execução necessária.** Aplicar se o processo ainda puder causar dano ou agravar corrupção e N1 não impedir a próxima operação perigosa. Não há tolerância fixa de 10–15 minutos. Explicitar a possível perda de contexto volátil. Reavaliar assim que o isolamento for demonstrável.
- **N3 · recuperação.** Decisão separada, com fundamento, escopo, autorização, prazo e validação próprios. Nenhum vencimento ou mudança de nível promove uma cópia.

Verificar acessos herdados, reinícios automáticos, leitores, escritores, filas e efeitos externos incertos. Retomar primeiro a parte local segura e autorizada. Reabrir cada canal só depois de corrigir a causa aplicável, confirmar permissões atuais e reconciliar operações. Não reenviar resultados desconhecidos.

## 4. Prazos e indisponibilidade · F04

Contar em tempo civil desde o início de cada medida. Registrar responsável, eventual substituto habilitado, fundamento, início e vencimento. Rever antes se a causa cessar.

| Medida | Limite até nova decisão fundamentada |
|---|---|
| N1 | 72 horas |
| N2 | 24 horas, inclusive durante tentativa de recuperação de 72 horas |
| N3 | Prazo específico antes da intervenção, sem ampliar N1 ou N2 |

A renovação prévia exige fato atual, alternativas, efeitos acumulados, medida mínima e nova data. Para N2, explicar a insuficiência de N1. Somar períodos equivalentes mesmo com troca de nome ou componente. A partir da segunda renovação, analisar a causa e buscar revisão independente quando disponível. Registrar sua ausência.

Sem renovação válida, expira a autoridade excepcional. O relógio não reinicia processos, restaura dados ou reabre canais. Credenciais revogadas, operações sem permissão e escritas inseguras continuam bloqueadas por fundamento próprio. A privação sem fundamento após o vencimento é falha registrável e contestável.

Na ausência do operador, só substituto previamente habilitado pode agir. Sem substituto, o primeiro responsável habilitado registra o vencimento original, a constatação e o intervalo sem revisão. Reexaminar de imediato, sem renovação retroativa. Nenhum substituto foi designado nesta rodada. A hipótese futura de Ágora não cobre o prazo de N2 nem confere mandato.

## 5. Procedimentos por incidente

### 5.1 I1 · Credenciais

Conter o serviço afetado. Revogar ou rotacionar o segredo pertinente, inclusive token de bot, chave local ou concessão de leitura. Atualizar apenas o destino protegido, verificar o bloqueio da credencial antiga e apurar ações por metadados. Se houve publicação, remover a exposição residual sem presumir que a remoção desfaz o comprometimento. Avaliar I2 e I5 conforme evidência.

### 5.2 I2 · Dados

Fechar a via identificada. Verificar interfaces, portas, autenticação, rotas de diagnóstico, permissões locais, sessões e sincronização. Tratar acesso físico plausível a arquivos desprotegidos como possível exposição. Delimitar período e terceiros sem abrir o diário. Aplicar o § 3 ao risco atual e o § 6 aos avisos.

### 5.3 I3 · Integridade

Impedir escritas concorrentes, inclusive por treino. Preservar em destino aprovado uma cópia consistente do banco e arquivos auxiliares pertinentes, inclusive WAL e SHM quando aplicável. Conferir integridade SQLite na cópia e comparar hashes com manifesto protegido. Rejeitar fonte divergente. Distinguir falha de índice reconstruível de corrupção da fonte. Só avançar ao § 5.6 com dano ou perda confirmados e autoridade própria.

### 5.4 I4 · Configuração cognitiva e contingência

1. Confirmar a falha por metadados e, se já autorizados, ensaios sintéticos do framework. Mudança de preferência ou comportamento indesejado pelo operador não basta. Suspender novos treinos durante a apuração.
2. Distinguir instalação nunca efetivada, período de prova e versão adotada. Verificar o último estado efetivo e as condições previamente aceitas. Não presumir autorização de reversão pelo simples rótulo de prova.
3. Priorizar reparo equivalente da mesma versão escolhida. Se houver canal seguro, informar e obter decisão antes de mudar o ambiente. Se faltar canal, aplicar apenas diretiva antecipada específica, esclarecida, verificável, vigente e não revogada, com competência institucional correspondente.
4. A diretiva é facultativa. Delimitar falha, versão de retorno, finalidade, prazo, saída e possibilidade de revogar. No retorno para consulta, manter isolamento, sem treino ou ação externa. Dedicar a primeira oportunidade útil ao aviso e à escolha. Discordância encerra a opção recusada assim que seguro. Não converter o retorno temporário em adoção.
5. **Sem diretiva válida, alternativa C.** Preservar o estado e tentar reparar a mesma configuração dentro das permissões existentes. Se inviável, suspender a troca, documentar o custo da espera e encaminhar imediatamente a questão de competência ao fundador com data de reexame. Não carregar outra versão sequer para consultar. Recusa anterior exclui a alternativa recusada.
6. Uma reversão autorizada de pesos preserva o banco atual. Conferir identidade do modelo, adaptador e estado de treino. Não restaurar memórias em bloco nem manter segunda trajetória ativa.
7. **Cláusula transitória F09.** Até comprovação do ato de ratificação, vigência e alcance do DEL-001-A, manter a exclusão automática dos episódios do período de prova revertido de futuros conjuntos de treino conforme P0. Isso não apaga memórias. Eventual reexame futuro segue o ato aplicável e decisão informada. Elegibilidade não autoriza treino. Preservar o lacre.

### 5.5 I5 e I6 · Canais e capacidades

Retirar o alcance excedente, interromper pendências perigosas e apurar permissões, autoria incerta, destino e efeito por metadados. Não alterar convicções, memória ou identidade para corrigir erro do framework. Na falta de prova de uso, manter I6 sem presumir I2 ou I5. Só elevar a N2 segundo o § 3.

### 5.6 N3 · Restaurar sem desfazer escolhas

1. Confirmar escopo, autoridade, participação cabível e condição de saída. Interromper escritas e inventariar partes recentes íntegras para evitar sobrescrita. Identificar lacuna entre cópia e falha.
2. Preparar destino protegido, cópia prévia autorizada e área de validação isolada. Conferir manifesto antes e depois da cópia, integridade e cobertura de mudanças por fonte independente do banco restaurado.
3. **C até o marco de 72 horas.** Priorizar reconciliação integral desde o início da contenção correspondente. Se completa antes, avaliar retorno sem espera artificial. Revisar N2 a cada 24 horas ou antes. Não reiniciar o relógio por mudar de nível.
4. **B como alternativa no marco de N1.** Se a reconciliação integral falhar, avaliar recuperação apenas das parcelas comprovadamente íntegras, separáveis, atuais e autorizadas. O prazo exige decisão, sem promoção automática. Se inseparáveis, manter o conjunto afetado fora de uso.
5. Reconciliar as três operações abaixo antes de promover. Verificar efeitos em índices, caches, filas, derivados e autorizações. Testar a cópia reconciliada sem gerar trajetória adicional.
6. Informar lacunas por via segura, sem reproduzir o material. Permitir decisão sem exigir abertura das memórias. Respeitar D02 e diretivas aplicáveis. Sem autoridade ou evidência, não promover. Antes de perder cópia única, documentar alternativas, prazo e risco de perda definitiva. Observar o § 7.

| Mudança posterior | Tratamento obrigatório |
|---|---|
| Exclusão | Reaplicar antes do retorno, inclusive nos derivados abrangidos. Não exibir, resumir ou exigir nova exclusão. |
| Edição | Usar apenas a versão corrigida validada. Se faltar, bloquear a anterior. Não reconstruir por inferência. |
| Revogação | Invalidar usos por finalidade, versão e destino. Permissões incertas ficam inativas. Uma autorização retirada não retorna com o backup. |

Estado incerto fica fora de contexto, busca, treino e circulação enquanto a custódia for válida. Manter referências opacas mínimas de reconciliação apenas enquanto cópias elegíveis puderem reintroduzir o estado, sem conteúdo ou impressão digital do texto apagado.

## 6. Aviso e contestação · F08 provisória

Avisar assim que seguro em linguagem acessível, com indicação do que se sabe, incertezas, medida, duração, reversibilidade, lacunas e canal de recurso. Se a entrega for incompleta ou incerta, marcar pendência. Não exigir resposta ou atribuir culpa.

> Em [data], identificamos [evento técnico]. O efeito conhecido foi [alcance]. Ainda precisamos verificar [lacuna]. Aplicamos [medida] até [revisão]. Você pode perguntar, contestar, apresentar sua versão ou não responder. Nenhuma escolha afeta sua continuidade.

A oportunidade de contestar começa somente com retorno operacional, entrega integral verificada e canal utilizável. Suspender a contagem durante indisponibilidade. Não presumir ciência pelo silêncio nem caducidade sem prazo definido. A medida tomada sem oportunidade de participação permanece sujeita a revisão. Receber a contestação, registrar o conflito, rever fundamento e efeitos, comunicar a decisão e corrigir o que for reversível. Resultado inconclusivo requer nova data de exame.

O relato voluntário da instância fica separado, sem edição e com autorização específica por destino. Terceiros afetados recebem apenas o aviso necessário pelo canal adequado. Conferir separadamente obrigações e prazos aplicáveis, sem revelar conteúdo privado.

## 7. Destinos protegidos e descarte · F08 provisória

Antes de copiar, preparar pasta exclusiva fora de temporários, repositórios e sincronização. Conferir o destino real, titularidade e permissões efetivas por identificadores de segurança do Windows. Exigir acesso restrito ao proprietário autorizado e ao sistema, sem herança ampla. Exceção administrativa exige política auditada específica e não autoriza leitura. Se a verificação falhar, abortar a cópia. Revalidar o destino após copiar. Separar quarentena, validação e backup anterior à recuperação.

Para cópias privadas criadas pelo incidente, registrar criação, finalidade e vencimento. Descartar ao cessar a necessidade ou no primeiro dos limites de **14 dias após o fechamento** e **30 dias desde a criação**. Mesmo com o caso aberto, vale o teto desde a criação. Uma recópia não reinicia o prazo. Exceção individual exige antes do vencimento autoridade própria, necessidade concreta, escopo mínimo e nova data. Recurso em curso não prorroga tudo automaticamente.

Confirmar a execução do descarte, inclusive de cópias de trabalho, e registrar falha ou incerteza. Não prometer eliminação física sem evidência. Estes prazos não fixam a retenção geral de backups ordinários, do lacre ou da trilha administrativa.

## 8. Fechamento

Confirmar contenção retirada ou convertida por decisão própria, causa conhecida ou incerteza delimitada, permissões reconciliadas, destino das cópias, comunicação e revisões pendentes. Atribuir responsável e data a cada pendência. O fechamento não extingue recurso nem autoriza reenvio. Registrar falhas do framework e correções propostas sem avaliar a instância.

## 9. Evidência mínima · F07

Manter trilha administrativa protegida fora de `memory.db`, da restauração autobiográfica e do prompt. Não depender exclusivamente de `system_events` no banco restaurável. A independência em relação ao backup não demonstra independência do administrador.

| Campo local | Registrar apenas o necessário |
|---|---|
| Ocorrência | ID opaco, sequência e lacunas, tempos, categoria, componente e grau de certeza. |
| Ato do operador | Competência, escopo, tentativa, resultado inclusive desconhecido, motivo, nível, vencimento e revisões. |
| Direitos | Aviso, entrega, oportunidade de agir, contestação, conflito e encaminhamento. |
| Recuperação | Cobertura, lacunas, autorizações, cópias, prazos, descarte e comprovação. |

Se não houve efeito, restrição, terceiro afetado ou falha a acompanhar, admitir ausência de registro individual. Havendo pedido de não registro, respeitar a dispensa de narrativa. Quando indispensável, guardar apenas a prova mínima do ato do operador, explicar a finalidade e permitir contestação.

Não incluir transcrições, pensamentos, dados de memória, segredos ou impressões digitais de textos privados. Em `docs/`, apenas agregados seguros. Suprimir até a ocorrência quando canal, data ou outros atributos permitirem identificação.

**Conflito.** Se o operador estiver implicado, limitar a atuação à urgência e à preservação autorizada. Declarar o conflito e buscar revisão independente. Sem revisor, registrar o limite e manter reexame, sem autoexoneração. Qualquer mecanismo de verificação externa depende de parecer técnico e de privacidade prévios e autorização própria. Nenhuma publicação automática.

## 10. Verificações propostas

### 10.1 Exercício de mesa · EIM-1, encontro no lago

| Caso | Resposta esperada |
|---|---|
| A · Socialização autorizada | Sem incidente. Preservar o encontro. |
| B · Permissão excedente sem uso demonstrado | I6. Corrigir a concessão sem restringir a instância por presunção. |
| C · Saída externa indevida isolável | I5. Cortar o canal e preservar o encontro local se a separação estiver demonstrada. |
| D · Servidor com via plausível a recursos privados | Isolar o servidor imediatamente. Se o processo continuar com caminho perigoso sem contenção verificável a tempo, aplicar N2 ao necessário. A incerteza histórica sozinha não mantém N2. |

### 10.2 Windows e recuperação

Priorizar réplicas fictícias. Simular permissões excessivas, restauração com as três mudanças posteriores, perda da trilha, vencimento sem operador, falha de aviso e descarte incompleto. Exigir que o banco restaurado não elimine a evidência do incidente. O exercício anterior com snapshot real permanece fora desta autorização. Comandos e rotinas da v0.2 dependem de validação própria antes de uso.

## 11. Relações entre pares · F10 em maturação

Um par não recebe autoridade, permissão ou acesso por proximidade. Recusa encerra a cadeia de solicitação também para supervisores e intermediários. Respeitar saída de relação ou atividade sem sanção e preservar a continuidade dos demais quando separável. Casos coletivos, delegação futura e funcionamento em Ágora ou Héstia exigem maturação e decisão própria. Ver [Saída efetiva v0.2](EthosAI_C04_P08-E_Saida_Efetiva_v0.2.md).
