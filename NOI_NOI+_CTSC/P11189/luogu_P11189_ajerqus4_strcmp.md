操作之间满足交换律是非常重要的性质。

这意味着我们可以任意决定当前要做什么类型的操作。

考虑把子树加操作放到后面，链减放到前面。

子树加什么时候能给树全部变成 $0$。当且仅当 $\forall a_u \le 0 \wedge a_{fa_u} \ge a_{u}$。

考虑链减如何把原树变成这样。

注意到链减不改变父亲到儿子的差分，所以如果初始有 $a_{fa_u} > a_u$ 那就只能输出 `Shuiniao` 了。

判掉，现在的限制只是根结点必须 $\le 0$。

注意到根结点的值是原值减去所有链减操作执行的次数。

设 $f_u$ 代表 $u$ 子树内最多进行 $f_u$ 次链减。

限制变为：

$$
\begin{aligned}
& v \in \text{subtree}(u) \\
& a_u - \sum g \ge a_v - g_v,\,0 \le g_v \le f_v \\
& f_u \leftarrow \sum g
\end{aligned}
$$

注意到 $f_u$ 的取值合法性必然是 $1111\dots10\dots0000$ 的形式的。

所以二分 $f_u$ 的值（也就是 $\sum g$），然后贪心判定即可。

时间复杂度 $\Theta(n \log n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pll = pair<ll, ll>;
const int maxn = 2e5 + 10, mod = 1e9 + 7; 
int C, T, n, fg; ll a[maxn], f[maxn]; vector<int> g[maxn];
inline int ck(int u, ll mid) {
    ll w = 0;
    for (int v : g[u]) w += max(a[v] + mid - a[u], 0LL);
    if (w > mid) return 0; w = 0;
    for (int v : g[u]) if (a[u] - mid < a[v] - f[v]) return 0; 
    return 1;
}
void dfs(int u, int fa) {
    f[u] = 1e13; 
    if (!fg || g[u].empty()) return; 
    ll l = 0, r = 0;
    for (int v : g[u]) dfs(v, u), r += f[v];
    while (l <= r) {
        ll mid = l + r >> 1;
        if (ck(u, mid)) l = mid + 1;
        else r = mid - 1;
    }
    f[u] = l - 1;
    if (f[u] < 0) fg = 0;
}
int main() {
    scanf("%d%d", &C, &T);
    while (T--) {
        scanf("%d", &n); int x;
        rep(i, 2, n) scanf("%d", &x), g[x].pb(i);
        rep(i, 1, n) scanf("%lld", &a[i]);
        fg = 1; dfs(1, 0);
        puts((fg && f[1] >= a[1]) ? "Huoyu" : "Shuiniao");
        rep(i, 1, n) g[i].clear(), f[i] = 0;
    }
    return 0;
}
```
