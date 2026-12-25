这是紫？很幽默的推式子。来一个不用组合意义的。


## solution


对任一排列，把位置 $1,\dots,n$ 上的数的奇偶性用二值向量 $a=(a_1,\dots,a_n)\in\{0,1\}^n$ 表示，$a_j=1$ 当且仅当位置 $j$ 放的是奇数。令 $m=\frac{n+1}{2}$ 显然 $\sum_{j=1}^n a_j = m$。

操作 $1$（加 $2$）不改奇偶，操作 $2$（相邻两位各加 $1$）在二值模型上等价于对某条边两端同时翻转。令最终各位的奇偶为 $p\in\{0,1\}$，由于 $n$ 为奇，取模 $2$ 有。
$$ p \equiv \sum_{j=1}^n a_j \bmod 2 \Longrightarrow p\equiv m\bmod 2 $$
因此 $p$ 是定值。定义：
$$ b_j = a_j \oplus p\quad(1\le j\le n),\quad b=(b_1,\dots,b_n) $$
用操作 $2$（每条边最多用一次）把 $b$ 变为全 $0$ 等价于在每条边 $i$（连接 $i$ 与 $i+1$）上取 $x_i\in\{0,1\}$，满足（模 $2$）：
$$ x_{i-1}+x_i \equiv b_i\quad(1\le i\le n),\quad x_0=x_n=0 $$
在路径上该方程组唯一解为递推式：
$$ x_i \equiv \sum_{j=1}^i b_j \bmod 2\quad(1\le i\le n-1) $$
因此对某二值串 $b$，使其消去所需的操作 $2$ 的最少次数为：
$$ \sum_{i=1}^{n-1} x_i = \sum_{i=1}^{n-1}\Bigl(\sum_{j=1}^i b_j \bmod2\Bigr) $$

现在对所有排列求和。固定某个 $a$（$|a|=m$）时，对应的排列数为 $m!(n-m)!$。因此总和为：
$$
\mathrm{Ans}(n)=m!(n-m)!\sum_{\substack{a\in\{0,1\}^n\\|a|=m}} \sum_{i=1}^{n-1}\Bigl(\sum_{j=1}^i (a_j\oplus p)\bigr)\bmod2
$$
对换求和次序，设：
$$ E_i:=\#\{a:\ |a|=m,\ (\sum_{j=1}^i (a_j\oplus p))\bmod2=1\} $$
则：
$$ \mathrm{Ans}(n)=m!(n-m)!\sum_{i=1}^{n-1} E_i $$

注意模 2 的恒等：
$$ \sum_{j=1}^i (a_j\oplus p) \equiv \sum_{j=1}^i a_j + i p \bmod 2 $$
于是：
$$ E_i=\#\{a:\ |a|=m,\ \sum_{j=1}^i a_j \equiv 1-ip\bmod 2\}
= \sum_{\substack{0\le k\le i\\ k\equiv 1-ip\;(\bmod2)}} \binom{i}{k}\binom{n-i}{m-k} $$

定义：
$$ T_i := \sum_{k=0}^i (-1)^k\binom{i}{k}\binom{n-i}{m-k} $$
用奇偶分解的常用恒等可得：
$$ \sum_{\substack{0\le k\le i\\ k\equiv r\;(\bmod2)}} \binom{i}{k}\binom{n-i}{m-k}
= \frac{1}{2}\Bigl(\binom{n}{m} - (-1)^r T_i\Bigr) $$
取 $r=1-ip$ 并整理，得到：
$$ E_i = \frac{1}{2}\bigl(\binom{n}{m}-T_i\bigr) $$
因此：
$$ \sum_{i=1}^{n-1} E_i = \frac{n-1}{2}\binom{n}{m} - \frac{1}{2}\sum_{i=1}^{n-1} T_i \tag{1} $$

用生成函数计算 $\sum_{i=1}^{n-1} T_i$。因为：
$$ T_i = [x^m](1-x)^i(1+x)^{n-i} $$
所以：
$$
\sum_{i=1}^{n-1} T_i = [x^m]\sum_{i=1}^{n-1}(1-x)^i(1+x)^{n-i}
\\ = [x^m](1+x)^n\sum_{i=1}^{n-1}\Bigl(\frac{1-x}{1+x}\Bigr)^i \\
= [x^m](1+x)^n\cdot\frac{\frac{1-x}{1+x}-\left(\frac{1-x}{1+x}\right)^n}{1-\frac{1-x}{1+x}}
$$
化简得：
$$
\sum_{i=1}^{n-1} T_i
= \tfrac{1}{2}\Bigl([x^{m+1}]\bigl((1+x)^n(1-x)\bigr) - [x^{m+1}]\bigl((1+x)(1-x)^n\bigr)\Bigr)
$$
直接展开系数得到：
$$
[x^{m+1}](1+x)^n(1-x)=\binom{n}{m+1}-\binom{n}{m}\\
[x^{m+1}](1+x)(1-x)^n = (-1)^{m+1}\binom{n}{m+1}+(-1)^m\binom{n}{m}
$$
代回后简化为：
$$
\sum_{i=1}^{n-1} T_i
=\tfrac{1}{2}\Bigl(\bigl(1-(-1)^{m+1}\bigr)\binom{n}{m+1}
+\bigl(-1-(-1)^m\bigr)\binom{n}{m}\Bigr)
$$

根据 $m$ 的奇偶性分两种情况：

若 $m$ 为奇（即 $n\equiv1\bmod 4$），有 $\sum_{i=1}^{n-1}T_i=0$。
于是由 $(1)$ 得：
$$
\sum_{i=1}^{n-1}E_i=\frac{n-1}{2}\binom{n}{m}
$$
从而：
$$
\mathrm{Ans}(n)=m!(n-m)!\cdot\frac{n-1}{2}\binom{n}{m}=\frac{n-1}{2}\,n!
$$

若 $m$ 为偶（即 $n\equiv3\bmod 4$），有 $\sum_{i=1}^{n-1}T_i=\binom{n}{m+1}-\binom{n}{m}$。
于是由 $(1)$ 得：
$$
\sum_{i=1}^{n-1}E_i=\frac{n}{2}\binom{n}{m}-\frac{1}{2}\binom{n}{m+1}
$$
从而：
$$
\mathrm{Ans}(n)=m!(n-m)!\Bigl(\frac{n}{2}\binom{n}{m}-\frac{1}{2}\binom{n}{m+1}\Bigr)
= n!\Bigl(\frac{n-1}{2}+\frac{1}{m+1}\Bigr)
$$

结论：
$$
\mathrm{Ans}(n)=\frac{n-1}{2}\,n!\quad\ n\equiv 1\bmod  4\\
\mathrm{Ans}(n)=n!\Bigl(\frac{n-1}{2}+\frac{1}{m+1}\Bigr)\quad n\equiv 3\bmod  4
$$
