在接触了更多概率工具之后，觉得当年出这题的时候，对时间复杂度的说明还是太 Naïve 了，本文将重新证明时间复杂度的正确性以及分析为什么算法高概率能通过。

首先简述一下本题的题解：设矩阵 $A\in [n]^{n\times n}$ 按照，可以证明答案为

$$n^2-\sum_{i=2}^n\mathrm{LCS}(A_{*,i-1},A_{*,i})$$

由于在计算 $\mathrm{LCS}(A_{*,i-1},A_{*,i})$ 时，使用树状数组维护稀疏，我们只需要关注那些点对 $(x,y)$ 使得 $A_{x,i-1}=A_{y,i}$。所以算法的运行时间为 $\log n$ 乘上这样的点对数量。

之前题解的说法是「由于期望下每列每种颜色只有 $O(1)$ 个，所以总的时间复杂度为 $O(n^2\log n)$」。作为直觉上的启发当然可以，但是很显然有两个破绽

1. 期望下每列每种颜色只有 $O(1)$ 个到总共只有 $O(n^2)$ 个这样的点对之间存在 gap。（只知道这个信息而对更细致的分布没有了解的话，存在反例）
2. 期望时间复杂度 $O(n^2\log n)$ 与能通过本题存在 gap。（只知道一阶矩信息只能用马尔可夫不等式估计超时概率，而这意味着每个数据点我们有常数的概率超时，i.e $1/10$。所以需要对尾部分布有更细致的估计）

所以本文将依次证明以下两件事情，记符合条件的点对数量为

$$T=\left|\left\{(x,i,y,j)\in [n]^4:j=i+1,A_{i,x}=A_{j,y}\right\}\right|$$

**Theorem 1** 期望意义下，只有不超过 $(n-1)n$ 个符合条件的点对。即 $\mathbb{E}[T]\le n(n-1)$。

**Theorem 2** 符合条件的点的数量超过 $8n^2$ 的概率小于等于 $\exp(-n\log n)$。即 $\Pr(T\ge 8\mathbb{E}[T])\le \exp(-n\log n)$。

定理 $1$ 的证明很简单，设指示随机变量 $I_{x,i,y,j,c}$ 表示事件 $A_{x,i}=A_{y,j}=c$ 发生。所以

$$\begin{align*}
\mathbb{E}[I_{x,i,y,j,c}]&=\Pr(A_{x,i}=A_{y,j}=c)\\
&=\Pr(A_{x,i}=c)\Pr(A_{y,j}=c|A_{x,i}=c)&\text{(chain rule)}\\
&=\frac{n}{n^2}\times\frac{n-1}{n^2-1}=\frac{1}{n(n+1)}
\end{align*}$$

由于 $T=\sum\limits_{x,i,y,j,c\in [n],j=i+1} I_{x,i,y,j,c}$，于是根据期望的线性性有

$$\mathbb{E}[T]=\sum_{x,i,y,j,c\in [n],j=i+1}\mathbb{E}[I_{x,i,y,j,c}]=\frac{n^2(n-1)}{n+1}\le n(n-1)$$

$\square$

证明期望收敛很简单，到这一步就足以让大部分的 OIer 满意了，但其实要保证不超时的性质，theorem 2 必不可少。

设事件 $A$ 表示 $T\ge 8n^2$，我们需要证明的是 $\Pr(A)<\exp(-n\log n)$。设 $X^{(c)}_{i}$ 表示第 $i$ 列有几个颜色 $c$。我们知道

$$T=\sum_{c\in [n]}\sum_{i=2}^n X^{(c)}_{i-1} X^{(c)}_{i}$$

最难的部分是 $X$ 在两个维度上都有相关性，考虑消除。设对于任意的 $c$，$\hat{X}^{(c)}\sim \mathrm{Multinomial}(n;1/n)$ 服从独立相同的多项分布。于是 $\left(X^{(1)},X^{(2)},\cdots,X^{(n)}\right)$ 的联合分布可以写成这样的条件分布

$$\mu_X(\cdot)=\mu_{\hat{X}}\left(\cdot\mid\forall i\in [n],\sum_{c\in [n]}\hat{X}^{(c)}_i=n\right)$$

设事件 $B$ 为 $i\in [n]$，$\sum\limits_{c\in [n]}\hat{X}^{(c)}_i=n$，则有

$$\Pr_{\mu_X}(A)=\Pr_{\mu_{\hat{X}}}(A\mid B)\le\frac{\Pr_{\mu_{\hat{X}}}(A)}{\Pr_{\mu_{\hat{X}}}(B)}$$

定义 $\hat{Y}_i=\sum\limits_{c\in [n]}\hat{X}^{(c)}_{i}$，由于 $\hat{X}^{(c)}$ 都是独立的多项分布，所以 $\hat{Y}\sim \mathrm{Multinomial}(n^2;1/n)$

$$\Pr_{\mu_{\hat{X}}}(B)=\Pr_{\mu_{\hat{X}}}\left(\hat{Y}=(n,n,\cdots,n)\right)=\frac{n^2!}{(n!)^n n^{n^2}}\ge \exp\left(-\frac{1}{2}n\log n-n\right)$$

所以我们只需要证明 $\Pr_{\mu_{\hat{X}}}(A)=\Pr\left(\hat{T}\ge 8n^2\right)\le\exp\left(-\frac{3}{2}n\log n-n\right)$ 即可，其中

$$\hat{T}=\sum_{c\in [n]}\hat{T}^{(c)}=\sum_{c\in [n]}\sum_{i=2}^n \hat{X}^{(c)}_{i-1} \hat{X}^{(c)}_{i}$$

其中 $\hat{T}^{(c)}$ 互相独立，但是由于其分布是 Super Gassian 的，所以无法使用 Chernoff-Hoeffding 那一套方案估计来。但是，我们可以观察到，这样的加和的尾分布上，往往存在某一个数占据了大部分权重。

**Lemma 3** 对于任意 $t\ge n$，$\Pr\left(\hat{T}^{(c)}\ge t+n\right)\le\exp\left(-\frac{1}{2}\sqrt{t}\log n+\sqrt{t}\right)$。

由于 $\hat{T}^{(c)}\le\sum\limits_{i\in [n]}\left(\hat{X}_i^{(c)}\right)^2$，用之前的独立化技巧，我们只需要定义 $\tilde{X}_1,\tilde{X_2},\cdots,\tilde{X}_n\sim\mathrm{Possion}(1)$ 服从独立的柏松分布。所以 $\tilde{S}=\sum\limits_{i} \tilde{X}_i\sim\mathrm{Possion}(n)$。设 $\tilde{T}=\sum\limits_{i}\tilde{X}_i^2$

由于凸性

$$\Pr(\tilde{T}\ge t+n)\le(1+o(1))\Pr(\tilde{X}^2_1\ge t)\le\exp\left(-\frac{1}{2}\sqrt{t}\log n+\sqrt{t}\right)$$

所以

$$\Pr\left(\hat{T}^{(c)}\ge t+n\right)\le\frac{\Pr(\tilde{T}\ge t+n)}{\Pr(\tilde{S}=n)}\le\exp\left(-\frac{1}{2}\sqrt{t}\log n+\sqrt{t}\right)$$

$\square$

于是进一步的

$$\begin{align*}\Pr\left(\hat{T}\ge 8n^2\right)&\le\sum_{x_1+x_2+\cdots+x_n\ge 8n^2}\Pr\left(\forall c\in [n],\hat{T}^{(c)}\ge x_c\right)\\
&\le n^{2n}\max_{x_1+x_2+\cdots+x_n\ge 8n^2}\prod_{c\in [n]}\Pr\left(\hat{T}^{(c)}\ge x_c\right)\end{align*}$$

由于凸性，所以

$$\max_{x_1+x_2+\cdots+x_n\ge cn^2}\prod_{c\in [n]}\Pr\left(\hat{T}^{(c)}\ge x_c\right)\le\Pr\left(\hat{T}^{(1)}\ge 7n^2+n\right)\le\exp\left(-\frac{7}{2}n\log n+3n\right)$$

由于 $n^{2n}=\exp(2n\log n)$，带入上式即可完成证明。$\square$

虽然 $8$ 这个常数不一定足够紧致，但是足以说明算法不会 TLE 了。
