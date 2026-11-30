# 0007 - Comparar todo modelo contra um piso que usa apenas o diâmetro do nódulo

Status: Aceito
Data: 2026-10-28

## Contexto

Depois que a CNN rasa chegou a 0,961 de AUC no teste, a equipe ficou com uma pergunta
incômoda: o modelo aprendeu a reconhecer textura e forma de nódulo maligno, ou aprendeu
que nódulo grande costuma ser maligno?

A suspeita tinha base no próprio dado. No conjunto, o diâmetro mediano é 7,5 mm nos
benignos e 17,1 mm nos malignos. Tamanho é, de longe, o critério mais usado na prática
clínica para suspeitar de um nódulo. Se o modelo só estivesse medindo tamanho de forma
indireta, a AUC alta não significaria que a imagem acrescenta algo.

Sem uma referência, não havia como responder. Comparar a CNN com a ResNet responde qual
rede é melhor, não se **alguma** rede é melhor que a coisa mais simples possível.

## Decisão

Criar um modelo de referência que usa **somente o diâmetro** do nódulo como escore, sem
treino nenhum: quanto maior o nódulo, mais provável de ser maligno.

Esse piso é calculado sobre exatamente os mesmos 111 nódulos de teste e entra em todas as
comparações. Nenhum resultado de modelo é apresentado sem ele ao lado.

A comparação contra o piso usa DeLong agrupado por paciente, e a hipótese foi registrada
antes de rodar.

## Consequências

**Melhora.** A pergunta passou a ter resposta medida. O diâmetro sozinho chega a **0,9463**
de AUC. A ResNet18 ajustada fica em 0,9294, abaixo do piso. A EfficientNet-B0 selecionada
fica em 0,8549, também abaixo. A CNN rasa fica em 0,9610, acima do piso por 0,015, e o
teste de DeLong deu p = 0,427: a diferença não é estatisticamente distinguível de zero.

Isso transformou o trabalho. A conclusão deixou de ser "treinamos uma rede com 96% de
AUC" e passou a ser "nenhum dos modelos demonstrou acrescentar informação além do
tamanho do nódulo, neste conjunto". É um resultado negativo, e é honesto.

**Piora.** O resultado principal do projeto ficou desfavorável aos modelos. Um trabalho
que não tivesse construído esse piso teria apresentado 0,961 como vitória e provavelmente
ninguém questionaria.

**Risco assumido conscientemente.** A equipe optou por construir a referência que poderia
derrubar o próprio resultado, e por publicá-la. O documento de instruções da disciplina
estabelece, na seção 3.4, que resultado negativo bem fundamentado vale nota máxima, mas a
decisão foi tomada antes de essa garantia ser confirmada.

**Limite do que foi medido.** O piso mostra que a rede não supera o tamanho. Ele **não**
prova que a rede só usa tamanho: essa é uma explicação provável e não demonstrada. A
distinção está escrita no documento de resultados.
