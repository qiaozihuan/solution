[题目传送门](https://www.luogu.com.cn/problem/P1829)

好吧，这题还是和 $\gcd$ 有一点不一样的。/雾

### 直接上式子吧：

$$

\begin{aligned}

&\sum_{i=1}^{n}\sum_{j=1}^{m}\operatorname{lcm}(i,j)\\

=&\sum_{i=1}^{n}\sum_{j=1}^{m}\dfrac{i\times j}{\gcd(i,j)}\\

=&\sum_{G=1}^{}\dfrac{1}{G}\sum_{i=1}^{n}\sum_{j=1}^{m}i\times j\times [G=\gcd(i,j)]\\

\end{aligned}

$$

然后对于右边那一部分，我们再给他处理一下，显然有莫反的套路：

$$

\begin{aligned}

&f(G)=\sum_{i=1}^{n}\sum_{j=1}^{m}i\times j\times [G=\gcd(i,j)]\\

&F(G)=\sum_{G|d}^{}f(d)=\sum_{i=1}^{n}\sum_{j=1}^{m}i\times j\times [G|\gcd(i,j)]=(\sum_{i=1}^{n}i\times [G|i])\times (\sum_{j=1}^{m}j\times [G|j])\\

&f(G)=\sum_{G|d}^{}\mu(\dfrac{d}{G})F(d)=\sum_{G|d}^{}\mu(\dfrac{d}{G})(\sum_{i=1}^{n}i\times [d|i])\times (\sum_{j=1}^{m}j\times [d|j])

\end{aligned}

$$

所以最后就是

$$

\begin{aligned}

&\sum_{G=1}^{}\dfrac{1}{G}\sum_{G|d}^{}\mu(\dfrac{d}{G})(\sum_{i=1}^{n}i\times [d|i])\times (\sum_{j=1}^{m}j\times [d|j])\\

\end{aligned}

$$

我们发现 $20101009\in \text{Prime}$，所以就可以求 $G^{-1}$ 了，后面两个括号里面的是等差数列，可以 $O(1)$ 求出。然后暴力是 $O(g\ln g)$，其中 $g$ 是这里的 $G$ 的枚举范围。这样的时间是可以 AC 此题的，但是好像卡我常数。

~~那如果不是质数怎么办？太菜了不会……~~

### 拓展：

如果将 $i$ 改成 $a_i$，$j$ 改成 $b_j$，其实也差不多：

$$

\begin{aligned}

\sum_{G=1}^{}\dfrac{1}{G}\sum_{G|d}^{}\mu(\dfrac{d}{G})(\sum_{i=1}^{n}a_i\times [d|a_i])\times (\sum_{j=1}^{m}b_j\times [d|b_j])

\end{aligned}

$$

后面两个括号预处理 $O(n\ln n+m\ln m)$，剩下暴力就是 $O(g\ln g)$。
