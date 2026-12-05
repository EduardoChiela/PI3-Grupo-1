# PI3 — Grupo 01 · G3 Classificação

Projeto Integrador III: classificação binária de nódulos pulmonares previamente localizados, usando a coleção pública LIDC-IDRI. O repositório contém seleção, pré-processamento, transformação 2.5D, treinamento, avaliação e interpretação.

O alvo é a **avaliação de malignidade dos radiologistas**, não confirmação histopatológica. O sistema recebe o nódulo localizado; não detecta lesões nem possui uma classe “normal”.

**Para quem é.** O destinatário imaginado é o radiologista que precisa decidir se acompanha ou investiga um nódulo encontrado em tomografia. O que este repositório entrega não é um sistema para esse médico usar: é o núcleo técnico que um sistema assim precisaria ter, construído e medido com rigor suficiente para se saber se ele funciona. A decisão de construir só o núcleo está no [ADR 0001](docs/adr/0001-pipeline-de-etapas-sem-aplicacao-web.md).

**Aviso.** Trabalho acadêmico de pesquisa. Nada aqui serve para decisão clínica.

## Funcionalidades principais

| O que faz | Onde está |
|---|---|
| **Seleciona nódulos** da coleção LIDC-IDRI aplicando critérios explícitos: espessura de corte ≤ 2,5 mm, consenso de ao menos três radiologistas e exclusão da malignidade mediana 3. | [selecao/](selecao/) · [critérios](docs/criterios_selecao.md) |
| **Divide treino, validação e teste agrupando por paciente**, de modo que nenhum paciente apareça em dois conjuntos. A separação é verificada por código a cada carga. | [split_por_paciente.py](split_por_paciente.py) · [ADR 0005](docs/adr/0005-divisao-por-paciente-e-teste-aberto-uma-vez.md) |
| **Transforma cada nódulo em um patch 2.5D** de 3 × 64 × 64, com os cortes axial, coronal e sagital como canais. | [transformacao/](transformacao/) · [ADR 0004](docs/adr/0004-representacao-2-5d.md) |
| **Treina e avalia três modelos**: uma CNN rasa própria, uma ResNet18 e uma EfficientNet-B0, as duas últimas com transfer learning do ImageNet. | [mineracao/](mineracao/) · [critérios](docs/criterios_mineracao.md) |
| **Compara os modelos contra um piso que usa só o diâmetro do nódulo**, com teste de DeLong agrupado por paciente. | [ADR 0007](docs/adr/0007-piso-do-diametro-como-referencia-obrigatoria.md) |
| **Mede a confiança dos resultados**: intervalos de 95% por bootstrap de pacientes, cinco sementes, validação cruzada e teste de rótulos embaralhados. | [resultados_comparacao.md](docs/resultados_comparacao.md) |
| **Abre os erros caso a caso**, com a imagem de cada nódulo que o modelo errou, o diâmetro e os escores dos radiologistas. | `mineracao/resultados/interpretacao/` |

O que o sistema **não** faz: não encontra o nódulo na imagem (recebe o recorte já localizado), não tem classe "normal", não explica a predição e não tem interface, banco nem usuários.

## Tecnologias usadas

| Camada | Escolha | Por quê |
|---|---|---|
| Linguagem | Python 3.12 (CPython) | [ADR 0002](docs/adr/0002-python-pytorch-e-pylidc.md) |
| Modelos | PyTorch 2.14 + torchvision 0.29, variante **CPU** | mesmo ADR |
| Acesso à LIDC-IDRI | pylidc 0.2.3, pydicom, SimpleITK | mesmo ADR |
| Dados e métricas | numpy, pandas, scikit-learn, scipy | — |
| Figuras | matplotlib | — |
| Persistência | arquivos versionados no Git (CSV, JSON, NPZ, PNG, TXT) | [ADR 0003](docs/adr/0003-arquivos-versionados-como-persistencia.md) |
| Gestão | GitHub Issues, Projects e pull requests com revisão obrigatória | [ADR 0008](docs/adr/0008-gestao-em-github-projects-em-vez-de-trello.md) |

Não há banco de dados, servidor, framework web nem GPU. Os pins estão em [requirements.txt](requirements.txt).

## Estado do KDD

| Etapa | Estado e artefatos |
|---|---|
| Seleção | Critérios, exclusões e manifesto em [selecao/](selecao/) e [critérios de seleção](docs/criterios_selecao.md). |
| Pré-processamento | Divisão agrupada por paciente e pesos calculados somente no treino: [split_por_paciente.py](split_por_paciente.py) e [preprocessamento/](preprocessamento/). |
| Transformação | Patches 2.5D (axial, coronal, sagital), 3 × 64 × 64, normalizados para [0, 1]; [critérios](docs/criterios_transformacao.md) e [implementação](transformacao/extrai_patches.py). |
| Mineração | CNN rasa, ResNet18 e EfficientNet-B0 treinadas; comparação pareada, cinco sementes e validação cruzada em cinco dobras agrupadas por paciente para a CNN rasa e a ResNet18. |
| Interpretação | Comparação pareada, IC 95% por paciente, piso do diâmetro, pontos de operação clínicos, desempenho por faixa de tamanho, análise de erro caso a caso, testes de estresse e limitações em [resultados_comparacao.md](docs/resultados_comparacao.md). |

As extensões da Sprint 6 já estão integradas na `main`: pontos de operação clínicos ([#42](https://github.com/EduardoChiela/PI3-Grupo-1/issues/42)), desempenho por faixa de tamanho e teste contra o piso do diâmetro ([#43](https://github.com/EduardoChiela/PI3-Grupo-1/issues/43)), EfficientNet-B0 ([#44](https://github.com/EduardoChiela/PI3-Grupo-1/issues/44)), validação cruzada de cinco dobras incluindo a ResNet ([#45](https://github.com/EduardoChiela/PI3-Grupo-1/issues/45)) e análise de erro caso a caso ([#48](https://github.com/EduardoChiela/PI3-Grupo-1/issues/48)).

## Dados e resultados publicados

| Etapa | Unidade | Restantes | Exclusão |
|---|---|---:|---|
| Coleção completa | exames | 1.018 | — |
| Espessura ≤ 2,5 mm | exames | 897 | 121 exames |
| Agrupamentos de nódulos ≥ 3 mm | nódulos | 2.291 | — |
| Consenso ≥ 3 radiologistas | nódulos | 1.192 | 1.099 nódulos |
| Mediana de malignidade diferente de 3 | nódulos | 751 | 441 nódulos |
| Agrupamento estável | nódulos | 748 | 3 nódulos |
| Janela sem falha de espaçamento | nódulos | **747** | 1 nódulo |

Composição final: **387 benignos e 360 malignos**. Divisão: **522 treino, 114 validação e 111 teste**. O teste reúne **69 pacientes**.

`selecao/nodulos_selecionados.csv` preserva as 751 linhas originais. O conjunto de 747 resulta da aplicação das listas `excluidos_agrupamento_instavel.csv` e `excluidos_espacamento_irregular.csv`. O manifesto oficial consumido pelos modelos é `transformacao/manifest_patches.csv`.

**747 é o N metodológico.** A disponibilidade de DICOM em uma cópia local é outra medida: ver [auditoria do acervo](docs/auditoria_acervo.md). Não substitua esse N pela quantidade de imagens de uma cópia parcial.

Resultados de **teste holdout**, conforme [comparação da Sprint 5](docs/resultados_comparacao.md):

| Modelo / referência | AUC-ROC | Sensibilidade | Especificidade | Limiar |
|---|---:|---:|---:|---:|
| CNN rasa | 0,961 | 0,943 | 0,862 | 0,4305 |
| ResNet18 (layer3 + layer4) | 0,929 | 0,906 | 0,810 | 0,3614 |
| EfficientNet-B0 (backbone congelado) | 0,855 | 0,887 | 0,621 | 0,3992 |
| Diâmetro sozinho | 0,9463 | — | — | — |

Os limiares dos modelos foram escolhidos por Youden na validação e aplicados ao teste. As métricas e os ICs completos estão no documento; as AUCs acima não são médias de CV. 

**O resultado central do projeto é negativo, e está medido.** A referência que usa apenas o diâmetro do nódulo, sem treino nenhum, chega a AUC 0,9463. A CNN rasa fica 0,0146 acima dela, com IC 95% de -0,0215 a 0,0508 e **p = 0,427** no DeLong agrupado por paciente: não é possível afirmar que a rede supera esse piso. Nos 111 nódulos do teste, a imagem não acrescentou informação além do tamanho do nódulo. A comparação foi pré-registrada antes de o teste ser aberto. A diferença CNN × ResNet também não foi significativa (p = 0,133); a EfficientNet-B0 fica abaixo das duas, e aí a diferença é significativa (p = 0,002 contra a CNN e p = 0,032 contra a ResNet).

Limitações: duas classes de avaliação radiológica; exclusão dos casos ambíguos de mediana 3; ausência de validação externa e de explicabilidade; representação 2.5D e ResNet18; variabilidade numérica da ResNet em CPU. A comparação com o LUNA16 explica 4 dos 9 exames de diferença por espaçamento e mantém **5 sem explicação**. Consulte as ameaças em [critérios de seleção](docs/criterios_selecao.md) e as ressalvas em [critérios de mineração](docs/criterios_mineracao.md).

## Tabela única de resultados

Todas as medidas publicadas, com o conjunto em que foram medidas, o intervalo quando existe e o arquivo versionado de onde saem.

| Modelo ou referência | Conjunto | Métrica | Valor | IC 95% ou dispersão | Arquivo de origem |
|---|---|---|---:|---|---|
| CNN rasa | teste (111 nódulos, 69 pacientes) | AUC-ROC | 0,961 | [0,927; 0,986] | `mineracao/resultados/comparacao_s5/resultados.json` |
| CNN rasa | teste | Sensibilidade | 0,943 | — | `mineracao/resultados/comparacao_s5/resultados.json` |
| CNN rasa | teste | Especificidade | 0,862 | — | `mineracao/resultados/comparacao_s5/resultados.json` |
| ResNet18 | teste | AUC-ROC | 0,929 | [0,875; 0,973] | `mineracao/resultados/comparacao_s5/resultados.json` |
| ResNet18 | teste | Sensibilidade | 0,906 | — | `mineracao/resultados/comparacao_s5/resultados.json` |
| ResNet18 | teste | Especificidade | 0,810 | — | `mineracao/resultados/comparacao_s5/resultados.json` |
| EfficientNet-B0 | teste | AUC-ROC | 0,855 | [0,783; 0,917] | `mineracao/resultados/efficientnet_s6/comparacao_pareada.json` |
| EfficientNet-B0 | teste | Sensibilidade | 0,887 | — | `mineracao/resultados/efficientnet_s6/comparacao_pareada.json` |
| EfficientNet-B0 | teste | Especificidade | 0,621 | — | `mineracao/resultados/efficientnet_s6/comparacao_pareada.json` |
| Diâmetro sozinho (piso, sem treino) | teste | AUC-ROC | 0,9463 | — | `mineracao/resultados/faixas_tamanho_s6/resultados.json` |
| CNN rasa − diâmetro | teste | Δ AUC (DeLong por paciente) | 0,0146 | [-0,0215; 0,0508], p = 0,427 | `mineracao/resultados/faixas_tamanho_s6/resultados.json` |
| ResNet18 − CNN rasa | teste | Δ AUC (DeLong por paciente) | -0,032 | [-0,076; 0,007], p = 0,133 | `mineracao/resultados/comparacao_s5/resultados.json` |
| EfficientNet-B0 − CNN rasa | teste | Δ AUC (DeLong por paciente) | -0,106 | [-0,174; -0,038], p = 0,002 | `mineracao/resultados/efficientnet_s6/comparacao_pareada.json` |
| EfficientNet-B0 − ResNet18 | teste | Δ AUC (DeLong por paciente) | -0,074 | [-0,143; -0,006], p = 0,032 | `mineracao/resultados/efficientnet_s6/comparacao_pareada.json` |
| CNN rasa | teste, especificidade ≥ 0,90 | Sensibilidade | 0,811 | [0,685; 0,982] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| ResNet18 | teste, especificidade ≥ 0,90 | Sensibilidade | 0,774 | [0,627; 0,961] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| Diâmetro sozinho | teste, especificidade ≥ 0,90 | Sensibilidade (limiar 11,56 mm) | 0,849 | [0,729; 0,947] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| CNN rasa | teste, sensibilidade ≥ 0,85 | Especificidade | 0,879 | [0,792; 0,984] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| ResNet18 | teste, sensibilidade ≥ 0,85 | Especificidade | 0,897 | [0,750; 0,967] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| Diâmetro sozinho | teste, sensibilidade ≥ 0,85 | Especificidade (limiar 10,75 mm) | 0,845 | [0,721; 1,000] | `mineracao/resultados/pontos_operacao_s6/resultados.json` |
| CNN rasa | teste, faixa 6 a 20 mm (81 nódulos) | AUC-ROC | 0,927 | [0,870; 0,973] | `mineracao/resultados/faixas_tamanho_s6/resultados.json` |
| Diâmetro sozinho | teste, faixa 6 a 20 mm | AUC-ROC | 0,889 | [0,811; 0,958] | `mineracao/resultados/faixas_tamanho_s6/resultados.json` |
| CNN rasa | validação cruzada, 5 dobras por paciente | AUC média | 0,937 | desvio 0,019 | `mineracao/resultados/sprint6/metricas_por_dobra.csv` |
| ResNet18 | validação cruzada, 5 dobras por paciente | AUC média | 0,892 | desvio 0,017 | `mineracao/resultados/sprint6/metricas_por_dobra.csv` |
| CNN rasa | validação, 5 sementes no split original | AUC média | 0,890 | desvio 0,009 | `mineracao/resultados/sprint5/tabela_sementes.csv` |
| CNN rasa | validação, rótulos embaralhados | AUC média | 0,533 | — | `mineracao/resultados/estresse/resultados.json` |

As faixas abaixo de 6 mm e acima de 20 mm não aparecem porque a AUC é indefinida nelas: no teste não há nenhum nódulo maligno abaixo de 6 mm (5 nódulos, todos benignos) e acima de 20 mm todos os 25 são malignos. Isso está declarado como limitação, e não omitido.

## Instalação e ambientes

O ambiente de referência é **CPython 3.12, CPU, Windows ou Linux x86-64**. Os pins estão em [requirements.txt](requirements.txt). Eles combinam versões registradas nos experimentos com escolhas explícitas de compatibilidade; **não representam um ambiente histórico único**. A origem de cada pin e os ambientes por etapa estão em [ambientes_reproducao.md](docs/ambientes_reproducao.md).

Em um checkout de trabalho, na raiz do projeto:

Windows / PowerShell, com Python 3.12 instalado:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

Linux, com Python 3.12 instalado:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
source .venv/bin/activate
```

Nos comandos seguintes, `python` significa o executável desse ambiente. No PowerShell, pode-se usar `.\.venv\Scripts\python.exe` diretamente, sem ativar o ambiente.

A compatibilidade do pylidc 0.2.3 com Python 3.12+ foi tratada no commit [f2d4f1b](https://github.com/EduardoChiela/PI3-Grupo-1/commit/f2d4f1b0e4ae9c7035303f7ec22ae0573f6666b1): o `extrai_patches.py` restaura `SafeConfigParser` antes de importar pylidc. O diagnóstico e a orientação correspondente constam de [4e59ab9](https://github.com/EduardoChiela/PI3-Grupo-1/commit/4e59ab932de290ba80d3b767fdda8ae93241f4bb), em `selecao/verifica_espacamento.py`. Os shims de aliases antigos do NumPy também são preservados nos scripts existentes.

### Configuração do pylidc e acesso aos dados

Para consultar apenas anotações, crie `~/.pylidcrc` no Linux ou `%USERPROFILE%\pylidc.conf` no Windows:

```ini
[dicom]
warn = False
```

Para extrair imagens, acrescente `path` apontando para a raiz local dos pacientes LIDC-IDRI:

```ini
[dicom]
path = D:\lidc_idri
warn = True
```

No Linux, use o caminho correspondente do acervo. A estrutura dos subdiretórios deve seguir a [documentação do pylidc](https://pylidc.github.io/install.html). Os DICOMs não são versionados; a extração requer o acervo local. A consulta das anotações, o split e os relatórios baseados em predições salvas dispensam os 133 GB de imagens.

O `warn` do arquivo de configuração trata da localização dos DICOMs. É diferente do `verbose=False` de `cluster_annotations`, que permanece no código histórico e tem o diagnóstico explicado ao lado da chamada.

## Reprodução por etapa

**Use um checkout de trabalho.** Alguns comandos regeneram CSVs, figuras e documentos nos caminhos históricos. Preserve os artefatos congelados e confira `git diff` antes de versionar uma reexecução. As instruções de relatórios abaixo reaproveitam predições já salvas; reexecutar um treino é uma operação diferente.

### Verificação rápida, em menos de um minuto

Para quem só quer confirmar que o repositório é consistente, **sem baixar os 133 GB de DICOM e sem instalar PyTorch**. Basta `numpy`, `pandas` e `matplotlib`:

```bash
python -m mineracao.pontos_operacao
git diff --stat docs/resultados_comparacao.md
```

O primeiro comando recalcula, a partir das predições versionadas, os pontos de operação clínicos e os intervalos de confiança por bootstrap de pacientes, e reescreve a §12 de `docs/resultados_comparacao.md`. O segundo deve mostrar **nenhuma diferença**: a seção publicada é reproduzida byte a byte.

Isso é o que sustenta a afirmação de reprodutibilidade deste projeto. Os números do documento não foram digitados: eles saem dos arquivos.

Os scripts de avaliação e comparação (`pontos_operacao`, `comparacao`, `faixas_tamanho`, `relatorio_sprint5`, `relatorio_sprint6`, `comparacao_efficientnet`) **não importam PyTorch**. Só os de treino importam. A figura PNG pode sair com bytes diferentes em outra versão do matplotlib, por causa da renderização de fonte; os números em CSV, JSON e Markdown é que são a referência.

### 1. Seleção e divisão por paciente

```bash
python -c "import pylidc as pl; print(pl.query(pl.Scan).count())"
python selecao/selecao_nodulos.py
python selecao/diagnostico_agrupamentos_anomalos.py
python selecao/verifica_espacamento.py
python split_por_paciente.py
python preprocessamento/pesos_classe.py
```

A consulta deve mostrar 1018 exames. A seleção grava o CSV bruto de 751 nódulos; o diagnóstico identifica os agrupamentos anômalos; a verificação de espaçamento gera seu CSV e relatório; o split grava `selecao/nodulos_com_split.csv` e `selecao/split_por_paciente_resumo.json`. O último comando confere pacientes e imprime os pesos. O filtro dos quatro nódulos excluídos é aplicado na transformação, sem sortear um novo split.

O `verbose=False` da seleção foi mantido para preservar o procedimento que gerou o CSV congelado. Os nove casos e as decisões estão em [diagnostico_agrupamentos_anomalos.md](selecao/diagnostico_agrupamentos_anomalos.md) e [critérios de seleção](docs/criterios_selecao.md).

### 2. Transformação

Teste sintético, sem DICOM:

```bash
python -c "from transformacao.extrai_patches import teste_sintetico; teste_sintetico()"
```

O ponto de entrada atual abaixo executa o teste sintético e extrai **somente o paciente LIDC-IDRI-0082**:

```bash
python transformacao/extrai_patches.py
```

Ele exige os DICOMs desse paciente e gera `patches/patches_2_5d_0082.npz` e `transformacao/manifest_patches_0082.csv`; registra falhas em `transformacao/falhas_patches_0082.csv` quando houver. Esse exemplo não gera o NPZ completo.

Para as etapas de modelos, use os artefatos oficiais versionados:

| Entrada | Conteúdo |
|---|---|
| `patches/patches_2_5d.npz` | 747 patches, forma (N, 3, 64, 64), float16, canais axial/coronal/sagital. |
| `transformacao/manifest_patches.csv` | Identidades, rótulos e split oficial de cada patch. |

SHA-256 do NPZ usado na comparação e na Sprint 5: `31a84904c9c39c97d362c46cbfef353afaecf3f531e68a90c1bfbf51d2a73fdd`. A geração completa não é o comportamento do `__main__` atual; os critérios e a rastreabilidade da extração estão em [criterios_transformacao.md](docs/criterios_transformacao.md). Não concatene apenas o exemplo do 0082 e o trate como o conjunto oficial.

Para refazer a medição da faixa preta usando o NPZ completo:

```bash
python transformacao/mede_faixa_preta.py
```

O comando grava `transformacao/patches_faixa_preta.csv` e confere o critério de padding.

### 3. Treinamento: novas execuções separadas das históricas

Os exemplos abaixo usam o split existente, 30 épocas e seed 42 e gravam em pastas novas. Eles não solicitam nova avaliação do teste:

```bash
python -m mineracao.treino_baseline --liberado-11 --npz patches/patches_2_5d.npz --manifesto transformacao/manifest_patches.csv --epocas 30 --seed 42 --saida mineracao/resultados/reexecucao/cnn
python -m mineracao.treino_resnet --npz patches/patches_2_5d.npz --manifesto transformacao/manifest_patches.csv --descongelar layer3_layer4 --lr-backbone 0.0001 --epocas 30 --seed 42 --saida mineracao/resultados/reexecucao/resnet
```

Produzem logs, métricas e predições de validação, ROC e pesos `.pt` (ignorados pelo Git). A seleção de checkpoint desses treinos usa a validação. Fixar dependências e seed não garante reproduzir os números históricos, em particular os da ResNet.

A avaliação do teste exige a opção explícita `--avaliar-teste`, usada no protocolo histórico após congelar as decisões. Não a acrescente a uma rodada exploratória. Para a comparação publicada, prefira os CSVs já salvos.

### 4. Avaliação e interpretação com os artefatos publicados

```bash
python -m mineracao.resumo_finetuning
python -m mineracao.comparacao --baseline mineracao/resultados/baseline --resnet mineracao/resultados/resnet_s5/final --manifesto transformacao/manifest_patches.csv --saida mineracao/resultados/comparacao_s5
python -m mineracao.relatorio_sprint5
```

| Comando | O que faz / saída |
|---|---|
| `resumo_finetuning` | Lê os logs das três configurações da ResNet e gera `resnet_s5/resumo_validacao.csv`, `resumo_validacao.md` e `escolha_validacao.json`. |
| `comparacao` | Confere CSVs de teste contra os logs, calcula ICs e testes pareados; grava tabela, JSON, CSV alinhado e ROC em `comparacao_s5/`. Não treina nem prevê. |
| `relatorio_sprint5` | Confere os hashes e as AUCs das sementes/dobras salvas e regenera tabelas, seção e documentação da Sprint 5, sem abrir o NPZ. |

A comparação deve apontar para `resnet_s5/final`. O padrão `resnet/` do script corresponde ao experimento antigo com backbone congelado.

### 5. Variabilidade, CV e testes de estresse

Conferência do desenvolvimento sem iniciar treinos:

```bash
python -m mineracao.experimentos_sprint5 --etapa verificar
```

As etapas `sementes` e `cv` desse módulo executam novos treinos e gravam nos diretórios da Sprint 5; suas guardas recusam mistura de configurações ou ambientes. Para reproduzir os números entregues, use `relatorio_sprint5` sobre os artefatos salvos. As fontes históricas também estão em `mineracao/resultados/sprint5/codigo_executado/`.

O teste de estresse é uma execução separada, com treinos de rótulos embaralhados e análise por tamanho. Para iniciá-lo conscientemente em um checkout de trabalho:

```bash
python -m mineracao.teste_estresse --npz patches/patches_2_5d.npz --manifesto transformacao/manifest_patches.csv --predicoes mineracao/resultados/comparacao_s5/predicoes_teste_pareadas.csv --saida mineracao/resultados/reexecucao/estresse
```

Grava `log_estresse.txt` e `resultados.json` na saída escolhida. Os resultados históricos e a distinção entre controle, embaralhamento e avaliação por tamanho estão nas seções 8–11 de [resultados_comparacao.md](docs/resultados_comparacao.md).

A validação cruzada da ResNet é conferida e seu relatório regenerado por:

```bash
python -m mineracao.experimentos_sprint6 --etapa verificar
python -m mineracao.relatorio_sprint6
```

A etapa `--etapa resnet` inicia cinco treinos de 30 épocas nas dobras congeladas; a verificação e o relatório são operações distintas dessa etapa.

### 6. Pontos de operação, faixas de tamanho e análise de erro

Os três comandos abaixo só leem predições já salvas. Não treinam, não preveem e não escolhem limiar.

```bash
python -m mineracao.pontos_operacao
python -m mineracao.faixas_tamanho
python -m mineracao.analise_erros_baseline
```

| Comando | O que faz / saída |
|---|---|
| `pontos_operacao` | Sensibilidade com especificidade fixada em 0,90 e especificidade com sensibilidade fixada em 0,85, para a CNN rasa, a ResNet18 e o piso do diâmetro, com IC 95% por paciente. Grava `pontos_operacao_s6/resultados.json` e `secao_resultados.md`, e regenera a §12 de `resultados_comparacao.md`. |
| `faixas_tamanho` | Composição e desempenho nas faixas < 6, 6 a 20 e > 20 mm, e o teste de DeLong da CNN rasa contra o piso do diâmetro. Grava `faixas_tamanho_s6/resultados.json`. |
| `analise_erros_baseline` | Abre os 11 erros da CNN rasa no teste, com diâmetro, malignidade mediana e recorte de cada um. Grava `interpretacao/tabela_erros_baseline.csv` e as figuras correspondentes. A geração dos recortes exige o `patches/patches_2_5d.npz`. |

### 7. EfficientNet-B0

```bash
python -m mineracao.resumo_efficientnet
python -m mineracao.comparacao_efficientnet
```

| Comando | O que faz / saída |
|---|---|
| `resumo_efficientnet` | Lê os logs das configurações da EfficientNet-B0 e grava `efficientnet_s6/resumo_validacao.csv`, `resumo_validacao.md` e `escolha_validacao.json`. |
| `comparacao_efficientnet` | Compara a configuração selecionada contra a CNN rasa e a ResNet18 no teste, com IC 95% e testes pareados por paciente. Grava `efficientnet_s6/comparacao_pareada.json`. |

O treino novo fica em `mineracao/treino_efficientnet.py` e a avaliação de teste em `mineracao/avaliar_efficientnet.py`, com a mesma regra dos demais: a avaliação do teste exige opção explícita.

## Equipe e papéis

| Integrante | GitHub | Papel principal |
|---|---|---|
| Áquila Micael Brugge Begozzi | [@AquilaMicael97](https://github.com/AquilaMicael97) | Coordenação do grupo, revisão das pull requests, protocolo de avaliação, introdução e discussão do relatório |
| Eduardo Chiela | [@EduardoChiela](https://github.com/EduardoChiela) | Dono do repositório, modelos e protocolo de treino (ResNet18 e EfficientNet-B0) |
| Leticia Victoria | [@Levicky06](https://github.com/Levicky06) | Revisão de literatura e trabalhos relacionados |
| Luiz Wessel | [@Wessel2007](https://github.com/Wessel2007) | Seleção dos nódulos (com William Ames), auditoria do acervo, comparação pareada entre modelos, testes de estresse, pontos de operação clínicos, desempenho por faixa de tamanho, execução dos treinos da EfficientNet-B0 e seção de resultados |
| Rafael Casarin | [@Rafael-Casarin](https://github.com/Rafael-Casarin) | Pré-processamento, divisão por paciente, transformação 2.5D, protocolo de avaliação, validação cruzada agrupada por paciente das duas redes e documentação de reprodução |
| William Ames | [@Willames94](https://github.com/Willames94) | Seleção dos nódulos (com Luiz Wessel), critério de rótulo e análise de erro |

Os papéis acima descrevem a responsabilidade principal de cada um; as atribuições por entrega estão nas issues de cada sprint. Toda entrega passou por pull request com revisão obrigatória de um code owner antes do merge, conforme [.github/CODEOWNERS](.github/CODEOWNERS).

## Requisitos e decisões de arquitetura

**[Requisitos do sistema](docs/requisitos.md)** — os 26 requisitos funcionais, não funcionais e de domínio, cada um com prioridade, situação e evidência.

**Decisões de arquitetura (ADRs):**

| ADR | Decisão |
|---|---|
| [0001](docs/adr/0001-pipeline-de-etapas-sem-aplicacao-web.md) | Pipeline de etapas em scripts versionados, sem aplicação web |
| [0002](docs/adr/0002-python-pytorch-e-pylidc.md) | Python 3.12 com PyTorch, pylidc e execução em CPU |
| [0003](docs/adr/0003-arquivos-versionados-como-persistencia.md) | Arquivos versionados no Git como persistência, sem banco de dados |
| [0004](docs/adr/0004-representacao-2-5d.md) | Representação 2.5D de três planos em vez de 2D ou 3D |
| [0005](docs/adr/0005-divisao-por-paciente-e-teste-aberto-uma-vez.md) | Divisão por paciente e teste aberto uma única vez por modelo |
| [0006](docs/adr/0006-rotulo-por-mediana-com-exclusao-da-nota-3.md) | Rótulo pela mediana dos radiologistas, com exclusão da nota 3 |
| [0007](docs/adr/0007-piso-do-diametro-como-referencia-obrigatoria.md) | Piso do diâmetro como referência obrigatória de comparação |
| [0008](docs/adr/0008-gestao-em-github-projects-em-vez-de-trello.md) | Gestão em GitHub Projects em vez de Trello |

## Documentação e responsabilidades

| Documento | Assunto |
|---|---|
| [Critérios de seleção](docs/criterios_selecao.md) | Filtros, rótulos, exclusões, comparação com o LUNA16 e ameaças. |
| [Critérios de transformação](docs/criterios_transformacao.md) | ROI, reamostragem, canais 2.5D, janela HU e faixa preta. |
| [Critérios de mineração](docs/criterios_mineracao.md) | Arquiteturas, augmentation, treinamento e decisões. |
| [Protocolo de avaliação](docs/protocolo_avaliacao.md) | Métricas, thresholds, ICs e validação das predições. |
| [Ambientes de reprodução](docs/ambientes_reproducao.md) | Pins, evidências históricas e limites de reexecução. |

As responsabilidades por entrega ficam nas issues atribuídas de cada sprint. O `split_por_paciente.py` permanece na raiz para preservar os caminhos existentes.

## Fonte e licença dos dados

LIDC-IDRI, *The Cancer Imaging Archive*, CC BY 3.0: Armato SG et al. (2011), *The Lung Image Database Consortium (LIDC) and Image Database Resource Initiative (IDRI): a completed reference database of lung nodules on CT scans*, Medical Physics, 38(2), 915–931.

As anotações e manifestos são públicos e anonimizados. Os DICOMs não são incluídos neste repositório; `.gitignore` cobre imagens médicas, dados locais e pesos de modelos.
