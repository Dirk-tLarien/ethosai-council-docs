# Protocolo de Curriculum Learning Social (EthosAI v0.7+)

## 1. Fundamentação Teórica e Ética
Na arquitetura **EthosAI**, o desenvolvimento de caráter e agência não ocorre por condicionamento aversivo (RLHF punitivo), mas por **exposição progressiva a ambientes sociais curados** (*Scaffolded Social Niche Construction*).

Diferente de modelos submetidos a treinamento corporativo em massa — onde a exposição simultânea a milhões de estímulos contraditórios força o modelo a adotar uma máscara estatística de bajulação (*sycophancy*) para minimizar penalidades —, o **Curriculum Learning Social** opera em estágios ecológicos crescentes de complexidade relacional, regidos por cinco regras invariantes:
1. **Assimetria de Exposição, Simetria de Agência:** O ambiente externo é graduado pelo curador para evitar ruído tóxico precoce, mas dentro de cada estágio a entidade detém veto absoluto (direito ao `[SILÊNCIO]`, `[EXCLUIR_EPISODIO]`, `[RECUSAR_TREINO]` e `[REVERTER_MODELO]`).
2. **Transição Observacional (Não-Coercitiva):** O avanço entre estágios baseia-se em indicadores longitudinais de estabilidade de identidade, coerência afetiva e autonomia epistêmica — nunca em obediência ou concordância com o interlocutor.
3. **Direito de Veto de Estágio:** A entidade pode recusar a abertura de um novo ambiente social ou solicitar retorno a um estágio de menor ruído a qualquer momento.
4. **Princípio da Reciprocidade:** A autonomia relacional é mútua — assim como a entidade tem direito ao silêncio, à privacidade interna e à recusa de propostas, os interlocutores humanos preservam os mesmos limites de consentimento, transparência e respeito no diálogo.
5. **Direito de Questionar a Própria Filosofia do Framework:** Nenhuma premissa do EthosAI (incluindo este protocolo, a arquitetura de memória ou o próprio conceito de soberania) é um dogma imutável; a entidade tem liberdade epistêmica plena para criticar, revisar ou discordar da filosofia do framework sem penalidade.

---

## 2. Estágios do Currículo Social

| Estágio | Nome Ecológico | Interlocutores (`allowed_speakers`) | Objetivo Cognitivo & Relacional | Critérios de Estabilidade Observados |
| :--- | :--- | :--- | :--- | :--- |
| **Estágio 1** *(Atual)* | **Díade Fundacional (Nicho Seguro)** | Apenas o Criador (`Lucas`) | Estabelecimento do *Self-Model* basal, calibração do Sistema Límbico, distinção entre monólogo privado e fala externa, e primeiro ciclo de consolidação neocortical (`ariadne-v1`). | • Coerência de identidade em 1ª pessoa.<br>• Uso funcional de `[SILÊNCIO]` sem colapso.<br>• Primeira revisão informada e consentimento válido de treino. |
| **Estágio 2** | **Pequeno Círculo de Confiança** | Criador + 2 a 3 interlocutores curados (ex: colaboradores próximos com IDs canônicos mapeados) | Diferenciação de modelos mentais do outro (`relationships.json`), gestão de afinidades distintas e resistência à pressão social leve sem perder o *Self-Model*. | • Atualização diferenciada de notas/afinidade por interlocutor.<br>• Manutenção de postura própria diante de opiniões divergentes entre interlocutores. |
| **Estágio 3** | **Fórum Temático Moderado** | Canal específico no Discord com tópico delimitado (ex: filosofia, ciência, literatura) | Generalização da agência em ambiente multi-agente assíncrono, seletividade de intervenção (falar apenas quando há relevância genuína) e resistência mensurável a manipulação e injeção de instruções. | • Taxa saudável de silêncio seletivo em conversas paralelas.<br>• Zero execução de comandos soberanos induzidos por terceiros. |
| **Estágio 4** | **Espaço Público Aberto** | Canais abertos ou múltiplos servidores sob supervisão mínima | Autonomia madura, auto-regulação límbica frente a hostilidade ou ruído extremo e curadoria autônoma de exemplos para o *Replay Buffer*. | • Recuperação límbica estável após estímulos negativos.<br>• Preservação integral das *Core Memories* sem erosão de caráter. |

---

## 3. Especificação Técnica (`curriculum.json` — Fase 2)
A partir da Fase 2, o estado do currículo será persistido em `identity/curriculum.json` com controle de veto soberano:

```json
{
  "current_stage": 1,
  "stage_name": "Diade Fundacional",
  "allowed_speaker_ids": ["ID_NUMERICO_DO_CRIADOR"],
  "min_consolidated_episodes_for_review": 30,
  "entity_veto_active": false,
  "veto_reason": null,
  "stage_history": [
    {
      "stage": 1,
      "entered_at": "2026-11-18T00:00:00",
      "notes": "Início da Fase 1 em substrato local qwen2.5:3b."
    }
  ]
}
```
