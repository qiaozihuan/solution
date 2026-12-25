## 解决办法

### 题面解析

要求动态维护一棵树，对于这棵树：
1. 查询树上一条链中所有节点中的值的前 $k$ 大（一个节点可能有多个值）。
2. 删除某个节点的某个值。
3. 添加某个值到某个节点。

### 分析

+ 显然需要进行树链剖分，动态维护树就变成动态维护数组了，那么问题就转化为查询一段区间中前 $k$ 大的数。

+ 单点修改、区间查询，问题就变成维护线段树了。

+ 发现：“查询一段区间中前 $k$ 大的数。”其实和维护区间最大值是类似的。具体地，在线段树 pushup 的过程中通过归并排序的思想将左儿子和右儿子中的前 $k$ 大存入节点 $p$ 中。

### 具体实现

+ 树剖线段树

在维护线段树的时候有一个小细节：叶子结点中的所有元素全部要维护，否则第一个点过不去。

如果暴力插入排序和删除在极端情况下会退化，所以可以使用 multiset 对原始数据进行维护，每次更新原始数据再存入线段树中。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 40004;

int rd()
{
    int x = 0,w = 1;
    char ch = 0;
    while(ch < '0' || ch > '9')
    {
        if(ch == '-') w = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9')
    {
        x = x * 10 + (ch - '0');
        ch = getchar();
    }
    return x * w;
}

int n,m,q,k,f[N],p[N];
struct node
{
    int num[25] = {0};
    int cnt = 0;
};
vector<int> adj[N];

int dep[N],siz[N],son[N],pre[N];
void dfs1(int u,int fa)
{
    dep[u] = dep[fa] + 1;
    siz[u] = 1;
    pre[u] = fa;
    for(auto v : adj[u])
    {
        if(v == fa) continue;
        dfs1(v,u);
        siz[u] += siz[v];
        if(siz[v] > siz[son[u]]) son[u] = v;
    }
}

int top[N],id[N],tot;
void dfs2(int u,int topc)
{
    top[u] = topc;
    id[u] = ++tot;
    if(!son[u]) return;
    dfs2(son[u],topc);
    for(auto v : adj[u])
    {
        if(v == pre[u] || v == son[u]) continue;
        dfs2(v,v);
    }
}

multiset<int,greater<int> > a[N];

namespace sgt
{
#define ls (p << 1)
#define rs (ls | 1)
#define mid ((pl + pr) >> 1)
node t[N << 2];

node merge(node l,node r)
{
    node res;
    int i = 0,j = 0;
    while(i < l.cnt && j < r.cnt && res.cnt < 20)
    {
        if(l.num[i + 1] > r.num[j + 1]) res.num[++res.cnt] = l.num[++i];
        else res.num[++res.cnt] = r.num[++j];
    }
    while(i < l.cnt && res.cnt < 20) res.num[++res.cnt] = l.num[++i];
    while(j < r.cnt && res.cnt < 20) res.num[++res.cnt] = r.num[++j];
    return res;
}

void pu(int p) {t[p] = merge(t[ls],t[rs]);}

void build(int p,int pl,int pr)
{
    if(pl == pr)
    {
        multiset<int,greater<int> >::iterator it = a[pl].begin();
        t[p].cnt = 0;
        for(int i = 1;i <= 20,it != a[pl].end();i++,it++) t[p].num[i] = *it,t[p].cnt++;
        return;
    }
    build(ls,pl,mid);
    build(rs,mid + 1,pr);
    pu(p);
}

void upd(int p,int pl,int pr,int lr,int d)
{
    if(pl == pr)
    {
        a[pl].insert(d);
        t[p].cnt = 0;
        for(auto v : a[pl])
        {
            t[p].num[++t[p].cnt] = v;
            if(t[p].cnt == 20) break;
        }
        return;
    }
    if(lr <= mid) upd(ls,pl,mid,lr,d);
    if(lr > mid) upd(rs,mid + 1,pr,lr,d);
    pu(p);
}

void del(int p,int pl,int pr,int lr,int d)
{
    if(pl == pr)
    {
        a[pl].erase(a[pl].lower_bound(d));
        t[p].cnt = 0;
        for(auto v : a[pl])
        {
            t[p].num[++t[p].cnt] = v;
            if(t[p].cnt == 20) break;
        }
        return;
    }
    if(lr <= mid) del(ls,pl,mid,lr,d);
    if(lr > mid) del(rs,mid + 1,pr,lr,d);
    pu(p);
}

node qry(int p,int pl,int pr,int l,int r)
{
    if(l <= pl && pr <= r)
    {
        return t[p];
    }
    node res;
    if(l <= mid) res = merge(res,qry(ls,pl,mid,l,r));
    if(r > mid) res = merge(res,qry(rs,mid + 1,pr,l,r));
    return res;
}

};

void qry(int u,int v)
{
    node res;
    while(top[u] != top[v])
    {
        if(dep[top[u]] < dep[top[v]]) swap(u,v);
        res = sgt::merge(res,sgt::qry(1,1,n,id[top[u]],id[u]));
        u = pre[top[u]];
    }
    if(dep[u] > dep[v]) swap(u,v);
    res = sgt::merge(res,sgt::qry(1,1,n,id[u],id[v]));
    if(res.cnt == 0) cout << "-1\n";
    else
    {
        int len = min(res.cnt,k);
        for(int i = 1;i <= len;i++) cout << res.num[i] << ' ';
        cout << '\n';
    }
}

signed main()
{
    n = rd();
    for(int i = 1;i < n;i++)
    {
        int u = rd(),v = rd();
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    dfs1(1,0);
    dfs2(1,1);
    m = rd();
    for(int i = 1;i <= m;i++)
    {
        f[i] = rd(),p[i] = rd();
        a[id[p[i]]].insert(f[i]);
    }
    sgt::build(1,1,n);
    q = rd(),k = rd();
    while(q--)
    {
        int opt = rd(),x = rd(),y = rd();
        if(opt == 1) qry(x,y);
        if(opt == 2)
        {
            sgt::del(1,1,n,id[p[x]],f[x]);
            p[x] = y;
            sgt::upd(1,1,n,id[p[x]],f[x]);
        }
        if(opt == 3)
        {
            sgt::del(1,1,n,id[p[x]],f[x]);
            f[x] = y;
            sgt::upd(1,1,n,id[p[x]],f[x]);
        }
    }
    return 0;
}
```
