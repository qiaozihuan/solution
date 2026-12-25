反悔贪心做法，附带完整证明。

PS：难度远大于 slope trick 做法，主要是证明不简单。

# Solution

首先，我们考虑我们要遍历树中的每个点，所以每条边最少被走一次。

不妨定根为 $1$，那么现在就是从根出发，走一遍整棵树再回到根。 

因为传送的终点已经被走过了，所以水晶球用于走一条端点具有祖先关系的点最优。

::::info[证明]

- 考虑如果走 $x \to y$ 且 $x \ne y \ne LCA(x,y)$。
- $x \to y$ 没被其他水晶球经过。
- 那么由于 $y$ 被走过了，而且现在到了 $x$，说明 $y \to LCA(x,y)$，已经被走了两次。
- 由于最终要回到根，所以又要走 $y \to LCA(x,y)$。
- 所以不如走 $x \to LCA(x,y)$。
::::

记 $f_i$ 表示：选择了不超过 $i$ 条具有祖先关系且不相交的链，能得到的最大权值和。

那么 $Ans_i = 2S - f_i$，其中 $S$ 表示所有边的权值和。

下文称：链的端点具有祖先关系的链为祖先链。

---

接下来考虑如何求 $f_i$。

记 $a_x$ 表示：当前方案中从 $x$ 所选择的儿子边权，若没有选择，则 $a_x=0$。

由于若干条不相交的祖先链中，每个点至多向一个儿子继续走，所以这样的表示是合法的。

当前总权值为：$\sum_{x} a_x$。

对于一条边 $x\to y$，若将 $x$ 当前选择的儿子改成 $y$，新增收益为 $w(x,y)-a_x$。

所以，我们定义：
$$
g_u = \max_{p \in \text{Ancestor}(u)} \sum_{(x \to y ) \in \text{path}(u,p)} w(x,y) - a_{x}
$$
注意：$u \not \in  \text{Ancestor}(u)$，$\text{path}(u,v)$ 表示的是点集。

为了方便：$(x \to y ) \in \text{path}(u,p)$ 表示 $x,y \in \text{path}(u,p) ,fa_y = x$。

$g_u$ 显然表示改一条从 $u$ 向上的祖先链的最优收益。

特别地：$g_1 = - \infty$。

## 性质 1

注意到，如果当前 $a_x$ 表示的是 $j=i-1$ 时的最优解，那么：
$$
f_i = f_{i-1} + \max(0,\max_{u} g_u)
$$
我们先考虑其具体含义：选一条最优的祖先链 $u \to p$，然后把原本的 $a_x$ 指向这条链中 $x$ 的儿子。

记 $M = \max_u g_u$，接下来我们不考虑 $M \le 0$ 的情况。

因为这个情况我们调整了反而不优，直接不调整，用 $j = i-1$ 的最优解。

::::info[证明]

### Step1：先证链的数量不会超

考虑有交的其他链，他们上向的链被 $u \to p$ 截断了，所以有交的链变为从交点儿子向下的链。

无交的链显然无影响。

所以链数至多会 $+1$，是否 $+1$ 取决于链上的点是否全部在最优解中。

$j = i-1$ 时最多有 $i-1$ 条链，加上这条链后不超过 $i$ 条链。 

### Step2：证明原式

考虑一个 $j = i-1$ 的最优解 $A$，假设 $u$ 选的儿子为 $sonA_u$，称其为方案 $A$。

考虑一个 $j = i$ 的最优解 $B$，满足 $\sum [sonB_u \ne sonA_u]$ 最小，称其为方案 $B$。

那么，选择方案 $B$ 就会比方案 $A$ 增加：
$$
\sum_{u} w(u,sonB_u) - w(u,sonA_u)
$$
我们肯定要让上式 $>0$，否则不调整保留 $A$ 更优。

考虑把 $sonA$ 调整为 $sonB$，我们称改一条链为：把这条链的所有 $sonA_u$ 改为 $sonB_u$。

找到所有 $sonA_x \ne sonB_x$ 的点 $x$，发现：我们可以只改一条祖先链，使得方案 $A \to B$。 

考虑反证： 

- 假设，我们必须要改两条祖先链。

- 首先由于相交的地方可以只改一次，我们拆成两条不相交的祖先链 $u_1 \to p_1,u_2 \to p_2$。

- 记 $L_i$ 表示第 $i$ 条链的贡献：
	$$
	L_i = \sum_{(x\to y) \in \text{path}(u_i,p_i)}  w(x,y) - w(x,sonA_x)
	$$
	总贡献为 $L_1 + L_2 > 0$。

- 发现每个 $L_i >0$，因为：

	- 如果 $L_i < 0$ 不如只改另一条链 ，能得到一个更优的解 $B'$，与 $B$ 为最优解矛盾。
	- 如果 $L_i = 0$ 也不如只改另一条链，得到一个与 $A$ 相差更小的最优解 $B'$，矛盾。

- 我们可以把至少一条链作用在 $A$ 上，得到 $A'$，使得链数也合法，证明考虑那两条链与 $A$ 的关系：

	- 若 $A$ 中有 $i-1$ 条链，考虑 $B$ 中最多有 $i$ 条链，所以至少有一条链单独修改不增加链数。
	- 若 $A$ 中有 $< i-1$ 条链，则两条链随便选一条即可，因为改一条链，最多会增加一条链，同 Step1。

- 在 $j = i-1$ 时，$A'$ 比 $A$ 优，这与 $A$ 为 $j = i-1$ 最优解矛盾。 

- 然后我们考虑要改多条链的情况：

	- 根据上面的分析，我们不做 $L_i \le 0$ 的修改更优。
	- 剩下的 $L_i > 0$ 的要么只剩一个，要么会与最优解矛盾。

- 所以，至多改一条链。

对于 $j = i-1$ 我们得到的最优解，改一条链的最大贡献正是 $M$。

---

证毕！

::::
## 性质 2

令 $P$ 为由当前 $a_x$ 表示的链所覆盖的点集

有：若 $x \in P$，则 $\text{path}(1,x) \subseteq P$。

::::info[证明]
考虑反证：

- 若 $x \in P,\text{path}(1,x) \not \subseteq P$。
- 考虑 $1 \to x$ 中，最浅的 $y$ 满足 $y \in P,fa_y \not \in P$，这样的 $y$ 一定能被找出来，因为至少有一个 $x$。
- 我们考虑此时我们可以把经过 $x$ 的路径，加上这条 $fa_y \to y$ 的边，由于边权为正数，所以更优。
- 由于 $fa_y \not \in P$，所以这条边没有被使用，不会与已有链冲突。
- 所以，最优解会变大，这与 $P$ 为最优解矛盾。

证毕！
::::
然后推广一下，就是：若 $u \in P$ 则 $g_u \le 0$，证明同上。

所以，我们可以认为：若 $u \in P$，则 $g_u = - \infty$。

## 性质 3

如果我们维护出来了所有的 $g$，假设 $g_u = \max_{x} g_x$，则：

存在一个 $p$ 满足：$p$ 为 $u$ 往上跳，第一个 $v$ 满足：$v \in P$ 或 $a_{fa_v} \ge w(fa_v,v)$。

注意到：
$$
\forall (x \to y) \in \text{path}(u,v) ,w(x,y) - a_x > 0 \\

\forall (x\to y) \in \text{path}(v,1) ,w(x,y) - a_x \le 0
$$
第一条易证，主要是第二条。

::::info[证明]
考虑若 $v \not \in  P$，则 $fa_v \in P$，因为 $a_{fa_v} \ge w(fa_v,v) \ge 1$，所以我们直接令：$v \leftarrow fa_v$。

考虑反证：

假设有一条在边 $(x\to y) \in \text{path}(1,v)$，满足 $w(x,y) > a_x$ 则：

由性质 2 可得：$\text{path}(1,v)$ 上的所有点都在最优解中。

所以我们可以直接把 $x$ 的儿子指定为 $y$。

链数不变是因为改的这个两个点都被最优解包含了，同性质 1 证明的 Step1。

所以最优解变大，矛盾。
::::
## 性质 4

$g_u$ 是可以递推的。

显然：
$$
g_u = \max(0,g_{fa_u}) + w(fa_u ,u) - a_{fa_u}
$$
证明：由于至少要一条边，所以至少要算上 $w(fa_u,u) - a_{fa_u}$，然后上面的继承父亲的方案即可。

## 性质 5

若在某个时刻 $g_u \le 0$，则在之后的所有时刻，$g_u$ 都 $\le0$。

证明：

- 若 $u \in P$，此时 $g_u = - \infty$ 之后都不会改 $u$。
- 若 $u \not \in P$，此时 $w(fa_u ,u) - a_{fa_u} \le 0$，所以 $fa_u \in P$，按照性质 3 的选择，不会把 $a_{fa_u}$ 改小，所以 $g_u$ 不会变大。 

所以，若 $g_u \le0$，则令 $g_u \leftarrow - \infty$。

## 维护

首先，我们肯定是维护 $g$。

然后从小到大枚举 $j$，然后根据性质 $1$，我们改收益最大的链即可。

现在我们可以找出最优的 $u \to p$ 祖先链。

此时，$\forall v \in \text{path}(u,p) ,P \leftarrow P \cup \{v\}$。

所以，令 $oa,og$ 为修改前的 $a,g$。
$$
\forall (x \to y) \in \text{path}(u,p), a_x \leftarrow w(x,y) \\

\forall v \in \text{path}(u,p),g_v \leftarrow - \infty
$$
现在考虑一个 $\text{path}(u,p)$ 上的一个点 $x$，首先有：$og_x = \sum_{(l \to r) \in \text{path}(u,p)} w(l,r) - a_l$。

然后现在考虑其他点 $g$ 的变化，显然变化的是 $\text{path}(u,p)$ 挂出去的子树。

对于一个 $x \in \text{path}(u,p)$，考虑其一个 $\not \in P$ 的儿子 $y$，有：

- $og_y = og_x + w(x,y) - oa_x$。

- $og_q = \max(0,og_y) + \sum_{(l \to r) \in \text{path}(q,y)} w(l,r)$，其中 $q \in subtree(y) \setminus\{y\}$。

	这是因为，我们由 $y \not \in P$，可以推出 $\text{subtree}(y) \cap P = \varnothing$。

	所以 $\forall i \in \text{subtree}(y) , a_i = 0$。

然后考虑现在：

- $g_y = w(x,y) - a_x$。
- $g_q = \max(0,g_y) + \sum_{(l \to r) \in \text{path}(q,y)} w(l,r)$。

考虑一下差值：

若 $og_y \le 0$，则 $og_y= - \infty$，$g_y,g_q$ 不会改变。

首先有：$g_y = og_y - og_x  + oa_x  - a_x$。

- $g_y > 0$ 则 $g_q = og_q - og_y  + g_y = og_q - og_x + oa_x - a_x$。
- $g_y \le 0$ 则 $g_q = og_q - og_y$。

容易发现：所以 $g_y > 0$ 的 $subtree(y)$，增量均为 $-og_x + oa_x - a_x$。

所以，我们考虑把儿子按照 $w$ 从小到大排序，然后去 dfs。

用一个指针 $cur$ 表示当前第一个 $og> 0$ 的儿子，这样我们就能快速跳过 $og_y \le 0$ 的点，这样一个点的儿子我们只会访问一次。

线段树维护 dfn。

对于所有 $g_y > 0$ 的点及其子树，在 dfn 上就是一个区间。

所以线段树维护：区间加，单点改，区间最大值/位置。

这样暴力更新链上的每一个点也对的，因为只有 $p$ 可能会被重复访问，但是只有 $k$ 次。

算一下时间复杂度：
$$
O((n+k) \log n + \sum_{i} deg_i \log n) = O((n+k) \log n)
$$
这样就做完了。

# 代码

附带一个垃圾大肠的实现。

::::info[Code]

```c++
#include<bits/stdc++.h>
#define PII pair<int,int>
#define ll long long
using namespace std;
const int N = 5e5+5;
const ll inf = 1e18;

vector<PII> G[N];

int n,k;

int fa[N],dfn[N],pos[N],siz[N],Id;

ll g[N],f[N],S;

bool vis[N];

int cur[N],a[N],wFa[N];

PII son[N];

inline void dfs(int u,int f){
    sort(G[u].begin(),G[u].end(), [&](PII a,PII b){
        return a.second < b.second;
    });

    fa[u] = f;

    dfn[u] = ++Id;

    g[dfn[u]] = g[dfn[f]] + wFa[u];

    pos[dfn[u]] = u; 

    siz[u] = 1;

    vector<PII> child;

    for(auto [v,w] : G[u]){
        if(v == f) continue;

        child.push_back({v,w});

        wFa[v] = w;
        
        dfs(v,u);
        
        siz[u] += siz[v];
    }

    swap(G[u],child);
}
struct Info{
    int pos;
    ll Mx;
    inline Info operator + (const Info x)const{
        return (Mx > x.Mx) ? (*this) : x;
    }
};

struct SegT{
    struct Tree{
        int ls,rs;
        Info S;
        ll tag;
        inline void apply(ll v){
            S.Mx += v;
            tag += v;
        }
    }t[N<<1];

    inline void up(int rt){
        t[rt].S = t[t[rt].ls].S + t[t[rt].rs].S;
    }

    inline void down(int rt){
        ll &tg = t[rt].tag;
        if(tg){
            t[t[rt].ls].apply(tg);
            t[t[rt].rs].apply(tg);
            tg = 0;
        }
    }

    int rt,tot = 0;

    inline void build(int &rt,int l,int r){
        rt = ++tot;
        if(l == r) return void(t[rt].S = {l,g[l]});

        int mid = l + r >> 1;

        build(t[rt].ls,l,mid);

        build(t[rt].rs,mid+1,r);

        up(rt);
    }

    inline void Plus(int rt,int tl,int tr,int ql,int qr,ll v){
        if(ql<=tl && tr<=qr) return t[rt].apply(v);

        int mid = tl + tr >> 1;

        down(rt);

        if(ql<=mid) Plus(t[rt].ls,tl,mid,ql,qr,v);

        if(qr>mid) Plus(t[rt].rs,mid+1,tr,ql,qr,v);

        up(rt);
    }
    inline Info Ask(void){return t[rt].S;}

    inline void Upd(int rt,int l,int r,int p,ll v){
        if(l == r) return void(t[rt].S.Mx = v);

        down(rt);

        int mid = l + r >> 1;

        if(p<=mid) Upd(t[rt].ls,l,mid,p,v);
        else Upd(t[rt].rs,mid+1,r,p,v);

        up(rt);
    }
}T;

inline void Upd(int x,ll gx,int nwA,int keep){
    while(cur[x] < (int)G[x].size() && G[x][cur[x]].second <= nwA){
        auto [y,w] = G[x][cur[x]];

        if(y ^ keep){
            T.Upd(T.rt,1,n,dfn[y],-inf);

            ll og = gx + max(0,w - a[x]);

            int L = dfn[y] + 1,R = dfn[y] + siz[y] - 1;

            if(L <= R) T.Plus(T.rt,1,n,L,R,-og);
        }
        ++cur[x];
    }

    if(cur[x] < (int)G[x].size()){
        int y = G[x][cur[x]].first;

        int L = dfn[y],R = dfn[x] + siz[x] - 1;

        T.Plus(T.rt,1,n,L,R,-gx + a[x] - nwA);
    }
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);

    cin >> n >> k;

    for(int i = 1,u,v,w;i<n;++i){
        cin >> u >> v >> w;

        G[u].push_back({v,w});

        G[v].push_back({u,w});

        S += (w << 1);
    }

    dfs(1,0);

    g[1] = -inf;

    T.build(T.rt,1,n);

    for(int i = 1;i<=k;++i){
        
        Info S = T.Ask();

        int u = pos[S.pos];

        if(S.Mx <= 0) break;
        else f[i] = S.Mx;

        son[u] = {-1,0};

        int p = u;
        while(p && !vis[p] && wFa[p] > a[fa[p]]){
            son[fa[p]] = {p,wFa[p]};
            p = fa[p];
        }

        ll gg = 0;
        for(int i = p;i != -1;){
            auto [nxt,w] = son[i];

            T.Upd(T.rt,1,n,dfn[i],-inf);

            Upd(i,gg,w,nxt);
            
            if(nxt != -1) gg += wFa[nxt] - a[i];

            a[i] = w,vis[i] = 1;
            
            i = nxt;
        }
    }

    for(int i = 1;i<=k;++i){
        f[i] += f[i-1];

        cout << (S - f[i]) << '\n';
    }
    return 0;
}
```
::::
