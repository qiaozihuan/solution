代码写出来完全没调直接过也太爽了。

---

用 $a \gg b$ 表示 $a$ 支配 $b$。

定理：若 $a \gg x$ 且 $b \gg x$ 则 $a\gg b$ 或 $b \gg a$，证明显然，则对于任意一个 $i$ 点，其受支配集为 $D_i$，则一定可以找到有且仅有一个 $fa_i$ 满足 $fa_i \gg i$ 且 $\forall x \in (D_i - \left \{fa_i\right\}),x \gg fa_i$。因此可以将支配关系表示成一棵树，$fa_i$ 就是 $i$ 在支配树上的父节点，在支配树上 $i$ 的任意一个祖宗节点都支配 $i$。

建立支配树可以从 $1$ 遍历到 $n$，设当前遍历到 $x$，在原图将 $x$ 删去后 $1$ 到达不了的点都被 $x$ 支配。随后在原图上建立 dfs 树，$fa_i$ 就是 $D_i$ 中在 dfs 树上深度最大的点。

考虑查询，如果加入新有向边后 $D_{fa_i}$ 改变了，则 $D_i$ 一定会改变，所以 $D_i$ 被修改的点集一定是多颗子树的并。找到这些子树的根节点即可。这其中的任意一个根节点 $x$ 一定满足在加入新有向边后存在不经过 $fa_x$ 的从 $1$ 到 $x$ 的路径，且在加入新有向边后如果对于 $x$ 存在不经过 $fa_x$ 的 $1$ 到 $x$ 的边，则支配树上 $x$ 为根的子树上的所有点的受支配集一定会被改变。

所以遍历 $1$ 到 $n$，当到 $x$ 时处理出不经过 $fa_x$ 时 $1$ 可以到达的点和 $x$ 可以到达的点，再处理出对于新有向边 $p \rightarrow q$，$1$ 能否不经过 $fa_x$ 到达 $p$ 且 $q$ 能否不经过 $fa_x$ 到达 $x$ 就能判断 $x$ 是否是这些子树的根节点了。最后还要特判 $fa_x$ 的取值不是 $1$ 和 $p$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 3010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
int n,m,q,now,fa[N],ord[N],dfc;
vector<int> g[N],h[N];// 正反图
vector<int> d[N];// 支配
int dep[N];bool used[N];
bool b[N][N],c[N][N];// 从 1 出发，x 反向
void solve(int x){if(x == now)return ;used[x] = 1;
    for(int v:g[x]){if(used[v])continue;solve(v);}
}
void solve1(int x){
    if(x == now)return ;used[x] = 1;
    for(int v:h[x]){if(used[v])continue;solve1(v);}
}
void dfs(int x){ord[++dfc] = x;
    for(int v:g[x]){if(dep[v])continue;dep[v] = dep[x] + 1;dfs(v);}
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> m >> q;
    while(m--){int u,v;cin >> u >> v;g[u].emplace_back(v),h[v].emplace_back(u);}
    dep[1] = 1;dfs(1);
    for(now = 1;now <= n;++now){
        for(int i = 1;i <= n;++i)used[i] = 0;solve(1);
        for(int i = 1;i <= n;++i)if(i != now && !used[i])d[i].emplace_back(now);
    }
    // 确定父亲
    for(int i = 2;i <= n;++i){
        fa[i] = 1;
        for(int v:d[i])if(dep[v] > dep[fa[i]])fa[i] = v;
    }
    for(int i = 2;i <= n;++i){// 不能经过 fa
        now = fa[i];
        for(int i = 1;i <= n;++i)used[i] = 0;solve(1);
        for(int j = 1;j <= n;++j)b[i][j] = used[j];
        for(int i = 1;i <= n;++i)used[i] = 0;solve1(i);
        for(int j = 1;j <= n;++j)c[i][j] = used[j];
    }
    while(q--){
        int p,q;cin >> p >> q;
        for(int i = 1;i <= n;++i)used[i] = 0;
        for(int i = 2;i <= n;++i){
            if(b[i][p] && c[i][q] && fa[i] != 1 && fa[i] != p)used[i] = 1;
        }
        int ans = 0;
        for(int i = 1;i <= n;++i)used[ord[i]] |= used[fa[ord[i]]],ans += used[ord[i]];
        cout << ans << '\n';
    }
    return 0;
}
```
