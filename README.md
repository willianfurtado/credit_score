# Previsão de escore de crédito com regressão linear

Modelo que estima o escore de crédito de clientes a partir de dados
demográficos, patrimoniais e de renda.

## Dados
Planilha `dados_credito.xlsx`, com 10.476 registros e 17 colunas. A variável alvo é `SCORE`.

## Etapas
1. Remoção do código do cliente
2. Preenchimento dos salários ausentes com a mediana
3. Remoção de outliers em quantidade de filhos (mais de 4)
4. Análise exploratória
5. Criação da faixa etária e codificação das categorias (`LabelEncoder`)
6. Divisão em treino e teste (80/20, `random_state=42`)
7. Normalização (`MinMaxScaler`) e regressão linear

## Resultados no teste
| Métrica | Valor |
|---|---|
| R² | 0,794 |
| MSE | 154,17 |
| RMSE | 12,42 |

## Como executar
O notebook foi feito no Google Colab. Coloque a planilha na raiz do
seu Google Drive e execute `credit_score.ipynb` em ordem.
