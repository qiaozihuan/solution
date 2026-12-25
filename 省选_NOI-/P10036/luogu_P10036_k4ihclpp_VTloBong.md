## 主要思路
一个 $O(\min(m\log{n},\log^3{n}))$ 的做法。  
首先令 $g_i$ 是从 $b_1=i$ 时 $b$ 序列的数目，$f_i$ 为 $g_i$ 的后缀和，特别的，$f_{n+1}=0$。  
那么有 $f_n=1$,$f_i =2 \times f_{i+1}-f_{\min\{ 2i, n + 1\}} (i<n)$，直接递推便是 $60$ 分的做法。  
为降低复杂度，考虑如何快速计算 $f_i$。  
将 $[1,n]$ 分为 $O(\log n)$ 个不相交区间：$[\lceil \frac{n}{2} \rceil,n]$，$[\lceil \frac{n}{4} \rceil,\lceil \frac{n}{2} \rceil)$，$[\lceil \frac{n}{8} \rceil,\lceil \frac{n}{4} \rceil)\cdots$
记第 $0$ 个区间是 $[\lceil \frac{n}{2} \rceil,n]$，第 $l(l>0)$ 个区间是 $[\lceil \frac{n}{2^{l+1}} \rceil,\lceil \frac{n}{2^l} \rceil)$，可以发现若 $i$ 在第 $l(l>0)$ 个区间中，则 $2i+1$ 在第 $l-1$ 个区间中。  
可以通过归纳法证明 $f_i$ 在第 $l$ 个区间内的通项公式具有 $\sum\limits_{k=0}^{l}c_{l,k}\times 2^{-i\times 2^k}$ 的形式。  
第 $0$ 个区间内通项公式为 $f_i = 2^{n-i}$，相应地，$c_{0,0}=2^n$。  
如果已知第 $l-1$ 个区间的通项公式为 $\sum\limits_{k=0}^{l-1}c_{l-1,k}\times 2^{-i\times 2^k}$，那么根据第 $l(l>0)$ 个区间 $[\lceil \frac{n}{2^{l+1}} \rceil,\lceil \frac{n}{2^l} \rceil)$ 内的递推公式：
$$f_i=2f_{i+1}-f_{2i+1}$$
其中 $2i+1 \in [\lceil \frac{n}{2^{l}} \rceil,\lceil \frac{n}{2^{l-1}} \rceil)$，可以得到：
$$f_i=2f_{i+1}-\sum\limits_{k=0}^{l-1}c_{l-1,k}\times 2^{-(2i+1)\times 2^k}$$
$$2^if_i=2^{i+1}f_{i+1}-\sum\limits_{k=0}^{l-1}\frac{c_{l-1,k}}{2^{2^k}}\times 2^{(1-2^{k+1})\times i}$$
递推并对等比数列求和得到：
$$\begin{aligned}2^if_i &=2^{\lceil \frac{n}{2^l} \rceil}f_{\lceil \frac{n}{2^l} \rceil}-\sum\limits_{k=0}^{l-1}\frac{c_{l-1,k}}{2^{2^k}}(\sum_{j=i}^{\lceil \frac{n}{2^l} \rceil-1} 2^{(1-2^{k+1})\times j}) \\&=\sum\limits_{k=0}^{l-1}c_{l-1,k}\ 2^{-\lceil \frac{n}{2^{l}} \rceil\times 2^k}-\sum\limits_{k=0}^{l-1}\frac{c_{l-1,k}(2^{(1-2^{k+1})\lceil \frac{n}{2^l} \rceil}- 2^{(1-2^{k+1})\times i})}{2^{1-2^{k}}-2^{2^k}}\end{aligned}$$  
整理得到：
$$f_i=2^{-i}\sum\limits_{k=0}^{l-1}c_{l-1,k}(2^{-\lceil \frac{n}{2^{l}} \rceil\times 2^k}-\frac{2^{(1-2^{k+1})\lceil \frac{n}{2^l} \rceil}}{2^{1-2^{k}}-2^{2^k}})+\sum\limits_{k=0}^{l-1}\frac{c_{l-1,k}2^{-i\times 2^{k+1}}}{2^{1-2^{k}}-2^{2^k}}$$
又因为：
$$f_i=\sum\limits_{k=0}^{l}c_{l,k}\times 2^{-i\times 2^k}$$
对照系数得到 $l>0$ 时的递推式：
$$c_{l,0}=\sum\limits_{k=0}^{l-1}c_{l-1,k}(2^{-\lceil \frac{n}{2^{l}} \rceil\times 2^k}-\frac{2^{(1-2^{k+1})\lceil \frac{n}{2^l} \rceil}}{2^{1-2^{k}}-2^{2^k}})$$
$$c_{l,k+1}=\frac{c_{l-1,k}}{2^{1-2^{k}}-2^{2^k}}$$

$O(\log^3n)$ 递推得到所有 $c_{l,k}$ 后，就能 $O(\log{n})$ 计算一次 $f_i$，因为需要计算每个 $g_{a_i}$，总复杂度为 $O(m\log{n})$。
## 参考代码：
```cpp
void solve()
{
    int n, m;
    cin >> m >> n;
    vector c(28, vector<int>(28));
    int i2 = (mod + 1) / 2;
    c[0][0] = qpow(2, m);
    for (int i = 1, j = (m + 1) / 2; j > 1; i++, j = (j + 1) / 2)
    {
        for (int k = 0; k < i; k++)
        {
            c[i][0] = (c[i][0] + (qpow(2, ((1 - (1LL << k)) * j)) + mod - qpow(2, (1 - (1LL << k + 1)) * j) * qpow(qpow(2, 1 - (1LL << k)) - qpow(2, (1LL << k)), mod - 2) % mod) % mod * c[i - 1][k] % mod) % mod;
            c[i][k + 1] = qpow(qpow(2, 1 - (1LL << k)) - qpow(2, (1LL << k)), mod - 2) * c[i - 1][k] % mod;
        }
    }
    auto f = [&](int x) -> i64
    {
        if (x > m)
            return 0;
        for (int i = 0, j = m; j > 1; i++, j = (j + 1) / 2)
        {
            if (x < (j + 1) / 2)
                continue;
            int res = 0, m2 = qpow(2, -x);
            for (int k = 0; k <= i; k++)
                res += c[i][k] * m2 % mod, 
                m2 = m2 * m2 % mod, res %= mod;
        
            return res;
        }
    };
    i64 ans = 0;
    for (int i = 1, x; i <= n; i++)
        cin >> x, ans = (ans + f(x) - f(x + 1) + mod) % mod;
    cout << ans << "\n";
}
```
