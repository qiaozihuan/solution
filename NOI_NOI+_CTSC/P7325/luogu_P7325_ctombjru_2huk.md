容易得到 $F_i = af_{i-1} + bf_i$，其中 $f_i$ 是斐波那契数列（$f_0=f_1=1$）。问题变成求最小 $i$ 使得：

$$
a f_{i-1}+bf_i\equiv 0\pmod m
$$

令 $b \gets -b$，变成：

$$
a f_{i-1} \equiv bf_i \pmod m
$$

设 $d = \gcd(a,b,m),a'=\frac ad, b' = \frac bd, m' = \frac md$。则上面条件等价于：

$$
a'f_{i-1} \equiv b'f_i \pmod {m'}
$$

:::info[为什么 $a \equiv b \pmod m$ 等价于 $\frac ad \equiv \frac bd \pmod{\frac md}$？]
$a \equiv b \pmod m \Longleftrightarrow m \mid (a-b) \Longleftrightarrow \frac md \mid \frac{a-b}d \Longleftrightarrow \frac ad \equiv \frac bd \pmod{\frac md}$。
:::

尝试将其转化成类似 $a'/b' = f_i/f_{i-1}$ 的形式。这样我们预处理右半部分，然后每次询问用左半部分的值查表。不过直接除不对，因为没有逆元，所以继续设 $d' = \gcd(b',m'),b'' = \frac {b'}{d'},m''=\frac{m'}{d'}$。

然后我们把两边除以 $d'$：

$$
a'\frac{f_{i-1}}{d'} \equiv b''f_i \pmod {m''}
$$

:::info[为什么 $d' \mid f_{i-1}$？]
把 $a'f_{i-1} \equiv b'f_i \pmod {m'}$ 的模数换成 $d'$：

$$
a'f_{i-1} \equiv b'f_i \pmod{d'}
$$

显然右边是 $0$。所以 $a'f_{i-1} \equiv 0 \pmod{d'}$。而因为 $a' \bot d'$，所以 $d' \mid f_{i-1}$。

:::info[为什么 $a' \bot d'$？]
不然的话 $d$ 会更大。
:::

那么 $b''$ 就可以除到左边了。同时注意到 $\frac{f_{i-1}}{d'} \bot m''$ 所以它也能除到右边，得到：

$$
a' (b'')^{-1} \equiv f_i \left(\frac{f_{i-1}}{d'}\right)^{-1} \pmod {m''}
$$

:::::info[为什么 $\frac{f_{i-1}}{d'} \bot m''$？]
反证法。设 $p$ 为 $\frac{f_{i-1}}{d'}, m''$ 的某个公共质因子，即：

- $p \mid \frac{f_{i-1}}{d'}$，即 $p \mid f_{i-1}$。
- $p \mid m''$，将 $a'\frac{f_{i-1}}{d'} \equiv b''f_i \pmod {m''}$ 的模数换成 $p$：

$$
a'\frac{f_{i-1}}{d'} \equiv b''f_i \pmod {p}
$$
- 显然左边是 $0$，因此 $p \mid b''f_i$。注意到 $p \nmid b''$，所以 $p \mid f_i$。

即 $\gcd(f_i,f_{i+1})>1$，矛盾。

::::info[为什么 $p \nmid b''$？]
因为 $\gcd(m'',b'')=1$，而且 $p \mid m''$，所以 $p \nmid b''$。
::::

::::info[为什么 $\gcd(f_i,f_{i+1}) = 1$？]
注意到 $f_{i+1}-f_i = f_{i-1}$。归纳并辗转相除即可。
::::
:::::

得到这个式子就足够了。预处理时，我们枚举 $d,d',i$，其中 $i \le \mathcal O(m'')$（根据神秘定理斐波那契数列在模 $P$ 意义下循环节长度是 $\mathcal O(P)$ 的），那么 $ans = f_i \left(\frac{f_{i-1}}{d'}\right)^{-1} \bmod {m''}$ 是容易求的。用 map 统计 $(d,d',ans)$ 对应的最小的 $i$ 即可。

不过这个复杂度有点大。首先 $d$ 是 $m$ 的约数，$d'$ 是 $m/d$ 的约数，而枚举 $i$ 的复杂度是 $m'' = m/d/d''$，是 $m$ 的约数的约数。因此这个复杂度是 $m$ 的约数的约数的和，爆炸了。

不过因为 $\frac {f_{i-1}}{d'}$ 和 $m''$ 互质，即 $\gcd(\frac{f_{i-1}}{d'}, \frac{m'}{d'})=1$，即 $\gcd(f_{i-1}, m')=d'$。所以当枚举 $d,i$ 时 $d'$ 是唯一确定的。因此复杂度是 $m$ 的约数和，不超过 $\mathcal O(m \log \log m)$。加上 map 后总复杂度为 $\mathcal O((m\log \log m+q)\log m)$。
