简单题。

考虑 dsu on tree。枚举 LCA（设为 $l$），然后再枚举每一个轻子树里的点 $u$，统计当前有多少个点 $v$ 满足条件，再将这个轻子树放到数据结构里。

具体来看，设节点深度为 $de_u$，我们需要满足的条件是：
$$
\begin{cases}
de_{u}-de_{l}+de_{v}-de_{l}\leq k\\
a_u+a_v=2a_l
\end{cases}
$$
稍微转化一下：
$$
\begin{cases}
de_{v}\le 2de_{l}-de_{u}+k\\
a_v=2a_l-a_u
\end{cases}
$$
我们考虑对于每个点权（也就是 $0$ 到 $n$）都开一棵动态开点值域线段树，对于每一个深度，维护有多少个点。

时间复杂度：$O(n\log^2n)$。

Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int MAXN=1e5+15;
struct graph{
    int nxt,to;
    graph(const int &A=0,const int &B=0):nxt(A),to(B){}
};
struct sgtree{
    int ls,rs,sum;
    sgtree(const int &A=0,const int &B=0,const int &C=0):ls(A),rs(B),sum(C){}
};
int n,m,tot,stot;
ll ans;
int hd[MAXN],a[MAXN],fa[MAXN],rt[MAXN],de[MAXN],siz[MAXN],hson[MAXN];
graph edge[MAXN];
sgtree sgt[MAXN<<5];
#define ls(p) (sgt[(p)].ls)
#define rs(p) (sgt[(p)].rs)
int update(const int &q,const int &l,const int &r,const int &p,const int &c){
    int rt=p;
    if(!rt) rt=++stot;
    sgt[rt]=sgtree(ls(rt),rs(rt),sgt[rt].sum+c);
    if(l==r) return rt;
    int mid=l+r>>1;
    if(mid>=q) sgt[rt].ls=update(q,l,mid,ls(rt),c);
    else sgt[rt].rs=update(q,mid+1,r,rs(rt),c);
    return rt;
}
ll query(const int &l,const int &r,const int &p,const int &ql,const int &qr){
    if(!p||ql>r||qr<l) return 0;
    if(ql<=l&&r<=qr) return sgt[p].sum;
    int mid=l+r>>1;
    ll res=0;
    if(ql<=mid) res+=query(l,mid,ls(p),ql,qr);
    if(qr>mid) res+=query(mid+1,r,rs(p),ql,qr);
    return res;
}
#undef ls
#undef rs
void add(const int &u,const int &v){
    edge[++tot]=graph(hd[u],v);
    hd[u]=tot;
    return;
}
void dfs1(const int &u){
    int v;
    de[u]=de[fa[u]]+1;
    siz[u]=1;
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        dfs1(v);
        siz[u]+=siz[v];
        if(siz[v]>=siz[hson[u]]) hson[u]=v;
    }
    return;
}
void dfs2(const int &u,const int &r){
    int v;
    if(2*a[r]-a[u]>=0&&2*a[r]-a[u]<=n&&m+2*de[r]-de[u]>=0) ans+=query(0,n,rt[2*a[r]-a[u]],0,min(m+2*de[r]-de[u],n));
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        dfs2(v,r);
    }
    return;
}
void dfs3(const int &u){
    int v;
    rt[a[u]]=update(de[u],0,n,rt[a[u]],1);
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        dfs3(v);
    }
}
void dfs4(const int &u){
    int v;
    rt[a[u]]=update(de[u],0,n,rt[a[u]],-1);
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        dfs4(v);
    }
    return;
}
void dfs5(const int &u,const bool &hs){
    int v;
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        if(v!=hson[u]) dfs5(v,false);
    }
    if(hson[u]) dfs5(hson[u],true);
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        if(v!=hson[u]){
            dfs2(v,u);//qry
            dfs3(v);//upd
        }
    }
    rt[a[u]]=update(de[u],0,n,rt[a[u]],1);
    if(!hs) dfs4(u);
    return;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=2;i<=n;i++){
        cin>>fa[i];
        add(fa[i],i);
    }
    dfs1(1);
    dfs5(1,false);
    cout<<ans*2;
    return 0;
}
```
