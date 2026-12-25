首先，处理 $\mu(ij)$ 是麻烦的。

发现在 $\gcd(i,j)=1$ 时，$\mu(ij)=\mu(i)\mu(j)$，否则 $\mu(ij)=0$。

推式子：

$$\begin{aligned}
\sum_{i=1}^{n}\sum_{j=1}^{n}\mu(ij)ij &=\sum_{i=1}^{n}\sum_{j=1}^{n}\mu(ij)ij[\gcd(i,j)=1]
\\ &=\sum_{i=1}^{n}\sum_{j=1}^{n}\mu(ij)ij\sum\limits_{d|i,d|j}\mu(d)
\\ &=\sum\limits_{d}\mu(d)(\sum\limits_{d|i}\mu(i)i)^2
\end{aligned}$$

直接做是 $O(Tn)$，但可以预处理答案，由于 $n\leftarrow n+1$ 时和式里面只有 $d(n+1)$ 个位置的值会变化，所以复杂度是 $O(n\log n+T)$ 的。
