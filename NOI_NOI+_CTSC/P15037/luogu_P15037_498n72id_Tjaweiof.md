### Subtask 1

很容易发现，如果当前操作还没结束即 $n>1$，则进行一次 $f(T)$ 操作后必然会让 $n$ 减小，于是 $m<n$。

直接根据题意模拟即可。

时间复杂度 $O(nm)$。

期望得分：$10$。

### Subtask 2

即树为菊花，容易发现每次只能减少恰好一个点，所以答案为 $n-1$。

期望得分：$5$，与前一档相加可以获得 $15$。

### Subtask 4

在 Subtask 2 的基础上，考虑先按题意模拟，模拟到菊花为止，这样做的操作次数是 $O(\sqrt{n})$ 的，可以归纳证明，$k$ 次操作后才会变成菊花的树至少要有 $k^2+k+1$ 个节点，比如一棵深度为 $3$ 的满 $k$ 叉树。

时间复杂度 $O(n\sqrt{n})$。

期望得分：$35$。

### Subtask 3

当树只有 $3$ 层的时候，假设根节点下面有 $k$ 个点，这些点又分别挂着 $a_1,a_2,\dots,a_k$ 个点，每次其实就是取一个 $a_i$ 最大（有相同取 $i$ 最小的）的 $i$，将 $a_i-1$ 个点挂到根节点下面，剩下的点 $j$ 的 $a_j\gets \max\{a_j-1,0\}$，最后加上菊花的时候的答案。

注意到所有 $a_j\gets \max\{a_j-1,0\}$ 不会改变 $a_j$ 相对大小顺序，故只需排一遍序即可。

时间复杂度 $O(n\log n)$。

期望得分：$15$。

### Subtask 5

直接在 Subtask 3 的基础上，先暴力模拟，深度 $\le3$ 就用 Subtask2/3 做即可。

同 Subtask 4 归纳可知，$k$ 次操作后才会变成深度 $\le3$ 的树至少要有 $k^3+k^2+k+1$ 个节点，比如一棵深度为 $4$ 的满 $k$ 叉树。

时间复杂度 $O(n\sqrt[3]{n})$，由于用了 vector 复制，常数相对大。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define FILE(x) freopen(x".in", "r", stdin); freopen(x".out", "w", stdout)
const int N = 1e6 + 5;
int n, m, de[N], sz[N], mn[N], son[N], md;
vector <int> g[N], G[N];
void dfs(int u, int fa)
{
    sz[u] = 1; son[u] = 0; de[u] = de[fa] + 1; md = max(md, de[u]);
    if (!m && u != 1) g[u].erase(find(g[u].begin(), g[u].end(), fa));
    if (g[u].empty()) return mn[u] = u, void();
    for (int v : g[u]) if (v != fa) 
    {
        dfs(v, u); sz[u] += sz[v];
        if (sz[v] > sz[son[u]] || (sz[v] == sz[son[u]] && v < son[u])) son[u] = v;
    }
    mn[u] = min(u, mn[son[u]]); 
}
void Dfs(int u, int fa)
{
    if (son[fa] == u) mn[u] = min(mn[fa], mn[u]);
    for (int v : g[u]) 
    {
        Dfs(v, u);
        if (v != fa && v != son[u]) G[mn[u]].push_back(mn[v]);
    }
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n;
    for (int i = 1, u, v; i < n; i++) cin >> u >> v, g[u].push_back(v), g[v].push_back(u);
    while (1)
    {
        md = 0; dfs(1, 0);
        if (md <= 2) return cout << m + (int)g[1].size() << "\n", 0;
        if (md == 3)
        {
            sort(g[1].begin(), g[1].end(), [&](int x, int y){return sz[x] > sz[y];});
            int o = 0;
            for (int u : g[1]) o++, m += 1 + max(0, sz[u] - o - 1);
            return cout << m << "\n", 0;
        }
        Dfs(1, 0); m++; 
        for (int i = 1; i <= n; i++) g[i] = G[i], G[i].clear();
    }
    return 0;
}
```

期望得分：$65$。

### Subtask 6&std

注意到，我们其实想多了，有一个不难注意到的结论，如果我们所有叶子都不访问，那么每一次访问一个节点必然减少一个点（和重儿子合并），这样复杂度就是对的了。

具体实现细节：

1. 开链表维护当前的非叶子节点，记一个数组 $lf_u$ 表示 $u$ 下面的叶子个数。
2. 从后往前遍历所有点。
3. 如果是叶子，删掉并将其父亲的 $lf\gets lf+1$。
4. 如果不是，跟重儿子合并（没有实际的就从 $lf_u$ 里随便弄一个），用并查集维护所有重链。
5. 更新父亲，回到第 $2$ 步。

注意到第 $3,4$ 步各只会被执行 $n$ 次，所以时间复杂度为 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e6 + 5;
int n, ans, fa[N], o[N], pre[N], nxt[N], sz[N], lf[N], son[N];
int find(int u) {return o[u] == u ? u : o[u] = find(o[u]);}
void del(int x) {pre[nxt[x]] = pre[x]; nxt[pre[x]] = nxt[x];}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) o[i] = i, pre[i] = i - 1, nxt[i] = i + 1; pre[n+1] = n;
    for (int i = 2; i <= n; i++) cin >> fa[i];
    while (pre[n+1] > 1)
    {
        for (int u = pre[n+1]; u; u = pre[u]) sz[u] = son[u] = 0;
        for (int u = pre[n+1]; u; u = pre[u])
        {
            if (!son[u] && !lf[u]) {lf[fa[u]]++; del(u); continue;}
            sz[u] += lf[u] + 1; int v = son[u];
            if (!v) lf[u]--;
            else lf[u] += lf[v], o[v] = u, del(v);
            if (u > 1)
            {
                sz[fa[u]] += sz[u]; 
                if (sz[u] >= sz[son[fa[u]]]) son[fa[u]] = u;
            }
        }
        for (int u = pre[n+1]; u; u = pre[u]) fa[u] = find(fa[u]);
        ans++;
    }
    cout << ans + lf[1] << "\n";
    return 0;
}
```
