发现求 $LRP(a,b)$ 时，存在 $a_j$ 和 $j$ 两个没有直接关系的变量，所以应该不能用数据结构一步得答案。

可以想到哈希。

先考虑 $a_j$。

预处理从根节点到每一个节点的哈希值 $hs_i$，树上倍增处理树上任何一段深度由大到小的序列的哈希值和 LCA。

考虑查询从 $u$ 到 $v$ 的一段序列的哈希值，设 $u,v$ 的 LCA 为 $p$，这个序列的哈希值为从 $u$ 到 $p$ 的哈希值：$hash(u,p)=hs_u-hs_{fa_p}\times base^{dep_u-dep_{fa_p}}$，加上从 $p$ 到 $v$ 的哈希值（用倍增求，代码如下）。

```cpp
static inline ull hsh(int x, int k) { // x 往上的长度为 k 的路径的哈希
    ull ret = 0;
    for (int i = 20; i >= 0; --i)
        if ((k >> i) & 1) {
            int len = dep[x] - dep[st[x][i]];
            ret = ret * power[len] + wst[x][i];
            x = st[x][i];
        }
    return ret;
}
```

再考虑第二个变量 $j$，直接预处理（代码如下），因为哈希的本质是一个 $base$ 进制的数对 $mod$ 取模的值，所以可以直接与 $a_j$ 的哈希值相加得到该序列总体的哈希值。

```cpp
for (int i = 1; i <= n; ++i) {
    jer[i] = jer[i - 1] + power[i - 1] * i;
}
```

显然 $LRP(a,b)$ 有单调性，可以二分答案。并且，新添加的点不会对答案造成影响，可以离线询问，便于预处理。

代码

```cpp
#include <iostream>
#include <tuple>
#include <vector>

#define ull unsigned long long

using namespace std;

const int base = 131;

int n, m, idx;
vector<int> vec[200005];
vector<tuple<int, int, int, int>> question;
int a[200005];
int w[200005];
int f[200005];
int dep[200005];
int st[200005][25];  // 倍增 LCA
ull wst[200005][25]; // 哈希
ull hs[200005];
ull power[200005]; // 预处理 base 的幂
ull jer[200005];   // 预处理 j 的幂

static inline void dfs(int u, int fa) {
    st[u][0] = fa;
    wst[u][0] = w[u];
    hs[u] = hs[fa] * base + w[u];
    f[u] = fa;
    dep[u] = dep[fa] + 1;
    for (int i = 1; i <= 20; ++i) {
        st[u][i] = st[st[u][i - 1]][i - 1];
        wst[u][i] = wst[u][i - 1] * power[dep[st[u][i - 1]] - dep[st[st[u][i - 1]][i - 1]]] + wst[st[u][i - 1]][i - 1];
    }
    for (auto v : vec[u]) {
        if (v == fa) {
            continue;
        }
        dfs(v, u);
    }
}
static inline int LCA(int u, int v) { // 最近公共祖先
    if (dep[u] < dep[v]) {
        swap(u, v);
    }
    for (int i = 20; i >= 0; --i) {
        if (dep[st[u][i]] >= dep[v]) {
            u = st[u][i];
        }
    }
    if (u == v) {
        return u;
    }
    for (int i = 20; i >= 0; --i) {
        if (st[u][i] != st[v][i]) {
            u = st[u][i];
            v = st[v][i];
        }
    }
    return st[u][0];
}
static inline int jump(int x, int k) { // 跳到 x 的 k 级祖先
                                       // 这和 轻重路径 的求法如出一辙
    for (int i = 20; i >= 0; --i) {
        if ((k >> i) & 1) {
            x = st[x][i];
        }
    }
    return x;
}
static inline ull hsh(int x, int k) { // x 往上的长度为 k 的路径的哈希
    ull ret = 0;
    for (int i = 20; i >= 0; --i)
        if ((k >> i) & 1) {
            int len = dep[x] - dep[st[x][i]];
            ret = ret * power[len] + wst[x][i];
            x = st[x][i];
        }
    return ret;
}
static inline ull Hash(int x, int y) {
    return hs[x] - hs[f[y]] * power[dep[x] - dep[f[y]]];
}
static inline ull get(int x, int y, int lca, int len) {
    int fl = dep[x] - dep[lca] + 1;
    if (len <= fl) {
        y = jump(x, len - 1);
        return Hash(x, y);
    }
    len -= (dep[x] - dep[lca] + 1);
    ull ans = Hash(x, lca);
    y = jump(y, dep[y] - dep[lca] - len);
    ans = ans + power[dep[x] - dep[lca] + 1] * hsh(y, len);
    return ans;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m >> idx;
    for (int i = 1; i <= n; ++i) {
        cin >> w[i];
    }
    for (int i = 1; i < n; ++i) {
        int u, v;
        cin >> u >> v;
        vec[u].push_back(v);
        vec[v].push_back(u);
    }
    while (m--) {
        int opt;
        cin >> opt;
        if (opt == 1) {
            int u1, v1, u2, v2;
            cin >> u1 >> v1 >> u2 >> v2;
            question.push_back(make_tuple(u1, v1, u2, v2)); // 询问离线
                                                            // 方便预处理
        } else {
            int u, x;
            cin >> u >> x;
            ++n;
            vec[u].push_back(n);
            w[n] = x;
        }
    }
    power[0] = 1;
    for (int i = 1; i <= n; ++i) {
        power[i] = power[i - 1] * base;
        jer[i] = jer[i - 1] + power[i - 1] * i;
    }
    dfs(1, 0);
    for (auto [u1, v1, u2, v2] : question) {
        int lca1 = LCA(u1, v1);
        int lca2 = LCA(u2, v2);
        int dis1 = dep[u1] + dep[v1] - dep[lca1] - dep[f[lca1]];
        int dis2 = dep[u2] + dep[v2] - dep[lca2] - dep[f[lca2]];
        int l = 1;
        int r = min(dis1, dis2);
        int ans = 0;
        while (l <= r) {
            int mid = (l + r) >> 1;
            if ((get(u1, v1, lca1, mid) + jer[mid]) == (get(u2, v2, lca2, mid))) {
                l = mid + 1;
                ans = mid;
            } else {
                r = mid - 1;
            }
        }
        cout << ans << endl;
    }
    return 0;
}
```

自然溢出哈希可过，应该没有我这种用 $10^{11}+3$ 作模数的见祖宗人吧。
