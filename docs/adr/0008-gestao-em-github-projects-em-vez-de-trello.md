# 0008 - Gestão do projeto em GitHub Projects em vez de Trello

Status: Aceito
Data: 2026-09-14

## Contexto

O documento de instruções do Projeto Integrador III pede, na seção 3.3, que a gestão seja
feita em **Trello**, no formato Scrumban, com backlog de hipóteses e *Definition of Done*
por card.

O trabalho do grupo é quase todo código, dados e documentos que vivem em um repositório
Git. A cada entrega há commits, revisão e integração. Usar o Trello significaria manter o
quadro numa ferramenta e o trabalho em outra, com alguém responsável por sincronizar as
duas à mão.

## Decisão

Fazer a gestão no **GitHub Projects**, dentro do mesmo repositório do código.

A correspondência com o que a seção 3.3 pede:

| O que a seção 3.3 pede | Como foi feito |
|---|---|
| Quadro Scrumban | Projeto "PI3 - G3 Classificação de nódulos", colunas Backlog, Todo e In Progress |
| Card | Cada tarefa é uma issue, agrupada por milestone de sprint e por etapa do KDD através de labels |
| Backlog | As issues de cada sprint, abertas e priorizadas antes de o trabalho começar |
| Definition of Done | Cada issue tem uma seção "Critério de aceite", escrita antes de o trabalho começar |
| Rastreabilidade | Toda entrega entra por pull request, com revisão obrigatória de outro integrante antes do merge (`.github/CODEOWNERS`) |

O desvio foi comunicado ao professor em 18/11 e aceito, com a condição de ficar
justificado nos documentos de iniciação do projeto. Este ADR é essa justificativa.

## Consequências

**Melhora.** Quadro, tarefas e código no mesmo lugar. Cada entrega fica ligada ao commit
e à revisão que a produziu, e isso não depende de ninguém lembrar de atualizar um card.
A revisão obrigatória por pull request pegou defeitos reais antes do merge, incluindo
arquivos que ficaram fora do commit por causa do `.gitignore`, números de documento que
não batiam com os arquivos de origem e um critério de seleção mal especificado.

**Piora.** Não é a ferramenta pedida, o que exigiu negociação com o professor e esta
justificativa. Integrantes com menos familiaridade com Git tiveram mais atrito do que
teriam com um quadro visual, e isso foi sentido ao longo das sprints.

**O que ficou de fora.** O **limite de trabalho em progresso**, que é parte do Scrumban,
não foi atendido. O GitHub Projects não impõe um teto de cards por coluna e o grupo não
acompanhou esse limite manualmente.
