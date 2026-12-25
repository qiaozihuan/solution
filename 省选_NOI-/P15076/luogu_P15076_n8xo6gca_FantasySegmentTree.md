$\text{P15076 [ICPC 2024 Chengdu R] Disrupting Communications}$

计数类问题，要么容斥，要么对于不同的情况找到一个指标确定它们不同，就不用容斥。这里连通块根节点（深度最小的点）就是一个合适的指标。

枚举深度最小的点。考虑 $f_i$ 表示在 $i$ 的子树中强制选 $i$ 的方案数量。则 $\displaystyle f_i = \prod_{j \in \mathrm{son}(i)} (f_j+1)$。只需考虑 $\mathrm{LCA}(x, y)$ 上面的部分如何选择。不妨再设 $g_i$ 表示 $i$ 子树中的其他节点不选，并选择 $i$ 的方案数量。则 $\displaystyle g_i = g_{p_i} \times \prod_{j \in \mathrm{son(p_i) }\land j \ne i}(f_j+1)+1$。最后的答案就是 $\left(\displaystyle \sum_{i \in \mathrm{path}(x,y) \land i \ne {\mathrm{LCA}(x,y)}} f_i\right)+g_{\mathrm{LCA}(x,y)}f_{\mathrm{LCA}(x,y)}$。
