# 0001 - Pipeline de etapas em scripts versionados, sem aplicação web

Status: Aceito
Data: 2026-09-14

## Contexto

A lista de requisitos levantada no início do projeto descreve um sistema web completo:
cadastro de médicos, envio de exames, prontuário, histórico e chat com IA. São 26
requisitos, dos quais 14 dependem dessa aplicação.

O semestre tinha duração fixa e a equipe tinha seis integrantes, nenhum deles com
experiência prévia em aprendizado de máquina aplicado a imagem médica. Era preciso
escolher entre construir uma fatia fina do produto inteiro, com interface e banco, ou
construir apenas o núcleo técnico e construí-lo bem.

Uma fatia fina do produto exigiria dividir o esforço entre front-end, back-end,
persistência e modelo. O modelo é a parte que sustenta todo o resto: sem ele, a aplicação
não tem o que mostrar.

## Decisão

Construir apenas o núcleo técnico: um pipeline de etapas do KDD, cada uma em scripts
Python versionados no repositório, executáveis por linha de comando.

As etapas são seleção, pré-processamento, transformação, mineração e interpretação. Cada
etapa lê artefatos versionados da anterior e grava os seus em `mineracao/resultados/`.
Não há banco de dados, servidor, autenticação nem interface. A entrada é a coleção
pública LIDC-IDRI; a saída são CSVs, JSONs, logs e figuras no próprio repositório.

A rastreabilidade entre o produto imaginado e o que foi construído está registrada
requisito por requisito em `docs/requisitos.md`.

## Consequências

**Melhora.** Todo resultado publicado tem o arquivo que o originou versionado ao lado.
Qualquer pessoa clona o repositório e regenera as tabelas e figuras, o que foi verificado:
a seção de pontos de operação clínicos é regerada byte a byte idêntica em um ambiente
diferente do original. O esforço inteiro foi para a parte que decide se o projeto tem
alguma validade.

**Piora.** Catorze dos 26 requisitos ficam sem atendimento e precisam ser declarados como
fora do escopo do semestre. Não existe nada que um médico possa usar nem demonstração
visual para quem não lê código. Quem avaliar o projeto esperando um sistema vai encontrar
um conjunto de scripts.

**Risco aceito.** A lista de requisitos foi escrita para o produto completo e não foi
separada em etapas no início. Isso tornou o acompanhamento mais confuso do que precisava
ser, e está registrado como lição na seção 6 de `docs/requisitos.md`.
