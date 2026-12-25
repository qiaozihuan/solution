设 $f_{n,m}$ 表示 $n$ 个点，$m$ 个叶子的有标号有根树个数。设

$$
F(x,y)=\sum_{n,m}f_{n,m}\frac{x^n}{n!}y^m.
$$

考虑根节点的儿子集合。若根节点没有儿子，则根本身是叶子，否则儿子分别对应若干棵有根树，因此有

$$
x\exp F-x+xy=F,
$$

也就是

$$
F=x(\exp F+y-1).
$$

对 $x$ 使用拉格朗日反演，有

$$
[x^n]F(x,y)=\frac{1}{n}[t^{n-1}](e^t+y-1)^n.
$$

展开：

$$
\begin{aligned}
[x^n]F(x,y)
&=\frac{1}{n}[t^{n-1}]
\sum_{i=0}^n\binom{n}{i}e^{it}(y-1)^{n-i},\\
\left[\frac{x^n}{n!}\right]F(x,y)
&=\sum_{i=0}^n\binom{n}{i}i^{n-1}(y-1)^{n-i}.
\end{aligned}
$$

令 $k=\lfloor n/2\rfloor$。我们需要统计叶子数大于 $k$ 的树。

注意上式统计的是根节点也带标号的有根树，因此总数为 $n^{n-1}$，而题目固定根为 $1$，最终答案需要再除以 $n$。

叶子数不超过 $k$ 的方案数可以写成

$$
[y^k]\frac{1}{1-y}\left[\frac{x^n}{n!}\right]F(x,y).
$$

注意 $i=n$ 的一项需要单独处理，于是

$$
\begin{aligned}
ANS
&=\frac{1}{n}\left(
n^{n-1}
-[y^k]\frac{1}{1-y}
\left[\frac{x^n}{n!}\right]F(x,y)
\right)\\
&=\frac{1}{n}\left(
n^{n-1}
-n^{n-1}
+[y^k]\sum_{i=0}^{n-1}
\binom{n}{i}i^{n-1}(y-1)^{n-i-1}
\right)\\
&=\frac{1}{n}
\sum_{i=0}^{n-1}
\binom{n}{i}i^{n-1}
\binom{n-i-1}{k}
(-1)^{n-i-1-k}.
\end{aligned}
$$
