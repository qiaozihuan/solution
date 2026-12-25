贪心地思考很难往上推广。我们考虑分析操作带来的结果。

不妨假设真币价值为 $0$，假币价值为 $t, t > 0$。我们设第 $i$ 次测量时，左边比右边多了 $a_{i, j}$ 个第 $j$ 个袋子里的币。显然 $a_{i, j} \in [-k, k]$ 且可以取到 $[-k, k]$ 中的任何数，且左右两边的币数应该相同不然没有意义，所以 $\sum a_i = 0$。设最后的假币为第 $x$ 个袋子，那么我们每次测量得到的就是 $a_{i, x} \times t$。我们一开始选定了所有 $a_{i, j}$，最后会得到 $(a_{1, x} \times t, a_{2, x} \times t, \dots, a_{m, x} \times t)$。如果我们把 $(a_{1,i}, a_{2,i},\dots, a_{m,i})$ 看作一个向量 $A_i$。那么 $x$ 就是和最后测得的向量共线的向量中的一个。如果 $A_i$ 之间有共线的情况，那么我们显然无法区分（这里的共线要求方向不能相反，因为 $t > 0$）。

也就是说，不存在 $A_j = \lambda A_i$ 的情况，其中 $\lambda > 0$。换句话说，$A_i$ 中所有元素除去自身 $\gcd$ 之后两两不同。所以其实 $A_i$ 最多的个数，即袋子个数的最大值，为 $|A \in [-k,k]^m\mid \gcd(|A_1|, |A_2|, \dots, |A_m|)=1|+1$。其中 $+1$ 表示零向量。

那么我们考虑枚举 $A_i$ 中的个数 $i$，并且对于每个 $A_i \neq 0$，有正负两种方案，由于$$|x_1,x_2,\dots,x_r\in[1,k]\mid\gcd(x_1,x_2,\dots,x_r)=1|=\sum\limits_{d=1}^k\mu(d)\left\lfloor\frac kd\right\rfloor^r$$
这部分对答案的贡献为
$$\binom m{m-i}2^{m-i}\sum\limits_{d=1}^k \mu(d)\left\lfloor\frac kd\right\rfloor^{m-i}$$
总答案为
$$1+\sum\limits_{i=1}^m\binom m{m-i}2^{m-i}\sum\limits_{d=1}^k \mu(d)\left\lfloor\frac kd\right\rfloor^{m-i}$$
$$=1+\sum\limits_{d=1}^k \mu(d)\left(\left(2\left\lfloor\frac kd\right\rfloor+1\right)^m-1\right)$$
直接计算即可，时间复杂度 $\mathcal{O}(n \log m)$。代码预处理 $\mu$ 的时候偷懒了没用线性筛，时间复杂度 $\mathcal{O}(k\log k+n\log m)$。
```cpp
namespace Loop1st {
ll m, k;
int mu[N];
ll qpow(ll a, ll b) {
    ll res = 1;
    for (; b; b >>= 1, a = a * a % mod) if (b & 1) res = res * a % mod;
    return res;
}
void init() {
    mu[1] = 1;
    for (int i = 1; i < N; i++) for (int j = i + i; j < N; j += i) mu[j] -= mu[i];
}
void Main(int tc) {
    cin >> m >> k;
    ll ans = 0;
    for (int d = 1; d <= k; d++) ans = (ans + mod + (qpow(2ll * (k / d) + 1, m) - 1) * mu[d]) % mod;
    ans = (ans + 1) % mod;
    cout << ans << '\n';
}

}
```
