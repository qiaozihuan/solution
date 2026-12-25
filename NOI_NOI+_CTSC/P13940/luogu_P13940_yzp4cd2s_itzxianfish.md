本人不知道抽了什么风会自信到来尝试 EC Final（O_o），总之赛时看了两题并以 0 题结束 awa。

# 思路

给定 $g$，$k$ 求 $f$，其中 $g=f^k$，$k$ 次方使用迪利克雷卷积：$(F*G)(n) = \sum_{d|n} F(d)G(\frac{n}{d})$ 来定义，所有运算在模 $p=998244353$ 下进行。

其实有个非常基本的设想，我们可以尝试求 $f = g^{\frac{1}{k}} \bmod p = g^{k^{-1}} \bmod p$，说人话就是直接开根，所以我们就想知道这个 $k^{-1}$ 是怎么解决的。

参考这个多项式的板子：[P5245 【模板】多项式快速幂](https://www.luogu.com.cn/problem/P5245)，所谓 $g^{k^{-1}} \bmod p$ 其实可以处理为 $g^{k^{-1} \bmod p} \bmod p$，求出 $k$ 模意义下的逆元 $inv\_k = k^{-1} \bmod p$，那我们的答案就是 $f = g^{inv\_k} \bmod p$。

比较可惜的是关于在迪利克雷卷积上证明这个结论我还没太想明白，故略过 qwq。

知道我们的目标是 $g^{inv\_k} \bmod p$ 就好办了，求幂部分显然是使用快速幂，对复杂度的贡献是 $O(\log inv\_k)$ 的，而求快速幂我们肯定还要实现迪利克雷卷积，所以求迪利克雷卷积我们最慢不能再慢过 $O(n\log n)$ 了。

我们先可以考虑枚举 $i \in [1, \sqrt{n}]$ 的数字，作为 $d$，然后内层枚举 $j > i$ 且 $ij \le n$ 来对系数进行填充，其实有点子像埃氏筛。

时间方面，外层循环是 $O(\sqrt{n})$，内层依赖于外层的循环变量，进行一次为 $\lfloor{\frac{n}{i}}\rfloor - i$，可列出式子：
$\sum_{i=1}^{\sqrt{n}} \lfloor{\frac{n}{i}}\rfloor - i$，主导项 $\sum_{i=1}^{\sqrt{n}} \lfloor{\frac{n}{i}}\rfloor$ 是一个调和级数的结构，提出 $n$ 得到上式是 $O(n\log n)$ 的。

综上，总复杂度是 $O(n\log n\log k)$ 的（简略逆元 $k$ 的写法），可以通过。

# Code

```cpp
int fp(int a, int n, int p) {
    int res = 1;
    while (n) {
        if (n & 1) res = 1LL * res * a % p;
        a = 1LL * a * a % p;
        n >>= 1;
    }
    return res;
}

const auto mul(const std::vector<int>& a, const std::vector<int>& b, int p) {
    int n = b.size() - 1;
    std::vector<int> res(n + 1);

    for (int i = 1; i * i <= n; i++) {
        res[i * i] = (1LL * res[i * i] + 1LL * a[i] * b[i]) % p;
        for (int j = i + 1; i * j <= n; j++) {
            res[i * j] = (1LL * res[i * j] + 1LL * a[i] * b[j] + 1LL * a[j] * b[i]) % p;
        }
    }

    return res;
}

const auto fp(std::vector<int>& a, int n, int p) {
    std::vector<int> res(a.size());
    res[1] = 1;
    while (n) {
        if (n & 1) res = mul(res, a, p);
        a = mul(a, a, p);
        n >>= 1;
    }
    return res;
}

void solve() {
    int n, k;
    std::cin >> n >> k;

    std::vector<int> g(n + 1);
    for (int i = 1; i <= n; i++) std::cin >> g[i];

    k = fp(k, MOD - 2, MOD);

    g = fp(g, k, MOD);
    for (int i = 1; i <= n; i++) std::cout << g[i] << " \n"[i == n];
}
```
