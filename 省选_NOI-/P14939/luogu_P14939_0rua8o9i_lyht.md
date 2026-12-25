你好，2026！

[题目传送门](https://www.luogu.com.cn/problem/P14939)

简单找规律题。目前 6.41s，最优解。

评价一下题目，单纯质量是可以的，但是这个卡快速幂真的没意思，由于没见过光速幂，赛时只有 79pts。但这玩意看过就会，完全不应该当作算法来考。

评价一下比赛，其实个人觉得题目（除了 B）质量都还可以，G 和 H 不做评价因为后面一直在卡这题。B 是真全场污点，没看的可以看看，OI 也可以考阅读理解哦。

# Soltuion

写这题建议不要贺，一定要打表自己体会一下，这里推荐 $n=5$。

打个表发现是一个每次分成四块，左下是全 $0$，左上和右下是 $n-1$ 子问题，右上有点特殊，是 $n-1$ 子问题但是 $x>y$ 的位置是 $1$ 不是 $0$。

你会发现所有 $0$ 在一个连通块中，经过 [oeis](https://oeis.org/A094375) 发现答案是 $\frac{4^n-2^n}2+3^n$。

这个 $n\le 10^{18}$ 很套路，它其实最多是 $\log_2V$ 的，然后写个递归就做完了，我写的是循环。

然后你会发现你的快速幂被卡了，预处理光速幂即可。

代码经过卡常，加了一些优化，仅仅看懂上面大概率看不懂，当然如果你很强看懂了自然当我没说。

代码中 $f_n=\frac{4^n-2^n}2$。

时间复杂度 $\mathcal{O}(\sqrt{P}+q\log_2V)$，常数极小，$P$ 为模数即 $998244353$。

# Code

```cpp
extern "C"
long long work(long long n, long long x, long long y) {
    static bool flg = 1;
    if (flg) init(); flg = 0;
    if (x > y || (x & y) == x) {
        int m = (n - 1) % (mod - 1), tmp = qp2(m);
        return (2ull * tmp * tmp - tmp + qp3(m + 1)) % mod;
    }
    while (1) {
        n = __lg(x ^ y), y ^= 1ll << n;
        if (x > y) return f[n]; if ((x & y) == x) return p3[n];
    }
}
```
