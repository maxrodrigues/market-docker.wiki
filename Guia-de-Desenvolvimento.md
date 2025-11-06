# 🧑‍💻 Guia de Desenvolvimento


Este documento estabelece os padrões e o fluxo de trabalho obrigatórios para todos os desenvolvedores que trabalham nos microsserviços do projeto.

## 📑 Índice da Página

[Padrão de Commits Semânticos](https://github.com/maxrodrigues/market-docker/wiki/Guia-de-Desenvolvimento#padr%C3%A3o-de-commits-sem%C3%A2nticos)
<!--
[Padrões de Código e Linting (A ser adicionado)](https://github.com/maxrodrigues/market-docker/wiki/Guia-de-Desenvolvimento#padr%C3%B5es-de-c%C3%B3digo-e-linting)
[Fluxo de Trabalho com Branches (A ser adicionado)](https://github.com/maxrodrigues/market-docker/wiki/Guia-de-Desenvolvimento#fluxo-de-trabalho-com-branches)
[Processo de Code Review (A ser adicionado)](https://github.com/maxrodrigues/market-docker/wiki/Guia-de-Desenvolvimento#processo-de-code-review)
[Diretrizes de Testes (A ser adicionado)](https://github.com/maxrodrigues/market-docker/wiki/Guia-de-Desenvolvimento#diretrizes-de-testes)
-->

### Padrão de Commits Semânticos

O projeto adota o Commit Semântico (Semantic Commit) como padrão obrigatório. Este modelo visa padronizar o histórico de versionamento, facilitando a automação de changelogs e a compreensão rápida do impacto de cada alteração.

#### Formato Obrigatório do Commit
Todo commit DEVE seguir o formato tipo(escopo opcional): descrição da alteração.
Elemento | Obrigatório? | Descrição | Exemplo
-- | -- | -- | --
tipo | Sim | Define a natureza da alteração (ex: feat, fix, docs). | feat
(escopo) | Opcional | Indica a área específica do código afetada (ex: frontend, auth, checkout). | (frontend)
descrição | Sim | Resumo conciso da alteração, no imperativo, com a primeira letra minúscula (máx. 50 caracteres). | adiciona novo campo de frete

> Exemplo Completo: fix(backend-auth): corrige erro 500 ao logar com email invalido

#### Tipos de Commits (Types)

Os tipos são utilizados para categorizar a alteração. Os tiposmais utilizados (Core) são:

Tipo | Descrição | Observações
-- | -- | --
`feat` | Inclusão de um novo recurso (funcionalidade). | Indica uma mudança no código que adiciona uma nova feature.
`fix` | Correção de um bug (problema). | Soluciona um problema de execução ou lógica.
`refactor` | Alteração no código que não altera a funcionalidade. | Mudanças de estrutura, melhoria de legibilidade ou padronização interna.
`test` | Criação, alteração ou exclusão de testes (unitários, integração, e2e). | Não deve incluir alterações no código-fonte principal.


Outros Tipos (Secundários)


Tipo | Descrição | Observações
-- | -- | --
`docs` | Alterações na documentação (Readme, Wiki, comentários, JSDoc). | Não deve incluir alterações em código.
`build` | Mudanças que afetam o sistema de build ou dependências externas. | Ex: Alteração de scripts em package.json, versão do NPM, Webpack.
`perf` | Alterações de código focadas em melhoria de performance. | Foco em otimização de velocidade ou uso de memória.
`style` | Mudanças de formatação (lint, ponto e vírgula, espaços, etc.). | Não inclui alterações na lógica ou funcionalidade.
`chore` | Outras tarefas que não afetam o código ou testes. | Ex: Atualização de pacotes, adição de arquivo no .gitignore.
`ci` | Alterações nos arquivos e scripts de Integração Contínua (CI). | Ex: Alteração nos arquivos .github/workflows ou jenkinsfile.
`raw` | Mudanças relacionadas a arquivos de configuração, dados ou parâmetros. | Ex: Alteração em um arquivo .env ou um arquivo de configuração JSON.
`cleanup` | Remoção de código comentado ou trechos desnecessários. | Focado em limpeza e manutenibilidade.
`remove` | `Exclusão de arquivos, diretórios ou funcionalidades obsoletas. | Indica remoção intencional de grandes partes do projeto.


Caso tenha alguma duvida de como fazer o commit, instale o [git-helper](https://github.com/maxrodrigues/git-helper)