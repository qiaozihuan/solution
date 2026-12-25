显然若有解会直接令 $g=9$。令矩阵大小为 $k$。

考虑写为集合形式，任意一个串的任意一个前缀对应一个集合 $X$。询问相当于给定集合 $A,B$，问是否存在一个 $X$ 满足 $A \subseteq X \subseteq B$，若有还需找出。

我们只需解决判定问题，然后诸位确定以额外 $O(k)$ 的复杂度求出解。

注意到 $\min\{|A|,|B\setminus A|,|U\setminus B|\} \leq \lfloor \dfrac{25}{3} \rfloor = 8$。所以只需要能分别提出复杂度只和 $|A|,|B \setminus A|,|U \setminus B|$ 相关的算法即可。

显然直接枚举所有 $A \subseteq X \subseteq B$ 的 $X$ 即为 $O(2^{|B\setminus A|})$ 复杂度。考虑 $|A|$ 和 $|U \setminus B|$ 的复杂度怎么做。

以 $|A|$ 为例，$|U \setminus B|$ 类似。限制是 $A \subseteq X \subseteq B$，对 $A \subseteq X$ 的限制容斥，钦定集合 $S \subseteq A$ 满足 $S \cap A = \varnothing$，限制为 $A \subseteq (B \setminus S)$，乘以容斥系数 $(-1)^{|S|}$。需要预处理高维前缀和。$|U \setminus B|$ 则是高维后缀和。

总复杂度 $O(k2^k+qk2^{\frac{k}{3}})$。
