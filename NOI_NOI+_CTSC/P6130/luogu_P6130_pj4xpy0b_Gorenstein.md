来个纯计算的做法。这个做法不太用动脑，一路算下去就好了。

首先我们考虑，将长度为 $L$ 的线段分成 $n$ 份后，最短的一条长度大于等于 $x$ 的概率有多大。我们将 $n$ 段分别减去 $x$ 的长度，则最短一段长度固定变为 $0$，余下 $n-1$ 段在 $L-nx$ 中取值，于是概率就是 $(L-nx)^{n-1}/L^{n-1}$。

我们记这个概率为 $P(\geq x):=(L-nx)^{n-1}/L^{n-1}$，并记 $E(L,n,k)$ 表示总长为 $L$，分为 $n$ 段，其中第 $k$ 段的长度的期望。由这个分布函数可得概率密度函数为 $p(x):=-P'(\geq x)=n(n-1)(L-nx)^{n-2}/L^{n-1}$，于是

$$
\begin{aligned}
E(L,n,1)&=\int_0^{L/n}xp(x)\,dx\\
&=\frac{n(n-1)}{L^{n-1}}\int_0^{L/n}x(L-nx)^{n-2}\,dx\\
&=\frac{n(n-1)}{L^{n-1}}\int_L^{0}\frac{L-t}{n}t^{n-2}\,d\frac{L-t}{n}\\
&=\frac{n-1}{nL^{n-1}}\int_0^L(L-t)t^{n-2}\,dt\\
&=\frac{n-1}{nL^{n-1}}\left(\frac{L^n}{n-1}-\frac{L^n}{n}\right)=\frac{L}{n^2}.
\end{aligned}
$$

对于 $k>1$，设最小段长度为 $x$。将所有段都减去 $x$ 的长度，则减去后最小段消失，第 $k$ 小段变为第 $k-1$ 小段，总长变为 $L-nx$。于是可得当最小段长度为 $x$ 时，第 $k$ 小段的期望长度为 $E(L-nx,n-1,k-1)+x$。从而有递推关系

$$
E(L,n,k)=\int_0^{L/n}p(x)(E(L-nx,n-1,k-1)+x)\,dx.
$$

目前我们还不能方便地解出这个递推。但是，直观地来看，应该有 $E(L,n,k)=L\cdot E(1,n,k)$，因为我们可以将每条线段都以 $L$ 倍伸缩。下面我们来严格证明这一点。

**引理** $\quad\ E(L,n,k)=L\cdot E(1,n,k)$。

**证明** $\quad$ 归纳，假设命题对 $k-1$ 成立，则

$$
\begin{aligned}
E(L,n,k)&=\int_0^{L/n}\frac{n(n-1)}{L^{n-1}}(L-nx)^{n-2}(E(L-nx,n-1,k-1)+x)\,dx\\
&=L\int_0^{1/n}\frac{n(n-1)}{L^{n-1}}(L-nLt)^{n-2}(E(L-nLt,n-1,k-1)+Lt)\,dt\\
&=L\int_0^{1/n}n(n-1)(1-nt)^{n-2}(E(1-nt,n-1,k-1)+t)\,dt\\
&=L\cdot E(1,n,k).
\end{aligned}
$$

而命题在 $k=1$ 时显然成立。于是命题对所有 $k\in\mathbb N$ 成立。$\square$

有了这点，这个积分递推式就变得更容易解出了。具体地

$$
\begin{aligned}
E(L,n,k)&=\int_0^{L/n}p(x)(E(L-nx,n-1,k-1)+x)\,dx\\
&=\frac{n(n-1)}{L^{n-1}}\int_0^{L/n}(L-nx)^{n-2}(E(L-nx,n-1,k-1)+x)\,dx.
\end{aligned}
$$

我们将这个积分拆成两部分算。首先计算第一部分，它是

$$
\begin{aligned}
\int_0^{L/n}(L-nx)^{n-2}&E(L-nx,n-1,k-1)\,dx\\
&=\int_0^{L/n}(L-nx)^{n-1}E(1,n-1,k-1)\,dx\\
&=E(1,n-1,k-1)\int_L^0 t^{n-1}\,d\frac{L-t}{n}\\
&=\frac{E(1,n-1,k-1)}{n}\int_0^Lt^{n-1}\,dt=\frac{L^n}{n^2}E(1,n-1,k-1).
\end{aligned}
$$

第二部分则是

$$
\begin{aligned}
\int_0^{L/n}x(L-nx)^{n-2}\,dx=\frac{1}{n^2}\int_0^L(L-t)t^{n-2}\,dt=\frac{L^n}{n^3(n-1)}.
\end{aligned}
$$

因此我们得到

$$
\begin{aligned}
E(L,n,k)&=\frac{n(n-1)}{L^{n-1}}\left(\frac{L^n}{n^2}E(1,n-1,k-1)+\frac{L^n}{n^3(n-1)}\right)\\
&=\frac{n-1}{n}E(L,n-1,k-1)+\frac{L}{n^2}.
\end{aligned}
$$

解这个递推式，得到

$$
\begin{aligned}
E(L,n,k)&=\frac{n-k+1}{n}E(L,n-k+1,1)+\frac{L}{n^2}+L\sum_{j=n-k+1}^{n-2}\frac{j+1}{n}\frac{1}{(j+1)^2}\\
&=\frac{L}{n(n-k+1)}+\frac{L}{n}\sum_{j=n-k+1}^{n-1}\frac{1}{j+1}\\
&=\frac{L}{n}(H_n-H_{n-k}).
\end{aligned}
$$

取 $L=1$ 即为本题结果。
