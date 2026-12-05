# Requisitos do sistema

Este documento é a **fonte única** dos requisitos do projeto. A página
[Requisitos Projeto Integrador III](https://github.com/EduardoChiela/PI3-Grupo-1/wiki/Requisitos-Projeto-Integrador-III)
do wiki aponta para cá.

Os requisitos foram levantados no início do projeto pensando no **produto completo**: um
sistema web que um médico usaria no dia a dia. O que foi construído neste semestre é o
**núcleo técnico** desse sistema, que é o modelo que recebe um nódulo pulmonar já
localizado em tomografia e diz se ele parece benigno ou maligno. A decisão de construir
só o núcleo está registrada no [ADR 0001](adr/0001-pipeline-de-etapas-sem-aplicacao-web.md).

Por isso cada requisito aparece com três informações: a **prioridade**, a **situação** e
a **evidência**.

## Como ler a prioridade e a situação

**Prioridade.** A lista original não trazia prioridade. Ela foi atribuída na revisão da
Sprint 6, olhando para o produto inteiro, e não para o que coube no semestre:

- **Alta** — sem isso o sistema não cumpre seu propósito clínico.
- **Média** — necessário para o produto funcionar na prática, mas não define o propósito.
- **Baixa** — desejável, acessório ou dependente de integração externa.

**Situação.**

- **Atendido** — feito, com evidência no repositório.
- **Atendido em parte** — feito um pedaço; a observação diz qual.
- **Não atendido** — estava previsto para este semestre e não foi feito.
- **Fora do escopo do PI3** — depende da aplicação web, que não foi construída.

---

## 1. Requisitos funcionais (RF)

| ID | Requisito | Prioridade | Situação | Observação |
|---|---|---|---|---|
| RF01 | O sistema deve permitir cadastro e autenticação de médicos e especialistas. | Média | Fora do escopo do PI3 | Não existe aplicação com usuários. |
| RF02 | O sistema deve realizar triagem inicial de situações de emergência. | Baixa | Fora do escopo do PI3 | Depende do cadastro de paciente e do fluxo de atendimento. |
| RF03 | O sistema deve permitir o envio de exames de tomografia para processamento. | Alta | Atendido em parte | Os exames entram no modelo por script, a partir da LIDC-IDRI. Não há tela de envio. |
| RF04 | O sistema deve disponibilizar relatórios com informações do paciente e dos exames. | Média | Fora do escopo do PI3 | Não há prontuário nem dados de paciente no sistema. |
| RF05 | O modelo deve analisar o exame e indicar alterações, com percentual de confiabilidade. | Alta | Atendido em parte | O modelo devolve a probabilidade de malignidade de cada nódulo. Não localiza o nódulo: recebe o recorte já localizado. A detecção não foi construída. |
| RF06 | O sistema deve oferecer um chat com IA para consulta sobre os achados. | Baixa | Fora do escopo do PI3 | Não foi iniciado. |
| RF07 | O sistema deve apresentar a justificativa dos fatores considerados na análise. | Alta | **Não atendido** | Seria o Grad-CAM, mapas que mostram onde o modelo olhou. Estava previsto e não foi feito. Hoje o modelo entrega um número sem mostrar o porquê. |
| RF08 | O sistema deve classificar os resultados entre benigno e maligno e, quando aplicável, indicar o estágio. | Alta | Atendido em parte | A classificação binária foi feita e medida. O estágio não é possível a partir do recorte de um nódulo: depende de tamanho do tumor no corpo, linfonodos e metástase. |
| RF09 | O sistema deve armazenar os resultados das análises para consulta posterior. | Média | Atendido em parte | Todo resultado fica versionado em `mineracao/resultados/` (CSV, JSON, logs e figuras). Não há banco nem consulta por paciente. Ver [ADR 0003](adr/0003-arquivos-versionados-como-persistencia.md). |
| RF10 | O sistema deve disponibilizar histórico de exames com filtro e busca. | Baixa | Fora do escopo do PI3 | Depende do banco e da interface. |
| RF11 | O sistema deve permitir a consulta detalhada de um exame. | Baixa | Fora do escopo do PI3 | Depende da interface. |

## 2. Requisitos não funcionais (RNF)

| ID | Requisito | Prioridade | Situação | Observação |
|---|---|---|---|---|
| RNF01 | Interface intuitiva para profissionais de saúde. | Média | Fora do escopo do PI3 | Não há interface para avaliar. |
| RNF02 | Compatibilidade com Chrome, Firefox, Edge, Opera e Brave. | Baixa | Fora do escopo do PI3 | Não há interface para testar. |
| RNF03 | Dados de paciente tratados como sensíveis, com acesso restrito a usuários autenticados. | Alta | Atendido em parte | A LIDC-IDRI é pública e anonimizada na origem, e o repositório só guarda identificadores do tipo `LIDC-IDRI-0003`. O controle de acesso não existe porque não existem usuários. |
| RNF04 | Disponibilidade 24 horas por dia. | Baixa | Fora do escopo do PI3 | Não há serviço no ar. |
| RNF05 | Tempo de resposta de até 30 minutos por análise completa. | Média | **Não atendido** | O tempo de ponta a ponta a partir do DICOM não foi medido. A classificação em si, com o recorte pronto, leva segundos. |
| RNF06 | Taxa de erro igual ou inferior a 10%. | Alta | Atendido em parte | Ver a nota 4.2. O modelo cumpre a meta na classe maligna e não cumpre na benigna. |
| RNF07 | Arquitetura expansível para diferentes hospitais. | Baixa | Fora do escopo do PI3 | Não há arquitetura de serviço. |
| RNF08 | Documentação adequada, arquitetura organizada e código estruturado. | Média | Atendido | Código dividido por módulo, documentação em `docs/`, revisão obrigatória por pull request (`.github/CODEOWNERS`), sementes fixas e SHA-256 dos dados registrado em cada log. |

## 3. Requisitos de domínio (RD)

| ID | Requisito | Prioridade | Situação | Observação |
|---|---|---|---|---|
| RD01 | Validação do CRM e da especialidade do médico. | Média | Fora do escopo do PI3 | Depende do cadastro. |
| RD02 | Histórico clínico organizado cronologicamente. | Baixa | Fora do escopo do PI3 | Depende do banco. |
| RD03 | Os modelos não devem ser usados para decisão clínica real. | Alta | Atendido | Declarado em todos os documentos do projeto. Nada foi usado com paciente real. |
| RD04 | As imagens devem ser recebidas e processadas no padrão DICOM. | Alta | Atendido | As imagens vêm de exames DICOM da LIDC-IDRI, lidos com pylidc. Ver [ADR 0002](adr/0002-python-pytorch-e-pylidc.md). |
| RD05 | Integração com notificação compulsória às autoridades de saúde. | Baixa | Fora do escopo do PI3 | Depende de integração externa. |
| RD06 | Proteção e anonimização dos dados de identificação do paciente. | Alta | Atendido | A base é pública e anonimizada na origem. O projeto não gera exportação com dado de paciente. |
| RD07 | Avaliação com métricas clínicas, com referência de sensibilidade acima de 90% para nódulos maiores que 4 mm. | Alta | Atendido na parte da sensibilidade | No teste o modelo acertou 94,3% dos malignos (50 de 53), e o menor nódulo do teste tem 4,83 mm. Ver a ressalva na nota 4.1. A parte dos falsos positivos não pode ser julgada porque o requisito não diz qual taxa é aceitável. |

## 4. Notas sobre requisitos que não se verificam direto

### 4.1 O que os 94,3% do RD07 não mostram

O número sozinho dá a impressão de que o modelo acerta 94,3% dos malignos em qualquer
tamanho, inclusive nos pequenos. Não é o que os dados permitem dizer.

Os 111 nódulos de teste, por faixa de tamanho:

| Faixa | Nódulos | Malignos |
|---|---:|---:|
| Abaixo de 6 mm | 5 | nenhum |
| De 6 a 20 mm | 81 | 28 |
| Acima de 20 mm | 25 | 25 |

Todos os 53 malignos do teste têm 6 mm ou mais. Abaixo de 6 mm existem só 5 nódulos, e os
cinco são benignos. **Não dá para calcular sensibilidade em nódulo pequeno**, porque não
há nenhum caso maligno nessa faixa.

A causa não é o modelo, é o critério de seleção do próprio grupo: exigir três
radiologistas e excluir a mediana 3 remove justamente os casos pequenos e duvidosos, que
são onde os leitores mais discordam. Ver o
[ADR 0006](adr/0006-rotulo-por-mediana-com-exclusao-da-nota-3.md).

O RD07 segue atendido no que pede literalmente. Mas quem ler o número esperando saber
como o modelo se comporta em nódulo pequeno não encontra resposta aqui, e nódulo pequeno
é o caso mais importante para diagnóstico precoce.

**O intervalo de confiança também precisa ser declarado.** A sensibilidade de 0,943 vem com
IC 95% de [0,878; 1,000], calculado por bootstrap de pacientes (§3 de
`docs/resultados_comparacao.md`). A estimativa pontual passa dos 90% que o RD07 pede, mas o
limite inferior fica abaixo. Com 53 malignos no teste, o dado não sustenta afirmar que a
meta foi batida com folga.

### 4.2 O RNF06 e o problema de escrita dele

Este foi o único requisito que mostrou um defeito de redação quando a equipe tentou
verificá-lo. Ele diz "taxa de erro igual ou inferior a 10%", mas não diz erro de quê.
Dependendo da leitura, o mesmo modelo passa ou não passa:

- **Erro geral:** 11 erros em 111 nódulos, ou 9,9%. Passa, por pouco.
- **Erro por classe**, que é a leitura que importa em saúde: 5,7% nos malignos (passa) e
  13,8% nos benignos (não passa).

A equipe entende que a segunda leitura é a correta, porque uma média geral esconde
justamente o tipo de erro que se quer controlar. O RNF06 fica declarado como **atendido em
parte**: o modelo marca como suspeito um número de nódulos benignos maior do que o
requisito permitia, o que levaria a exames de acompanhamento desnecessários.

**Trocar o limiar não resolve.** A maior sensibilidade que a CNN alcança no teste mantendo
especificidade de pelo menos 0,90 é 0,811 (§12.2 de `docs/resultados_comparacao.md`), o que
dá 18,9% de erro na classe maligna. Não existe ponto de operação nesta curva que deixe o
erro em até 10% nas duas classes ao mesmo tempo. A limitação é do modelo e do tamanho do
conjunto de teste, não da escolha do limiar.

## 5. Resumo

| Categoria | Alta | Média | Baixa | Total |
|---|---:|---:|---:|---:|
| Funcionais (RF) | 4 | 3 | 4 | 11 |
| Não funcionais (RNF) | 2 | 3 | 3 | 8 |
| Domínio (RD) | 4 | 1 | 2 | 7 |
| **Total** | **10** | **7** | **9** | **26** |

| Situação | Quantidade | Quais |
|---|---:|---|
| Atendido | 4 | RNF08, RD03, RD04, RD06 |
| Atendido na parte da sensibilidade | 1 | RD07 |
| Atendido em parte | 6 | RF03, RF05, RF08, RF09, RNF03, RNF06 |
| **Não atendido** | 2 | RF07 (Grad-CAM), RNF05 (tempo de ponta a ponta) |
| Fora do escopo do PI3 | 13 | RF01, RF02, RF04, RF06, RF10, RF11, RNF01, RNF02, RNF04, RNF07, RD01, RD02, RD05 |

## 6. O que aprendemos sobre a nossa própria lista

Levantar os requisitos e depois conferir um por um mostrou três coisas que valem
registrar:

**A lista foi escrita para o produto inteiro, não para o semestre.** Dos 26 requisitos, 13
estão marcados como fora do escopo porque dependem de uma aplicação web que nunca entrou
no planejamento das sprints, e um décimo quarto (RNF05, tempo de ponta a ponta) só
poderia ser medido com ela de pé. Eles não estão
errados, só não eram para agora. Separar desde o início o que é desta etapa e o que é de
etapa futura teria tornado o acompanhamento mais honesto.

**Requisito sem número não dá para verificar.** O RNF06 e o RD07 falam de "taxa de erro" e
de "taxa aceitável de falsos positivos" sem dizer qual número e sobre qual métrica. Na
hora de conferir foi preciso escolher a interpretação, e isso é sinal de requisito mal
escrito, não de modelo bom ou ruim.

**Um requisito pode ser impossível e ninguém percebe na hora.** O RF08 pede o estágio da
doença. Isso não sai de um recorte de nódulo, por melhor que o modelo fique. Era uma
expectativa sobre o que a IA faz, não um requisito viável.

Para a continuação do trabalho, a sugestão é reescrever a lista em duas partes, uma do
modelo e outra da aplicação, e colocar número e métrica em todo requisito que fale de
desempenho.
