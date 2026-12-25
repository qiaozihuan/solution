以下内容转载自官方题解：

先考虑所有 $\mathrm{weight} = 1$ 的情况。把每个区间 $(L, R)$ 看成平面上 $x = L, y = R$ 的一个点。一个区间包含另一个即前者在后者左上方。那么可以斜角按 $R - L$ 由大到小 dp，维护考虑了 $\frac{n\times (n+1)}{2}$ 个区间中的前 $i$ 个时，选择了 $j$ 个区间，并且没有被覆盖到的区间形成的边界线是 $n \geq a_1 \geq a2 \geq \dots \geq a_n \geq 0$ 时的花费。边界线总情况是 $2n$ 选 $n$，总共的 $\mathrm{state}$ 大概是 $(\frac{n(n+1)}{2})^2 \times \binom{2n}{n}$。转移可以 $O(n)$ 实现。

加上 $\mathrm{weight}$ 之后，实际是考虑点 $\mathrm{prefix}_{L-1}$ 和 $\mathrm{prefix}_{R}$, 实现时只需要按照区间 $(L,R)$ 的 $\mathrm{weight}$ 排序，由大往小做即可。
