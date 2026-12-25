**算法介绍**

重点在于介绍重链剖分。

重链剖分是在 $O(\log n \times T(n))$ 的复杂度下维护树上的任意一条链的算法（$T(n)$ 是修改或查询的时间复杂度）。

在此之前，我们先看看怎么使用重链剖分求两点的 LCA。

顾名思义，重链剖分就是将树拆分成一条一条的重链，然后利用重链的性质去解决树上任意链的问题。

我们先借助图来理解什么是重边：

![](https://cdn.luogu.com.cn/upload/image_hosting/mnr4hyjp.png)

在这幅图中画出的用两根线连着的边是重边，而连续的重边形成重链。重边怎么界定呢？我们规定重儿子是一个节点的子结点中子树大小最大的子节点，重边是一个点到其重儿子的边（若有多个，任取其一）。

![](https://cdn.luogu.com.cn/upload/image_hosting/vgabllo3.png)

然后在这幅图中，标记了每个点的父亲与重儿子还有字数大小来帮助理解。

了解了上述后开始进行实现。

先定义一些数组（这些就是我们要预处理的）：

1. $father_x$ 是节点 $x$ 的父亲编号。
2. $deep_x$ 是节点 $x$ 的树上深度。
3. $siz_x$ 是节点 $x$ 的字树大小。
4. $son_x$ 是节点 $x$ 的重儿子。
5. $top_x$ 是节点 $x$ 所处重链的链头。

我们需要进行两次 dfs 来做到对如上数组的定义。

在第一次 dfs 中，我们需要完成对每个节点重儿子，深度，子树大小，与父亲的处理。重儿子是节点的儿子中子树大小最大的儿子。

不难，所以直接给出代码：
```cpp
void dfs1(int u, int fa){
    deep[u] = deep[fa] + 1;
    father[u] = fa;
    siz[u] = 1;
    for(auto v : G[u]){
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(!son[u] || siz[son[u]] < siz[v]){
            son[u] = v;
        }
    }
}
```

在第二个 dfs 中，我们就需要记录节点的链头。

代码：
```cpp
void dfs2(int u, int topx){
    top[u] = topx;
    if(!son[u]) return;
    dfs2(son[u], topx); //重儿子与节点自己在同一个重链上
    for(auto v : G[u]){
        if(v == father[u] || v == son[u]) continue;
        dfs2(v, v);//开一条新链，此边为轻边
    }
}
```
做完了重链剖分以后怎么去利用我们统计好的节点内的结果去计算 LCA 呢？

我们利用好重链的性质。我们知道若 $top_u \not = top_v$ 则 $u$，$v$ 不一定存在祖先后代关系。

而在 $top_u=top_v$ 时必定深度小的为祖先。

我们就让所在链头深度大的往上跳。知道链头相同时退出。

代码：
```cpp
int lca(int u, int v){
    while(top[u] != top[v]){
        if(deep[top[u]] < deep[top[v]]) swap(u, v);
        u = father[top[u]];
    }
    return (deep[u] < deep[v] ? u : v);
}
```

这样我们就得到了树链剖分求 LCA 的全过程了。

**正确性证明**

对于重链剖分后的一棵树，若 $(u,v)$ 是一条轻链则 $$siz_v \le \frac{siz_u}{2}$$。

由上可知，任意两点间的路径轻链不会超过 $2 \log_2n$ 条，故向上跳的次数上界为 $2\log_2n$ 次。

于是我们就得到单次查询的复杂度应为 $O(\log n)$。

**本题做法**

我们利用重链剖分中将一条链拆分成若干个链的思想，再利用树的 dfs 序来维护链上点的信息（本质是将一棵树拆分成了序列）。

对于链上修改与查询，我们使用线段树来处理这个已经转换为区间修改区间和的问题。

上面针对 LCA 的树链剖分的两次 dfs 显得不够用了，我们还需要 dfs 序将树拉成序列，为了方便还要记录每个点转换成的 dfs 序编号，以及它的反映射。

修改完的完全体代码如下：

```cpp
vector<int>G[N];
int deep[N], father[N], siz[N], son[N];
int top[N], dfn[N], rev[N], num, w[N];

int val[N];//原编号点权

void dfs1(int u, int fa){
    deep[u] = deep[fa] + 1;
    father[u] = fa;
    siz[u] = 1;
    for(auto v : G[u]){
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(!son[u] || siz[son[u]] < siz[v]){
            son[u] = v;
        }
    }
}

void dfs2(int u, int topx){
    dfn[u] = ++num; //dfs序
    w[num] = val[u]; //dfs序编号对应的点权，这里是为了方便
    rev[num] = u; //dfs序->点编号
    top[u] = topx;
    if(!son[u]) return;
    dfs2(son[u], topx);
    for(auto v : G[u]){
        if(v == father[u] || v == son[u]) continue;
        dfs2(v, v);
    }
}
```

然后利用上面 lca 的结构来写查询与修改。不难发现，就是拆分了链为若干条重链后的每条重链都处理一遍（代码中的 query 与 modify 函数是线段树处理的事）。

解释一下：为什么可以用区间修改的方式处理每条重链。原因在于我们在 dfs2 中，每颗子树都先访问的是重儿子，所以每条重链上 dfs 序是连续的。

代码：

```cpp
void add_in_path(int x, int y, int z){
    while(top[x] != top[y]){
        if(deep[top[x]] < deep[top[y]]) swap(x, y);
        modify(1, dfn[top[x]], dfn[x], z);//这是待修链的对应序列区间，在query中也是一样的
        x = father[top[x]];
    }
    if(deep[x] > deep[y]) swap(x, y);
    modify(1, dfn[x], dfn[y], z);//最后一段
}

int query_in_path(int x, int y){
    int ans = 0;
    while(top[x] != top[y]){
        if(deep[top[x]] < deep[top[y]]) swap(x, y);
        (ans += query(1, dfn[top[x]], dfn[x])) %= mod;
        x = father[top[x]];
    }
    if(deep[x] > deep[y]) swap(x, y);
    (ans += query(1, dfn[x], dfn[y])) %= mod;
    return ans;
}
```

上述部分是特指链上操作的部分，而一整颗子树的操作的话我们利用 dfs 序，直接操作区间 $[dfn_x,dfn_x+siz_x-1]$，就好了。

树链剖分的板子就好了（其实树链剖分的板子真实意义上是 lca 那道题）。

代码的时间复杂度容易分析是：$O(\log^2n)$。

**代码实现**

再贴一遍：

```cpp
#include<iostream>
#include<cstring>
#include<algorithm>
#include<vector>
using namespace std;
#define int long long
const int N = 1e5 + 5;
int mod = 0;

//树链剖分

vector<int>G[N];
int deep[N], father[N], siz[N], son[N];
int top[N], dfn[N], rev[N], num, w[N];

int val[N];

void dfs1(int u, int fa){
    deep[u] = deep[fa] + 1;
    father[u] = fa;
    siz[u] = 1;
    for(auto v : G[u]){
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(!son[u] || siz[son[u]] < siz[v]){
            son[u] = v;
        }
    }
}

void dfs2(int u, int topx){
    dfn[u] = ++num;
    w[num] = val[u];
    rev[num] = u;
    top[u] = topx;
    if(!son[u]) return;
    dfs2(son[u], topx);
    for(auto v : G[u]){
        if(v == father[u] || v == son[u]) continue;
        dfs2(v, v);
    }
}

//线段树

struct node{
    int l, r;
    int sum, tag;
}tree[N << 2];

void pushup(int k){
    int lc = k * 2;
    int rc = k * 2 + 1;
    tree[k].sum = tree[lc].sum + tree[rc].sum;
    tree[k].sum %= mod;
}

void add_tag(int k, int v){
    tree[k].sum = (tree[k].sum + (long long)(tree[k].r - tree[k].l + 1) * v % mod) % mod;
    tree[k].tag += v;
    tree[k].tag %= mod;
}

void pushdown(int k){
    int lc = k * 2;
    int rc = k * 2 + 1;
    if(tree[k].tag){
        add_tag(lc, tree[k].tag);
        add_tag(rc, tree[k].tag);
        tree[k].tag = 0;
    }
}

void build(int k, int l, int r){
    tree[k].l = l, tree[k].r = r;
    if(l == r){
        tree[k].sum = w[l];
        return;
    }
    int mid = (l + r) >> 1;
    int lc = k * 2;
    int rc = k * 2 + 1;
    build(lc, l, mid);
    build(rc, mid + 1, r);
    pushup(k);
}

void modify(int k, int l, int r, int v){
    if(tree[k].l >= l && tree[k].r <= r){
        add_tag(k, v);
        return;
    }
    pushdown(k);
    int mid = (tree[k].l + tree[k].r) >> 1;
    int lc = k * 2;
    int rc = k * 2 + 1;
    if(r <= mid) modify(lc, l, r, v);
    else if(l > mid) modify(rc, l, r, v);
    else modify(lc, l, mid, v), modify(rc, mid + 1, r, v);
    pushup(k);
}

int query(int k, int l, int r){
    if(tree[k].l >= l && tree[k].r <= r){
        return tree[k].sum % mod;
    }
    pushdown(k);
    int mid = (tree[k].l + tree[k].r) >> 1;
    int lc = k * 2;
    int rc = k * 2 + 1;
    if(r <= mid) return query(lc, l, r);
    else if(l > mid) return query(rc, l, r);
    else return (query(lc, l, mid) + query(rc, mid + 1, r)) % mod;
}

//具体函数

void add_in_path(int x, int y, int z){
    while(top[x] != top[y]){
        if(deep[top[x]] < deep[top[y]]) swap(x, y);
        modify(1, dfn[top[x]], dfn[x], z);
        x = father[top[x]];
    }
    if(deep[x] > deep[y]) swap(x, y);
    modify(1, dfn[x], dfn[y], z);
}

int query_in_path(int x, int y){
    int ans = 0;
    while(top[x] != top[y]){
        if(deep[top[x]] < deep[top[y]]) swap(x, y);
        (ans += query(1, dfn[top[x]], dfn[x])) %= mod;
        x = father[top[x]];
    }
    if(deep[x] > deep[y]) swap(x, y);
    (ans += query(1, dfn[x], dfn[y])) %= mod;
    return ans;
}

void solve(){
    int n, m, r, p;
    cin >> n >> m >> r >> p;
    mod = p;
    for(int i = 1; i <= n; i++){
        cin >> val[i];
    }
    for(int i = 1; i < n; i++){
        int u, v;
        cin >> u >> v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs1(r, 0);
    dfs2(r, r);
    //cout << siz[6] << ' ';
    build(1, 1, n);
    for(int i = 1; i <= m; i++){
        int op;
        cin >> op;
        if(op == 1){
            int x, y, z;
            cin >> x >> y >> z;
            z %= mod;
            add_in_path(x, y, z);
        }else if(op == 2){
            int x, y;
            cin >> x >> y;
            cout << query_in_path(x, y) << '\n';
        }else if(op == 3){
            int x, z;
            cin >> x >> z;
            z %= mod;
            modify(1, dfn[x], dfn[x] + siz[x] - 1, z);
        }else if(op == 4){
            int x;
            cin >> x;
            cout << query(1, dfn[x], dfn[x] + siz[x] - 1) << '\n';
        }
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int t = 1;
    //cin >> t;
    while(t--){
        solve();
    }
    return 0;
}
```
