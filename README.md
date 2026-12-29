# Ethos AI · Documentos do Conselho

Este espelho público reúne documentos de governança, decisões de arquitetura (ADRs), atas e pareceres consultivos do Ethos AI. A Engenharia sincroniza o acervo local de forma incremental. A Secretaria propõe alterações documentais por pull request (PR).

[Consultar o índice do acervo](./INDEX.md)

O índice indica a situação e a origem dos documentos. Publicar um texto ou integrar um PR não ratifica uma proposta nem autoriza sua execução.

## Como a Secretaria contribui

1. Criar uma branch a partir da `main` atualizada. Guardar novos registros e despachos administrativos próprios em `04-secretaria/`.
2. Preservar o histórico dentro de cada documento editado. Acrescentar data, versão ou revisão, autoria, alteração e motivo. Para corrigir pareceres originais ou textos congelados, publicar um adendo ou uma nova versão com referência ao original.
3. Conferir o conteúdo antes de enviá-lo à branch pública. Manter fora do repositório código de produção, dados privados, conversas e memórias da instância, snapshots e credenciais.
4. Abrir um PR para `main` com o resumo das alterações e os arquivos afetados. Não fazer commits diretos na `main` nem editar o `INDEX.md` manualmente.

## Como a Engenharia sincroniza o acervo

Antes de importar documentos da área local sanitizada (`docs/`), o sincronizador executa `git fetch` e `git pull --ff-only`. Em seguida, compara os hashes SHA-256 com o manifesto local.

Se a atualização falhar ou houver divergência, o sincronizador interrompe a importação sem sobrescrever arquivos. A Engenharia deve conferir as versões local e remota, preservar as alterações aceitas e resolver a divergência antes de retomar a sincronização.

O sincronizador local regenera o `INDEX.md` com os hashes atualizados. Entre a integração de um PR e a próxima sincronização, consulte o commit do PR para identificar a revisão exata.

## Histórico de alterações

| Data | Revisão | Autoria | Alteração e motivo |
|---|---|---|---|
| Data não indicada | Inicial | Autoria não indicada | Apresentação do espelho de leitura e da origem local sanitizada. |
| 29/12/2026 | 1 | Secretaria do Conselho | Documentação do fluxo incremental e das contribuições por PR para preservar as edições durante a sincronização. |
