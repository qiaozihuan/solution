出题人生成函数水平不足，因此只能想到立方的 ACAM DP 做法，在此致歉。赛时过 T4 的应该都是 GF 做法吧。

# Subtask 1

暴力枚举树的形态，二进制枚举节点是否在 $S$ 中，判掉同构的树，模拟即可。

一种写起来更简单的暴力是将树匹配转化为括号序列做匹配，然后暴力枚举括号序列，详见下文的转化。

# Subtask 2

不难发现概率只是个诈骗的条件，因为**总共会有 $\bm{H_{i-1}}$ 种无标号有根有序树**。其中 $H_i$ 表示第 $i$ 个卡特兰数。所以只需要求出每种可能的 $Y$ 有多少种满足要求的方案即可。

同时因为 $k = 0$，所以对于所有可能的 $Y$，都有 $\omega_Y = 0$。选择方案是唯一的，即什么都不能标记。

所以答案就是 $\dfrac{H_{n - 1}}{H_{n-1}\times 2^n} = \dfrac{1}{2 ^ n}$。

# Subtask 3

Subtask 2 已经提示了卡特兰数，考虑卡特兰数的等价转化，发现**括号序**恰好能与“无标号有根有序树”的条件相匹配。即**任何不同的“无标号有根有序树”都对应着一个唯一的括号序**。于是问题被转化为对括号串进行计数。

具体地，我们可以对树进行一次遍历，求出其欧拉序，然后求出欧拉序中相邻两个节点的深度之差（后一个节点减前一个节点）。容易发现最终形成的序列中只可能包含 $1, -1$。因为**要求整颗子树完全匹配**，所以最后形成的序列前面需要加上一个 $1$，最后需要加上一个 $-1$。

Subtask 3 只有单串进行匹配，且 $C_i = 1$，容易想到 **KMP 上 DP**。定义 $dp_{i, j, k, l}$ 表示考虑到括号序的第 $i$ 个字符，树的深度为 $j$，自动机上的节点为 $k$，上一个标记的节点在位置 $l$ 处的方案数。转移即可。

时间复杂度 $O(n^4)$。

# Subtask 4

容易发现 Subtask 3 中 DP 的最后一维根本没有用，因为只匹配一颗树的情况下**所有匹配的部分必然无交**，所以一旦匹配直接将方案数乘 $C_{m_i}^{C_i}$ 即可。

时间复杂度 $O(n^3)$。

# Subtask 5

由单串变为多串，$C_i$ 依然是 $1$，所以考虑将 Subtask 3 中的 KMP 换成 **AC 自动机**。DP 状态的定义是一样的，每次匹配到一棵树的时候判断该树是否已经被标记掉。直接转移即可。

时间复杂度 $O(n^4)$。

# Subtask 6

注意到所有匹配的部分只会有两种关系：**包含关系**和**不交关系**。在树上就对应着一棵树是另一棵树的子树。

根据这个性质，我们可以将 DP 的第四维去掉，因为只有匹配到一个不包含其他树的树才必须要标记一个节点。所以转移的时候，如果匹配上了不包含其他树的树直接乘一个 $C_{m_i}^{C_i}$ 的系数即可。

时间复杂度 $O(n^3)$。

# Subtask 7

去掉了 $C_i = 1$ 的限制，发现“只有匹配到一个不包含其他树的树才必须要标记一个节点”的性质不成立了。于是可以考虑每匹配完一棵树对当前答案的贡献。

首先，计算匹配到单个树的时候的标记方案数是容易的，直接跑**树上背包**即可。

对于 $Y$ 已经确定了的情况，我们计算的方案数一定是类似于 $res_1\times res_2 \times \cdots \times res_x$ 的形式（$res_i$ 表示匹配的第 $i$ 颗树对结果产生的贡献）。如果要撤销一个树的贡献，则直接除以 $res_i$ 即可。所以我们可以构造每一颗待匹配树的撤销系数，使得在跑 ACAM 上 DP 的时候匹配上该树则乘上该树的撤销系数，就能自动将之前匹配的、包含于当前匹配的树的贡献撤销。

构造 $X_i$ 的撤销系数可以对每棵树再在 ACAM 上匹配一次，发现此时只需要抵消满足下列条件的树 $T$ 的贡献：
- $T$ 为 $X_i$ 的子树。
- 不存在一棵树 $X_j$，满足 $j \ne i$、$T$ 是 $X_j$ 的子树且 $X_j$ 是 $X_i$ 的子树。

为了求出这些满足要求的树，可以在匹配的过程中维护一个**栈**，将当前求得的满足要求的树推入栈中，每次匹配到另一棵树的时候将不满足要求的树弹出栈即可。

最后的该树的撤销系数即为所有满足要求的树的方案数的乘积。

时间复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
using pi=pair<int,int>;
const int N = 405;
const ll mod = 998244353;
bitset<2 * N> s[N];
int n, t, tsz[N];
vector<int> g[N][2 * N];
int cnt = 0, slen[N], sxid[N][2 * N], a[2 * N], h[2 * N], cw[N], treesz[N], lmt[N];
ll cont[N], treedp[N][N], tmpdp[N], treecon[N];
int ch[2 * N][2], idx, ne[2 * N], tid[2 * N];
vector<int> fail[2 * N];
ll qpow(ll a, ll b)
{
    ll res = 1;
    while(b)
    {
        if(b & 1) res = (res * a) % mod;
        b >>= 1;
        a = (a * a) % mod;
    }
    return res;
}
ll fc[2 * N], gc[2 * N];
void init()
{
    fc[0] = gc[0] = 1;
    for(int i = 1; i < 2 * N; i++)
    {
        fc[i] = (fc[i - 1] * i) % mod;
        gc[i] = (gc[i - 1] * qpow(i, mod - 2)) % mod;
    } 
}
ll C(int n, int m)
{
    return (fc[n] * gc[m] % mod * gc[n - m] % mod);
}
void tagdown(int u)
{
    for(auto v : fail[u])
    {
        if(tid[u]) tid[v] = tid[u];
        tagdown(v);
    }
}
void insert(int nid)
{
    int p = 0;
    for(int i = 1; i <= slen[nid]; i++)
    {
        int x = s[nid][i];
        if(ch[p][x] == 0) ch[p][x] = ++idx;
        p = ch[p][x];
    }
    if(tid[p])
    {
        if(cw[nid] > cw[tid[p]])
            tid[p] = nid;
    }
    else tid[p] = nid;
}
void build()
{
    queue<int> q;
    if(ch[0][0]) q.push(ch[0][0]);
    if(ch[0][1]) q.push(ch[0][1]);
    while(!q.empty())
    {
        int u = q.front();
        q.pop();
        for(int i = 0; i < 2; i++)
        {
            int v = ch[u][i];
            if(v) {ne[v] = ch[ne[u]][i]; q.push(v);}
            else ch[u][i] = ch[ne[u]][i];
        }
    }
    for(int i = 1; i <= idx; i++)
        fail[ne[i]].push_back(i);
    tagdown(0);
}
void match1(int nid)
{
    int p = 0;
    for(int i = 1; i <= slen[nid]; i++)
    {
        p = ch[p][s[nid][i]];
        if(tid[p])
            lmt[sxid[nid][i]] = max(lmt[sxid[nid][i]], cw[tid[p]]);
    }
}
void merge(int u, int v)
{
    for(int i = 0; i <= treesz[u]; i++)
    {
        tmpdp[i] = treedp[u][i];
        treedp[u][i] = 0;
    }
    for(int i = 0; i <= treesz[u]; i++)
        for(int j = 0; j <= treesz[v]; j++)
            treedp[u][i + j] = (treedp[u][i + j] + tmpdp[i] * treedp[v][j] % mod) % mod;
    treesz[u] += treesz[v];
}
void dfs2(int nid, int u)
{
    treesz[u] = 1;
    treedp[u][0] = treedp[u][1] = 1;
    for(auto v : g[nid][u])
    {
        dfs2(nid, v);
        merge(u, v);
    }
    for(int i = 0; i < lmt[u]; i++)
        treedp[u][i] = 0;
}
pi stk[N];
void match2(int nid)
{
    int p = 0, tp = 0;
    cont[nid] = 1;
    tp = 0;
    for(int i = 1; i <= slen[nid]; i++)
    {
        p = ch[p][s[nid][i]];
        if(tid[p] && tid[p] != nid)
        {
            while(tp && stk[tp].fi > i - slen[tid[p]]) tp--;
            stk[++tp] = {i, treecon[tid[p]]};
        }
    }
    for(int i = 1; i <= tp; i++) cont[nid] = (cont[nid] * qpow(stk[i].se, mod - 2)) % mod;
    cont[nid] = (cont[nid] * treecon[nid]) % mod;
}
void dfs(int nid, int u)
{
    a[++cnt] = u;
    for(auto v : g[nid][u])
    {
        h[v] = h[u] + 1;
        dfs(nid, v);
        a[++cnt] = u;
    }
}
void getarr(int nid)
{
    h[1] = cnt = 0;
    dfs(nid, 1);
    slen[nid] = 0;
    s[nid][++slen[nid]] = 1;
    for(int i = 2; i <= cnt; i++)
    {
        s[nid][++slen[nid]] = (h[a[i]] > h[a[i - 1]] ? 1 : 0);
        sxid[nid][slen[nid]] = a[i - 1];
    }
    s[nid][++slen[nid]] = 0;
    sxid[nid][slen[nid]] = a[cnt];
    insert(nid);
}
ll dp[2][N][2 * N];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    cin >> n >> t;
    for(int i = 1; i <= t; i++)
    {
        cin >> tsz[i] >> cw[i];
        for(int j = 1; j <= tsz[i]; j++)
        {
            int son;
            cin >> son;
            while(son--)
            {
                int x;
                cin >> x;
                g[i][j].push_back(x);
            }
        }
        getarr(i);
    }
    build();
    for(int i = 1; i <= t; i++)
    {
        for(int j = 0; j <= tsz[i]; j++)
        {
            lmt[j] = 0;
            for(int k = 0; k <= tsz[i]; k++)
                treedp[j][k] = 0;
        }
        match1(i);
        dfs2(i, 1);
        for(int j = 0; j <= n; j++)
        {
            if(treedp[1][j])
            {
                treecon[i] = treedp[1][j];
                break;
            }
        }
    }
    cont[0] = 1;
    for(int i = 1; i <= t; i++)
        match2(i);
    dp[1][1][ch[0][1]] = 1;
    for(int i = 1; i < 2 * n; i++)
    {
        int cur = (i & 1), to = ((i & 1) ^ 1);
        memset(dp[to], 0, sizeof(dp[to]));
        for(int j = 1; j <= n; j++)
        {
            for(int k = 0; k <= idx; k++)
            {
                int v = ch[k][0];
                dp[to][j - 1][v] = (dp[to][j - 1][v] + dp[cur][j][k] * cont[tid[v]] % mod) % mod;
                v = ch[k][1];
                dp[to][j + 1][v] = (dp[to][j + 1][v] + dp[cur][j][k] * cont[tid[v]] % mod) % mod;
            }
        }
    }
    ll ans = 0;
    for(int i = 0; i <= idx; i++)
        ans = (ans + dp[0][0][i]) % mod;
    ans = (ans * qpow(C(2 * (n - 1), n - 1) * qpow(n, mod - 2) % mod * qpow(2, n) % mod, mod - 2)) % mod;
    cout << ans;
    return 0;
}
```
