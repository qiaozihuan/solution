首先将 $a_{2k}$ 取反，然后我们可以得到一个显然的贪心：记当前 $i$ 结尾的最大子段和为 $s$，如果每次让 $s \gets \max(s + a_i, 0)$，然后能切就切，令 $ans \gets ans + \left\lfloor\dfrac{s}{k}\right\rfloor$，$s \gets s \bmod k$。

然后考虑刻画这个过程，我们发现当 $s + a_i$ 在某一刻 $le 0$ 之后，就会让 $s$ 变成 $0$ 从而开始新的一段，找到从 $i$ 开始更新 $s$，第一个让 $s + a_i \le 0$ 的 $j$，那么在处理 $[i, j]$ 时就不用考虑和 $0$ 取 $\max$ 了，可以简单计算贡献。

那么我们可以理解成每次往后跳到第一个 $j$，然后计算贡献，重复这个过程。这启发我们用倍增优化。那么我们只要考虑怎么对于每个 $i$ 找到第一个 $j$，我们记 $s_i$ 表示 $a_i$ 的前缀和 $\bmod k$ 的结果，则要求 $(s_{j - 1} - s_{i - 1}) \bmod k + a_j \le 0$，然后分讨两种情况：
1. $s_{j - 1} \ge s_{i - 1}$，则 $s_{j - 1} + a_j \le s_{i - 1} \le s_{j - 1}$ 的 $i$ 都可以被 $j$ 更新到
2. $s_{j - 1} < s_{i - 1}$，则 $s_{i - 1} \ge \max(s_{j - 1} + 1, s_{j - 1} + a_j + k)$ 的 $i$ 都可以被 $j$ 更新到。
从大到小枚举 $j$ 用于更新，容易用珂朵莉树做到 $\mathcal{O}(n \log n)$。加上倍增，总复杂度 $\mathcal{O}(n \log n)$。
```cpp
namespace Loop1st {
int n, Q, f[20][N];
ll k, a[N], s[N], pre[N], g[20][N];
map<ll, int>mp;
void split(ll x) {
    auto it = prev(mp.upper_bound(x));
    mp[x] = it -> second;
}
void assign(ll l, ll r, int v) {
    l = max(l, 0ll); r = min(r, k - 1);
    if (l > r) return ;
    r++; split(l); split(r);
    auto it = mp.find(l);
    while (it -> first != r) it = mp.erase(it);
    mp[l] = v;
}
int ask(ll x) {
    return prev(mp.upper_bound(x)) -> second;
}
void Main(int tc) {
    cin >> n >> Q >> k;
    mp[0] = mp[k + 1] = n + 1;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        if (i % 2 == 0) a[i] = -a[i];
        pre[i] = pre[i - 1] + a[i];
        s[i] = (s[i - 1] + a[i]) % k;
        if (s[i] < 0) s[i] += k;
    }
    for (int i = n; i; i--) {
        if (a[i] < 0) {
            assign(s[i - 1] + a[i], s[i - 1], i);
            assign(max(s[i - 1] + 1, s[i - 1] + a[i] + k), k - 1, i);
        }
        f[0][i] = ask(s[i - 1]);
        g[0][i] = (pre[f[0][i] - 1] - pre[i - 1]) / k;
        // dbg(i, f[0][i], g[0][i]);
    }
    f[0][n + 1] = f[0][n + 2] = n + 1;
    for (int d = 1; d < 20; d++) {
        f[d][n + 1] = f[d][n + 2] = n + 1;
        for (int i = 1; i <= n; i++) {
            f[d][i] = f[d - 1][f[d - 1][i] + 1];
            g[d][i] = g[d - 1][i] + g[d - 1][f[d - 1][i] + 1];
        }
    }
    while (Q--) {
        int l, r; cin >> l >> r;
        ll res = 0;
        for (int d = 19; ~d; d--) {
            if (f[d][l] && f[d][l] <= r) {
                res += g[d][l];
                l = f[d][l] + 1;
            }
        }
        if (l <= r) res += (pre[r] - pre[l - 1]) / k;
        cout << res << '\n';
    }
}

}
```
