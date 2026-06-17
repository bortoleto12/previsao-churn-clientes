# Previsão de Churn de Clientes Bancários

Modelo de ML para identificar clientes com risco de abandono em instituição financeira.

## Resultados
| Modelo | AUC-ROC | Accuracy |
|--------|---------|----------|
| Random Forest | 0.8525 | 86% |
| XGBoost | 0.8392 | 85% |

## Principais insights
- **Idade** é o fator mais importante para prever churn
- Clientes que saíram tinham em média 9 anos a mais
- Saldo e score de crédito também influenciam significativamente

## Como rodar
```bash
pip install -r requirements.txt
jupyter notebook churn_analysis.ipynb
```

## Stack
Python · scikit-learn · XGBoost · Pandas · Seaborn · Matplotlib
