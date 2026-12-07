# 📦 Supply Chain Analytics: Previsão de Riscos e Atrasos Logísticos

## 🎯 1. Visão Geral do Projeto
Este projeto de **Data Mining e Machine Learning** tem como objetivo analisar a cadeia de suprimentos da base **DataCo Smart Supply Chain**, aplicando técnicas estatísticas e preditivas em Python para antecipar riscos de atrasos em entregas e otimizar processos logísticos e operacionais.

---

## 🛠️ 2. Stack Tecnológica
* **Linguagem:** Python 3
* **Ambiente:** Google Colab / Jupyter Notebook
* **Bibliotecas Principais:** `pandas`, `NumPy`, `scikit-learn`, `Matplotlib`, `Seaborn`, `mlxtend`
* **Visualização de Resultados:** Microsoft Power BI

---

## 📈 3. Ingestão e Inspeção Inicial dos Dados
A base de dados utilizada contém **180.519 registros e 53 variáveis** estruturadas cobrindo transações comerciais, datas de envio real vs agendado e status de entrega.

![Ingestão de Dados](images/01_ingestao_dados.png)

---

## 📊 4. Análise Exploratória de Dados (EDA)

A análise da variável alvo (`Late_delivery_risk`) revelou um cenário crítico de ineficiência operacional na cadeia de suprimentos:

* **Desequilíbrio Operacional:** **54,83%** dos pedidos (98.977 registros) apresentam risco real de atraso, contra **45,17%** (81.542 registros) entregues dentro do prazo.
* **Gargalo nos Fretes Expressos:** Ao cruzar o risco com a modalidade de envio (`Shipping Mode`), identificou-se que a categoria **First Class** concentra uma taxa de risco de **95,32%**, evidenciando falhas severas no cumprimento de SLAs prioritários. Em contrapartida, a modalidade **Standard Class** apresenta a maior previsibilidade, com **61,93%** das entregas sem risco.

![Análise Exploratória - Risco de Atraso](images/02_eda_risco_atraso.png)

---

## 🧹 5. Limpeza de Dados e Engenharia de Features

Para garantir a integridade estatística do modelo preditivo e evitar *Data Leakage* (vazamento de informações futuras que não existem no momento do despacho), a base passou por um rigoroso processo de higienização, reduzindo a dimensionalidade de **53 para 28 variáveis** sem perda de registros (180.519 linhas mantidas e 0 valores nulos):

* **Prevenção de Data Leakage:** Remoção de variáveis conhecidas apenas após o envio ou entrega (`Days for shipping (real)`, `Delivery Status`, `Order Status`, `shipping date`).
* **Tratamento de Nulos e Privacidade (LGPD):** Descarte de colunas inviáveis (`Product Description` com 100% de nulos e `Order Zipcode` com 86,2% de nulos) e remoção de dados pessoais sensíveis (e-mails, senhas, endereços exatos) e identificadores únicos (IDs).
* **Eliminação de Redundâncias:** Remoção de colunas financeiras espelhadas para evitar multicolinearidade.
* **Engenharia de Features Temporais:** Extração de `Order_Month` (mês), `Order_DayOfWeek` (dia da semana) e `Order_Hour` (hora do pedido) a partir do timestamp original para capturar gargalos operacionais de virada de turno e fins de semana.

---

## 🤖 6. Pré-processamento e Modelagem Preditiva (Baseline vs. Gradient Boosting)

Para preparar os dados para os algoritmos de classificação sem introduzir vazamento de dados (*Data Leakage*), foi estruturado um pipeline de transformação ajustado exclusivamente sobre o conjunto de treino:

- **Redução de Ruído Geográfico:** Exclusão de colunas de altíssima cardinalidade (`Order City`, `Order State`, `Order Country` e `Customer City`) para evitar explosão de dimensionalidade e *overfitting*, mantendo níveis agregados (`Market` e `Order Region`).
- **Divisão Estratificada (Train/Test Split):** Separação em **80% treino** (`144.415` registros) e **20% teste** (`36.104` registros), preservando a proporção original da variável alvo (`Late_delivery_risk`).
- **Codificação e Escalonamento (`ColumnTransformer`):**
  - `OneHotEncoder` para variáveis categóricas de baixa cardinalidade (`Type`, `Shipping Mode`, `Market`, `Customer Country`, `Customer Segment`, `Department Name`).
  - `OrdinalEncoder` para variáveis categóricas de média/alta cardinalidade (`Category Name`, `Customer State`, `Order Region`, `Product Name`).
  - `StandardScaler` aplicado às variáveis numéricas para garantir convergência dos algoritmos lineares.
  - Todo o ajuste (`fit`) foi executado exclusivamente em `X_train` e aplicado (`transform`) em `X_test`.

### 📊 Comparativo de Desempenho (Conjunto de Teste)

| Modelo | Acurácia (Treino) | Acurácia (Teste) | Precision (Classe 1) | Recall (Classe 1) | F1-Score (Classe 1) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression (Baseline)** | 70,88% | 71,11% | 0,86 | 0,57 | 0,68 |
| **HistGradientBoostingClassifier** | 72,19% | 72,22% | 0,86 | 0,59 | 0,70 |

- **Diagnóstico Técnico:** Ambos os modelos mantiveram estabilidade entre treino e teste (ausência de *overfitting*). O ganho moderado (~1,11 p.p.) ao migrar de um modelo linear para um algoritmo baseado em árvores indica que o próximo salto de performance depende diretamente de engenharia de novas features e análise de importância das variáveis, além do ajuste do limiar de decisão (*threshold*) conforme o custo operacional de falsos negativos (*Recall* atual de 0,59 na classe de atraso).

---

## 🔍 7. Importância de Variáveis, Engenharia de Features e Ajuste de Threshold

Após a comparação inicial entre `LogisticRegression` e `HistGradientBoostingClassifier`, foram conduzidas três verificações diagnósticas sobre o conjunto de teste:

- **Importância por Permutação (*Permutation Importance*):** As variáveis ligadas à modalidade de envio (`Shipping Mode`) e ao horário do pedido (`Order_Hour`) concentraram os maiores impactos na queda de desempenho quando embaralhadas, enquanto variáveis financeiras e de catálogo isoladas apresentaram importância próxima de zero ou levemente negativa.
- **Teste de Novas Features:** As variáveis derivadas `Is_Weekend_Order`, `Order_Shift` e `Shipping_x_SchedDays` foram avaliadas no `HistGradientBoostingClassifier` sem vazamento de dados, resultando em acurácia de `0.7227` no teste (ganho prático nulo frente a `0.7222`) e *Recall* inalterado (`0.59`) para a classe `1`.
- **Análise de Limiar de Decisão (*Threshold*):** A variação do corte sobre `predict_proba` evidenciou o *trade-off* operacional da classe `1` (risco de atraso):
  - **Threshold `0.50`:** Acurácia `0.7222` | Precision `0.8579` | Recall `0.5912` | F1 `0.7000`
  - **Threshold `0.40`:** Acurácia `0.7082` | Precision `0.7191` | Recall `0.7677` | F1 `0.7426`
- **Critério Operacional:** A escolha entre `0.50` (menor volume de alertas falsos e menor carga imediata de intervenção) e `0.40` (maior captura de atrasos reais, com ~28,1% de falsos positivos entre os alertas) depende do custo relativo entre ação preventiva indevida e falha de SLA/atraso na operação.

---

## 📉 8. Camada de BI e Simulação de Decisão (Power BI)

Para operacionalizar os resultados do modelo preditivo e apoiar a tomada de decisão, o projeto integra as bases **`dataco_powerbi_operacao`** e **`dataco_powerbi_teste_scores`** em um relatório no Power BI (tema escuro `#12161F`, medidas organizadas na pasta `_Medidas`):

- **`01 - Operacional` (Concluída):** visão executiva com filtros globais (`Market`, `Shipping Mode` e `Order_YearMonth`), cinco cartões de KPI (**181 Mil** pedidos, **99 Mil** pedidos atrasados, **54,8%** de taxa de atraso, **$36,78 Mi** de receita total e **$20,13 Mi** de receita em risco), gráfico combinado de evolução mensal (volume de pedidos vs. taxa de atraso) e análise de receita em risco por mercado e região.
- **`02 - Fatores de Risco` (Em desenvolvimento):** análise diagnóstica de gargalos por modalidade de envio (`Shipping Mode`), prazo agendado e janelas temporais.
- **`03 - Simulação de Threshold` (Planejada):** simulação de cenários comparando os limiares **`0.50`** e **`0.40`** para avaliar o impacto sobre atrasos capturados, alertas gerados e receita exposta.