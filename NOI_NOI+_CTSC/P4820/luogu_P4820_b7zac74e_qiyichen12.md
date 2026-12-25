# 题解
在 $n \gg 1$ 时 $\sum^n_{i = 1} \frac{1}{i}=\ln(n)+γ$

好像还没有人讲一下他。

鄙人不善严格证明，但其中大概的道理或许能说明白。
在 $a > b \gg 1$ 时 $\sum^a_{i=b}\frac{1}{i} ≈ \int^a_b \frac{1}{x} \, dx$。而 $\frac{1}{x}$ 的原函数为 $\ln(x)$。故 $\int^a_b \frac{1}{x} \, dx = \ln(a)-\ln(b)$。此时 $\sum^a_{i = 1} \frac{1}{i} = \sum^a_{i=b}\frac{1}{i} \,+\sum^{b}_{i = 1} \frac{1}{i} \,+\frac{1}{b} ≈ \ln(a)-\ln(b)+\sum^{b}_{i = 1} \frac{1}{i}-\frac{1}{b}$ 此时在 $b \gg 1$ 时会有一个固定的常数 $γ$，使得 $\sum^{b}_{i = 1} \frac{1}{i} ≈ \int^{b}_1 \frac{1}{x} \, dx \,+γ$。故 $\sum^a_{i = 1} \frac{1}{i} = \int^a_b \frac{1}{x} \, dx\,+\int^b_1 \frac{1}{x} \, dx\,+γ = \int^a_1 \frac{1}{x} \, dx \,+γ= \ln(a)-\ln(1)+γ = \ln(a)+γ$。其中 $γ$ 经计算得出约为 $0.5772156649$。
