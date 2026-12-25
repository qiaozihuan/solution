考虑算出每个 $a_i$ 对污水高度的**总和**的贡献。

根据定义，如果 $a_i$ 所在的连通块共有 $x$ 个数，且 $a$ 一共被分成了 $y$ 个连通块，那么 $a_i$ 就会产生 $\frac{a_i}{xy}$ 的贡献。

因此直接推公式。令 $f_i$ 为 $a_i$ 对总和的贡献，则我们枚举 $a_i$ 所在的连通块的开头 $j$，有：

$f_i=a_i\sum\limits_{x=1}^n\sum\limits_{y=1}^{n-x+1}\frac{1}{xy}\sum\limits_{j=\max(1,i-x+1)}^{\min(i,n-x+1)}\sum\limits_{k=0}^{y-1}g(j-1,k)g(n+1-x-j,y-k-1)$。

其中 $g(a,b)$ 表示将 $a$ 个数分成 $b$ 个连通块的方案数，即 $g(a,b)=\begin{cases}1&a=b=0\\\binom{a-1}{b-1}&\text{otherwise}\end{cases}$。为了方便，我们定义当 $x<y$ 或 $y<0$ 时，$\binom{x}{y}=0$。

因此我们可以化简原式（标红的地方属于 corner case，需要单独拎出来讨论）：


$$
\begin{aligned}
f_i&=a_i+a_i\sum\limits_{x=1}^{\color{red}n-1}\sum\limits_{y=1}^{n-x+1}\frac{1}{xy}\left([i\le x]\binom{n-x-1}{y-2}+[i\ge n+1-x]\binom{n-x-1}{y-2}+\sum\limits_{j=\max({\color{red}2},i-x+1)}^{\min(i,n-x+1-{\color{red}1})}\sum\limits_{k={\color{red}1}}^{\color{red}y-2}\binom{j-2}{k-1}\binom{n-x-j}{y-k-2}\right)\\
&=a_i+a_i\sum\limits_{x=1}^{\color{red}n-1}\sum\limits_{y=1}^{n-x+1}\frac{1}{xy}\left([i\le x]\binom{n-x-1}{y-2}+[i\ge n+1-x]\binom{n-x-1}{y-2}+\sum\limits_{j=\max({\color{red}2},i-x+1)}^{\min(i,n-x+1-{\color{red}1})}\binom{n-x-2}{y-3}\right)\\
&=a_i+a_i\sum\limits_{x=i}^{\color{red}n-1}\frac{1}{x}\sum\limits_{y=1}^{n-x+1}\frac{1}{y}\binom{n-x-1}{y-2}+a_i\sum\limits_{x=n+1-i}^{\color{red}n-1}\frac{1}{x}\sum\limits_{y=1}^{n-x+1}\frac{1}{y}\binom{n-x-1}{y-2}+a_i\sum\limits_{x=1}^{\color{red}n-1}\frac{1}{x}(\min(i,n-x+1-{\color{red}1})-\max({\color{red}2},i-x+1)+1)\sum\limits_{y=1}^{n-x+1}\frac{1}{y}\binom{n-x-2}{y-3}\\
&=a_i+a_i\sum\limits_{x=i}^{\color{red}n-1}\frac{1}{x}h1(n-x-1)+a_i\sum\limits_{x=n+1-i}^{\color{red}n-1}\frac{1}{x}h1(n-x-1)+a_i\sum\limits_{x=1}^{n-1}\frac{1}{x}(\min(i,n-x+1-{\color{red}1})-\max({\color{red}2},i-x+1)+1)h2(n-x-2)
\end{aligned}
$$
在这里，我们为了方便，定义 $h1(x)=\sum\limits_{i=0}^x\frac{1}{i+2}\binom{x}{i},h2(x)=\sum\limits_{i=0}^x\frac{1}{i+3}\binom{x}{i}$。

推导 $h1(x)$ 和 $h2(x)$。但实际上，$h2(x)$ 的推导过程类似 $h1(x)$ 的推导过程，所以我们在这里只推导 $h2(x)$。这里利用了 $\binom{x-1}{y-1}+\binom{x-1}{y}=\binom{x}{y}$ 的推论：$\binom{x}{y}=\binom{x+1}{y+1}-\binom{x}{y+1}$。
$$
\begin{aligned}
h2(x)&=\sum\limits_{i=0}^x\frac{1}{i+3}\left(\binom{x+1}{i+1}-\binom{x}{i+1}\right)\\
&=\sum\limits_{i=0}^x\frac{1}{i+3}\left(\left(\binom{x+2}{i+2}-\binom{x+1}{i+2}\right)-\left(\binom{x+1}{i+2}-\binom{x}{i+2}\right)\right)\\
&=\sum\limits_{i=0}^x\frac{1}{i+3}\left(\binom{x+2}{i+2}-2\binom{x+1}{i+2}+\binom{x}{i+2}\right)\\
&=\sum\limits_{i=0}^x\frac{1}{i+3}\times\frac{(x+2)!}{(i+2)!(x-i)!}-2\sum\limits_{i=0}^x\frac{1}{i+3}\times\frac{(x+1)!}{(i+2)!(x-i-1)!}+\sum\limits_{i=0}^x\frac{1}{i+3}\times\frac{x!}{(i+2)!(x-i-2)!}\\
&=\frac{1}{x+3}\sum\limits_{i=0}^x\frac{(x+3)!}{(i+3)!(x-i)!}-\frac{2}{x+2}\sum\limits_{i=0}^{x}\frac{(x+2)!}{(i+3)!(x-i-1)!}+\frac{1}{x+1}\sum\limits_{i=0}^{x}\frac{(x+1)!}{(i+3)!(x-i-2)!}\\
&=\frac{1}{x+3}\sum\limits_{i=0}^x\binom{x+3}{i+3}-\frac{2}{x+2}\sum\limits_{i=0}^x\binom{x+2}{i+3}+\frac{1}{x+1}\sum\limits_{i=0}^x\binom{x+1}{i+3}\\
&=\frac{1}{x+3}\left(2^{x+3}-\binom{x+3}{0}-\binom{x+3}{1}-\binom{x+3}{2}\right)-\frac{2}{x+2}\left(2^{x+2}-\binom{x+2}{0}-\binom{x+2}{1}-\binom{x+2}{2}\right)+\frac{1}{x+1}\left(2^{x+1}-\binom{x+1}{0}-\binom{x+1}{1}-\binom{x+1}{2}\right)
\end{aligned}
$$
由于写题解的人太懒，最后的一步化简不做进一步书写。

因此，我们可以通过各种预处理在 $O(1)$ 时间内 求出 $h1(x)$ 和 $h2(x)$。

代入回 $f_i$，我们就可以在 $O(n)$ 的时间复杂度求出单个 $f_i$。

最后，可以根据简单的前缀和，在 $O(n)$ 的时间复杂度内求出所有 $f_i$ 的值。
