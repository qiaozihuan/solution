## Solution

Lem. 1：令 $b_i$ 为 $i$ 的度数，$h_i=\sum_{j=1}^{i}w_i$，$w(T,s)=\sum_{i=1}^{n}h_{b_i}$。

证明：考虑一个点 $x$ 会被经过几次。若 $x$ 有父亲，则在进入它的子树时会访问它一次。对于 $x$ 的每个儿子 $y$，从 $y$ 子树外返回时会访问它一次。因此，$x$ 会被访问 $b_i$ 次。得证。

可以发现只要 $s$ 是 $T$ 的 dfs 序，$w(T,s)$ 的值就和 $s$ 无关。下文省略 $s$，只写 $w(T)$。

Lem. 2：对于任意 $1\sim n$ 的排列 $p$，$s=p$ 的答案与 $s=[1,2,\cdots,n]$ 的答案相同。

证明：简单理解就是每个点都平等。要证明的话，对一个合法的 $T=(r,E)$，对于所有 $(x,y)\in E$，将 $(p_x,p_y)$ 加入 $E'$，令 $T'=(p_r,E')$。可以发现 $w(T)=w(T')$，且容易证明 $f(T)=T'$ 形成双射。得证。

考虑求所有 $s$ 答案之和，除以 $n!$ 即为答案。令 $\text{DFN}(T)$ 为 $T$ 的 dfs 序集合，答案为：
$$
\begin{aligned}
&\frac{1}{n!}\sum_{s}\sum_{T}[s\in\text{DFN}(T)]w(T)\\
=&\frac{1}{n!}\sum_{T}w(T)\sum_{s}[s\in\text{DFN}(T)]
\end{aligned}
$$

考虑这个 $\sum_{s}[s\in\text{DFN}(T)]$，求的是 $T$ 的 dfs 序个数。记 $b_i$ 表示 $i$ 的度数，在每个结点处，可以以任意顺序访问儿子，故这个等于 $\prod_{i=1}^{n}(b_i-[i\neq r])!$。

代入式子，并拆开 $w(T)$，得：
$$\frac{1}{n!}\sum_{T}\sum_{i=1}^{n}h_{b_i}\prod_{i=1}^{n}(b_i-[i\neq r])!$$

后面的项只和度数与根有关，考虑用 Prüfer 序列来计数。枚举长度为 $n-1$、值域为 $[1,n]$ 的序列 $d$，前 $n-2$ 项为 Prüfer 序列，而 $d_{n-1}$ 表示树的根。记 $c_i$ 为 $i$ 在 $\{d_{n-1}\}$ 中的出现次数，容易发现 $c_i=b_i-[i\neq r]$。式子变为：
$$
\begin{aligned}
&\frac{1}{n!}\sum_{d}\sum_{i=1}^{n}h_{c_i+[i\neq d_{n-1}]}\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n!}\sum_{d}\sum_{i=1}^{n}h_{c_i+[i\neq d_{n-1}]}\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n!}\sum_{d}\left(\sum_{i=1}^{n}h_{c_i+1}\prod_{i=1}^{n}c_i!+(h_{c_{d_{n-1}}}-h_{c_{d_{n-1}}+1})\prod_{i=1}^{n}c_i!\right)\\
=&\left(\frac{1}{n!}\sum_{d}\sum_{i=1}^{n}h_{c_i+1}\prod_{i=1}^{n}c_i!\right)+\left(\frac{1}{n!}\sum_{d}(h_{c_{d_{n-1}}}-h_{c_{d_{n-1}}+1})\prod_{i=1}^{n}c_i!\right)\\
\end{aligned}
$$

把式子分成两部分看：
$$
\begin{aligned}
=&\frac{1}{n!}\sum_{d}\sum_{i=1}^{n}h_{c_i+1}\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n!}\sum_{c}\binom{n-1}{c_1,c_2,\cdots,c_n}\sum_{i=1}^{n}h_{c_i+1}\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n!}\sum_{c}[\sum c_i=n-1]\frac{(n-1)!}{\prod_{i=1}^{n}c_i!}\sum_{i=1}^{n}h_{c_i+1}\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n}\sum_{c}[\sum c_i=n-1]\sum_{i=1}^{n}h_{c_i+1}\\
=&\frac{1}{n}\sum_{i=1}^{n}\sum_{x=0}^{n-1}h_{x+1}\sum_{c}[c_i=x][\sum c_i=n-1]\\
=&\frac{1}{n}\sum_{i=1}^{n}\sum_{x=0}^{n-1}h_{x+1}\binom{2n-x-3}{n-2}\\
=&\sum_{x=0}^{n-1}h_{x+1}\binom{2n-x-3}{n-2}\\
\end{aligned}
$$

接着另一部分：
$$
\begin{aligned}
&\frac{1}{n!}\sum_{d}(h_{c_{d_{n-1}}}-h_{c_{d_{n-1}}+1})\prod_{i=1}^{n}c_i!\\
=&\frac{1}{n!}\sum_{x=1}^{n-1}(h_{x}-h_{x+1})x!\sum_{d}[c_{d_{n-1}}=x]\prod_{i\in[1,n]\land i\neq d_{n-1}}c_i!\\
\end{aligned}
$$

钦定 $d_{n-1}=n$，$d_{n-1}$ 为其他值时的贡献相同，乘上 $n$ 即可。

$$
\begin{aligned}
&\frac{1}{n!}\sum_{x=1}^{n-1}(h_{x}-h_{x+1})x!\sum_{d}[c_{d_{n-1}}=x]\prod_{i\in[1,n]\land i\neq d_{n-1}}c_i!\\
=&\frac{1}{n!}\sum_{x=1}^{n-1}(h_{x}-h_{x+1})x!n\binom{n-2}{x-1}\sum_{c}\binom{n-x-1}{c_1,c_2,\cdots,c_{n-1}}\prod_{i=1}^{n-1}c_i!\\
=&\frac{1}{n!}\sum_{x=1}^{n-1}(h_{x}-h_{x+1})x!n\binom{n-2}{x-1}\sum_{c}[\sum c_i=n-x-1](n-x-1)!\\
=&-\frac{1}{(n-1)!}\sum_{x=1}^{n-1}w_{x+1}x!(n-x-1)!\binom{n-2}{x-1}\binom{2n-x-3}{n-2}\\
\end{aligned}
$$

两部分都可以线性求出，总复杂度 $\mathcal{O}(n)$。
