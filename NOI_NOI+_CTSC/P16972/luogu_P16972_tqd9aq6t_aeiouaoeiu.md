巧了，你怎么知道我也只会 $\Omicron(n^3)$ dp。

首先确定一点，这个题目里的子树定义是：任选一个点，然后取以这个点为根的子树。

无标号有根有序树，将其按顺序 dfs 时的进栈、出栈操作按顺序记录下来，可以变成一个 01 串。其子树可以看作这个串的一个子串。这里认为根节点也有进栈出栈行为，即这个串开头总是 $1$，结尾总是 $0$。

这个串可以转为一个 dyck 路，于是总方案数是一个卡特兰数乘 $2^n$。接下来均只讨论合法方案数，且默认将树视作 01 串。

考虑一颗已经确定的树 $Y$ 的贡献。

在 $Y$ 中匹配 $X_1,\ldots,X_k$，将匹配到的区间标出来，容易发现这些区间包含但不相离，证明是假设两个区间相交但不包含，此时考虑相交部分，其一定包括了左边区间将根节点出栈的部分，对右边区间，相交部分是其开头，但右边区间并不包含左边根节点入栈的部分，于是会出现将空栈顶端弹出的不合法情况。用类似的方法可以证明，这些区间不共用左右端点（默认 $X_i$ 互不相同）。

于是这些匹配区间形成一个树状结构，对这个树状结构做树上背包可以得到答案。具体地，设 $h_{i, j}$ 表示考虑到节点 $i$，这个节点所代表区间内标记了 $j$ 个点的方案数，那么合并形如 $h_{u, i}\times h_{v, j}\to h'_{u, i + j}$，一个节点计算完后，令 $0\to h_{i, j}(j<c_i)$。这样可以得到每个区间的贡献。对 $X_1,\ldots, X_k$ 建立 ACAM，在 ACAM 上跑对 $Y$ 的匹配可以得到这些区间。

然后考虑整个问题，那就记录一下当前造出的 $Y$ 在 ACAM 上跳转到哪个节点。设 $f_{i, j, k}$ 表示构造到 01 串第 $i$ 位，当前节点深度为 $j$，在 ACAM 上跳转到节点 $k$ 的方案数。转移有 $f_{i, j, k}\times w_{\text{nxt}_{k, c}}\to f_{i + 1, j\pm 1, \text{nxt}_{k, c}}$。现在问题就是如何计算 $w_i$，即跳到某个节点的贡献。

设在 ACAM 上跳到节点 $p$ 时，完成了对 $X_i$ 的匹配，可得 $X_i$ 是唯一的。在 $X_i$ 中匹配 $X_1,\ldots, X_k$，匹配区间依然形成一个树状结构，套用上文方法做树上背包，可以得到出现一次 $X_i$ 时造成的总贡献。问题是，这个总贡献不等同于 $w_p$，因为 $f$ 的转移过程中，$X_i$ 中所有匹配到的区间都做了一次贡献。所以，若设这些贡献的乘积为 $P$，$X_i$ 实际上造成的贡献为 $w_p=\dfrac {X_i}P$。

对每个 $X_i$ 都算一次贡献，再对应到相应的节点 $p$ 上就可以了。时间复杂度 $\Omicron(n^3+kn^2)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn = 1007, ee = 1e9, p = 998244353;
int C[maxn][maxn];
int n, k, c[maxn], f[2][407][807], ans;
string tr[maxn];
int nxt[maxn][2], fail[maxn], cnt, to[maxn], Len[maxn], m[maxn];
int g[maxn], w[maxn], h1[maxn][maxn], h2[maxn][maxn];
int siz[maxn], tmp[maxn], t2[maxn];
vector<int> edge[maxn];
vector<pair<int, int>> e2[maxn];
void ups(int &a, int b) {
    a = (a + b >= p) ? (a + b - p) : (a + b);
}
int qpow(int a, int b) {
    int E = 1;
    for (; b; b >>= 1, a = 1ll * a * a % p) {
        if (b & 1) {
            E = 1ll * E * a % p;
        }
    }
    return E;
}
void dfs(int u, string &S) {
    S.push_back('1');
    for (auto v : edge[u]) dfs(v, S);
    S.push_back('0');
}
void dfs2(int u) {
    for (auto v : edge[u]) {
        if (to[u] && !to[v]) to[v] = to[u];
        dfs2(v);
    }
}
void insert(string &S, int id) {
    int u = 0, ch;
    for (auto x : S) {
        ch = x - '0';
        if (!nxt[u][ch]) nxt[u][ch] = ++cnt;
        u = nxt[u][ch];
    }
    to[u] = id;
}
void build(void) {
    queue<int> q;
    for (int i = 0; i <= 1; i++) {
        if (nxt[0][i]) q.push(nxt[0][i]);
    }
    for (int u; !q.empty(); ) {
        u = q.front(), q.pop();
        for (int i = 0; i <= 1; i++) {
            if (nxt[u][i]) q.push(nxt[u][i]), fail[nxt[u][i]] = nxt[fail[u]][i];
            else nxt[u][i] = nxt[fail[u]][i];
        }
    }
    for (int i = 1; i <= cnt; i++) {
        edge[fail[i]].pb(i);
    }
    dfs2(0);
}
void calc(int u) {
    g[u] = m[u], w[u] = 1, h1[u][0] = 1;
    h2[u][0] = 1;
    int cur = Len[u] + 1, v, l;
    for (auto x : e2[u]) {
        v = x.first, l = x.second;
        g[u] -= g[v], w[u] = w[u] * 1ll * w[v] % p;
        if (l >= cur) continue;
        cur = l - Len[v] + 1;
        for (int i = 0; i <= siz[u]; i++) {
            tmp[i] = h1[u][i], h1[u][i] = 0;
            t2[i] = h2[u][i], h2[u][i] = 0;
        }
        for (int i = 0; i <= siz[u]; i++) {
            for (int j = 0; j <= m[v]; j++) {
                ups(h1[u][i + j], tmp[i] * 1ll * h1[v][j] % p);
                h2[u][i + j] |= (t2[i] & h2[v][j]);
            }
        }
        siz[u] += m[v];
    }
    for (int i = 0; i <= siz[u]; i++) {
        tmp[i] = h1[u][i], h1[u][i] = 0;
        t2[i] = h2[u][i], h2[u][i] = 0;
    }
    for (int i = 0; i <= siz[u]; i++) {
        for (int j = 0; j <= g[u]; j++) {
            ups(h1[u][i + j], tmp[i] * 1ll * C[g[u]][j] % p);
            h2[u][i + j] |= t2[i];
        }
    }
    siz[u] += g[u];
    for (int i = 0; i < c[u]; i++) h1[u][i] = h2[u][i] = 0;
    for (int i = c[u]; i <= siz[u]; i++) {
        if (h2[u][i]) {
            w[u] = h1[u][i] * 1ll * qpow(w[u], p - 2) % p;
            break;
        }
    }
}
int main(void) {
    //freopen("data.in", "r", stdin);
    //freopen("data.out", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);
    
    for (int i = 0; i < maxn; i++) {
        C[i][0] = 1;
        for (int j = 1; j <= i; j++) {
            C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % p;
        }
    }
    cin >> n >> k;
    if (n == 1) {
        cout << qpow(2, p - 2) << "\n";
        exit(0);
    }
    map<string, int> pm;
    string ts;
    for (int i = 1; i <= k; i++) {
        cin >> m[i] >> c[i];
        for (int j = 1, t; j <= m[i]; j++) {
            cin >> t;
            for (int x; t--; ) {
                cin >> x;
                edge[j].pb(x);
            }
        }
        ts.clear();
        dfs(1, ts);
        if (pm.count(ts)) pm[ts] = max(pm[ts], c[i]);
        else pm[ts] = c[i];
        for (int j = 1; j <= m[i]; j++) edge[j].clear();
    }
    k = 0;
    for (auto x : pm) {
        tr[++k] = x.first, c[k] = x.second;
    }
    for (int i = 1; i <= k; i++) {
        insert(tr[i], i);
        Len[i] = tr[i].size();
        m[i] = Len[i] / 2;
    }
    build();
    for (int i = 1; i <= k; i++) {
        int u = 0, len = tr[i].size();
        for (int j = 0; j < len - 1; j++) {
            u = nxt[u][tr[i][j] - '0'];
            if (to[u]) e2[i].pb(to[u], j);
        }
        reverse(e2[i].begin(), e2[i].end());
    }
    w[0] = 1;
    vector<int> id(k + 1);
    for (int i = 1; i <= k; i++) id[i] = i;
    sort(id.begin(), id.end(), [&](int x, int y) {return tr[x].size() < tr[y].size();});
    for (int i = 1; i <= k; i++) calc(id[i]);
    f[0][0][0] = 1;
    for (int i = 1, i0 = 0, i1 = 1; i <= 2 * n; i++) {
        memset(f[i1], 0, sizeof(f[i1]));
        for (int j = (i != 1); j <= n; j++) {
            for (int x = 0; x <= cnt; x++) {
                if (i <= 2 * n - 2) {
                    ups(f[i1][j + 1][nxt[x][1]], f[i0][j][x] * 1ll * w[to[nxt[x][1]]] % p);
                }
                if (i > 2) {
                    ups(f[i1][j - 1][nxt[x][0]], f[i0][j][x] * 1ll * w[to[nxt[x][0]]] % p);
                }
            }
        }
        i0 ^= 1, i1 ^= 1;
    }
    for (int i = 0; i <= cnt; i++) ups(ans, f[0][0][i]);
    int tot = (C[2 * n - 2][n - 1] + p - C[2 * n - 2][n]) % p * 1ll * qpow(2, n) % p;
    cout << ans * 1ll * qpow(tot, p - 2) % p << "\n";

    return 0;
}
```
:::
