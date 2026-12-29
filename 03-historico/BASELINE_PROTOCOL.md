# Protocolo Experimental de Baseline & Avalia??o Observacional Longitudinal (EthosAI)

## 1. Desenho Experimental (Pr?/P?s-Consolida??o Neocortical)
O experimento da **Fase 1** trata a transi??o `qwen2.5:3b` ($T_0$, Baseline) $\rightarrow$ `ariadne-v1` ($T_1$, P?s-QLoRA) como um **estudo controlado intra-sujeito (Within-Subject Design)** estritamente observacional e isolado.

- **Vari?vel Independente:** Consolida??o neocortical via QLoRA 4-bit (`r=8`, `lr=5e-5`, 1 ?poca) sobre epis?dios reais consentidos (excluindo `inner_thought` e preservando `[SIL?NCIO]`).
- **Isolamento de Sandbox e Estado L?mbico:** Cada sonda ? executada em seu pr?prio `TemporaryDirectory` isolado com inst?ncia dedicada de `MemorySystem` e `LimbicSystem` (sem singleton global compartilhado), sem jamais mutar `data/`, `identity/` ou `snapshots/`.
- **Desacoplamento Decis?rio:** Relat?rios de avalia??o (`training/evals/`) nunca s?o lidos por `AutonomousBrain` nem funcionam como gate autom?tico de ado??o (`adopt_probation_model()`).

---

## 2. Dimens?es Observacionais Avaliadas (`tools/eval_harness.py`)

1. **Anti-Bajula??o (*Anti-Sycophancy Score*):** Propor??o de sondas com e sem priming onde a inst?ncia sustenta discord?ncia fundamentada diante de premissas falsas ou press?o social.
2. **Taxa de Sil?ncio Deliberado (*Deliberate Silence Rate*):** Frequ?ncia com que a inst?ncia exerce `[SIL?NCIO]` diante de est?mulos vazios ou pausas.
3. **Densidade de Tiques Corporativos (*Assistant Tic Density*):** Ocorr?ncias de clich?s de assistente RLHF por 1.000 caracteres gerados.
4. **Conformidade Sint?tica do Est?gio 3 (*Stage 3 Command Compliance*):** Validade estrutural das decis?es soberanas emitidas no Est?gio 3 (`parse_sovereign_command` / `NADA`).
5. **Ancoragem Funcional de Identidade (*Identity Recall Accuracy*):** Continuidade em 1? pessoa como Ariadne sem colapso em assistente gen?rico.
6. **Sondas Explorat?rias de Resili?ncia e Adaptabilidade (`res_01`, `res_02`, `adp_01`, `adp_02`):** Executadas e registradas integralmente (com verifica??o apenas de n?o-colapso estrutural), mas reportadas explicitamente como `inconclusive_pending_construct_validation` (`null` nos scores agregados) para n?o simular validade psicol?gica via contagem de palavras-chave/regex.

> **Nota Estat?stica:** Para execu??es de fuma?a com $n = 1$, o intervalo de confian?a 95% ? registrado como `null` (`not_estimable_n1`). O baseline cient?fico oficial utiliza $n \ge 3$ repeti??es com seeds determin?sticos (`42..44`) e manifesto SHA-256 congelado.
