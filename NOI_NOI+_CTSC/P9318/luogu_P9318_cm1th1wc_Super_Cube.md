# Solution

以下令 $n=w,m=h$。

比较自然的想法是 $dp_{i,j}$ 表示第 $i$ 列有 $j$ 个突起的方案数。

初始化 $dp_{1,i}=\displaystyle\binom{m}{i}$，转移为 $dp_{i,j}=\displaystyle\sum_{k=1}^mdp_{i-1,k}\cdot\binom{m-k}{j}$，答案为 $\displaystyle\sum_{i=1}^{m}dp_{n-1,i}$。时间复杂度 $O(nm^2)$。

还有个不太好想的方法，$dp_i$ 表示在行数为 $m$ 的情况下有 $n$ 列满足要求（锁死）的方案数。转移为 $dp_i={f_i}^m-\displaystyle\sum_{j=1}^{i-1}{f_{i-j}}^mdp_{j}$，其中 $f_i$ 为只有一行且不考虑锁死的方案数，即斐波那契第 $i$ 项，答案为 $dp_n$。时间复杂度 $O(n^2)$。

注意到 $nm\le 5\times 10^5$，对数据分治，当 $n>m^2$ 跑第一类，$n\le m^2$ 跑第二类，即可平衡复杂度。

当然对于第二类 dp，注意到是卷积形式，考虑生成函数 $G=F-F\times G$，所以 $G=\dfrac{F}{F+1}$，时间复杂度 $O(n\log m+n\log n)$，直接可过。不过因为是任意模，跑得飞慢。
