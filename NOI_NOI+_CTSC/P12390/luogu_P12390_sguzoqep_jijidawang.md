> **Lemma**
>
> 若 $n$ 模 $p$ 意义下的逆元为 $I$，则 $n$ 模 $p^k$ 意义下的逆元：
> $$I'\equiv I\sum_{i=0}^{k-1}\dbinom k{i+1}\cdot (-nI)^i\pmod{p^k}$$

证明：令 $nI=pt+1$，则:
$$\begin{aligned}nI'&=nI\sum_{i=0}^{k-1}\dbinom k{i+1}\cdot (-nI)^i\\&=1-\sum_{i=0}^k\dbinom ki(-nI)^i\\&=1-(1-nI)^k\\&=1+(-1)^{k+1}t^kp^k\\&\equiv1&\pmod{p^k}\end{aligned}$$

那么可以知道：

$$\begin{aligned}\sum_{i=1}^n\operatorname{inv}(i,p^k)&\equiv\sum_{i=1}^n\operatorname{inv}(i,p)\sum_{j=0}^{k-1}\dbinom{k}{j+1}(-i\operatorname{inv}(i,p))^j&\pmod{p^k}\\&=\sum_{j=0}^{k-1}(-1)^j\dbinom k{j+1}\sum_{i=1}^ni^j\operatorname{inv}(i,p)^{j+1}\\&=\sum_{j=0}^{k-1}(-1)^j\dbinom{k}{j+1}\sum_{i=0}^{p-1}\operatorname{inv}(i,p)^{j+1}\sum_{t=0}^{\lfloor\frac{n-i}p\rfloor}(pt+i)^j\\&=\sum_{j=0}^{k-1}(-1)^j\dbinom{k}{j+1}\sum_{i=0}^{p-1}\operatorname{inv}(i,p)^{j+1}\sum_{t=0}^{\lfloor\frac{n-i}p\rfloor}\sum_{l=0}^j\dbinom jl(pt)^li^{j-l}\\&=\sum_{j=0}^{k-1}(-1)^j\dbinom{k}{j+1}\sum_{l=0}^jp^l\dbinom jl\sum_{i=0}^{p-1}i^{j-l}\operatorname{inv}(i,p)^{j+1}\sum_{t=0}^{\lfloor\frac{n-i}p\rfloor}t^l\end{aligned}$$

已经可以直接 $\tilde O(pk^2+k^3)$ 计算了（自然数幂和直接暴力 $O(k^2)$ 算）。实现要稍微精细一点。

关于怎么求自然数幂和：首先有经典转化：
$$\sum_{i=1}^ni^k=\sum_{i=0}^k{k\brace i}\dfrac{(n+1)^{\underline{i+1}}}{i+1}$$
此处下降幂是 $i+1$ 个数的乘积，一定有一个数是 $i+1$ 的倍数，暴力求下降幂的时候找到它然后除掉就可以了。
