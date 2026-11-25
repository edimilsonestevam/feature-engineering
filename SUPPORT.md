# Aprendizado de Máquina aplicado à análise de risco de crédito (Credit Scoring)

**Etapas do projeto - Modelo de previsão de risco de crédito**

1. **Identificação do problema de negócio:** concessão de cartões de crédito a um número elevado de clientes inadimplentes, ocasionando prejuízos financeiros à companhia.
2. **Desenvolvimento de um novo modelo de Credit Scoring:** construção de um modelo preditivo para apoiar a análise de risco e a tomada de decisão antes da concessão de cartões de crédito aos solicitantes.
3. **Engenharia de Características (Feature Engineering):** aprimoramento do Dataset por meio da aplicação de boas práticas de engenharia de características, visando melhorar a qualidade e a capacidade preditiva das variáveis.
4. **Definição da variável alvo (Target):** utilização exclusivamente das solicitações de cartões de crédito aprovadas, classificando os clientes conforme seu histórico de pagamento no primeiro ano após a contratação:

   | Variável            | Classificação | Regra                                                                     |
   | -------------------- | --------------- | ------------------------------------------------------------------------- |
   | ROTULO_ALVO_MAU = 1  | Bad             | Cliente apresentou atraso superior a 60 dias nos primeiros 12 meses.      |
   | ROTULO_ALVO_MAU = 0  | Good            | Cliente não apresentou atraso superior a 60 dias nos primeiros 12 meses. |
5. **Pré-processamento dos dados (Data Preprocessing):** tratamento de valores ausentes (Data Imputation), normalização e padronização, codificação de variáveis categóricas (Encoding), seleção de características (Feature Selection) e tratamento de possíveis inconsistências.
6. **Treinamento dos modelos de classificação:** implementação e avaliação de algoritmos de Aprendizado de Máquina, como Regressão Logística (Logistic Regression) e Random Forest para identificar e prever o risco de inadimplência dos solicitantes.
7. **Divisão do Dataset (Train/Test Split):** separação dos dados em conjuntos de treinamento e teste, utilizando uma forma aleatória (random_state ou random_seed) para garantir a reprodutibilidade dos experimentos.
8. **Avaliação de desempenho:** utilização de métricas como Acurácia, Precisão, Recall, F1-Score, ROC-AUC e Matriz de Confusão.
9. **Tratamento do desbalanceamento das classes:** análise da distribuição entre bons e maus pagadores, quando necessário, aplicação de técnicas como SMOTE ou ajuste de pesos das classes (class_weight).
10. **Definição do limiar de classificação (Classification Threshold):** estabelecimento de um limiar adequado para equilibrar a identificação de maus pagadores e a aprovação de clientes com baixo risco de inadimplência.

---

**Nota:** como o modelo será treinado apenas com solicitações aprovadas, existe o problema conhecido como Reject Inference. O modelo aprende com o comportamento de pagamento dos clientes anteriormente aprovados, mas não conhece o comportamento dos solicitantes que foram rejeitados. Isso deve ser considerado ao avaliar sua capacidade de generalização.
