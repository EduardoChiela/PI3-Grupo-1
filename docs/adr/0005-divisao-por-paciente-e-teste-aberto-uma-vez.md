# 0005 - Divisão por paciente e conjunto de teste aberto uma única vez por modelo

Status: Aceito
Data: 2026-10-14

## Contexto

Um mesmo paciente da LIDC-IDRI pode ter vários nódulos: no conjunto final, 747 nódulos
pertencem a 461 pacientes, e um único paciente chega a concentrar seis nódulos.

Se a divisão entre treino, validação e teste for sorteada por nódulo, nódulos do mesmo
paciente caem em conjuntos diferentes. O modelo então vê, no treino, imagens do mesmo
pulmão que vai avaliar no teste. O resultado fica otimista e o erro é invisível: nenhuma
métrica acusa.

Havia também o risco oposto, mais sutil. Com o teste aberto a cada experimento, qualquer
escolha feita depois de olhar o resultado do teste (arquitetura, época, limiar) contamina
a estimativa final, mesmo sem ninguém agir de má-fé.

## Decisão

**A divisão é por paciente, nunca por nódulo.** Ela vem sempre da coluna `split` do
manifesto; nenhum script sorteia divisão própria. O loader (`mineracao/dataset.py`)
recusa o manifesto se algum paciente aparecer em mais de um split.

A divisão resultante é 522 treino, 114 validação e 111 teste, em 322, 70 e 69 pacientes.

**Toda escolha é feita na validação.** Arquitetura, configuração de descongelamento,
época do checkpoint e limiar de decisão saem da validação. O limiar é o ponto de máximo
índice de Youden, calculado na validação e congelado antes de o teste ser aberto.

**Cada modelo abre o teste uma vez.** Os intervalos de confiança usam bootstrap
reamostrando **pacientes**, não nódulos, com 2.000 réplicas e semente 42. O script de
avaliação final da EfficientNet grava um marcador em disco antes de ler o teste e se
recusa a executar uma segunda vez.

## Consequências

**Melhora.** O número do teste é uma estimativa honesta de desempenho em pacientes
nunca vistos. A separação é verificada por código em cada carga, não por disciplina
humana. Os intervalos de confiança refletem a dependência entre nódulos do mesmo
paciente, que é real: o erro-padrão em cluster é maior que o por nódulo, como esperado.

**Piora.** O teste tem apenas 111 nódulos de 69 pacientes, e os intervalos de confiança
são largos. O da AUC da CNN vai de 0,927 a 0,986, e o piso do diâmetro (0,9463) cai dentro
dele. Isso impede afirmar que a rede supera o diâmetro, embora o ponto estimado seja maior.

**Custo que a equipe pagou.** Em uma issue da Sprint 6, o critério pré-registrado de
seleção escolheu a pior das três configurações da EfficientNet, porque selecionava pelo
recall no limiar de Youden de cada configuração e o limiar da pior caiu mais baixo. A
regra foi honrada mesmo assim, e o custo está medido e escrito no relatório. Trocar a
regra depois de ver os números anularia o valor de tê-la registrado antes.
