## 分析

对于 $\bigoplus\limits_{i=1}^{n} i$，有结论：

1. $n\bmod 4 = 0$，值为 $n$。
2. $n\bmod 4 = 1$，值为 $1$。
3. $n\bmod 4 = 2$，值为 $n+1$。
4. $n\bmod 4 = 3$，值为 $0$。

那么对 $i$ 分类讨论：

1. $i\bmod 4 = 0$。此时对 $k$ 贡献 $i^k$。
2. $i\bmod 4 = 1$。此时对 $k$ 贡献 $1$。
3. $i\bmod 4 = 2$。此时对 $k$ 贡献 $i^k + [k=1]$。
4. $i\bmod 4 = 3$。此时对 $k$ 贡献 $[k\bmod 2 = 0]$。

对于 $\sum\limits_{k=1}^{t}\sum\limits_{i=x}^{y}f(i,k)$，就等于：
$$
\sum\limits_{i=x}^{y}([i\bmod 4 = 0]\cdot\sum\limits_{k=1}^{t}i^k + [i\bmod 4 = 1]\cdot t + [i\bmod 4 = 2]\cdot (1 + \sum\limits_{k=1}^{t}i^k)+[i\bmod 4 = 3]\cdot \lfloor\frac{t}{2}\rfloor)
$$
分类处理：

1. 对于 $i\bmod 4 = 0$ 或 $i\bmod 4 = 2$ 贡献的 $i^k$。

   式子可以写成 $\sum\limits_{i=\lceil\frac{x}{2}\rceil}^{\lfloor\frac{y}{2}\rfloor}\sum\limits_{k=1}^{t}(2i)^k$。记 $g(x) = \sum\limits_{i=1}^{x}\sum\limits_{k=1}^{t}(2i)^k = \sum\limits_{i=1}^{x}\frac{(2i)^{t+1}-2i}{2i-1}$。这个拉插一下就行了，是一个次数不超过 $t$ 的函数。时间复杂度 $O(t\log V)$。

2. 对于 $i\bmod 4 = 2$ 贡献的 $1$，$i\bmod 4 = 1$ 贡献的 $t$，$i\bmod 4 = 3$ 贡献的 $\lfloor\frac{t}{2}\rfloor$。算一下这样 $i$ 的数量即可。

那么整体时间复杂度 $O(t\log V)$。

## 代码

```cpp
const int N = 1e5 + 10, mod = 1e9 + 7;
int t, x, y;
int Y[N], fac[N], inv[N];
int f[N], g[N];
int delt[N];

il void add(int &x, int y){ x = (x + y % mod) % mod; }
il int calc(int L, int R, int r){
    while(R % 4 != r && R >= 0) --R;
    while(L % 4 != r) ++L;
    if(L > R) return 0;
    return (((R - L) / 4 + 1) % mod + mod) % mod;
}
il int Lag(int X){
    f[0] = 1, g[t + 3] = 1;
    U(i, 1, t + 3) f[i] = f[i - 1] * (X % mod - i + mod) % mod;
    D(i, t + 2, 1) g[i] = g[i + 1] * (X % mod - i + mod) % mod;
    int sum = 0;
    U(i, 1, t + 2){
        int __ = (((t + 2 - i) & 1) ? mod - 1 : 1);
        __ = __ * inv[i - 1] % mod;
        __ = __ * inv[t + 2 - i] % mod;
        __ = __ * f[i - 1] % mod;
        __ = __ * g[i + 1] % mod;
        add(sum, Y[i] * __);
    }
    return sum;
}

il void solve(){ 
    t = rd, x = rd, y = rd;
    int res = 0;
    add(res, calc(x, y, 2) * 1);
    add(res, calc(x, y, 1) * t);
    add(res, calc(x, y, 3) * (t / 2));
    fac[0] = 1; UU(i, 1, N) fac[i] = fac[i - 1] * i % mod;
    UU(i, 0, N) inv[i] = qmi(fac[i], mod - 2, mod);
    U(i, 1, t + 2){
        int x = 2 * i;
        Y[i] = (qmi(x, t + 1, mod) - x + mod) % mod;
        Y[i] = Y[i] * qmi(x - 1, mod - 2, mod) % mod;
        add(Y[i], Y[i - 1]);
    }
    add(res, Lag(y / 2) - Lag((x - 1) / 2) + mod);
    cout << (long long)res << "\n";
	return ;
}
```
