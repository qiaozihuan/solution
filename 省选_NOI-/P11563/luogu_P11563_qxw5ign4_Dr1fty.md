好厉害的题。

### Solution

首先把 $(i, a_i)$ 都连上无向边，造出来一个基环树森林。

注意到排列连完边了之后构成一个有向环的集合，那么把边看作等量关系，会发现问题等价于在无向图上每条边任选一条方向使得这个有向环集合能够包含这个无向图的有向图的方案数。

然后你会发现在无向图中，基环数的环有可能是二元环，这种情况我们直接把它看作一整条等价的链方便统计。

显然，如果图中存在度数大于 $2$ 的点就无解。

接下来图由环和链构成。

接下来分讨，把自环、环和链的个数求出来做掉。

但是这样做会发现对于二元环会寄，原因是二元环中正反是无所谓的，那么我们就钦定不变的二元环的个数，然后容斥就可以去重了，注意实际上是跟链一起做掉的。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
constexpr int64_t P = 998244353;
constexpr size_t N = 1e6 + 7;
auto fpow = [](i64 a, int x) {
    i64 ans = 1;
    for (; x; x >>= 1, a = a * a % P)
        if (x & 1) ans = ans * a % P;
    return ans;
};
auto get_factorial = [](i64 *f, i64 *g, size_t n) -> void {
    f[0] = g[0] = 1;
    for (size_t i = 1; i <= n; i ++) f[i] = f[i - 1] * i % P;
    g[n] = fpow(f[n], P - 2);
    for (size_t i = n - 1; i; i --) g[i] = (i + 1) * g[i + 1] % P;
};
int n;
bool vis[N];
i64 fc[N], ifc[N], ans;
set <int> e[N];
auto C = [](i64 n, i64 m) {
    return n < 0 || m < 0 || n < m ? 
        0ll : fc[n] * ifc[m] % P * ifc[n - m] % P;
};
void dfs (int u, int &x, int &y) {
    vis[u] = 1; x ++; y += e[u].size();
    for (auto v : e[u]) if (!vis[v]) dfs (v, x, y);
}

int main() {
    cin.tie(nullptr) -> sync_with_stdio(false);
    cin >> n;
    for (int i = 1, w; i <= n; i ++) 
        cin >> w, e[i].insert(w), e[w].insert(i);
    get_factorial (fc, ifc, n);
    for (int i = 1; i <= n; i ++) if (e[i].size() > 2 || 
        (e[i].size() == 2 && find(e[i].begin(), e[i].end(), i) != 
        e[i].end())) return cout << 0 << '\n', 0; 
    int cyc = 0, lin = 0, cnt = 0;
    for (int i = 1; i <= n; i ++) {
        if (!vis[i]) {
            int x = 0, y = 0;
            dfs (i, x, y);
            if (x == 1) continue;
            if (x * 2 == y) /*环*/ cyc ++;
            else if (x == 2) /*二元环*/ cnt ++;
            else lin ++;
        }
    }
    for (int i = 0; i <= cnt; i ++) {
        ans = (ans + C(cnt, i) * fpow(2, lin + cnt - i) % P *
        fc[lin + cnt - i] % P * (i % 2 ? P - 1 : 1) % P) % P;
    }
    cout << ans * fpow(2, cyc) % P << '\n';
    return 0; 
}
```
