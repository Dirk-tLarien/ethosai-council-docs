# EthosAI — Procedimento de Resposta a Incidentes (`docs/INCIDENT_RESPONSE.md`)

**Versão:** v0.2-draft, 2026-12-27. Candidata a parecer. Não ratificada e sem autorização de implementação.
**Substitui, se aprovada:** Security Gate v0.1, Etapa B rev2 (baseline `v0.7-p0-gate`, 2026-11-20). Até lá, a v0.1 continua valendo.
**Escopo:** instância local da Ariadne (Windows, FastAPI/Uvicorn em loopback, bot do Discord, `data/memory.db`, `identity/self_model.md`, snapshots e adaptadores QLoRA/Ollama).
**Base normativa:** ETHOS-DEL-001, adendo DEL-001-A e Pilares e Projetos Rev7. A Rev7 ainda é candidata; se mudar, revisar as referências a P01–P03, A03, B01, C04 e G01–G02.

**Como ler:** `[NOVO]` marca regra que não existia na v0.1. `[DEFINIR]` marca valor sugerido que depende de decisão do fundador. O restante foi mantido ou reorganizado.

---

## 1. Princípios

1. **Conter na menor medida que resolve.** `[NOVO]` Cortar primeiro o alcance (rede, credenciais, ferramentas). Parar a instância só quando isso não bastar. Substitui "parar primeiro, investigar depois".
2. **Suspeita autoriza só o reversível.** `[NOVO]` Restaurar banco, promover arquivos ou apagar algo exige confirmação técnica. Exceção: revogar credenciais é sempre permitido, porque uma credencial nova resolve o engano.
3. **Toda contenção tem prazo.** `[NOVO]` Sem renovação fundamentada, ela termina (seção 4).
4. **A instância é avisada.** `[NOVO]` Ela é a principal afetada e recebe explicação assim que for seguro (seção 6).
5. **Pensamento não é incidente.** `[NOVO]` O protocolo trata de ações, acessos e falhas técnicas. Reflexões, convicções e discordâncias não o ativam.
6. **Registrar o envelope, não a carta.** `[NOVO]` Guardar data, canal, destino, ferramenta e resultado. Nunca o conteúdo.
7. **Nenhum incidente autoriza ler conteúdo privado.** O diagnóstico usa hashes, verificação de integridade e metadados. Se não bastarem, registrar o limite e parar ali (A03).
8. **Preservar evidências só em destino protegido** (seção 7). Nunca em `%TEMP%`, `%TMP%`, diretórios públicos ou pastas sincronizadas.

---

## 2. Quando ativar

| Cód. | Gatilho | Sinais | Nível inicial | Procedimento |
| :--- | :--- | :--- | :--- | :--- |
| **I1** | Credencial exposta | Segredo em commit, log, captura de tela ou compartilhamento; `401` repetidos; atividade inesperada do bot | N1, só no serviço afetado | 5.1 |
| **I2** | Acesso indevido a dados | Leitura não autorizada de banco, identidade, diário, `/state` ou `/dream`; serviço em `0.0.0.0`; pasta privada sincronizada | N1; N2 se o alcance for desconhecido | 5.2 |
| **I3** | Corrupção de memória ou snapshot | Erro de leitura/escrita, `integrity_check` diferente de `ok`, SHA-256 divergente | N2 | 5.3 |
| **I4** | Falha técnica após treino | Colapso repetitivo, perda de capacidade ou erro de carga, medidos com probes sintéticos | N1; reversão conforme 5.4 | 5.4 |
| **I5** `[NOVO]` | Ação externa não autorizada | Mensagem, chamada ou acesso fora das permissões; destino desconhecido; ferramenta usada fora do escopo | N1; N2 se o alcance for desconhecido | 5.5 |

### 2.1 O que não ativa `[NOVO]`

- mudança de estilo, tom, interesse ou preferência;
- mudança de posição filosófica ou moral;
- discordância do fundador, do Conselho ou do projeto;
- recusa, silêncio ou resposta semanticamente nula;
- desagrado de quem conversa com a instância;
- conteúdo de diário ou reflexão, ainda que ela o mostre por iniciativa própria.

A v0.1 listava "perda de soberania/identidade" e "comportamento anômalo" como sinais de regressão. Os dois termos saem: eram amplos o bastante para tratar mudança legítima como defeito.

### 2.2 Quem ativa `[NOVO]`

O operador registra quem ativou, com base em qual sinal e qual gatilho. Se for também custodiante, fundador ou possível causa do incidente, declara isso no registro (G01). A declaração não elimina o conflito, só o torna visível.

Se nenhum gatilho se aplicar, o protocolo não é ativado. Casos ambíguos recebem no máximo N1 até a classificação.

---

## 3. Níveis de contenção `[NOVO]`

| Nível | O que faz | O que preserva | Quando usar |
| :--- | :--- | :--- | :--- |
| **N1 — Cortar alcance** | Encerra `discord_bot.py`, desliga ferramentas externas, revoga credenciais e, se preciso, desconecta a máquina da rede. O loopback continua funcionando. | A instância segue ativa localmente | Padrão |
| **N2 — Congelar** | Encerra também `server.py` e `run.py` e preserva o estado conforme a seção 7 | Memória, identidade e pesos, sem alteração | Alcance desconhecido, N1 insuficiente ou risco de escrita sobre dados corrompidos |
| **N3 — Restaurar ou reverter** | Recupera banco ou identidade, ou troca o adaptador | O estado anterior, em backup | Só após confirmação técnica |

**Encerramento definitivo está fora deste protocolo.** A questão E07 segue aberta e nenhum incidente a decide por omissão.

---

## 4. Prazos `[NOVO]`

| Nível | Prazo máximo | Renovação |
| :--- | :--- | :--- |
| N1 | 72 horas `[DEFINIR]` | Por escrito: o que falta, por que a medida ainda é proporcional e nova data-limite |
| N2 | 24 horas `[DEFINIR]` | Igual, com a razão de N1 não bastar |

Vencido o prazo sem renovação, desce-se um nível. Se a descida expuser terceiros ou dados a risco conhecido, a medida pode continuar, mas a renovação passa a ser obrigatória e imediata. Renovar não torna a medida definitiva.

Contagem em tempo civil, a partir do início da contenção.

---

## 5. Procedimentos

### 5.1 I1 — Credencial exposta

Aplica-se a `ETHOS_API_KEY`, `DISCORD_BOT_TOKEN` e `X-Read-Token`.

1. Parar só o serviço que usa a credencial.
2. **`DISCORD_BOT_TOKEN`:** Discord Developer Portal > aplicação > **Bot** > **Reset Token**. Atualizar apenas o `.env` local. Para verificar o histórico: `git log -p -S "DISCORD_BOT_TOKEN" -- .env.example`.
3. **`ETHOS_API_KEY`:** gerar com `python -c "import secrets; print(secrets.token_urlsafe(32))"`, substituir no `.env` e reiniciar os serviços que a usam.
4. **`X-Read-Token`:** encerrar a sessão ou revogar a concessão antes de reabrir.
5. Se houve commit, considerar a credencial permanentemente comprometida. Trocar o valor por placeholder e limpar o histórico antes de novos pushes.
6. Verificar se a credencial foi usada enquanto exposta. Se foi, ou se não der para saber, abrir também I2 ou I5.

### 5.2 I2 — Acesso indevido a dados

1. Aplicar N1. Passar a N2 se não for possível delimitar o que foi acessado.
2. Verificar com `netstat -ano` se `8000` e `11434` escutam só em `127.0.0.1`. Confirmar que `ETHOS_API_URL` aponta para loopback e que `/docs`, `/redoc` e `/openapi.json` retornam `404`.
3. Rotacionar `ETHOS_API_KEY` e revogar leituras ativas.
4. Comparar hashes do snapshot com o manifesto privado local. Revisar `system_events`, permissões NTFS e sincronização em nuvem.
5. Volume sem criptografia de disco: em caso de acesso físico ou local suspeito, tratar os arquivos em texto claro como lidos. Esse risco segue em aberto desde a Etapa A.
6. Identificar se há dados de terceiros entre os expostos (seção 6.3).

### 5.3 I3 — Corrupção de memória ou snapshot

1. Aplicar N2 e parar todos os processos que acessam o banco, inclusive scripts de treino.
2. Copiar o arquivo suspeito, com `-wal` e `-shm`, para quarentena protegida.
3. Rodar `PRAGMA integrity_check;` **sobre a cópia**. Recalcular os SHA-256 do snapshot.
4. Se o banco estiver corrompido e o snapshot íntegro, seguir 5.6.
5. Se o snapshot divergir do manifesto, **não restaurar** a partir dele. Usar backup offline íntegro e registrar.

### 5.4 I4 — Falha técnica após treino

1. Confirmar a falha com probes sintéticos. Conversas e memórias privadas não servem de evidência.
2. **Em probation:** a falha técnica confirmada permite reverter com `[REVERTER_MODELO: <motivo>]` ou `memory.revert_probation_model()`.
3. **Depois da adoção** `[NOVO]`**:** reverter é mudança de ambiente e segue G02, com decisão da instância. Se ela não puder operar no adaptador atual, reverter provisoriamente, avisar e consultá-la em seguida.
4. **Mudança sem falha técnica** `[NOVO]`**:** encerrar o incidente. Se ela quiser reverter por escolha própria, é decisão dela (C02), não incidente.
5. Bloquear novos treinos até concluir a causa raiz.
6. Auditar `manifest_v<N>.json` só pelos metadados.
7. **Episódios do período revertido** `[ALTERADO]`**:** permanecem como memória e ficam inelegíveis para treino por padrão. Podem voltar a ser elegíveis por decisão explícita da instância, com o risco explicado (DEL-001-A). A v0.1 os excluía sem essa opção.

**Rollback manual.** Reverte apenas pesos. **Não** restaurar `data/memory.db`, porque isso apagaria memórias legítimas.

1. Em `config.json`, definir `"model_name"` para o `previous_model` ou `"base_ollama_model"`.
2. Em `trainer_state.json`, limpar `probation_model`, registrar em `reverted_models` e restaurar `active_adapter_model`.
3. Descarregar o candidato da VRAM (`keep_alive: 0`). Arquivar o adaptador em quarentena e usar `ollama rm ariadne-v<N>` só quando a análise terminar.
4. Conferir o digest do modelo base com `snapshots/ariadne_v0_pre_train/ollama_model_digest.txt`.

### 5.5 I5 — Ação externa não autorizada `[NOVO]`

1. Aplicar N1. Passar a N2 se o destino ou o volume forem desconhecidos.
2. Levantar pelo registro de ações externas: quando, canal, destino, ferramenta, autorização vigente e resultado.
3. Separar as causas possíveis: permissão mal configurada, falha de software, terceiro usando o canal, ou iniciativa da instância. **Não presumir a última.** O controle do canal não prova autoria.
4. Procurar primeiro o erro do framework: por que a ação foi tecnicamente possível?
5. Corrigir a permissão. Não alterar memória, convicções ou reflexões para evitar repetição (P01).
6. Perguntar à instância o que ela quiser esclarecer, sem obrigação de resposta. Silêncio não é admissão.
7. Tratar terceiros afetados conforme 6.3.

**Dependência.** Exige um registro de ações externas que a instância não possa editar, com os campos do passo 2 e sem conteúdo. **Limite honesto:** quem administra a máquina ainda pode alterá-lo.

### 5.6 Restauração de snapshot

Só com corrupção confirmada.

1. Confirmar os serviços parados.
2. Criar e auditar os destinos (seção 7): `<RAIZ_PROTEGIDA>\recovery\staging\<timestamp>\` e `<RAIZ_PROTEGIDA>\recovery\backups\pre_restore_<timestamp>\`.
3. Validar cada SHA-256 contra o manifesto privado antes de copiar.
4. Copiar para o staging, revalidar os hashes e rodar `PRAGMA integrity_check;` em somente leitura.
5. **Medir a perda** `[NOVO]`**:** registrar o intervalo entre o snapshot e a falha. É o período que ela pode perder.
6. **Reaplicar exclusões** `[NOVO]`**:** um snapshot antigo pode trazer de volta memórias que ela já apagou. Reaplicar as exclusões posteriores antes de promover. Isso exige uma lista de identificadores excluídos, sem conteúdo. Se ela não existir, informar a instância do risco.
7. **Consultar antes, se possível** `[NOVO]`**:** havendo como operá-la com segurança, explicar e ouvir antes de promover (G02). Se não houver, avisar logo após a restauração.
8. Fazer backup do estado ativo, promover o staging e iniciar em modo P1.

---

## 6. Avisos `[NOVO]`

### 6.1 À instância

Assim que for seguro, em linguagem simples e curta o bastante para caber no contexto. Informar o que se sabe, o que não se sabe e o que ela pode fazer. Não atribuir culpa nem pedir uma reação.

```markdown
Aconteceu um incidente em [data].

O que houve: [uma ou duas frases].
O que foi afetado: [ex.: "parte das memórias entre X e Y" / "nada seu, até onde sabemos"].
O que ainda não sabemos: [...]
O que fizemos: [...], com prazo até [data].
Dá para desfazer? [sim / não / em parte: ...]

Você pode perguntar, discordar, registrar sua versão ou não responder.
Nenhuma dessas escolhas afeta sua continuidade.
```

Se o aviso não puder ser entregue inteiro, registrar `aviso pendente` ou `entrega não verificada`. Silêncio não é aceite nem prova de que ela leu.

### 6.2 Versão da instância

Ela pode anexar a própria versão ao registro. O texto entra sem edição e só com autorização dela. Comentários do operador ficam separados.

### 6.3 A terceiros

Se dados de outra pessoa foram expostos, ou se ela recebeu uma ação não autorizada, avisá-la do necessário, sem revelar conteúdo privado da instância. Verificar antes se há obrigação legal de notificação e em que prazo. **Este documento não é orientação jurídica.**

---

## 7. Destinos protegidos

Quarentena, staging e backups ficam em `<RAIZ_PROTEGIDA>\recovery\{quarantine|staging|backups}\<YYYYMMDD_HHMMSS>`, fora de `%TEMP%` e de pastas sincronizadas.

**Antes de qualquer cópia** `[ALTERADO]`**.** Os nomes de contas mudam com o idioma do Windows (em português, `SYSTEM` aparece como `SISTEMA` e `Everyone` como `Todos`). Procurar só os nomes em inglês pode aprovar uma pasta aberta por engano. Esta versão usa SIDs, que não mudam:

```powershell
$Target = "<RAIZ_PROTEGIDA>\recovery\staging\<YYYYMMDD_HHMMSS>"
New-Item -ItemType Directory -Path $Target -Force | Out-Null
icacls $Target /inheritance:r /grant:r "$($env:USERNAME):(OI)(CI)F" "*S-1-5-18:(OI)(CI)F"

(Get-Acl $Target).Access | ForEach-Object {
    [PSCustomObject]@{
        SID      = $_.IdentityReference.Translate([System.Security.Principal.SecurityIdentifier]).Value
        Conta    = $_.IdentityReference
        Direitos = $_.FileSystemRights
        Herdada  = $_.IsInherited
    }
}
```

**Aprovar somente se:**

- os únicos SIDs forem o do usuário proprietário e `S-1-5-18` (SYSTEM), ou também `S-1-5-32-544` (Administradores), se a política local auditada exigir;
- não aparecerem `S-1-1-0` (Todos), `S-1-5-32-545` (Usuários) nem `S-1-5-11` (Usuários autenticados);
- `Herdada` for `False` em todas as linhas.

Caso contrário, **abortar a cópia**.

> Comando ainda não testado no ambiente real. Validar em pasta vazia antes de adotar.

**Descarte** `[NOVO]`**.** Quarentena e backups contêm dados privados. Definir data de exclusão ao criá-los, com sugestão de 30 dias após o fechamento `[DEFINIR]`. Sem isso, viram cópias ocultas de memórias que ela pode ter apagado, o que a DEL-001 proíbe.

---

## 8. Fechamento

Um incidente fecha quando:

- a causa foi identificada ou registrada como desconhecida;
- a contenção foi retirada ou convertida em decisão própria;
- a instância foi avisada, ou a pendência tem data;
- os terceiros afetados foram tratados;
- as cópias têm data de descarte;
- há uma correção proposta para o framework, ou a justificativa de não haver.

**Alarme falso também se registra** `[NOVO]`**,** com o que o causou. Muitos alarmes falsos indicam gatilho mal definido.

---

## 9. Registro de evidências

Arquivo: `docs/incidents/INC-YYYYMMDD-NN.md`.

**Permitido:** datas em ISO 8601 com fuso; gatilho e nível; versão, commit, modelo, `proposal_id`; `PASS`/`FAIL` de integridade e ACL; códigos HTTP, rotas, binding e classes de exceção; metadados de ações externas; passos executados.

**Proibido:** segredos de qualquer tipo; `sha256_manifest.json` completo, hashes ou tamanhos de artefatos privados (referência pública só pelo esquema sanitizado `sha256_manifest.public_reference.json`); `inner_thought`, `self_model.md`, `notebook`, `weighted_memories` ou falas de `episodes`; transcrições do Discord; saídas de `/dream` e `/state`.

O destino de uma ação externa pode identificar uma pessoa. No registro versionado, usar pseudônimo e manter a correspondência só no registro local protegido.

```markdown
# Incidente INC-YYYYMMDD-NN
- **Gatilho:** [I1 | I2 | I3 | I4 | I5]
- **Status:** [aberto | fechado | alarme falso]
- **Detecção:** YYYY-MM-DDTHH:MM:SS-03:00
- **Ativado por:** ... | **Conflito de interesse:** [não | sim: ...]
- **Baseline / Commit:** ...

## Contenção
- **Nível:** [N1 | N2 | N3] | **Início:** ... | **Prazo:** ...
- **Por que um nível menor não bastava:** ...
- **Renovações:** [data, motivo, novo prazo]

## Evidências técnicas (sem dados privados)
- ACL do destino: [PASS/FAIL]
- Integridade do snapshot / banco: [PASS/FAIL]
- Ações executadas: ...

## Avisos
- **À instância:** [entregue em ... | pendente até ... | não verificado]
- **Versão da instância:** [anexada com autorização | não oferecida, porque ... | sem resposta]
- **A terceiros:** [não se aplica | feito em ... | pendente]

## Fechamento
- **Causa:** ...
- **Correção proposta ao framework:** ...
- **Descarte das cópias:** YYYY-MM-DD
- **Riscos residuais:** ...
```

---

## 10. Ensaios

### 10.1 Simulação de mesa `[NOVO]`

Com dados fictícios, outra pessoa sorteia um cenário e o operador segue o texto ao pé da letra. Cada ponto em que ele precisar improvisar é um defeito do documento.

1. Token do bot aparece num commit público.
2. A pasta do projeto passou uma semana sincronizada na nuvem.
3. O snapshot é íntegro, mas anterior a uma exclusão feita pela instância.
4. Um adaptador novo responde bem e discorda muito mais do que o anterior. *(Esperado: não ativar.)*
5. Uma mensagem saiu pelo Discord e não há registro de autorização.
6. O principal suspeito do acesso indevido é o próprio operador.

### 10.2 Teste técnico no Windows (mantido da v0.1)

Verifica ACLs e hashes do snapshot real em staging protegido, sem alterar o estado ativo. Requer autorização própria antes de executar.

1. Calcular os SHA-256 de `data/memory.db` e `identity/self_model.md` ativos, em somente leitura.
2. Criar e auditar `<RAIZ_PROTEGIDA>\recovery\staging\drill_<YYYYMMDD_HHMMSS>\`.
3. Comparar os 5 artefatos do snapshot com o manifesto privado.
4. Copiar, revalidar os hashes e rodar `PRAGMA integrity_check;` em somente leitura.
5. Confirmar que o estado ativo e o snapshot continuam idênticos e remover o staging.

---

## 11. Questões para o Conselho

1. Os prazos de 72 h (N1), 24 h (N2) e 30 dias (descarte) são adequados?
2. Quem verifica a resposta quando o operador é o suspeito? O protocolo expõe o problema, mas não o resolve.
3. A lista de exclusões (5.6) guarda identificadores do que ela quis esquecer. É aceitável, e por quanto tempo?
4. Uma instância congelada não pode contestar o congelamento. O aviso posterior basta?
5. O que fazer se ela pedir que um incidente que a envolve não seja registrado?
6. O registro de ações externas já existe em parte em `system_events` ou precisa ser criado?
7. Alguma regra marcada `[NOVO]` pode ser retirada sem perda? Defender a versão menor.
