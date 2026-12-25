朴素的 Kruskal 和 Prim 并不好直接做这个题，所以考虑使用 Borůvka。

## Borůvka

Borůvka 求生成树的方式如下：

- 先将所有边删掉，得到 $n$ 个连通块。
- 执行若干轮如下操作，直到只剩 $1$ 个连通块：
  - 对于每个连通块，找到一条从它内部连接到其他连通块的最小权值边。
  - 依次遍历每条找到的边，如果当前边的两端不在同一连通块，就将其加入生成树。

每次至少会给每个连通块两两配对，连通块数量至少减半，故轮数为 $\log n$ 级别。

时间复杂度为 $\Theta(n(f(n)+\alpha(n))\log n)$，其中 $f(n)$ 为给一个连通块找最小权值边的复杂度。

## 本题题解

可以直接上 Borůvka。

考虑怎么维护从**每个点** $i$ 连接到其他连通块的最小权值边。边权 $p_i+p_j$ 中的 $p_i$ 是定值，只需考虑找到一个最小的 $p_j$。

边可以分为两种：

- $x\to y,y\in[l,r]$，由点指向区间；
- $y\to x,y\in[l,r]$，由区间指向点。

对于第一种边，先将与 $i$ 同一连通块的点的权值设为 $+\infty$，然后使用线段树维护最值即可。

对于第二种边，由于起点是区间，可以给区间端点打标记然后线性扫描。

第二种边需要维护 $x$ 为各个连通块内点的最值；再给各个连通块的最值求最大、最小值。这两个需求都可以用 multiset 解决。具体可以参考代码实现。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e5+5;
int n,m,a[N],b[N],rs;
vector<pii>e1[N],e2[N];
namespace dsu{
    int fa[N];
    int find(int x){
        if (fa[x]==x)
            return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if (x!=y)
            fa[x]=y;
    }
}
using namespace dsu;
vector<int>ecol[N];
int col[N],to[N];
namespace sgm{
    #define lc (x<<1)
    #define rc (x<<1|1)
    #define mid ((l+r)>>1)
    int mn[N<<2];
    void upd(int x,int l,int r,int t){
        if (l==r){
            mn[x]=l;
            return;
        }
        if (t<=mid)
            upd(lc,l,mid,t);
        else upd(rc,mid+1,r,t);
        mn[x]=(b[mn[lc]]<b[mn[rc]]?mn[lc]:mn[rc]);
    }
    int query(int x,int l,int r,int ql,int qr){
        if (ql<=l&&r<=qr)
            return mn[x];
        int rs=0,rt;
        if (ql<=mid){
            rt=query(lc,l,mid,ql,qr);
            rs=(b[rs]>b[rt]?rt:rs);
        }
        if (qr>mid){
            rt=query(rc,mid+1,r,ql,qr);
            rs=(b[rs]>b[rt]?rt:rs);
        }
        return rs;
    }
}
using namespace sgm;
multiset<pii>st[N],stm;
void solve(){
    fo(i,1,n){
        ecol[i].clear();
        st[i].clear();
        to[i]=0;
    }
    stm.clear();
    fo(i,1,n){
        col[i]=find(i);
        ecol[col[i]].push_back(i);
        upd(1,1,n,i);
    }
    fo(c,1,n){
        for (auto i:ecol[c]){
            b[i]=1e18;
            upd(1,1,n,i);
        }
        for (auto i:ecol[c])
            for (auto [l,r]:e1[i]){
                int rt=query(1,1,n,l,r);
                to[i]=(b[to[i]]>b[rt]?rt:to[i]);
            }
        for (auto i:ecol[c]){
            b[i]=a[i];
            upd(1,1,n,i);
        }
    }
    fo(i,1,n){
        for (auto [j,op]:e2[i]){
            if (st[col[j]].size()){
                pii x=(*st[col[j]].begin());
                stm.erase(stm.find(x));
            }
            if (op)
                st[col[j]].insert({b[j],j});
            else st[col[j]].erase(st[col[j]].find({b[j],j}));
            if (st[col[j]].size()){
                pii x=(*st[col[j]].begin());
                stm.insert(x);
            }
        }
        if (!stm.size())
            continue;
        int x=(*stm.begin()).sc;
        if (col[x]!=col[i]){
            to[i]=(b[to[i]]>b[x]?x:to[i]);
            continue;
        }
        stm.erase(stm.begin());
        if (stm.size()){
            int y=(*stm.begin()).sc;
            to[i]=(b[to[i]]>b[y]?y:to[i]);
        }
        stm.insert({b[x],x});
    }
    fo(c,1,n)
        if (ecol[c].size()){
            int x=0,y=0,v=1e18;
            for (auto i:ecol[c])
                if (v>b[i]+b[to[i]]){
                    v=b[i]+b[to[i]];
                    x=i,y=to[i];
                }
            if (find(x)!=find(y)){
                merge(x,y);
                rs+=v;
            }
        }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    b[0]=1e18;
    fo(i,1,n){
        cin>>a[i];
        b[i]=a[i];
        fa[i]=i;
    }
    fo(i,1,m){
        int x,l,r;
        cin>>x>>l>>r;
        e1[x].push_back({l,r});
        e2[l].push_back({x,1});
        e2[r+1].push_back({x,0});
    }
    fo(i,1,18)
        solve();
    cout<<rs<<'\n';
    return 0;
}
```
