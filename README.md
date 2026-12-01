# Previsão de rendimento de safra com Machine Learning

**Análise exploratória, clusterização e cinco modelos de regressão para prever o rendimento de quatro culturas a partir de clima e solo. O melhor modelo (Random Forest) chegou a R² 0,995 no teste e 0,985 na validação cruzada. Inclui estimativa de custo para servir o modelo na AWS.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## ✨ Destaques

- **EDA completa:** distribuições, correlações e rendimento por cultura (cacau, dendê, arroz e borracha).
- **Clusterização K-Means** com método do cotovelo, visualização em PCA e detecção de outliers por IQR.
- **Cinco modelos comparados** com MAE, RMSE, R² e validação cruzada de 5 folds.
- **Decisão de arquitetura em nuvem:** EC2 em São Paulo (US$ 6,13/mês) escolhida em vez da Virgínia (US$ 3,80/mês) por causa da LGPD e da latência para os sensores de campo.

## 📈 Resultados

| Modelo | MAE | RMSE | R² (teste) | R² (CV 5 folds) |
|---|---|---|---|---|
| **Random Forest** | **2.586** | **4.459** | **0,995** | **0,985** |
| Árvore de Decisão | 3.017 | 5.086 | 0,993 | 0,975 |
| Gradient Boosting | 3.058 | 5.181 | 0,993 | 0,982 |
| KNN | 28.504 | 35.676 | 0,672 | 0,454 |
| Regressão Linear | 53.724 | 65.365 | -0,102 | -0,028 |

O R² alto dos modelos de árvore vem em boa parte de a cultura explicar sozinha a maior parte da variação do rendimento. A regressão linear falha porque a relação entre clima e rendimento muda de cultura para cultura.

## 🔧 Como executar

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pedromoreira427/farmtech-crop-yield-ml/blob/main/crop_yield_analysis.ipynb)

1. Abra `crop_yield_analysis.ipynb` no Colab (ou localmente com `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`).
2. O notebook lê o `crop_yield.csv` local ou baixa direto deste repositório; não precisa montar o Drive.
3. Execute as células em ordem.

## 📁 Arquivos

- `crop_yield_analysis.ipynb`: notebook com EDA, clusterização e modelos
- `crop_yield.csv`: dataset (precipitação, umidade específica e relativa, temperatura e rendimento)
- `assets/aws_custo_*.jpeg`: estimativas da AWS Pricing Calculator

---

## 🎓 Contexto acadêmico

Projeto do curso de Inteligência Artificial da FIAP (FarmTech Solutions, Fase 5). Coordenador: André Godoi.

Vídeos: [Machine Learning](https://youtu.be/b3dY15Qy7i0) · [Custos AWS](https://youtu.be/YU79-mJUoQU)

## 👤 Autor

**Pedro Gustavo França Moreira** · [LinkedIn](https://www.linkedin.com/in/pedrogu-moreira) · [GitHub](https://github.com/pedromoreira427)

## 📄 Licença

Código sob licença [MIT](LICENSE).
