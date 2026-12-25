~~大半夜写篇题解真的很急屎~~

## 思路

首先分析题意，不难发现由等号相连的式子可以直接视作一个整体，考虑使用并查集。

然后发现一个现象，当一个式子有比它更优先的时候，我们可以将其视作比他更优先的式子的儿子，此时不难发现，整个题目给的所有信息可以变成一个森林，然后重新建一个虚点将所有树都连在一起即可，发现变成了子树与子树之间的排列组合问题。

我们详细来说，假设有式子 $a_1,a_2,a_3,a_4$，假设有：

$$a_1 < a_2$$
$$a_3 < a_4$$

不难发现我们只是针对这两个式子的分段排列组合，在树上来说，也就是子树分成多少个部分，方案与方案之间的排列组合。

考虑遍历一棵树的时候有这两个部分：当前探明的部分 $t_1$ 与最新探明但是没有统计进去的部分 $t_2$，考虑到我们上面的思考，我们定义 $dp_{i, j}$ 为 $i$ 的子树分成 $j$ 段的方案数。同时我们考虑这两个部分合起来的树称为 $t$，假设有 $k$ 段，发现 $t$ 的每一段可能是两个部分分别的单独一段，也可能是两个部分的某一段合起来的。（这是因为每一个子树是处于一个相对独立的状态的），那么我们考虑转移方程。

首先不难想到：$dp_{t_1, u} \times dp_{t_2, v}$，但是我们还发现需要排列组合。先想到在 $k$ 段里选择 $u$ 个位置放 $t_1$，但是根据我们前面说的：

- 假设有 $k$ 段，发现 $t$ 的每一段可能是两个部分分别的单独一段，也可能是两个部分的某一段合起来的。

所以 $k \leq u+v$，那么我们此时剩下 $k-u$ 个位置，考虑现在提前选出来的 $u$ 个位置里选择 $v-(k-u)$ 个位置合并，剩下就可以和 $v$ 剩下的一一对应。那么式子就变成：

$$dp_{t, k} = dp_{t_1, u} \times dp_{t_2, v} \times C_k^u \times C_u^{v-(k-u)}$$

同时发现 $k$ 的限制是 $k \leq u+v$，所以我们可以枚举 $u$ 和 $v$，然后再统计 $k$。

然后跑个树上背包就行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
const int N = 2e2+100;
const int MOD = 1e9+7;

struct P {
    int a, b;
    char op;
}pan[N];

struct R {
    int u, v, lst, w;
}road[N<<1];

ll n, m, tot, final[N], fa[N], col[N], cnt, c[N][N], si[N], tmp[N];
ll dp[N][N];
bool check[N][N], hav[N];

void add (int u, int v) {
    road[++tot].u = u, road[tot].v = v, road[tot].lst = final[u], final[u] = tot;
}

void C () {
    c[0][0] = c[1][0] = c[1][1] = 1;
    for (int i = 2;i <= 150;i++) {
        c[i][0] = c[i][i] = 1;
        for (int j = 1;j < i;j++) {
            c[i][j] = (c[i-1][j] + c[i-1][j-1]) % MOD;
        }
    }
}

int find (int a) {
    if (fa[a] == a) return a;
    return fa[a] = find(fa[a]);
}

void merge (int a, int b) {
    int faa = find(a), fab = find(b);
    if (faa != fab) fa[faa] = fab;
}

void floyd () {
    for (int k = 1;k <= n;k++) 
        for (int i = 1;i <= n;i++)
            for (int j = 1;j <= n;j++) 
                check[i][j] |= check[i][k] & check[k][j];
}

void dfs (int now) {
    dp[now][0] = 1;
    for (int i = final[now];i;i = road[i].lst) {
        int to = road[i].v;
        dfs(to);
        for (int k = 0;k <= si[now] + si[to];k++) tmp[k] = 0;
        for (int u = 0;u <= si[now];u++) {
            for (int v = 0;v <= si[to];v++) {
                for (int k = max(u, v);k <= u+v;k++) {
                    tmp[k] = (tmp[k] + 1ll * dp[now][u] * dp[to][v] % MOD * 
                        c[k][u] % MOD * c[u][v-(k-u)] % MOD) % MOD;
                }
            }
        }
        for (int k = 0;k <= si[now] + si[to];k++) dp[now][k] = tmp[k];
        si[now] += si[to];
    }
    si[now]++; // 补回最初的根节点
    for (int i = si[now];i;i--) dp[now][i] = dp[now][i-1];
    dp[now][0] = 0;
}

void solve () {
    cin >> n >> m;
    for (int i = 1;i <= n;i++) fa[i] = i;
    for (int i = 1;i <= m;i++) {
        cin >> pan[i].a >> pan[i].op >> pan[i].b;
        if (pan[i].op == '=') merge(find(pan[i].a), find(pan[i].b)); 
    }

    for (int i = 1;i <= n;i++) if (fa[i] == i) col[i] = ++cnt;
    n = cnt;
    for (int i = 1;i <= m;i++) {
        if (pan[i].op == '=') continue;
        check[col[find(pan[i].a)]][col[find(pan[i].b)]] = 1;
    }
    floyd();
    for (int i = 1;i <= n;i++) 
        for (int j = 1;j <= n;j++)
            if (check[i][j] & check[j][i]) { cout << "0\n"; return; }
    C();
    for (int i = 1;i <= m;i++) {
        if (pan[i].op == '=') continue;
        bool flag = false;
        int faa = find(pan[i].a), fab = find(pan[i].b);
        faa = col[faa], fab = col[fab];
        for (int k = 1;k <= n;k++) {
            if (check[faa][k] & check[k][fab]) { flag = true; break; }
        }
        if (flag) continue;
        add(faa, fab);
        hav[fab] = true;
    }

    for (int i = 1;i <= n;i++) if (!hav[i]) add(0, i);
    dfs(0);
    ll ans = 0;
    for (int i = 1;i <= n+1;i++) 
        ans = (ans + dp[0][i]) % MOD;
    cout << ans << "\n";
}

int main () {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    int _ = 1;
    while (_--) solve();
    return 0;
}
```
