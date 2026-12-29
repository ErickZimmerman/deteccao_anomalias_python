# Detecção de fraudes em cartões de crédito

**Erick Zimmermann · Desafio DIO · Python e aprendizado de máquina**

O Random Forest enviou **79 transações para revisão** no teste. Dessas, 71 eram fraudes e 8 eram compras legítimas. Outras 24 fraudes passaram sem alerta.

## O que a acurácia esconde

Das 284.807 transações originais, 492 eram fraudulentas (0,173%). Aprovar tudo daria 99,827% de acurácia e deixaria passar todas as fraudes. Por isso, avaliei quantas fraudes foram encontradas (recall), quantos alertas estavam corretos (precisão) e a média harmônica dessas medidas (F1).

## Como reproduzir

Abra [fraudes.ipynb](fraudes.ipynb) para ver as saídas. Para executar, envie o notebook ao [Google Colab](https://colab.research.google.com/) e selecione **Ambiente de execução → Executar tudo**. O pandas lê a [base do TensorFlow](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv) diretamente pela URL. O CSV fica fora do repositório.

Para reproduzir localmente em Python 3.12, use um ambiente virtual, execute `python -m pip install -r requirements.txt` e abra o notebook com `jupyter lab`. As versões do Colab podem produzir pequenas diferenças.

## Preparação e seleção

Não havia valores ausentes. Removi 1.081 repetições exatas antes da divisão para evitar cópias entre treino, validação e teste. Restaram 283.726 registros. Sem identificador de compra, essa decisão pode excluir eventos legítimos idênticos.

Mantive Time e V1 a V28, substituí Amount por log(1 + Amount) e separei Class como alvo. Fiz divisões estratificadas de aproximadamente 60%, 20% e 20%, com semente 42. O StandardScaler foi ajustado dentro dos pipelines.

Comparei uma regressão logística simples, uma ajustada por GridSearchCV com três dobras e seleção por recall, um Random Forest com pesos balanceados e um XGBoost com peso positivo proporcional ao desbalanceamento do treino.

A busca da logística escolheu C = 0,1 e pesos balanceados. Para escolher entre modelos e limiares, usei o maior F1 na validação, pois não havia custos definidos para os dois tipos de erro. O Random Forest a 0,3 venceu com F1 de 0,8804. Mantive essa escolha no teste.

## Resultados no teste · 95 fraudes em 56.746 transações

| Modelo | Limiar | Recall | Precisão | F1 | Fraudes detectadas | Alarmes falsos |
|---|---:|---:|---:|---:|---:|---:|
| Logística | 0,5 | 0,5895 | 0,8615 | 0,7000 | 56 | 9 |
| Logística | 0,3 | 0,6421 | 0,8472 | 0,7305 | 61 | 11 |
| Logística CV | 0,5 | 0,8737 | 0,0499 | 0,0945 | 83 | 1579 |
| Logística CV | 0,3 | 0,8737 | 0,0254 | 0,0493 | 83 | 3187 |
| Random Forest | 0,5 | 0,7053 | 0,9437 | 0,8072 | 67 | 4 |
| Random Forest | 0,3 | 0,7474 | 0,8987 | 0,8161 | 71 | 8 |
| XGBoost | 0,5 | 0,8000 | 0,6441 | 0,7136 | 76 | 42 |
| XGBoost | 0,3 | 0,8316 | 0,4247 | 0,5623 | 79 | 107 |

Ao reduzir o corte do Random Forest, a fila passou de 71 para 79 alertas. Das oito revisões adicionais, quatro revelaram fraudes. Na logística ajustada, a mesma mudança acrescentou 1.608 alarmes falsos sem recuperar nenhuma fraude adicional.

O XGBoost obteve AP de 0,7992, ligeiramente acima do Random Forest (0,7948). A AP resume a curva precisão–recall ao longo dos cortes. O F1 mede uma decisão específica. Isso explica por que os dois critérios podem indicar vencedores diferentes.

## O que pesou nos alertas

Na amostra aleatória de 512 transações, V14, V12 e V4 tiveram os maiores valores médios absolutos de SHAP. O notebook também verifica se as contribuições somadas ao valor de base reproduzem cada escore.

- **Fraude detectada, índice 116139.** V14 (+0,126), V10 (+0,106) e V12 (+0,092) elevaram o escore até 0,887 em conjunto com as demais variáveis.
- **Alarme falso, índice 10620.** V14 (+0,110) também favoreceu o alerta. V26 e V27 compensaram parte do aumento. O escore de 0,537 passou pelos dois cortes.

Como V1 a V28 são componentes de PCA, esses sinais explicam a decisão matemática. Não permitem atribuir a fraude a um comportamento específico.

## O que acrescentei ao roteiro da aula

Separei uma validação exclusiva, tratei duplicatas antes da divisão, comparei os dois limiares em todos os pipelines e confrontei um acerto com um erro usando SHAP. Também medi o volume adicional de revisões. A divisão aleatória mistura períodos e há apenas 95 fraudes no teste. Antes de usar esse corte em produção, avaliaria um período futuro e estimaria o custo dos erros.
