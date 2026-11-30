# 0006 - Rótulo pela mediana dos radiologistas, com consenso mínimo de três e exclusão da nota 3

Status: Aceito
Data: 2026-09-19

## Contexto

A LIDC-IDRI não tem uma coluna de resposta certa. Cada exame foi lido por quatro
radiologistas torácicos de forma independente, e cada um atribuiu a cada nódulo uma nota
de malignidade de 1 a 5. O consenso nunca foi forçado: quem discordou seguiu discordando,
e a discordância está registrada.

Isso significa que o rótulo binário de benigno ou maligno **não existe no dado**. Ele é
uma regra que quem usa a base precisa definir, e essa regra muda o problema.

Três questões precisavam de decisão: quantos radiologistas precisam ter visto o nódulo
para ele entrar; como transformar quatro notas em um rótulo; e o que fazer com a nota 3,
que significa exatamente "não sei".

## Decisão

**Consenso mínimo de três radiologistas.** Nódulos vistos por um ou dois leitores saem.
Isso reduz de 2.291 agrupamentos para 1.192 nódulos.

**Rótulo pela mediana das notas.** Mediana acima de 3 é maligno, abaixo de 3 é benigno.

**Nódulos com mediana exatamente 3 são excluídos.** São 441 nódulos, e saem porque a nota
3 é a declaração de incerteza do radiologista. Forçá-los para um dos lados inventaria uma
resposta que o especialista se recusou a dar.

Restam 751 nódulos, que viram 747 após duas exclusões técnicas documentadas
(agrupamento instável e falha de espaçamento na janela).

## Consequências

**Melhora.** O rótulo é defensável e reproduzível: qualquer pessoa aplica a mesma regra e
chega aos mesmos 747 nódulos. A exclusão da nota 3 evita treinar o modelo contra um
rótulo que os próprios especialistas não sustentam.

**Piora, e é a limitação mais importante do trabalho.** Excluir a mediana 3 e exigir três
leitores remove justamente os casos difíceis. O conjunto resultante é **mais fácil** que a
LIDC-IDRI completa, e os números não são diretamente comparáveis aos de trabalhos que
usam outros critérios. Essa ressalva aparece obrigatoriamente em toda comparação com a
literatura, na seção 6 de `docs/resultados_comparacao.md`.

**Efeito colateral que só apareceu na análise de erro.** Os casos removidos são
desproporcionalmente os nódulos pequenos, que são onde os radiologistas mais discordam.
O conjunto de teste ficou sem nenhum maligno abaixo de 6 mm, de modo que a sensibilidade
em nódulo pequeno, que é o caso mais importante para diagnóstico precoce, **não pode ser
medida neste trabalho**. Está registrado na seção 5.4 de `docs/requisitos.md`.

**Confirmação posterior.** A análise individualizada dos 11 erros do baseline mostrou que
os 3 malignos perdidos têm todos mediana 3,5, que é a nota mais baixa ainda classificada
como maligna, e que dos 36 malignos com mediana acima de 3,5 nenhum foi perdido. O modelo
erra exatamente na fronteira que esta decisão criou.
