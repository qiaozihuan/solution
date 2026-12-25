## 具体思路
### 子问题 1
我们先解决第一个子问题，此时我们要分别求出以每一个结点为根时的危险度。对于这种题目，考虑换根 DP。\
我们先以 $1$ 为根，求出以 $1$ 为根时的危险度。很显然，这是一个树上逆序对问题，可以用 DFS 与树状数组求出（与正常逆序对相似），现在思考如何转移到其他结点。显然，若以 $i$ 为根，它的父节点的其他子树将同父节点一起作为 $i$ 的子树，此时危险度将会加上这颗“新子树”与结点 $i$ 的贡献。对于以 $i$ 为根的子树同理，将会减去子树上每一个结点与 $i$ 父节点的贡献。记 $dp_i$ 为以 $i$ 为根时的危险度，记 $f_i$ 为父节点的其他子树上的结点 $j$ 有 $a_i > a_j$ 的数量（包括父节点），记 $c_i$ 为以 $i$ 为根子树上的每一个结点 $j$ 有 $a_{p(i)} > a_j$ 的数量（$p(i)$ 表示 $i$ 的父节点）。易得以下动态转移方程：
$$
dp_i=dp_{p(i)}+f_i-c_i
$$
对于 $f_i$ 与 $c_i$ 同样可以通过 DFS 与树状数组计算（具体的说，便是进入子树前的状态与进入子树后的状态相减，这里不过多赘述）。
### 子问题 2
现在我们思考如何解决每一次操作后的问题。我们注意到，每次交换都是两个相邻的值之间，也就是说，这次交换只会影响到结点 $i$ 与 结点 $i+1$ 之间的贡献，不会影响其他节点之间或其他节点与结点 $i$ 或结点 $i+1$ 之间的贡献。对于结点 $i$ 与结点 $i+1$ 之间的影响，分为以下三种情况（原树中 $i$ 与 $i+1$ 不存在祖先关系）：

1. 对于以 $i$ 为根子树上的结点 $j$，$dp_j$ 增加 $1$。
2. 对于以 $i+1$ 为根子树上的结点 $j$，$dp_j$ 减少 $1$。
3. 对于其他结点 $j$，$dp_j$ 不变。

现在，考虑如何快速修改 $dp_j$。这里我们可以先记录下每一个结点的 DFS 序，显然，在同一颗子树中的结点的 DFS 编号是连续的。所以，我们可以很轻易的用一颗线段树来维护每一次修改（具体细节见代码）。
## AC 代码
```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) (x & -x)
#define lc (p<<1)
#define rc (p<<1|1)
using namespace std;
const int N = 2e5 + 10;
int n,q,idx,a[N],b[N],dp[N],fs[N],cs[N],dfn[N],out[N],dep[N],f[N][20],rev[N];
vector<int> e[N];
struct BIT{
    int sum[N];
    void update(int x,int v){
        while(x <= n) sum[x] += v,x += lowbit(x);
    }
    int query(int x){
        int cnt = 0;
        while(x) cnt += sum[x],x -= lowbit(x);
        return cnt;
    }
}s1,s2;
struct linetree{
    int l[N*4],r[N*4],mn[N*4],lzy[N*4];
    void build(int p,int x,int y){
        l[p] = x,r[p] = y;
        if(x == y) return void(mn[p] = dp[rev[x]]);
        int mid = (x + y) >> 1;
        build(lc,x,mid);
        build(rc,mid + 1,y);
        mn[p] = min(mn[lc],mn[rc]);
    }
    void pushdown(int p){
        if(lzy[p]){
            mn[lc] += lzy[p],mn[rc] += lzy[p];
            lzy[lc] += lzy[p],lzy[rc] += lzy[p];
            lzy[p] = 0;
        }
    }
    void update(int p,int x,int y,int k){
        if(x <= l[p] && r[p] <= y){
            mn[p] += k,lzy[p] += k;
            return;
        }
        int mid = (l[p] + r[p]) >> 1;
        pushdown(p);
        if(x <= mid) update(lc,x,y,k);
        if(mid < y) update(rc,x,y,k);
        mn[p] = min(mn[lc],mn[rc]);
    }
}t;
void dfs1(int u,int fa){
    int cnt1 = s2.query(b[fa]),cnt2 = s2.query(b[u]);
    dfn[u] = ++idx,dep[u] = dep[fa] + 1,f[u][0] = fa;
    s1.update(b[u],1);
    for(int i = 1;i <= 19;i++)
        f[u][i] = f[f[u][i-1]][i-1];
    for(int v : e[u])
        if(v != fa) dfs1(v,u),dp[u] += dp[v];
    dp[u] += s1.query(n) - s1.query(b[u]);
    s1.update(b[u],-1),s2.update(b[u],1);
    if(u != 1) cs[u] = s2.query(b[fa]) - cnt1,fs[u] = b[u] - s2.query(b[u]) + cnt2;
    out[u] = idx,rev[dfn[u]] = u;
}
void dfs2(int u,int fa){
    if(u != 1) dp[u] = dp[fa] - cs[u] + fs[u];
    for(int v : e[u]) if(v != fa) dfs2(v,u);
}
int lca(int u,int v){
    if(dep[u] < dep[v]) swap(u,v);
    for(int i = 19;i >= 0;i--)
        if(dep[f[u][i]] >= dep[v]) u = f[u][i];
    if(u == v) return u;
    for(int i = 19;i >= 0;i--)
        if(f[u][i] != f[v][i]) u = f[u][i],v = f[v][i];
    return f[u][0];
}
int cmp(int u,int v){
    if(dep[u] < dep[v]) swap(u,v);
    for(int i = 19;i >= 0;i--)
        if(dep[f[u][i]] >= dep[v] + 1) u = f[u][i];
    return u;
}
signed main(){
    scanf("%lld%lld",&n,&q);
    for(int i = 1;i <= n;i++) scanf("%lld",&a[i]),b[a[i]] = i;
    for(int i = 1,u,v;i < n;i++){
        scanf("%lld%lld",&u,&v);
        e[u].push_back(v),e[v].push_back(u);
    }
    dfs1(1,0),dfs2(1,0),t.build(1,1,n);
    cout << t.mn[1] << "\n";
    while(q--){
        int x;
        scanf("%lld",&x);
        int LCA = lca(a[x],a[x+1]);
        // 处理 i 与 i+1 存在祖先关系的情况
        if(LCA == a[x]){
            int u = cmp(a[x],a[x+1]);
            // 利用简单容斥解决（自行画图）
            t.update(1,1,n,1);
            t.update(1,dfn[u],out[u],-1);
            // 深度较高的结点子树处理方式不变
            t.update(1,dfn[a[x+1]],out[a[x+1]],-1);
        }else if(LCA == a[x+1]){
            int u = cmp(a[x],a[x+1]);
            // 利用简单容斥解决（自行画图）
            t.update(1,1,n,-1);
            t.update(1,dfn[u],out[u],1);
            // 深度较高的结点子树处理方式不变
            t.update(1,dfn[a[x]],out[a[x]],1);
        }else{
            t.update(1,dfn[a[x]],out[a[x]],1);
            t.update(1,dfn[a[x+1]],out[a[x+1]],-1);
        }
        swap(a[x],a[x+1]);
        cout << t.mn[1] << "\n";
    }
}
```
