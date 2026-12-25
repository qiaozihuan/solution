## 题意

> 给定一棵 $n$ 个点的树，根节点为 $1$，边有边权。有 $m$ 个标记，一开始第 $i$ 个标记在点 $s_i$ 上。对于标记 $i$，你需要选择一个终点 $t_i$，定义代价 $w_i$ 为连接 $s_i$ 和 $t_i$ 路径上所有边的边权之和，但是 $t_i\ne 1$。你需要最小化 $\max_{i=1}^m w_i$，使得在移动完标记后，每个叶子节点到根都有至少一个标记。
>
> $2\le m\le n\le 5\times 10^4$，边权为 $[1,10^9]$ 中的正整数。

## 题解

最小化一个最大值，考虑二分这个 $\max_i w_i$，设其为 $dis$。若一个标记最终到了点 $u$，那么它就解决了 $u$ 子树中所有叶子，相当于这个标记覆盖了 $u$ 的子树。问题转化为：需要使整棵树除了根节点，其余节点均需要被覆盖至少一次。一个朴素的想法是，显然标记的深度越浅，它能管辖的子树越大。于是对于第 $i$ 个标记，我们让它从 $s_i$ 开始不断往祖先跳，直到代价超过 $dis$ 或者跳到了根节点，最后从根开始 dfs 进行 check。

这个做法错在哪里呢？对于标记 $i$，若 $i$ 在到达根节点之前代价就达到了 $dis$，那么终点确实应该尽可能往上。那如果 $i$ 能到达根节点，且跳到根节点后，它的代价还允许 $i$ 跳到根节点的其他孩子；也就是说，当根节点有一个孩子的子树没被覆盖完，那么这个学有余力的 $i$ 就可以去支援这个兄弟子树。

那就稍微改一改？我们把所有走到根节点后代价仍 $\le dis$ 的标记存下来，记录一下根节点有哪些孩子不合法。我们贪心地，把剩余可用路程更少的标记，分配给连接根节点与不合法的孩子的边的边权更小的孩子进行支援；若发现某个标记无力支援分配给它的子树，那么这个标记就留在自己的子树里。这看起来完美了，但是貌似还有一个问题：这些能够走到根节点的标记，有留在自己子树的选择，此时代价为 $0$；也就是说，对于每个标记，它选择留在自己子树的代价，与支援其他子树的代价的计算方式本质不同。

不妨看看什么时候标记会选择支援其他子树。注意到一个标记选择支援其他子树，那么自己的子树也需要一个标记挪过来。设标记 $u$ 选择离开 $i$ 的子树到达 $j$ 的子树，又有一个标记 $v$ 替补了 $u$ 的位置到达 $i$ 的子树。令 $w(i,1)$ 表示从 $i$ 到根节点 $1$ 的边权，$w(j,1)$ 同理。

- 若 $w(i,1)\ge w(j,1)$，那么 $v$ 既然能走到 $i$ 就必定能走到 $j$，我们调整 $v$ 的终点到 $j$，即 $u$ 原本的终点；而 $u$ 就可以安心呆在 $i$ 上，$j$ 子树也会被 $v$ 覆盖。
- 若 $w(i,1)<w(j,1)$，类似的我们发现 $u$ 完全可以从 $i$ 走到 $1$ 后仍有余力回到 $i$ 上，此时我们就不用关心 $u$ 走到 $i$ 时代价是 $0$ 还是 $2\times w(i,1)$。

那就再改一改：对于标记 $i$，若它能走到 $1$ 又走回到自己的子树，那么就没什么特殊的；否则按照上述的调整方式，一定可以使 $i$ 留在自己的子树里，我们直接让 $i$ 呆着就行了。贪心方式仍和之前是一样的。

往祖先跳的过程可以考虑倍增，时间复杂度 $O(n\log^2n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e4 + 5;
#define ll long long
int n,m;
vector<pair<int,ll> > mp[maxn];
void addEdge(int u,int v,ll w) {
    mp[u].emplace_back(v,w);
}
int army[maxn];
int f[maxn][30];
ll dis[maxn][30];
void Dfs(int u,int fa) {
    f[u][0] = fa;
    for (int i = 1;i <= 20; i ++)
        f[u][i] = f[f[u][i - 1]][i - 1],
        dis[u][i] = dis[u][i - 1] + dis[f[u][i - 1]][i - 1];
    for (auto v : mp[u])
        if (v.first != fa) {
            dis[v.first][0] = v.second;
            Dfs(v.first,u);
        }
}
pair<ll,int> mor[maxn]; int tot;
bool sty[maxn];
bool dfs(int u,int fa) {
    if (sty[u]) return true;
    bool ok = false;
    for (auto V : mp[u]) {
        int v = V.first;
        if (v == fa) continue;
        ok = 1;
        if (!dfs(v,u)) return false;
    }
    return ok;
}
bool ned[maxn];
int cnt1, A[maxn];
int cnt2, B[maxn];
bool check(ll X) {
    memset(sty,false,sizeof(sty));
    tot = cnt1 = cnt2 = 0;
    for (int i = 1;i <= m;i ++) {
        int now = army[i]; ll sum = 0;
        for (int j = 20;j >= 0;j --)
            if (f[now][j] > 1 && sum + dis[now][j] <= X)
                sum += dis[now][j], now = f[now][j];
        if (f[now][0] == 1 && sum + dis[now][0] <= X)
            mor[++ tot] = {X - sum - dis[now][0],now};
        else sty[now] = 1;
    }
    memset(ned,0,sizeof(ned));
    for (auto u : mp[1])
        if (!dfs(u.first,1))
            ned[u.first] = 1;
    sort(mor + 1,mor + tot + 1);
    for (int i = 1;i <= tot;i ++) {
        int c = mor[i].first,u = mor[i].second;
        if (ned[u] && dis[u][0] > c) ned[u] = 0;
        else A[++ cnt1] = c;
    }
    for (auto u : mp[1])
        if (ned[u.first])
            B[++ cnt2] = dis[u.first][0];
    if (cnt1 < cnt2) return false;
    sort(A + 1,A + cnt1 + 1); 
    sort(B + 1,B + cnt2 + 1);
    int i, j;
    for (i = 1,j = 1;i <= cnt2 && j <= cnt1;)
        if (A[j] >= B[i]) i ++, j ++;
        else j ++;
    return i > cnt2;
}
int main() {
    scanf("%d",&n);
    ll r = 0; ll w;
    for (int i = 1,u,v;i < n;i ++) {
        scanf("%d%d%lld",&u,&v,&w);
        addEdge(u,v,w); addEdge(v,u,w);
        r += w;
    }
    Dfs(1,0);
    scanf("%d",&m);
    for (int i = 1;i <= m;i ++)
        scanf("%d",&army[i]);
    ll l = 1; ll ans = -1;
    while (l <= r) {
        ll mid = l + r >> 1ll;
        if (check(mid)) r = (ans = mid) - 1;
        else l = mid + 1;
    }
    printf("%lld",ans);
    return 0;
}
```
