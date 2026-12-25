容斥，钦定叶子集合的子集 $S(|S|=j)$，考虑不在 $S$ 中的点构成的树的方案数为 $(n-j)^{n-j-2}$。$S$ 中每个结点需要选择一个父亲，方案为 $(n-j)^j$。这乘起来就是 $(n-j)^{n-2}$。

用二项式反演，可以求出恰好 $k$ 个叶子的方案数是

$$g_k=\sum_{j=k}^{n-1} (-1)^{j-k} \binom{j}{k} \binom{n-1}{j}(n-j)^{n-2}$$

这实际上给出了一个 $\mathcal O(n^2)$ 的做法，答案是 $\sum_{k=h}^n g_k$ 其中 $h=\lfloor \frac{n}{2} \rfloor+1$。考虑对于固定的 $j$ 反推贡献系数：

$$\begin{aligned} c_j &= \sum_{k=h}^j (-1)^{j-k}\binom{j}{k} \\&= \sum_{k=h}^{j-1} (-1)^{j-k}\binom{j-1}{k}+ \sum_{k=h}^{j-1} (-1)^{j-k}\binom{j-1}{k-1} \\&= -c_{j-1}+\sum_{m=h-1}^{j-1}(-1)^{j-1-m}\binom{j-1}{m} \\&= -c_{j-1}+\left( c_{j-1}+(-1)^{j-h} \binom{j-1}{h-1} \right) \\&= (-1)^{j-h} \binom{j-1}{h-1} \end{aligned}$$

这样它也可以 $\mathcal O(1)$ 求了，答案即为 $\sum_{k=h}^n c_j \binom{n-1}{j}(n-j)^{n-2}$。

总复杂度 $\mathcal O(n \log n)$，线性筛出 $x^{n-2}$ 就能做到线性。
