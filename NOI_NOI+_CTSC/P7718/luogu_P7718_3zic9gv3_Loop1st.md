首先大概率是要差分的，目标是除了 $d_0$ 和 $d_{n - 1}$ 差分数组（这里是 0-indexed 的）都为 $0$，然后区间修改可以变成两个操作：

1. 单点修 $d_x$
2. 选择 $x, y, d_x \leftarrow d_x + k, d_y \leftarrow d_y - k$

然后考虑图论建模，操作 $1$ 就是自环，操作 $2$ 是连边，不考虑 $0, n - 1$ 两个点，连完边之后会形成若干个连通块，对于每个连通块，将所有点转移到一个点上，如果所有元素和为 $0$ 直接不管，否则要对这个点进行一次操作 $1$，转移到 $0$ 或 $n - 1$，所以每个连通块 $S$ 的操作次数为 $|S| - [\sum\limits_{i \in S} d_i = 0]$。要相当于划分出尽量多的和为 $0$ 的连通块，dp 即可，答案为 $n - 1$ 减去这个值。

考虑计算方案，在最优的情况下，对于一个连通块 $S$，由于有 $|S| - 1$ 条边，所以是树，根据无根数计数，有 $|S|^{|S| - 2}$ 种方案，如果和不为 $0$ 需要找一个点修改，并且单点修改是有两种区间可以选择的，所以方案数为 $|S|^{|S| - 2} \times 2|S| = 2|S|^{|S| - 1}$，转移考虑枚举包含 lowbit 的 $S$ 子集即可，因为对于 $S$ 的子集 $T, S$ 和 $S \setminus T$ 之间有且只有一个包含 lowbit。

时间复杂度 $\mathcal{O}(3^{m})$，其中 $m = n - 1$。

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int N = 19, mod = 1e9 + 7;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    cout << arg << ' ';
    dbg(args...);
}
int n, a[N], d[N], f[1 << N], g[1 << N], pw[N];
ll sum[1 << N];
int qpow(int a, int b) {
    int res = 1;
    for (; b; b >>= 1, a = (ll)a * a % mod) if (b & 1) res = (ll)res * a % mod;
    return res;
}
int main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n;
    for (int i = 0; i < n; i++) cin >> a[i];
    n--;
    for (int i = 0; i < n; i++) d[i] = a[i + 1] - a[i];
    for (int s = 0; s < (1 << n); s++) for (int i = 0; i < n; i++) if (s >> i & 1) sum[s] += d[i];
    pw[1] = 1;
    for (int i = 2; i <= n; i++) pw[i] = qpow(i, i - 2);
    for (int s = 1; s < (1 << n); s++) {
        f[s] = !sum[s];
        int cnt = __builtin_popcount(s);
        for (int t = (s - 1) & s; t; t = (t - 1) & s) f[s] = max(f[s], f[t] + f[s ^ t]);
        if (!sum[s] && f[s] == 1) g[s] = pw[cnt];
        else if (sum[s] && !f[s]) g[s] = 2ll * pw[cnt] * cnt % mod;
        int low = s & -s;
        for (int t = (s - 1) & s; t; t = (t - 1) & s) if (!sum[t] + f[s ^ t] == f[s] && (t & low) == low) {
            cnt = __builtin_popcount(t);
            g[s] = (g[s] + (ll)g[s ^ t] * (!sum[t] ? pw[cnt] : 2ll * pw[cnt] * cnt % mod) % mod) % mod;
        }
    }
    int all = (1 << n) - 1, ans = (n + 1) - 1 - f[all], way = g[all];
    for (int i = 1; i <= ans; i++) way = (ll)way * i % mod;
    cout << ans << '\n' << way << '\n';
    return 0;
}
~~~
