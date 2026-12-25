# P14052 [SDCPC 2019] Happy Equation

鸽了很久的一篇题解了。  
怎么没人写题解啊，唯一的一篇题解还是暴力算的 $a$ 为奇数的情况。

## $a$ 为奇数

首先你通过打表或~~瞪眼~~发现 $a$ 为奇数时答案为 $1$，赛时打表打出来结论了，但是很显然我并不会证明（这下知道为什么样例只给了 $a$ 为偶数的情况了）。

### 证明

这里直接给出整理后的官方题解的证明方法了：

注：官方题解好像把所有的 $\equiv$ 写成 $=$ 了，不知道为什么，写题解的人不会打吗？

通过反证法证明以下两个引理。

#### 引理 1

> 引理 1：不存在两个奇数 $x$ 和 $y$ 满足 $x,y \in [1,2^p]$ 且 $x ^ a \equiv y ^ a \pmod {a ^ p}$。

假设存在两个满足要求的奇数 $x$ 和 $y$，进行因式分解得:

$$x^a-y^a = \sum_{i = 0}^{a - 1}x^iy^{a - 1 - i}$$

由于 $\sum$ 里的每一项的奇数，共有 $a$ 项，奇数个奇数项相加仍然是奇数项，不存在质因子 $2$。而 $x - y \le 2 ^ p - 1 < 2 ^ p$，因此质因子 $2$ 少于 $p$ 个。即:

$$x ^ a - y ^ a \ne 0 \pmod{2 ^ p}$$

与假设矛盾。

#### 引理 2

记 $v_2(t)$ 表示 $t$ 质因数分解后 $2$ 的数量。
> 引理 2：设 $x \equiv y \pmod{2 ^ p}$ 且 $v_2(x) < p$ 且 $v_2(y) < p $，则 $v_2(x) = v_2(y)$。

不失一般性地，假设 $v_2(x) < v_2(y)$，由题设有：

$$x - k_x \times 2 ^ p = y - k_y \times 2 ^ p$$

等式两边同除以 $2^{v_2(x)}$ 得：

$$\frac{x}{2 ^ {v_2(x)}} - k_x \times 2 ^ {p - v_2(x)} = \frac{y}{2 ^ {v_2(x)}} - k_y \times 2^{p - v_2(x)}$$

注：此处官方题解出现笔误。

$\frac{x}{2^{v_2(x)}}$ 是奇数，由于 $v_2(x) < p $ 则 $k_x \times 2 ^ {p - v_2(x)}$ 是偶数，因此等式左边是奇数；由于 $v_2(x) < v_2(y)$ 则 $\frac{y}{2 ^ {v_2(y)}}$ 是偶数，由于 $v_2(x) < p$ 则 $k_y \times 2 ^ {p - v_2(x)}$ 是偶数，因此等式右边是偶数。产生矛盾。

#### 证明

当 $a$ 为奇数时，很显然的 $x \equiv a \pmod {2 ^ p}$ 是一个解。

首先，当 $a < 2 ^ p$ 时，$x \equiv a \pmod {2 ^ p}$ 显然满足 $a ^ x \equiv x ^ a \pmod {2 ^ p}$。

当 $a \ge 2 ^ p$ 时，根据模的性质得 $a^x \equiv x^x \pmod{2^p}$，根据欧拉定理有：

$$x ^ {\varphi(2 ^ p)} \equiv x ^ {2p - 1} \equiv 1 \pmod {2 ^ p}$$

然后用反证法证明：不存在两个奇数 $x$ 和 $y$ 满足 $1 \le x < y \le 2 ^ p$ 且 $a ^ x \equiv x ^ a \pmod{2 ^ p}$ 且 $a ^ y \equiv y ^ a \pmod{2 ^ p}$。

假设存在两个满足要求的奇数 $x$ 和 $y$，相减得:

$$a ^ y - a ^ x \equiv y ^ a - a ^ y \pmod{a ^ p}$$

记 $v_2(t)$ 表示 $t$ 质因数分解后 $2$ 的数量。由引理 1 得 $v_2(y^a - x ^ a) < p$，则 $v_2(a ^ y - a ^ x) < p$ （否则 $a ^ y - a ^ x = 0 \ne y ^ a - x ^ a \pmod{2 ^ p}$），由引理 2 得 $v_2(a ^ y - a ^ x) = v_2(y ^ a - x ^ a)$。

根据升幂定理有：

$$\begin{aligned}v_2(a ^ y - a ^ x) &= v_2(a ^ x(a ^ {y - x} - 1)) \\ &= v_2(a ^ x(a ^ {y - x} - 1 ^{y - x})) \\ &= v_2(a^x) + v_2(a ^ {y - x} - 1 ^ {y - x}) \\ &= v_2(a^x) + v_2(a - 1) + v_2(a + 1) + v_2(y - x) - 1\end{aligned}$$

又因为（升幂定理）

$$v_2(a ^ y - a ^ x) = v_2(y - x)$$

即：

$$v_2(a^x) + v_2(a - 1) + v_2(a + 1) - 1 = 0$$

因为 $a^x$ 是奇数，所以 $v_2(a^x) = 0$。因为 $a$ 是奇数，当 $a \ge 3$ 时，$a - 1$ 和 $a + 1$ 均为正偶数，因此 $v_2(a - 1) \ge 1$，$v_2(a + 1) \ge 1$。因此：

$$v_2(a^x) + v_2(a - 1) + v_2(a + 1) - 1 \ge 1 \ne 0$$

产生矛盾。

当 $a = 1$ 时满足 $1 ^ x \equiv x ^ 1 \pmod{2 ^ p}$ 且 $x \in [1,2 ^ p)$ 的 $x$ 显然只有 $x = 1$。

## $a$ 为偶数

[这篇题解](https://www.luogu.com.cn/article/xdg6jgr3)的 $a$ 为偶数的情况分析比较简单，比官方题解更加简单易懂。

$a$ 为偶数时，设 $v_2(a) = q$ （继续沿用上边的表示方法），则 $v_2(a ^ x) = qx$。因为 $a$ 是正偶数，即 $q \ge 1$，所以当 $x \ge p$ 时我们只要考虑满足 $x ^ a \equiv 0 \pmod{2 ^ p}$ 的 $x$。

类似的，设 $v_2(x) = k$，则 $v_2(x ^ a) = ka$，要使 $x ^ a \equiv 0 \pmod{2 ^ p}$，就必须要 $ka \ge p$，即 $k \ge \lceil \frac{p}{a} \rceil = k'$。$[p, 2 ^ p]$ 中，$2 ^ {k'}$ 的倍数有 $(2 ^{p - k'} - \lfloor \frac{p - 1}{2 ^ {k'}}\rfloor)$ 个。

$x < p$ 时直接枚举即可。

code:

```cpp
    int ans = 0, cnt = 0;
    cin >> a >> p;
    int mod = 1 << p;
    if(a & 1){
        cout << 1 << endl;
        continue;
    }
    for(int i = 1; i < p; i++)
        if(qpow(a, i, mod) == qpow(i, a, mod)) ans++;
    int k = (p + a - 1) / a;
    ans += (1 << (p - k)) - (p - 1) / (1 << k);
    cout << ans << endl;
```
