# Experimento de ML – California Housing

**Aluno:** Michael Henrique Araújo Monteiro

## 1. Métricas do baseline
- R²: 0.8051
- RMSE: 0.5053

## 2. Modelo otimizado
- Parâmetros: {'max_depth': None, 'min_samples_leaf': 3, 'n_estimators': 100}
- R²: 0.8037
- RMSE: 0.5072

## 3. Comparação
- Redução do RMSE: -0.37% (negativo indica aumento do erro).
- Modelo selecionado pela validação cruzada: Otimizado.

## 4. Feature Importance
- Variável mais importante: MedInc (0.5460).
- Importância preditiva não implica causalidade.

## 5. Próximos passos
- Preparar a API da Aula 10 com modelo_california_aula9.pkl.
- Ordem das features: MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude.
- Versão do scikit-learn: 1.6.1.
