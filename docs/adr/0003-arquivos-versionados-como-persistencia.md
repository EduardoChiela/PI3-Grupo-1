# 0003 - Arquivos versionados no Git como camada de persistência, sem banco de dados

Status: Aceito
Data: 2026-09-19

## Contexto

Cada etapa do pipeline produz dados que a etapa seguinte consome: o CSV dos nódulos
selecionados, o manifesto com a divisão por paciente, os patches em formato NPZ, as
predições de cada modelo, os logs de treino, as métricas e as figuras.

Era preciso decidir onde isso vive. As opções eram um banco de dados, um armazenamento
externo tipo Drive ou bucket, ou os próprios arquivos dentro do repositório Git.

O projeto é acadêmico e será avaliado por pessoas que vão querer conferir os números. A
coleção de origem é pública e anonimizada, então não há dado sensível de paciente em
nenhum dos arquivos intermediários: os identificadores são do tipo `LIDC-IDRI-0003`.

## Decisão

Os artefatos de cada etapa são arquivos versionados no próprio repositório, em formatos
abertos: CSV para tabelas, JSON para métricas e parâmetros, TXT para logs, PNG para
figuras e NPZ para os patches.

O `.gitignore` exclui apenas três coisas: as imagens DICOM de origem, que somam cerca de
133 GB, os dados locais de cada integrante, e os pesos de modelo (`**/*.pt`, `**/*.pth`).

Cada log de treino registra o SHA-256 do NPZ consumido, as versões de Python, torch e
torchvision, o dispositivo, a semente e os tamanhos dos splits.

## Consequências

**Melhora.** Qualquer número publicado pode ser conferido abrindo o arquivo que o
originou, no mesmo commit. A comparação entre modelos verifica, por código, que as
predições cobrem exatamente os mesmos nódulos do manifesto e que o hash do NPZ é idêntico
entre as execuções. Não existe "o banco de dados tinha outro valor na época": o histórico
do Git é o histórico dos dados. Um avaliador externo não precisa de credencial nenhuma.

**Piora.** O NPZ dos patches tem 15 MB e fica versionado, o que não é o uso natural do
Git. Não há consulta por paciente nem índice: tudo é varredura de arquivo. E, como cada
reexecução sobrescreve arquivos nos caminhos históricos, foi preciso criar a regra de
trabalhar em checkout separado e conferir `git diff` antes de versionar.

**Problema que apareceu depois.** Os pesos dos modelos ficaram de fora pelo `.gitignore`,
e isso tem custo: a rodada final da ResNet não guardou o `predicoes_validacao.csv` nem o
`.pt`, e por isso uma métrica pedida pelo documento de instruções não pôde ser calculada.
Está registrada como pendência explícita na seção 12.3 de
`docs/resultados_comparacao.md`. A lição é que ignorar os pesos é correto pelo tamanho,
mas as predições de validação deveriam ter sido tratadas como artefato obrigatório.
