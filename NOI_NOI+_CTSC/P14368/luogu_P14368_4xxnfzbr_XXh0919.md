# Solution

我们仔细分析题目，发现如果要跨天进行阅读，必须满足 $a_i>a_{i+1}$，这样 $a_i$ 和 $a_{i+1}$ 就会分成两天进行阅读。

注意到这个东西实质其实是将整个排列分成了若干递增的段。而根据题目要求，我们需要恰好 $k$ 个这样的段，即需要 $k-1$ 个位置 $i$ 满足 $a_{i}>a_{i+1}$。计算这样的排列数量，这不就是欧拉数吗？答案即为 $\left\langle {n \atop k-1} \right\rangle$。

考虑怎么线性算这个欧拉数。我们钦定在这个排列产生的 $n+1$ 个位置中有 $j$ 个位置满足 $a_{i}>a_{i+1}$，那么整个排列就被分成了 $n-j$ 个递增的块。从 $n+1$ 个位置中选 $j$ 个的方案数是 $\binom{n+1}{j}$，把 $n$ 个数塞到 $n-j$ 个块里面的方案数为 $(k-j)^n$，那么 $j$ 的贡献即为 $\binom{n+1}{j}(k-j)^n$。然后我们发现需要容斥，所以最终答案即为

$$
\left\langle {n \atop k-1} \right\rangle=\sum_{j=0}^{k-1}(-1)^j\binom{n+1}{j}(k-j)^n
$$

预处理组合数，直接算即可。

:::success[Code]
```cpp
int n, k;
mo fac[N], inv[N];//mo 是自己写的取模类

inline void init () {
    fac[0] = 1;
    for (int i = 1; i <= N - 15; ++ i) fac[i] = fac[i - 1] * i;
    inv[N - 15] = ~fac[N - 15];
    for (int i = N - 15; i >= 1; -- i) inv[i - 1] = inv[i] * i;
}

inline mo C(int n, int m) {
    if (n < 0 || m < 0 || n < m) return 0;
    return fac[n] * inv[m] * inv[n - m];
}

int main () {
    init();
    cin >> n >> k;
    mo ans = 0;
    for (int i = 0; i < k; ++ i) {
        if (i & 1) ans -= C(n + 1, i) * (mo(k - i) ^ n);
        else ans += C(n + 1, i) * (mo(k - i) ^ n);
    }//按照式子算
    cout << ans << endl;
    return 0;
}
```
:::
