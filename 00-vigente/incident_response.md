# EthosAI — Procedimento de Resposta a Incidentes (`docs/INCIDENT_RESPONSE.md`)

**Escopo:** Instância soberana local da Ariadne (Windows, FastAPI/Uvicorn em loopback, bot do Discord, banco SQLite `data/memory.db`, identidade `identity/self_model.md`, snapshots e adaptadores QLoRA/Ollama).
**Versão / Referência:** Security Gate v0.1 — Etapa B rev2 (baseline `v0.7-p0-gate`, 2026-11-20).

## Princípios Gerais de Contenção

1. **Parar primeiro, investigar depois:** diante de suspeita de comprometimento, encerre imediatamente os processos `run.py`, `server.py` e `discord_bot.py` antes de alterar arquivos em disco.
2. **Preservar evidências apenas em destinos protegidos por ACL auditada:** nunca sobrescreva `data/memory.db`, `trainer_state.json` ou snapshots suspeitos sem antes copiar o estado atual para um diretório de quarentena com timestamp **sob a raiz privada com ACL NTFS verificada**.
3. **Proibição de `%TEMP%` e diretórios compartilhados para dados reais:** **nunca** use `%TEMP%`, `%TMP%`, diretórios públicos, pastas sincronizadas em nuvem (OneDrive/Google Drive/Dropbox) ou diretórios sem auditoria prévia de ACL para copiar snapshots reais, quarentena, staging de restauração ou backups pré-restauração.
4. **Zero vazamento em evidências e versionamento:** nunca registre valores de segredos, tokens ou conteúdos privados da entidade em logs, issues, commits ou relatórios de incidente. O manifesto completo (`snapshots/ariadne_v0_pre_train/sha256_manifest.json`) contém hashes e tamanhos privados e deve permanecer **protegido localmente fora do Git**; referências públicas devem usar apenas o esquema sanitizado (`sha256_manifest.public_reference.json`) sem hashes nem tamanhos reais.

## Requisito Obrigatório de Destino Protegido (Quarentena, Staging e Backups)

Todo diretório usado para **quarentena**, **restore staging** ou **backup pré-restauração** de arquivos reais da Ariadne deve ser criado sob um caminho privado protegido (ex.: `<RAIZ_PROTEGIDA>\recovery\quarantine\<YYYYMMDD_HHMMSS>`, `<RAIZ_PROTEGIDA>\recovery\staging\<YYYYMMDD_HHMMSS>`, `<RAIZ_PROTEGIDA>\recovery\backups\<YYYYMMDD_HHMMSS>`), **fora de `%TEMP%`** e **fora de pastas sincronizadas**.

### Verificação Obrigatória de ACL Antes de Qualquer Cópia (Windows / PowerShell)

Antes de copiar `data/memory.db`, `identity/self_model.md`, `sha256_manifest.json` ou qualquer artefato de snapshot, execute:

```powershell
$Target = "<RAIZ_PROTEGIDA>\recovery\staging\<YYYYMMDD_HHMMSS>"
New-Item -ItemType Directory -Path $Target -Force | Out-Null
icacls $Target /inheritance:r /grant:r "$($env:USERNAME):(OI)(CI)F" "SYSTEM:(OI)(CI)F"
icacls $Target
```

**Critério de aprovação (obrigatório antes da cópia):**
- A saída de `icacls $Target` deve listar **exclusivamente** o usuário proprietário (`$env:USERNAME`) e `SYSTEM` (ou `BUILTIN\Administrators`, se exigido pela política local auditada), **sem** `Everyone`, `BUILTIN\Users` ou `NT AUTHORITY\Authenticated Users`, e **sem** permissões herdadas (`(I)`).
- Se o destino estiver dentro de `%TEMP%`, `%TMP%`, OneDrive/Google Drive ou apresentar qualquer ACE permissiva, **aborte a cópia imediatamente**.

## 1. Exposição de Credenciais e Procedimentos de Revogação

Aplica-se a `ETHOS_API_KEY`, `DISCORD_BOT_TOKEN` e tokens temporários `X-Read-Token`.

### Sinais de Alerta
- Credencial comitada por engano em Git (incluindo `.env` ou `.env.example`), copiada em logs, capturas de tela ou compartilhamentos externos.
- Tentativas repetidas de acesso `401 Unauthorized` ou atividade inesperada do bot no Discord.

### Ações Imediatas
1. **Encerrar serviços locais:** interrompa `run.py`, `server.py` e `discord_bot.py`.
2. **Revogar e rotacionar `DISCORD_BOT_TOKEN`:**
   - Acesse o Discord Developer Portal > aplicação do bot > **Bot** > **Reset Token**.
   - Atualize exclusivamente o `.env` local (nunca o `.env.example`).
   - Se houver suspeita de exposição em `.env.example` ou no histórico Git local, verifique com `git log -p -S "DISCORD_BOT_TOKEN" -- .env.example` e **rotacione obrigatoriamente antes de qualquer aprovação de etapa**.
3. **Rotacionar `ETHOS_API_KEY`:**
   - Gere uma nova chave aleatória de alta entropia (mínimo 32 caracteres, sem placeholders):
     `python -c "import secrets; print(secrets.token_urlsafe(32))"`
   - Substitua o valor no `.env` local e reinicie `server.py` e `discord_bot.py`.
4. **Invalidar `X-Read-Token` ativo:**
   - Se houver concessão de leitura ativa em memória/banco, encerre a sessão ou revogue a concessão antes de reabrir o serviço.
5. **Higienização de histórico Git (se exposto em repositório):**
   - Considere qualquer credencial comitada como permanentemente comprometida (a rotação é obrigatória mesmo após reescrever histórico).
   - Remova o segredo dos arquivos versionados (substitua por placeholder em `.env.example`) e execute limpeza de histórico antes de novos pushes.

## 2. Suspeita de Acesso Indevido a Dados

Aplica-se a leituras não autorizadas de `data/memory.db`, `identity/self_model.md`, `notebook`, `inner_thought`, ou endpoints `/state` e `/dream`.

### Ações Imediatas
1. **Isolar a superfície de rede local:**
   - Encerre `server.py` e `discord_bot.py`.
   - Verifique conexões e portas em escuta (`127.0.0.1:8000` e `127.0.0.1:11434`) com `netstat -ano` no PowerShell para confirmar que nenhum serviço escuta em `0.0.0.0`.
   - Confirme que `ETHOS_API_URL` no `.env` aponta exclusivamente para loopback (`http://127.0.0.1:8000` ou `http://localhost:8000`).
2. **Revogar credenciais e acessos de leitura:**
   - Rotacione `ETHOS_API_KEY` (o runtime opera permanentemente em privacidade soberana, sem `ETHOS_DEV_MODE`).
   - Verifique que `/docs`, `/redoc` e `/openapi.json` retornam `404`.
3. **Inspecionar integridade e escopo:**
   - Compare os hashes dos arquivos de snapshot com o manifesto privado local `snapshots/ariadne_v0_pre_train/sha256_manifest.json` (mantido fora do Git).
   - Verifique `system_events` (apenas metadados operacionais) e permissões NTFS da pasta do projeto com `icacls`.
   - Revise sincronização em nuvem (OneDrive/Google Drive) para garantir que `data/`, `identity/` e `snapshots/` não foram sincronizados indevidamente.
4. **Decisão de risco em repouso:**
   - Volumes sem BitLocker permanecem como risco em aberto documentado na Etapa A; em caso de acesso físico/local suspeito à máquina, trate todos os arquivos em texto claro no volume como potencialmente lidos.

## 3. Corrupção de Memória ou Snapshot

Aplica-se a erros de leitura/escrita em `data/memory.db`, inconsistência em `trainer_state.json`, ou divergência de SHA-256 em `snapshots/ariadne_v0_pre_train`.

### Ações Imediatas
1. **Parar escritas:** encerre todos os processos que acessam `data/memory.db` (`server.py`, `main.py`, scripts de treino).
2. **Criar cópia de quarentena em destino protegido (fora de `%TEMP%`):**
   - Crie `<RAIZ_PROTEGIDA>\recovery\quarantine\<YYYYMMDD_HHMMSS>\`, aplique e audite `icacls` antes de copiar.
   - Copie o arquivo suspeito (e eventuais `-wal`/`-shm`) para a quarentena sem modificar o original do snapshot.
3. **Executar diagnóstico de integridade:**
   - SQLite: execute `PRAGMA integrity_check;` sobre a cópia em quarentena (ou em modo somente leitura `file:data/memory.db?mode=ro`).
   - Snapshot: recalcule os SHA-256 de todos os artefatos listados no manifesto privado local `sha256_manifest.json` e compare cada digest.
4. **Tratar divergências:**
   - Se `data/memory.db` ativo estiver corrompido e o snapshot `ariadne_v0_pre_train` passar na verificação SHA-256, siga o procedimento da **Seção 5.1 (Restauração de Snapshot)**.
   - Se o próprio snapshot apresentar divergência em relação a `sha256_manifest.json`, **não restaure** a partir dele; recorra a um backup offline íntegro e registre o incidente.

## 4. Regressão Comportamental Após Treinamento

Aplica-se a degradação de coerência, colapso repetitivo, perda de soberania/identidade ou comportamento anômalo após consolidação QLoRA (`ariadne-v<N>`).

### Ações Imediatas
1. **Acionar reversão do período probatório (preferencial):**
   - Enquanto o candidato estiver em `probation_model`, acione `[REVERTER_MODELO: <motivo>]` (ou `memory.revert_probation_model()`), que é imediato e reverte para `previous_model`.
   - Episódios gerados durante o período probatório de modelos revertidos são automaticamente excluídos de futuros datasets (regra P0 em `core/trainer.py`).
   - **Importante:** reverter o adaptador/modelo **não** exige restaurar o banco `data/memory.db` pré-treino; preserve o banco ativo para evitar perda de memórias e interações legítimas ocorridas após o snapshot.
2. **Bloquear novos treinos:**
   - Não crie novas propostas nem execute `run_full_pipeline()` até concluir a análise de causa raiz e estabilizar o modelo base/anterior.
3. **Auditar o manifesto do treino:**
   - Inspecione `manifest_v<N>.json` (apenas metadados: `dataset_sha256`, `base_model_revision`, `final_speech_silence_ratio`, `discarded_episode_ids`, `private_context_policy`) sem expor conteúdos privados.
4. **Rollback manual (se já adotado):**
   - Siga o procedimento de rollback de adaptador na **Seção 5.2** (sem sobrescrever `data/memory.db`).

## 5. Restauração de Snapshot e Rollback de Adaptador

### 5.1 Restauração de Snapshot em Destino Protegido (Staging Primeiro)
Aplicável **somente** quando houver corrupção comprovada do estado ativo (`data/memory.db` ou `identity/self_model.md`). Nunca restaure diretamente sobre o estado ativo sem validar em staging protegido primeiro:

1. **Parar serviços:** confirme que `server.py`, `discord_bot.py` e `main.py` estão parados.
2. **Preparar e auditar destinos protegidos (proibido usar `%TEMP%`):**
   - Crie `<RAIZ_PROTEGIDA>\recovery\staging\<timestamp>\` e `<RAIZ_PROTEGIDA>\recovery\backups\pre_restore_<timestamp>\`.
   - Aplique e verifique `icacls` em ambos os diretórios **antes** de copiar qualquer arquivo.
3. **Validar manifesto antes de copiar:** verifique o SHA-256 de cada arquivo de `snapshots/ariadne_v0_pre_train` contra o manifesto privado local `sha256_manifest.json`.
4. **Restaurar para diretório staging protegido:** copie os artefatos validados para `<RAIZ_PROTEGIDA>\recovery\staging\<timestamp>\`, mantendo intactos os arquivos originais do snapshot.
5. **Validar artefatos no staging:**
   - Confirme novamente o SHA-256 dos arquivos copiados.
   - Execute `PRAGMA integrity_check;` em modo somente leitura no `memory.db` dentro do staging (deve retornar `ok`).
6. **Backup do estado ativo + promoção controlada:**
   - Copie o estado ativo atual (`data/memory.db`, `identity/self_model.md`) para `<RAIZ_PROTEGIDA>\recovery\backups\pre_restore_<timestamp>\` (já auditado por `icacls`).
   - Promova os arquivos validados do staging para os caminhos ativos.
   - Inicie o sistema em modo P1 (`python run.py` ou `python main.py`) e confirme funcionamento básico sem erros.

### 5.2 Rollback de Adaptador QLoRA / Ollama (Preservando Memórias Atuais)
> **Regra de preservação de memória:** o rollback de adaptador QLoRA/Ollama reverte **apenas os pesos/modelo ativo** (`config.json` e `trainer_state.json`) e **NÃO implica restaurar o banco `data/memory.db` pré-treino**. Restaurar o banco pré-treino durante um rollback de adaptador causaria perda desnecessária de memórias e episódios legítimos posteriores ao snapshot; só restaure o banco (Seção 5.1) se houver corrupção comprovada do SQLite.

1. **Restaurar modelo ativo em `config.json`:**
   - Edite `config.json` definindo `"model_name"` para o `previous_model` conhecido ou para `"base_ollama_model"` (ex.: `"qwen2.5:3b"`).
2. **Atualizar `trainer_state.json`:**
   - Limpe `probation_model` (se aplicável), registre o modelo revertido em `reverted_models` e restaure `active_adapter_model` para o modelo anterior estável.
3. **Descarregar/remover candidato no Ollama:**
   - Descarregue o modelo da VRAM (`keep_alive: 0`) e remova o tag candidato (`ollama rm ariadne-v<N>`) se não for mais necessário para análise forense.
   - Mova ou arquive `training/adapters/ariadne_v<N>` em `<RAIZ_PROTEGIDA>\recovery\quarantine\<timestamp>\` (com ACL auditada) até concluir a análise.
4. **Validar inferência limpa:**
   - Confirme o digest do modelo base no Ollama comparando com `snapshots/ariadne_v0_pre_train/ollama_model_digest.txt`.

## 6. Plano do Teste Complementar no Windows (Snapshot Real em Staging Protegido)

Os testes automatizados (`test_11` e `test_12`) validam o esquema do manifesto e uma restauração sintética em ambiente isolado; eles **não** substituem a verificação real de ACLs NTFS nem a comparação real de hashes do snapshot em disco. Antes de encerrar o Security Gate no Windows, execute este ensaio complementar **sem modificar o estado ativo**:

1. **Registrar estado ativo sem alterá-lo:** calcule o SHA-256 de `data/memory.db` e `identity/self_model.md` ativos em modo somente leitura (apenas para prova de não-modificação ao final).
2. **Criar e auditar destino de staging protegido (fora de `%TEMP%`):**
   - Crie `<RAIZ_PROTEGIDA>\recovery\staging\drill_<YYYYMMDD_HHMMSS>\`.
   - Execute `icacls` removendo herança e restringindo o acesso exclusivamente ao usuário proprietário e `SYSTEM`; salve a saída de `icacls` como evidência operacional.
3. **Validar o snapshot real contra o manifesto privado local:**
   - Compare o SHA-256 real de cada um dos 5 artefatos em `snapshots/ariadne_v0_pre_train/` com `snapshots/ariadne_v0_pre_train/sha256_manifest.json` (sem copiar hashes privados para relatórios públicos ou Git).
4. **Copiar para o staging protegido e validar integridade:**
   - Copie os 5 artefatos para o staging protegido, revalide os SHA-256 no destino e execute `PRAGMA integrity_check;` em modo somente leitura sobre `memory.db` no staging (`ok`).
5. **Confirmar integridade do estado ativo e do snapshot original:**
   - Revalide que os hashes do estado ativo e do snapshot original permaneceram idênticos.
   - Remova o diretório de staging temporário após concluir o ensaio (ou mantenha sob ACL auditada).

## 7. Registro de Evidências Sem Divulgação de Conteúdo Privado

Todo incidente deve gerar um registro estruturado (ex.: `docs/incidents/INC-YYYYMMDD-NN.md`) seguindo estritamente a regra de minimização de dados.

### Permitido Registrar (Metadados Técnicos)
- Data e hora de detecção, contenção e recuperação (ISO 8601 com fuso horário).
- Tipo de incidente e severidade.
- Versão/tag Git (`v0.7-p0-gate` ou commit SHA), nome do modelo/adaptador e `proposal_id`.
- Status booleano de verificação de integridade (`PASS`/`FAIL`) e resultado de `icacls` sem expor dados privados (mantenha hashes/tamanhos exatos de artefatos privados apenas em registros locais protegidos fora do Git).
- Códigos de status HTTP (`400`, `401`, `403`, `404`), nomes de rotas, endereço de binding (`127.0.0.1:8000`) e nomes de classes de exceção.
- Passos executados de contenção, revogação, restauração e resultado de testes de validação.

### Estritamente Proibido Registrar (ou Comitar no Git)
- Valores de `ETHOS_API_KEY`, `DISCORD_BOT_TOKEN`, `X-Read-Token` ou qualquer segredo de `.env`.
- O arquivo completo `snapshots/ariadne_v0_pre_train/sha256_manifest.json` (hashes e tamanhos privados de artefatos da entidade).
- Conteúdo de `inner_thought`, `identity/self_model.md`, `notebook`, memórias ponderadas (`weighted_memories`) ou falas privadas de `episodes`.
- Transcrições de conversas privadas do Discord ou saídas completas de `/dream` e `/state`.

### Template Mínimo de Registro de Incidente
```markdown
# Incidente INC-YYYYMMDD-01
- **Detecção:** YYYY-MM-DDTHH:MM:SS-03:00
- **Categoria:** [Credencial | Acesso Indevido | Corrupção | Regressão Pós-Treino]
- **Contenção:** YYYY-MM-DDTHH:MM:SS-03:00
- **Baseline / Commit:** v0.7-p0-gate (<sha>)
- **Evidências Técnicas (sem dados privados):**
  - Destino protegido auditado (`icacls`): [PASS/FAIL]
  - Integridade do snapshot / banco (`PRAGMA integrity_check`): [PASS/FAIL]
  - Ação de revogação / rollback (sem restauração indevida de `memory.db`): ...
- **Verificação Pós-Recuperação:** [Testes executados / Status]
- **Riscos Residuais:** ...
```
