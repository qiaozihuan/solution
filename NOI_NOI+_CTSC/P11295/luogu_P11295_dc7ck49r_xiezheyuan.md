感觉大家好像都写的是 $O((n+d)\log n)$ 的，给大家来一个 $O(n\log n+d\log^2 n)$ 的做法养养眼（bushi），成功抢下最劣解。

## 简要题意

有一个 $n$ 个点的树，第 $i$ 个点有 $b_i$ 个数，均为 $s_i$。

有 $d$ 次询问，每次询问给出一个点 $h_i$，一个人从 $h_i$ 走到 $1$，经过（包含起点和终点）的每一个点时，如果这个点有数，就将点上的任意一个数拿到手中，输出此时手中的数的种类数。询问完成后，将手中的所有数丢弃。

询问与询问之间**不相互独立**。

$1\leq n\leq 2\times 10^5,1\leq m\leq 2\times 10^6$。时间限制 $5000\mathrm{ms}$。

## 思路

首先考虑序列上的问题怎么做（也就是 Subtask 4）。问题就变成了给定一个序列，第 $i$ 个位置有 $b_i$ 个 $s_i$，每次询问就是一个人从 $h_i$ 出发走到 $1$，也就是走一段前缀。

我们不妨维护每一个点 $i$ 前（祖先）中离 $i$ 最近（深度最大）的点上写的数和 $i$ 相同的点，记作 $\mathrm{lst}(i)$，同时定义 $\mathrm{nxt}(\mathrm{lst}(i))=i$。那么我们可以维护一个树状数组，在每种颜色最早出现（深度最小）的位置增加 $1$，然后我们维护一个神秘数据结构，在这个数据结构上做前缀减 $1$，然后求出这段前缀中所有为 $0$ 的元素。

如果找到的点 $i$ 在树状数组中加过了 $1$（也就是成为了深度最浅的），就减去，然后尝试找到这个点 $i$ 的 $\mathrm{nxt}(i)$，然后重复此流程找到一个在数据结构中不为 $0$ 的 $i'$，将树状数组中的 $i'$ 增加 $1$。

以上思路都是很显然的，唯一的问题就是这个“神秘数据结构”是什么，需要支持前缀减 $1$ 同时查询新变成 $0$ 的元素。实际上这玩意用线段树就可以实现。具体来说，前缀减 $1$ 就正常打标记，查询时在线段树上做一个类似势能线段树的东西，如果当前节点的最小值 $\geq 1$，就直接跳出，因为子树内没有答案，否则直接递归，到达叶子结点就找到了答案，注意此时要将叶子节点的值设为 $\infty$ 表示以后这个点不会被用到了。由于每个叶子结点只会访问一次，故复杂度正确。

时间复杂度 $O((n+d)\log n)$。

现在考虑将这个做法上树，对树进行重链剖分，唯一的问题是 $\mathrm{nxt}(i)$ 不唯一，可以用一个 `vector` 记录一下，更新的时候写一个 BFS 即可。

时间复杂度 $O(n\log n+d\log^2 n)$ 无压力通过本题。利用全局平衡二叉树，可以优化到 $O((n+d)\log n)$，不过没必要。

## 代码

注意实现细节。

```cpp
#include <bits/stdc++.h>
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 2e5 + 5, M = 2e6 + 5;
int n, m, a[N], b[N], qry[M], lst[M];
vector<int> g[N], kcr[N];

int dep[N], siz[N], son[N], father[N], top[N], seg[N], rev[N];
bool failed[N];

void dfs1(int u, int fa){
    dep[u] = dep[fa] + 1, siz[u] = 1, father[u] = fa;
    int tmp = lst[b[u]];
    if(a[u]){
        kcr[lst[b[u]]].emplace_back(u);
        lst[b[u]] = u;
    }
    for(int v : g[u]){
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(siz[v] > siz[son[u]]) son[u] = v;
    }
    lst[b[u]] = tmp;
}

void dfs2(int u, int fa){
    if(son[u]){
        top[son[u]] = top[u], seg[son[u]] = ++seg[0], rev[seg[0]] = son[u];
        dfs2(son[u], u);
    }
    for(int v : g[u]){
        if(v == fa || v == son[u]) continue;
        top[v] = v, seg[v] = ++seg[0], rev[seg[0]] = v;
        dfs2(v, u);
    }
}

int mint[N << 2], tag[N << 2];

void build(int i, int l, int r){
    if(l == r) return (mint[i] = (a[rev[l]] ? a[rev[l]] : m)), void();
    build(ls, l, mid), build(rs, mid + 1, r);
    mint[i] = min(mint[ls], mint[rs]);
}

void mktag(int i, int v){ mint[i] += v, tag[i] += v; }
void pushdown(int i){
    if(tag[i]) mktag(ls, tag[i]), mktag(rs, tag[i]), tag[i] = 0;
}

vector<int> vct;

void update(int ql, int qr, int v, int i, int l, int r){
    if(ql <= l && r <= qr) return mktag(i, v);
    pushdown(i);
    if(ql <= mid) update(ql, qr, v, ls, l, mid);
    if(qr > mid) update(ql, qr, v, rs, mid + 1, r);
    mint[i] = min(mint[ls], mint[rs]);
}

void maintain(int ql, int qr, int i, int l, int r){
    if(mint[i] >= 1) return;
    if(l == r) return (mint[i] = m), vct.emplace_back(rev[l]), void();
    pushdown(i);
    if(ql <= mid) maintain(ql, qr, ls, l, mid);
    if(qr > mid) maintain(ql, qr, rs, mid + 1, r);
    mint[i] = min(mint[ls], mint[rs]);
}

void Update(int u){
    vct.clear();
    while(u){
        update(seg[top[u]], seg[u], -1, 1, 1, n);
        maintain(seg[top[u]], seg[u], 1, 1, n);
        u = father[top[u]];
    }
}

int t[N];

void update(int p, int v){
    while(p <= n) t[p] += v, p += lowbit(p);
}

int query(int p){
    int ret = 0;
    while(p) ret += t[p], p -= lowbit(p);
    return ret;
}

int Query(int u){
    int ret = 0;
    while(u){
        ret += query(seg[u]) - query(seg[top[u]] - 1);
        u = father[top[u]];
    }
    return ret;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m;
    for(int i=1;i<=n;i++) cin >> a[i];
    for(int i=1;i<=n;i++) cin >> b[i];
    for(int i=1;i<=m;i++) cin >> qry[i];
    for(int i=1,u,v;i<n;i++){
        cin >> u >> v;
        g[u].emplace_back(v), g[v].emplace_back(u);
    }
    seg[1] = seg[0] = top[1] = rev[1] = 1;
    dfs1(1, 0), dfs2(1, 0), build(1, 1, n);
    for(int v : kcr[0]) update(seg[v], 1);
    for(int i=1;i<=m;i++){
        cout << Query(qry[i]) << ' ';
        Update(qry[i]);
        for(int j : vct){
            queue<int> q; q.emplace(j); failed[j] = 1;
            if((query(seg[j]) - query(seg[j] - 1)) != 1) continue;
            update(seg[j], -1);
            while(!q.empty()){
                int u = q.front(); q.pop();
                if(!failed[u]){
                    update(seg[u], 1);
                    continue;
                }
                if((query(seg[u]) - query(seg[u] - 1)) == 1) update(seg[u], -1);
                for(int v : kcr[u]) q.emplace(v);
            }
        }
    }
    return 0;
}

// Written by xiezheyuan
```
