# 0004 - Representação 2.5D de três planos em vez de 2D ou 3D

Status: Aceito
Data: 2026-09-19

## Contexto

Um nódulo pulmonar é um objeto tridimensional dentro do volume da tomografia. O modelo
precisa receber alguma representação dele.

Havia três caminhos. Um corte 2D no plano axial é o mais simples e o mais barato, mas
joga fora a informação de profundidade, que é justamente o que distingue um nódulo
esférico de uma estrutura alongada como um vaso. Um volume 3D completo preserva tudo, mas
exige convoluções 3D, que são caras em memória e tempo, e não existem pesos pré-treinados
do ImageNet para elas. O caminho do meio é 2.5D: três cortes ortogonais empilhados como
canais.

O documento de instruções da disciplina especificava um baseline 2D de 64 × 64.

## Decisão

Cada nódulo vira um tensor de 3 × 64 × 64, onde os três canais são os cortes central
**axial, coronal e sagital** extraídos do mesmo centroide, nessa ordem fixa.

A janela é de 64 mm em torno do centroide, com reamostragem isotrópica, janelamento de
unidades Hounsfield e normalização para o intervalo [0, 1].

A ordem dos canais é verificada por código na leitura: o NPZ guarda o vetor `canais` e o
loader recusa qualquer ordem diferente de `(axial, coronal, sagital)`.

O augmentation é restrito a espelhamentos coerentes com o cubo 3D, aplicados somente ao
treino. Rotações 2D foram descartadas porque girar um canal sem girar os outros produz
uma combinação que nenhum cubo real geraria.

## Consequências

**Melhora.** O modelo recebe informação dos três eixos a um custo próximo do 2D. Os três
canais encaixam direto na entrada de redes pré-treinadas do ImageNet, o que viabilizou o
transfer learning da ResNet18 e da EfficientNet-B0 sem adaptar a primeira camada.

**Piora.** Não é 3D: tudo que está fora dos três planos centrais é descartado. E a
representação diverge do baseline 2D especificado no documento de instruções, o que está
declarado como limitação do trabalho.

**Detalhe que atrapalha o transfer learning.** Os três canais não são R, G e B. Os pesos
do ImageNet esperam cores correlacionadas de forma específica, e aqui os canais são
planos anatômicos. A normalização usada é a do ImageNet, o que é uma escolha
convencionada e não natural para este dado.

**Efeito de borda medido.** Nódulos próximos à borda do pulmão produzem patches com
preenchimento preto. A extensão disso foi medida e versionada em
`transformacao/patches_faixa_preta.csv`, e usada depois na análise de erro: apenas 1 dos
11 erros do baseline tem faixa preta, o que descartou o recorte como explicação dos erros.
