# 题面分析

模板树剖线段树加树剖性质。

对于操作 $0$，模板树剖线段树简单解决。

对于操作 $1$，去重有点麻烦。

思考树剖查询一条链的和的本质，该操作其实是把一条链拆成几段贴到线段树上查询，那我们直接把原本要查询的一些段存下来再统一扫一遍查询就可以实现在去重的情况下查询。

## 关于具体实现

由于树上一段链最多能拆成 $\log n$ 段，而 $k \leq 5$，时间显然是对的。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define db double
#define fi first
#define se second
#define pii pair<int,int>
#define vi vector<int>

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

const int N = 2e5 + 5;
const int mod = 1 << 31;
int n,q;
vector<int> adj[N];
int dep[N],siz[N],son[N],pre[N];
void dfs1(int u,int fa)
{
    siz[u] = 1;
    dep[u] = dep[fa] + 1;
    pre[u] = fa;
    for(auto v : adj[u])
    {
        if(v == fa) continue;
        dfs1(v,u);
        siz[u] += siz[v];
        if(siz[v] > siz[son[u]]) son[u] = v;
    }
}

int top[N],dfn[N],tim;
void dfs2(int u,int topc)
{
    top[u] = topc;
    dfn[u] = ++tim;
    if(!son[u]) return;
    dfs2(son[u],topc);
    for(auto v : adj[u])
    {
        if(v == pre[u] || v == son[u]) continue;
        dfs2(v,v);
    }
}

#define ls (p << 1)
#define rs (ls | 1)
#define mid ((pl + pr) >> 1)

int t[N << 2],tag[N << 2];

void pu(int p)
{
    t[p] = (t[ls] + t[rs]) % mod;
}

void at(int p,int pl,int pr,int d)
{
    t[p] += ((pr - pl + 1) * d) % mod;
    t[p] %= mod;
    tag[p] += d;
    tag[p] %= mod;
}

void pd(int p,int pl,int pr)
{
    if(tag[p])
    {
        at(ls,pl,mid,tag[p]);
        at(rs,mid + 1,pr,tag[p]);
        tag[p] = 0;
    }
}

void upd(int p,int pl,int pr,int l,int r,int d)
{
    if(l <= pl && pr <= r)
    {
        at(p,pl,pr,d);
        return;
    }
    pd(p,pl,pr);
    if(l <= mid) upd(ls,pl,mid,l,r,d);
    if(r > mid) upd(rs,mid + 1,pr,l,r,d);
    pu(p);
}

int qry(int p,int pl,int pr,int l,int r)
{
    if(l <= pl && pr <= r) return t[p];
    pd(p,pl,pr);
    int res = 0;
    if(l <= mid) res += qry(ls,pl,mid,l,r) % mod;
    if(r > mid) res += qry(rs,mid + 1,pr,l,r) % mod;
    return res % mod;
}

void upd(int u,int d) { upd(1,1,n,dfn[u],dfn[u] + siz[u] - 1,d); }

vector<pii> seg;

void qry(int l,int r)
{
    int ans = 0;
    while(top[l] != top[r])
    {
        if(dep[top[l]] < dep[top[r]]) swap(l,r);
        seg.push_back({dfn[top[l]],dfn[l]});
        l = pre[top[l]];
    }
    if(dep[l] > dep[r]) swap(l,r);
    seg.push_back({dfn[l],dfn[r]});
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
    dfs1(1,0),dfs2(1,1);
    q = rd();
    while(q--)
    {
        bool op = rd();
        if(op == 0)
        {
            int u = rd(),d = rd();
            upd(u,d);
        }
        else
        {
            int k = rd();
            seg.clear();
            while(k--)
            {
                int u = rd(),v = rd();
                qry(u,v);
            }
            sort(seg.begin(),seg.end());
            int l = seg[0].first,r = seg[0].second,ans = 0;
            ans = (ans + qry(1,1,n,l,r)) % mod;
            for(int i = 1;i < seg.size();i++)
            {
                l = max(r + 1,seg[i].first);
                r = seg[i].second;
                if(r >= l) ans = (ans + qry(1,1,n,l,r)) % mod;
                r = max(r,l - 1);
            }
            cout << ans << '\n';
        }
    }
    return 0;
}
```

提供一个不知道能不能做的思路：每次查询更新该点查询时间，再通过查询时间看加不加贡献。
