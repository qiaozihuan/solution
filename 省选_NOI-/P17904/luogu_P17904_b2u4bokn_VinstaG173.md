### 暴力

直接枚举求 $\gcd$，时间复杂度 $O(n^3\log n)$。

### $l=r$ 为质数

考虑对于怎样的 $k$，有组合数 $C_k^i$ 均不被质数 $p$ 整除。

可以尝试打一些小的表找找规律。先给出结论：

**结论** 当且仅当 $k+1=cp^b$，其中 $c<p$ 时以上条件成立。

::::info[结论证明]

记 $v_p(n)$ 表示使得 $p^a\mid n$ 的最大整数 $a$，称之为 $n$ 包含 $p$ 的**幂次**。为了证明这个结论，先证明以下引理：

**引理** $\displaystyle v_p(k!)=\sum_{a\ge1}\left\lfloor\dfrac k{p^a}\right\rfloor$。

:::info[引理证明]

$1,\dots,k$ 中有 $\left\lfloor\dfrac kp\right\rfloor$ 个数被 $p$ 整除，这些数会给 $k!$ 包含 $p$ 的幂次数、增加 $1$。接下来，其中有 $\left\lfloor\dfrac k{p^2}\right\rfloor$ 个数被 $p^2$ 整除，这些数会给 $k!$ 包含 $p$ 的幂次再增加 $1$。依此类推，即得引理中的公式。$\square$

:::

回到原证明。由组合数的公式 $\displaystyle C_k^i=\dfrac{k!}{i!(k-i)!}$，因此 $v_p(C_k^i)=v_p(k!)-v_p(i!)-v_p((k-i)!)$。由引理，可以将其写成

$$\begin{aligned}
v_p(C_k^i)&=\sum_{a\ge1}\left(\left\lfloor\dfrac k{p^a}\right\rfloor-\left\lfloor\dfrac i{p^a}\right\rfloor-\left\lfloor\dfrac{k-i}{p^a}\right\rfloor\right).
\end{aligned}$$

由于 $k=i+(k-i)$，因此 $\left\lfloor\dfrac k{p^a}\right\rfloor-\left\lfloor\dfrac i{p^a}\right\rfloor-\left\lfloor\dfrac{k-i}{p^a}\right\rfloor\ge0$。将 $k$ 写成 $p$ 进制数 $k=(\overline{k_b\dots k_0})_ p$ 后，若存在 $0\le j\le b-1$ 使得 $k_j\le p-2$，则取 $i=(\overline{(p-1)k_{j-1}\dots k_0})_ p$，有 $k-i=(\overline{k_b\dots(k_{j+1}-1)(k_j+1)0\dots0})_ p$，从而 $\left\lfloor\dfrac k{p^{j+1}}\right\rfloor-\left\lfloor\dfrac i{p^{j+1}}\right\rfloor-\left\lfloor\dfrac{k-i}{p^{j+1}}\right\rfloor=(\overline{k_b\dots k_{j+1}})_ p-(\overline{k_b\dots(k_{j+1}-1)})_ p=1$，故 $v_p(C_k^i)\ge1$，即 $p\mid C_k^i$。

对于 $k=cp^b-1$，容易验证 $p\nmid C_k^i$ 对所有 $0\le i\le k$ 成立。$\square$

::::

因此我们只需要求出有多少个 $1\le k\le n$ 使得 $k+1=cp^b$。容易用 $O(\log_p n)$ 时间复杂度解决。

### $l=r$

记 $m=l=r$。若 $m=p^a$，则与 $m=p$ 等价。否则对于 $m$ 的每个质因子 $p_i$ 都要有 $k+1=c_ip_i^{b_i}$。由整数的唯一分解定理可以知道，由于 $c_i<p_i$，因此只可能有一个 $p_i$ 能够使得**上式中 $b_i\ge1$**。也就是说，对于其他所有的质因子都有 $b_i=0$，即 $k+1<p_i$。显然可能使得 $b_i\ge1$ 的只能为 $m$ 的最小质因子 $p_0$。

设 $m$ 的次小质因子为 $p_1$，则只需要求出有多少个 $1\le k\le\min(p_1-2,n)$ 使得 $k+1=cp_0^b$。同上复杂度 $O(\log_{p_0}p_1)$。瓶颈应当在质因数分解的 $O(\sqrt m)$。

### $r\le10^6$

发现 $p_0,p_1$ 都可以线性筛出来，再 $O(\log n)$ 对于每个 $m$ 计算 $k$ 的数量即可。

### $r\le3\times10^7$

实际上 $p_0,p_1$ 对应的答案也可以在线性筛中传递，甚至可以在 $p_0p_1$ 处存起来，同理 $p^a$ 对应答案也相同。需要重新求答案的只有质数 $p$ 和两个不同质数乘积 $p_0p_1$，显然可以优化到 $O(\frac m{\log m}\log n)$。
