# 0002 - Python 3.12 com PyTorch, pylidc e execução em CPU

Status: Aceito
Data: 2026-09-14

## Contexto

O projeto precisava ler a coleção LIDC-IDRI, que é distribuída em DICOM com as anotações
dos radiologistas num banco separado, e treinar redes convolucionais sobre recortes
dessas imagens.

Nenhum integrante tinha GPU dedicada. As máquinas disponíveis eram notebooks pessoais com
Windows e Linux, e o Google Colab como alternativa. O conjunto final tem 747 nódulos, que
é pequeno o suficiente para treinar em CPU em minutos.

## Decisão

Python 3.12 como linguagem, com:

- **pylidc 0.2.3** para consultar as anotações da LIDC-IDRI e agrupar as marcações dos
  radiologistas por proximidade espacial;
- **PyTorch 2.14 com torchvision 0.29**, variante CPU, para os modelos;
- **numpy, pandas, scikit-learn, scipy e matplotlib** para dados, métricas e figuras;
- **SimpleITK e pydicom** no acesso às imagens.

Os pins estão em `requirements.txt`. O ambiente de referência é CPython 3.12 em CPU,
Windows ou Linux x86-64.

Treino em CPU, sem GPU. As três arquiteturas treinadas (CNN rasa, ResNet18 e
EfficientNet-B0) rodam em minutos nesse conjunto.

## Consequências

**Melhora.** Qualquer integrante consegue rodar qualquer etapa no próprio notebook, sem
depender de alocação de GPU nem de nuvem. O pylidc resolve o agrupamento das anotações,
que é a parte mais delicada da seleção, e evita reimplementar uma heurística própria. Os
scripts de avaliação e comparação não importam PyTorch, então rodam com numpy e pandas
apenas, o que foi verificado.

**Piora.** O pylidc 0.2.3 importa `pkg_resources` e usa `SafeConfigParser`, ambos
removidos em versões recentes de Python e setuptools. Foi preciso restaurar
`SafeConfigParser` antes do import e pinar `setuptools==78.1.0`. Treinar em CPU limita o
tamanho das arquiteturas: ResNet50 e EfficientNet maiores que a B0 ficaram inviáveis.

**Consequência inesperada e registrada.** Duas execuções do mesmo treino, com a mesma
semente, no mesmo ambiente CPU, divergiram em 0,0154 de AUC de validação. Semente fixa
não garantiu repetibilidade numérica. Isso virou uma limitação declarada do trabalho e
mudou como os resultados são interpretados: diferenças menores que essa margem não são
tratadas como reais.
