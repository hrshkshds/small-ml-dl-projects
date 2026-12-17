## Mathematical Formulation

### 1. Feature Engineering & Target Definition
Let $C_t$ denote the closing price and $V_t$ denote the trading volume at trading day $t$.

1. **$k$-Day Percentage Return ($k \in \{1, 5\}$):**
   $$R_t^{(k)} = \frac{C_t - C_{t-k}}{C_{t-k}}$$

2. **Simple Moving Average (SMA) Ratio ($N \in \{10, 50\}$):**
   $$\text{SMA}_t^{(N)} = \frac{1}{N} \sum_{i=0}^{N-1} C_{t-i}, \qquad \text{MA\_Ratio}_t^{(N)} = \frac{C_t}{\text{SMA}_t^{(N)}}$$

3. **Rolling Volatility ($N = 10$):**
   $$\sigma_t^{(10)} = \sqrt{\frac{1}{N - 1} \sum_{i=0}^{N-1} \left( R_{t-i}^{(1)} - \bar{R}_t \right)^2}$$

4. **Daily Volume Change:**
   $$\Delta V_t = \frac{V_t - V_{t-1}}{V_{t-1}}$$

5. **14-Day Relative Strength Index ($\text{RSI}_{14}$):**
   $$U_t = \max(C_t - C_{t-1}, 0), \qquad D_t = \max(-(C_t - C_{t-1}), 0)$$
   $$\text{RS}_t = \frac{\frac{1}{14} \sum_{i=0}^{13} U_{t-i}}{\frac{1}{14} \sum_{i=0}^{13} D_{t-i}}, \qquad \text{RSI}_t = 100 - \frac{100}{1 + \text{RS}_t}$$

6. **Binary Classification Target ($y_t$):**
   $$y_t = \begin{cases} 1, & \text{if } C_{t+1} > C_t \\ 0, & \text{otherwise} \end{cases}$$

---

### 2. Random Forest Classifier
1. **Gini Impurity:**
   $$G(m) = 1 - \sum_{k \in \{0, 1\}} p_{m,k}^2 = 1 - \left( p_{m,0}^2 + p_{m,1}^2 \right)$$

2. **Gini Gain (Split Criterion):**
   $$\Delta G = G(m) - \left( \frac{N_L}{N_m} G(L) + \frac{N_R}{N_m} G(R) \right)$$

3. **Ensemble Majority Voting ($B = 200$ trees):**
   $$\hat{y}_t = \text{mode}\left\{ T_1(\mathbf{x}_t), T_2(\mathbf{x}_t), \dots, T_B(\mathbf{x}_t) \right\}$$

4. **Feature Importance (Mean Decrease in Impurity):**
   $$I(j) = \frac{\sum_{b=1}^{B} \sum_{m \in T_b,\, \text{split}=j} \frac{N_m}{N_{\text{total}}} \Delta G_m}{\sum_{k=1}^{p} \sum_{b=1}^{B} \sum_{m \in T_b,\, \text{split}=k} \frac{N_m}{N_{\text{total}}} \Delta G_m}$$

---

### 3. Evaluation Metrics
$$\text{Accuracy} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}, \qquad \text{Precision} = \frac{\text{TP}}{\text{TP} + \text{FP}}, \qquad \text{Recall} = \frac{\text{TP}}{\text{TP} + \text{FN}}, \qquad \text{F1} = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
