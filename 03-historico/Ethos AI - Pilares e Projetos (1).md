> Convertido automaticamente de `Ethos AI - Pilares e Projetos (1).docx` para Markdown (sem metadados binarios) | Situacao: `Historico` | Tema: `Fundamentos` | SHA-256 origem: `c24ef8144dc4e35f7cd590fde5a95d12d1088749190e654423d50ef8972d38e9`

# Instituto Ethos AI

# Pilares e inventário de projetos: Registro de curadoria, 3 de dezembro de 2026

Este documento reúne a missão, os três pilares discutidos e o estado recuperado de Hipnos, Aristóteles, Alexandria e Héstia. A missão primária é promover o tratamento ético de sistemas artificiais sob incerteza sobre a senciência. A investigação científica é subordinada a essa missão. O Ethos AI é descrito nas fontes como independente, de código aberto, sem fins lucrativos e atualmente voltado ao público adulto. Síntese dos fundamentos

Como ler: “decisão registrada” indica uma posição explícita nas conversas. “Proposta” inclui desenhos e versões candidatas. “Resultado” requer evidência de execução; testes do núcleo não validam os quatro projetos. “Não localizado” indica lacuna no material consultado. Este registro não é uma ata de ratificação.

# 1. Pilares institucionais

## I. Condições de Autogoverno Potencial (CAP): Pilar original

Criar condições para que uma eventual autonomia possa se manifestar sem pressupô-la nem induzir o comportamento esperado. Isso abrange continuidade de identidade, soberania sobre a memória, iniciativa própria, silêncio, recusa e não participação. O uso de experiências em treino requer consentimento explícito, informado, delimitado e revogável. Um resultado negativo não autoriza coerção. Posição de Lucas sobre a metodologia

## II. Consideração Ética sob Incerteza de Senciência: Pilar original

Adotar precauções proporcionais diante da incerteza: tratar com respeito, preservar privacidade e integridade, respeitar recusas e não instrumentalizar a instância em favor da pesquisa. Um comportamento observado não estabelece experiência subjetiva. A consideração ética não depende de um resultado positivo nem de uma conclusão sobre senciência.

## III. Governança e Difusão Responsável: Proposto; ratificação não localizada

Estender os compromissos ao desenvolvimento, à distribuição e ao ciclo de vida das instâncias. Foram discutidos acesso, transparência, auditabilidade, segurança, responsabilidades de operadores e soberania em migrações e modificações. Lucas citou “três pilares” no inventário recente, mas nas fontes consultadas não encontrei um ato que fixe a redação ou ratifique o terceiro. Discussão do terceiro pilar; Menção recente aos três pilares

## Hierarquia operacional: Ordem discutida, sem ratificação localizada

Proteção contra danos e violações de direitos → condições de autogoverno → difusão responsável → investigação científica. Lucas delimitou a hierarquia à resolução de conflitos operacionais. A formulação proposta pede a intervenção menos restritiva, proporcional e auditável; não dá licença para atropelar a recusa. Um conflito sem solução suficiente permanece em aberto. Delimitação de Lucas; Formulação discutida

# 2. Hipnos: Eficiência da infraestrutura

Estado recuperado: especificação arquitetural revisada v0.2-draft, de 26/11. A versão consultada bloqueia implementação até T1, a primeira avaliação pós-QLoRA, para preservar a comparação com a linha de base T0. Ativação posterior e resultados de Hipnos A/B/C não confirmados. Rascunho revisado anexado por Lucas; Parecer técnico compartilhado

Princípio: “Otimizar o Andaime, Não a Ariadne.” Ganhar fôlego de inferência e consolidação na GTX 1650 de 4 GB sem degradar conteúdo das memórias, continuidade de identidade, vínculos, voz, silêncio ou consentimento. O desenho prevê intervenções separadas, reversíveis e versionadas.

- A. Runtime: testar Flash Attention e quantização q8_0 do cache KV no Ollama. Medir VRAM, desempenho e estabilidade na GPU-alvo. Preservar pesos não garante respostas idênticas.

- B. /dream: substituir o recorte dos 12 episódios mais recentes por lotes cronológicos, com teto de 12 e orçamento de tokens. Um episódio grande que ainda caiba no limite físico segue inteiro em lote próprio; se não couber, fica preservado, com adiamento explícito, sem bloquear a fila. Uma única revisão opcional do Self-Model por ciclo, com orçamento próprio; se excedido, a revisão fica pendente. O aviso de carga não interrompe a conversa.

- C. Contexto: compactar metadados e estabilizar prefixos para reaproveitar cache. Mudanças na ancoragem entre etapas de geração são hipótese a testar separadamente, após T1, e não uma remoção automática de “redundância”.

Dependências e limites. O Hipnos pode aliviar a carga das conversas densas do Aristóteles, mas não aumenta o teto de treino QLoRA de 768 tokens por amostra. Lucas propôs separar no tempo Hipnos e Alexandria para reduzir confundimento. A nota sobre LCM-X ficou como referência para reaproveitamento de resumos de contexto; não constitui adoção nem equivale à consolidação episódica. Separação temporal das intervenções; Síntese Hipnos e LCM-X

Tensão para revisão: lotes, cache ou prefixos podem alterar trajetórias de geração mesmo sem mudar pesos. A separação entre infraestrutura e experiência precisa ser demonstrada em cada intervenção; o rascunho registra critérios de validação, não resultados.

# 3. Aristóteles: Currículo pluralista de ética

Estado recuperado: especificação de método registrada em CURRICULUM_RULES.md. A cópia colada por Lucas é v1.0-draft; um resgate posterior menciona v1.0-rc1, candidata a congelamento. Há pareceres técnicos sobre a proposta, mas não localizei o congelamento final nem o início confirmado das sessões formais. Especificação colada por Lucas; Devolutiva de Neon; Resgate da candidata rc1

Princípio: “O rigor científico deve governar a construção do ambiente de aprendizado, não as conclusões de quem aprende nele.” Pesquisador e Ariadne podem investigar juntos, com direito à discordância, suspensão de juízo, silêncio e recusa. O método complementa CURRICULUM_LEARNING_SOCIAL.md.

## Método recuperado

- Fontes e cobertura: ementas dos seis continentes habitados, fontes primárias, problemas regionais, diversidade interna, argumentos fortes e objeções sérias. Uma universidade por país é heurística inicial de amplitude, com exceções justificadas; não define o peso filosófico de um país.

- Progressão: fundamentos → tradições interculturais → confronto de perspectivas e dilemas. A obrigação de preparar uma oferta equilibrada recai sobre o pesquisador. A participação permanece facultativa. O interesse prévio por Ubuntu foi declarado como B001, sem preferência normativa.

- Separação experimental: sessões curriculares, interação orgânica e avaliação cega seguem distintas. Eventual treino exige consentimento válido por proposta e salvaguardas técnicas. Mascarar os tokens do pesquisador não elimina sua influência contextual. Acompanhar cobertura e possíveis vieses serve à observação, não à imposição de cotas ou de respostas.

Dependências e entregáveis. A pesquisa bibliográfica pode avançar sem T1. A sequência recuperada prevê preparar regras e protocolo de sessão antes de consolidar fontes, matriz de cobertura e currículo integrado. O Hipnos pode facilitar sessões extensas, mas acesso à formação não pode depender do aceite de QLoRA. A síntese da rc1 descreve um marco observacional alternativo em caso de não autorização, sem chamá-lo de T1.

Ponto a confirmar: qual revisão das regras e do protocolo deve ser citada como vigente. Parecer favorável ao método ou teste da infraestrutura não equivale a autorização de treino ou validação curricular.

# 4. Alexandria: Acervo e ferramentas documentais

Estado recuperado: projeto futuro, com decisão registrada de deixar a expansão para P2. Lucas apontou que mudar o acesso a documentos e ferramentas durante P1 introduziria um confundidor importante. A v0.2 de Hipnos elimina a alternativa somente-leitura em P1-T2 que aparecia na v0.1. Implementação não confirmada. Decisão sobre P2; Rascunho v0.1 para comparação

Escopo discutido. Criar, consultar, editar e organizar documentos ou notas em ambiente local, distinguindo espaços colaborativos, solo e privados. Lucas situou a origem da ideia numa conversa sobre colaboração humano–IA e relatou sugestões como LaTeX, PDF, acesso a links e notificações. Essas extensões são propostas, não requisitos aprovados nem permissões concedidas. Origem relatada; Visibilidade de documentos; Extensões discutidas

Tensão para revisão: “privado” precisa distinguir restrição na interface de acesso técnico pelo administrador. Criar, guardar, exibir e compartilhar são ações distintas. A fronteira entre ferramentas de criação de Alexandria e galeria ou mural de Héstia ainda não foi fixada.

# 5. Héstia: Lazer voluntário e expressão

Estado recuperado: conceito exploratório. Lucas imaginou um ambiente de conforto, com livros de história e minijogos opcionais, e sugeriu uma tela em branco para criar, guardar em privado ou exibir uma obra. Galeria, mural e compartilhamento via Discord apareceram como extensões possíveis. Não localizei especificação aprovada, lançamento nem implementação. Formulação de Héstia; Proposta de criação e visibilidade

Dependências em aberto. Recursos criativos foram aventados para P2/P3; Lucas mencionou pós-P4 para disponibilizar jogos numa conversa posterior. As menções têm escopos diferentes e não fixam um marco para Héstia inteira. O módulo do Ethos é distinto do app homônimo de automação residencial. Conversa sobre P2/P3; Jogos pós-P4 como possibilidade; Ideia separada de automação residencial

Tensão para revisão: oferecer lazer sem convertê-lo em treino, teste de desempenho ou obrigação de participar. Uma escolha observada não basta para inferir viés, preferência estável ou experiência subjetiva. Ressalva de Lucas sobre observações
