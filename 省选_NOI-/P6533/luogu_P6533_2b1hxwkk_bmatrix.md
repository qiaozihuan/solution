[题面](https://www.luogu.com.cn/problem/P6533)。

为啥都是线段树。。。来一发最劣 $O(nc+qc^2)$，实际远远跑不到的做法。

首先考虑补集转化，用总方案数减去 $\le c$ 个人买彩色画的方案数。

显然总方案数 $tot=\prod_{i=1}^na_i+b_i$，后者容易想到用背包求出：设 $f_{i,j}$ 表示只考虑前 $i$ 个人，有 $j$ 个人买了彩色画的方案数，显然有：（为方便表述，不妨认为 $j<0$ 时 $f$ 为 $0$）
$$
f_{i,j}=b_if_{i-1,j}+a_if_{i-1,j-1}
$$
修改时直接退背包即可，不会退背包的看 [这题](https://www.luogu.com.cn/problem/P4141)。

于是我们写出了如下 $O((n+q)c)$ 的代码，喜提 56pts：

```cpp
constexpr int N = 1e5 + 5, C = 25, mod = 1e4 + 7;

ll pw(ll a, ll b = mod - 2, ll res = 1) {
    for(; b; b >>= 1, a = a * a % mod)
        if(b & 1) res = res * a % mod;
    return res;
}

int n, c, a[N], b[N];
ll f[C];

void mian() {
    read(n, c);
    rep(i, 1, n) read(a[i]);
    rep(i, 1, n) read(b[i]);
    f[0] = 1;
    rep(i, 1, n) per(j, c - 1, 0) {
        (f[j] *= b[i]) %= mod;
        if(c) (f[j] += f[j - 1] * a[i]) %= mod;
    }
    ll tot = 1;
    rep(i, 1, n) (tot *= a[i] + b[i]) %= mod;
    int q; read(q);
    while(q--) {
        int p, x, y;
        read(p, x, y);
        int inv = pw(b[p]);
        rep(j, 0, c - 1) {
            if(c) (f[j] -= f[j - 1] * a[p]) %= mod;
            (f[j] += mod) %= mod;
            (f[j] *= inv) %= mod;
        }
        (tot *= pw(a[p] + b[p])) %= mod;
        per(j, c - 1, 0) {
            (f[j] *= y) %= mod;
            if(c) (f[j] += f[j - 1] * x) %= mod;
        }
        (tot *= x + y) %= mod;
        a[p] = x, b[p] = y;
        int res = tot;
        rep(j, 0, c - 1) res = (res - f[j] + mod) % mod;
        cout << res << endl;
    }
}
```

WA 的原因是我们退背包和重新计算 $tot$ 时需要用除法，而本题模数过小导致可能除数为 $0$。

考虑在 DP 时跳过 $b=0$ 的情况，把 $b=0$ 的所有位置放在一个 `set` 里，询问时再计算。

这样每次询问的代价是 $c\times$ `set` 大小 的。但是我们发现，当进行了 $c$ 次 $b=0$ 的转移后，$f$ 的所有位置就都是 $0$ 了，因此把这部分判掉，单次询问最劣就是 $O(c^2)$ 的了。

$tot$ 的计算更加简单，只需要记录现在有几个 $(a_i+b_i)\bmod P=0$ 的位置即可。

是目前的最优解：

```cpp
constexpr int N = 1e5 + 5, C = 25, mod = 1e4 + 7;

ll pw(ll a, ll b = mod - 2, ll res = 1) {
    for(; b; b >>= 1, a = a * a % mod)
        if(b & 1) res = res * a % mod;
    return res;
}

int n, c, a[N], b[N];
ll f[C], g[C];

void mian() {
    read(n, c);
    rep(i, 1, n) read(a[i]);
    rep(i, 1, n) read(b[i]);
    f[0] = 1;
    int ab0 = 0;
    multiset<int> st;
    rep(i, 1, n) {
        a[i] %= mod, b[i] %= mod;
        if(b[i] == 0) st.emplace(a[i]);
        else {
            per(j, c - 1, 0) {
                (f[j] *= b[i]) %= mod;
                if(j) (f[j] += f[j - 1] * a[i]) %= mod;
            }
        }
    }
    ll tot = 1;
    rep(i, 1, n) {
        if((a[i] + b[i]) % mod == 0) ++ab0;
        else (tot *= a[i] + b[i]) %= mod;
    }
    int q; read(q);
    while(q--) {
        int p, x, y;
        read(p, x, y);
        x %= mod, y %= mod;
        if(b[p] == 0) st.erase(st.find(a[p]));
        else {
            int inv = pw(b[p]);
            rep(j, 0, c - 1) {
                if(j) (f[j] -= f[j - 1] * a[p]) %= mod;
                (f[j] += mod) %= mod;
                (f[j] *= inv) %= mod;
            }
        }
        if((a[p] + b[p]) % mod == 0) --ab0;
        else (tot *= pw(a[p] + b[p])) %= mod;
        if(y == 0) st.emplace(x);
        else {
            per(j, c - 1, 0) {
                (f[j] *= y) %= mod;
                if(j) (f[j] += f[j - 1] * x) %= mod;
            }
        }
        if((x + y) % mod == 0) ++ab0;
        else (tot *= x + y) %= mod;
        a[p] = x, b[p] = y;
        int res = ab0 ? 0 : tot;
        if(!st.empty()) {
            if(st.size() > c) memset(g, 0, sizeof g);
            else {
                memcpy(g, f, sizeof f);
                for(auto a : st) {
                    per(j, c - 1, 0) {
                        g[j] = 0;
                        if(j) g[j] = g[j - 1] * a % mod;
                    }
                }
            }
            rep(j, 0, c - 1) res = (res - g[j] + mod) % mod;
        }
        else {
            rep(j, 0, c - 1) res = (res - f[j] + mod) % mod;
        }
        cout << res << endl;
    }
}
```
