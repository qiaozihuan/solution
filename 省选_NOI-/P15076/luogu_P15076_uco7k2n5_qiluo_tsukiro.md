# P15076 题解

[题面](https://www.luogu.com.cn/problem/P15076)

## 题意

给定一些询问，求树上经过一条简单路径的至少一点的不同的**连通子图**个数。

## 核心思路：最浅交点

（**最浅**指树上深度最小的点。）

不妨钦定这个连通子图与路径的最浅交点为该连通子图上**最浅的点**（即最高点）。

一条简单路径由一个 LCA 和两条从 LCA 到端点的链组成。按上面的想法，如果我们对两条链上的每个点（除 LCA 外）求出以该点为最高点的连通子图数，再求和，就能算出这两段的贡献。  
暴力的复杂度是 $O(n)$，没关系，做一个树上前缀和就能优化到 $O(1)$。

但存在问题：以 LCA 为最浅点的连通子图还可以向上延伸，但这些情况被前面的统计忽略了。因此我们还需要计算：以 LCA 为根，无其他限制的连通子图个数。

## DP 定义

设：

- $f_u$：以 $u$ 为根，且 $u$ 是连通子图中深度最小的点（最浅点）的不同连通子图个数。
- $g_u$：以 $u$ 为根的不同连通子图个数。

## $f$ 的转移

对于 $u$ 的每个儿子 $v$，可以选择包含以 $v$ 为最高点的连通子图，方案数为 $f_v$；也可以完全不选这个儿子（即该方向为空）。根据乘法原理：

$$
f_u = \prod_{v \in \text{son}(u)} (f_v + 1)。
$$

## $g$ 的转移（换根 DP）

首先，对于树根，有 $g_{\text{root}} = f_{\text{root}}$。

现在从父节点 $u$ 转移到它的一个儿子 $v$。  
对于 $v$，选父亲的方案等于：父节点 $u$ 的所有方案 $g_u$ 中，去掉包含 $v$ 这棵子树的方案加 $1$。  
这个“去掉包含 $v$”的值怎么求呢？因为 $g_u$ 里本来就有一个因子 $(f_v+1)$，所以除掉它就行啦：

$$
\frac{g_u}{f_v+1}。
$$

而 $v$ 自己的儿子部分已经有 $f_v$ 种方案，所以：

$$
g_v = \left( \frac{g_u}{f_v+1} + 1 \right) \cdot f_v。
$$

注意到这里面出现了模意义下的除法，使用逆元即可。  
（不会逆元的同学请看[这里](https://www.luogu.com.cn/problem/P3811)。）

然后我们得到了：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 500000;
const ll mod = 998244353;

ll extend_gcd(ll a,ll b,ll &x,ll &y){
    if(b == 0){x = 1;y = 0;return a;}
    ll d = extend_gcd(b,a%b,y,x);
    y -= a / b * x;
    return d;
}
ll inverse(ll a){
    ll x,y;
    ll m = mod;
    extend_gcd(a,m,x,y);
    return (x % m + m) % m;
}

vector<int>G[N];
ll f[N];
ll g[N];
ll qzh[N];
int fat[N][21];
int deep[N];
void dfs1(int u,int fa){
    f[u] = 1;
    for(auto v : G[u]){
        if(v == fa)continue;
        dfs1(v,u);
        f[u] = (f[u] * ((f[v]+1ll) % mod)) % mod;
    }
}
void dfs2(int u,int fa){
    qzh[u] = (qzh[fa] + f[u]) % mod;
    if(fa == 0){
        g[u] = f[u];
    }
    else{
        ll tmp = (((g[fa] % mod) * (inverse(f[u]+1) % mod) + 1) % mod) % mod;
        g[u] = (((tmp) % mod) * (f[u] % mod)) % mod;
    }
    for(auto v : G[u]){
        if(v == fa)continue;
        dfs2(v,u);
    }
}

void dfs3(int x,int fa){
    deep[x] = deep[fa]+1;
    fat[x][0] = fa;
    for(int i = 1;i<20;i++){
        fat[x][i] = fat[fat[x][i-1]][i-1];
    }
    for(auto i : G[x]){
        if(i != fa){
            dfs3(i,x);
        }
    }
}
int LCA(int x,int y){
    if(deep[x] < deep[y])swap(x,y);
    int diff = deep[x] - deep[y];
    for(int i = 0;i<20;i++){
        if(diff & (1<<i)){
            x = fat[x][i];
        }
    }
    if(x == y){
        return x;
    }
    for(int i = 20;i>=0;i--){
        if(fat[x][i] != fat[y][i]){
            x = fat[x][i];
            y = fat[y][i];
        }

    }
    return fat[x][0];
}
int n,q,u,v;

void Q(){

    cin>>n>>q;
    
    for(int i = 0;i<=n+10;i++){
        G[i].clear();
    }

    for(int i = 2;i<=n;i++){
        u = i;
        cin>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs1(1,0);
    dfs2(1,0);
    dfs3(1,0);

    while(q--){
        cin>>u>>v;
        int lca = LCA(u,v);
        ll ans = 0;
        ans = (ans + (qzh[u] % mod - qzh[lca] % mod + mod) % mod) % mod;
        ans = (ans + (qzh[v] % mod - qzh[lca] % mod + mod) % mod) % mod;
        ans = (ans + g[lca] % mod) % mod;
        cout<<ans % mod<<endl;
    }
}

int t;
int main(){

    ios::sync_with_stdio(false);
    cin.tie(0);

    cin>>t;
    while(t--){
        Q();
    }
}
```

然后你就发现你被卡了 ovo。

## 避免模意义下的除零

为什么被卡了？  
当 $f_v+1 \equiv 0 \pmod{998244353}$ 时，求逆元会求 $0$ 爆炸。出题人可以刻意构造这样的数据卡掉逆元做法。

解决方法很简单：

设 $u$ 的儿子为 $v_1, v_2, \dots, v_k$。  
预处理前缀积 $\text{pre}_i = \prod_{j=1}^{i} (f_{v_j}+1)$，  
后缀积 $\text{suf}_i = \prod_{j=i}^{k} (f_{v_j}+1)$。

那么对于儿子 $v_i$，要除掉的 $(f_{v_i}+1)$ 正好可以表示为：

$$
\frac{\prod_{j=1}^{k} (f_{v_j}+1)}{f_{v_i}+1} = \text{pre}_{i-1} \cdot \text{suf}_{i+1}。
$$

这样完全不需要逆元，也不会被除零卡掉。其余部分和之前的换根 DP 一样，就可以安全地转移出 $g$ 了。

## 代码环节 qwq

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 500000;
const ll mod = 998244353;

vector<int> G[N];
ll f[N];        
ll g[N];        
ll d[N];
ll qzh[N];
int fat[N][21];
int deep[N];

void dfs1(int u, int fa){
    f[u] = 1;
    d[u] = 1;
    for(auto v : G[u]){
        if(v == fa) continue;
        dfs1(v, u);
        f[u] = (f[u] * ((f[v] + 1ll) % mod)) % mod;
    }
}

void dfs2(int u, int fa){
    qzh[u] = (qzh[fa] + f[u]) % mod;
    if(fa == 0){
        g[u] = f[u];
        ll qzj = 1;
        for(auto v : G[u]){
            if(v == fa) continue;
            d[v] = ((d[v] % mod) * (qzj % mod)) % mod;
            qzj = ((qzj % mod) * ((f[v] + 1) % mod)) % mod;
        }
        ll hzj = 1;
        for(int i = G[u].size() - 1; i >= 0; i--){
            int v = G[u][i];
            if(v == fa) continue;
            d[v] = ((d[v] % mod) * (hzj % mod)) % mod;
            hzj = ((hzj % mod) * ((f[v] + 1) % mod)) % mod;
        }
    } else {
        g[u] = (((d[u] % mod + 1) % mod) * (f[u] % mod)) % mod;

        ll qzj = (d[u] + 1) % mod;
        for(auto v : G[u]){
            if(v == fa) continue;
            d[v] = ((d[v] % mod) * (qzj % mod)) % mod;
            qzj = ((qzj % mod) * ((f[v] + 1) % mod)) % mod;
        }
        ll hzj = 1;
        for(int i = G[u].size() - 1; i >= 0; i--){
            int v = G[u][i];
            if(v == fa) continue;
            d[v] = ((d[v] % mod) * (hzj % mod)) % mod;
            hzj = ((hzj % mod) * ((f[v] + 1) % mod)) % mod;
        }
    }
    for(auto v : G[u]){
        if(v == fa) continue;
        dfs2(v, u);
    }
}

void dfs3(int x, int fa){
    deep[x] = deep[fa] + 1;
    fat[x][0] = fa;
    for(int i = 1; i < 20; i++){
        fat[x][i] = fat[fat[x][i-1]][i-1];
    }
    for(auto i : G[x]){
        if(i != fa){
            dfs3(i, x);
        }
    }
}

int LCA(int x, int y){
    if(deep[x] < deep[y]) swap(x, y);
    int diff = deep[x] - deep[y];
    for(int i = 0; i < 20; i++){
        if(diff & (1 << i)){
            x = fat[x][i];
        }
    }
    if(x == y) return x;
    for(int i = 20; i >= 0; i--){
        if(fat[x][i] != fat[y][i]){
            x = fat[x][i];
            y = fat[y][i];
        }
    }
    return fat[x][0];
}

int n, q, u, v;

void Q(){
    cin >> n >> q;
    
    for(int i = 0; i <= n + 10; i++){
        G[i].clear();
    }

    for(int i = 2; i <= n; i++){
        u = i;
        cin >> v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs1(1, 0);
    dfs2(1, 0);
    dfs3(1, 0);

    while(q--){
        cin >> u >> v;
        int lca = LCA(u, v);
        ll ans = 0;
        ans = (ans + (qzh[u] % mod - qzh[lca] % mod + mod) % mod) % mod;
        ans = (ans + (qzh[v] % mod - qzh[lca] % mod + mod) % mod) % mod;
        ans = (ans + g[lca] % mod) % mod;
        cout << ans % mod << endl;
    }
}

int t;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin >> t;
    while(t--){
        Q();
    }
}
```
