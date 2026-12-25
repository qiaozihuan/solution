题目大意：求贝尔数。

注意到 $B(n,m)=\sum_{i=0}^mS(n,i)$。

第二类斯特林数有：

$$
S(n,m)=\dfrac{1}{m!}\sum_{i=0}^m(-1)^{m-i}i^nC_m^i=\sum_{i=0}^m(-1)^{m-i}\dfrac{i^n}{i!(m-i)!}
$$

那么我们能得到：

$$
\begin{aligned}
B(n,m)&=\sum_{i=0}^m\sum_{j=0}^i(-1)^{i-j}\dfrac{j^n}{j!(i-j)!}\\&=\sum_{j=0}^m\dfrac{j^n}{j!}\sum_{i=j}^m\dfrac{(-1)^{i-j}}{(i-j)!}\\&=\sum_{j=0}^m\dfrac{j^n}{j!}\sum_{i=0}^{m-j}\dfrac{(-1)^i}{i!}
\end{aligned}
$$

后面的部分预处理即可。为了保证复杂度，$j^n$ 需要线性筛筛出来而非直接求。

时间复杂度：$O(Tn)$。
