人话题意：给定一棵带权树，需要支持添加/删除关键点和查询关键点到一条链的距离和。

---

记 $l$ 为链的 $\text{LCA}$。考虑将一个点 $u$ 到链分成两部分：$dis(u,l)$ 减去 $u$ 到 $l$ 的路径与链重合的部分。

而 $dis(u,l)=dis(1,u)+dis(1,l)-2\times dis(1,\text{LCA}(u,l))$。$dis(1,u)$ 和 $dis(1,l)$ 是很好维护的，只需要记录关键点个数和 $dis(1,u)$ 的和即可。对于 $dis(1,\text{LCA}(u,l))$，这是[经典技巧](https://www.luogu.com.cn/problem/P4211)，将每个关键点到根的路径上经过的边的贡献加上他的权值，然后这个东西就等于 $l$ 到根经过的边的贡献和了。

对于 $u$ 到 $l$ 的路径与链重合的部分，与上面的类似，改成链经过的边的贡献和就可以了。

用树剖维护，时间复杂度 $O(n\log^2n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
int n,m,fcnt,fsum,_;
int siz[N],dep[N],dis[N],fa[N],son[N],top[N],dfn[N],tot,id[N];
int tag[N<<2],sum[N<<2],res[N<<2];
vector<pair<int,int>>g[N];
bool f[N];
void build(int k,int L,int R){
    if(L==R) return void(sum[k]=dis[id[L]]-dis[fa[id[L]]]);
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    build(ls,L,mid),build(rs,mid+1,R);
    sum[k]=sum[ls]+sum[rs];
}
void maketag(int k,int x){tag[k]+=x,res[k]+=sum[k]*x;}
void pushdown(int k,int ls,int rs){maketag(ls,tag[k]),maketag(rs,tag[k]),tag[k]=0;}
void pushup(int k,int ls,int rs){res[k]=res[ls]+res[rs];}
void update(int k,int L,int R,int l,int r,int x){
    if(L>r||R<l) return ;
    if(l<=L&&R<=r) return maketag(k,x);
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    pushdown(k,ls,rs);
    update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
    pushup(k,ls,rs);
}
int query(int k,int L,int R,int l,int r){
    if(L>r||R<l) return 0;
    if(l<=L&&R<=r) return res[k];
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    pushdown(k,ls,rs);
    return query(ls,L,mid,l,r)+query(rs,mid+1,R,l,r);
}
int query(int x,int y){
    int s=0;
    while(top[x]!=top[y])
        if(dep[top[x]]>dep[top[y]]) s+=query(1,1,n,dfn[top[x]],dfn[x]),x=fa[top[x]];
        else s+=query(1,1,n,dfn[top[y]],dfn[y]),y=fa[top[y]];
    if(dep[x]<dep[y]) swap(x,y);
    s+=query(1,1,n,dfn[y]+1,dfn[x]),x=y;
    while(x) s+=2*query(1,1,n,dfn[top[x]],dfn[x]),x=fa[top[x]];
    return fsum+dis[y]*fcnt-s;
}
void update(int x){
    int bs=(f[x]?-1:1);
    f[x]^=1,fcnt+=bs,fsum+=bs*dis[x];
    while(x) update(1,1,n,dfn[top[x]],dfn[x],bs),x=fa[top[x]];
}
void dfs1(int x,int f,int w){
    siz[x]=1,dep[x]=dep[f]+1,dis[x]=dis[f]+w,fa[x]=f;
    for(auto [y,w]:g[x]){
        if(y==f) continue ;
        dfs1(y,x,w),siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}
void dfs2(int x,int ftop){
    tot++,id[tot]=x,dfn[x]=tot;
    top[x]=ftop;
    if(son[x]) dfs2(son[x],ftop);
    for(auto [y,w]:g[x]) if(y!=son[x]&&y!=fa[x]) dfs2(y,y);
}
void init(){dfs1(1,0,0),dfs2(1,1),build(1,1,n);}
signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m>>_;
    for(int i=1;i<n;i++){
        int u,v,w;cin>>u>>v>>w;
        g[u].push_back(make_pair(v,w));
        g[v].push_back(make_pair(u,w));
    }
    init();
    for(int i=1;i<=n;i++){
        bool f;cin>>f;
        if(f) update(i);
    }
    while(m--){
        int op,x,y;cin>>op;
        if(op==1) cin>>x,update(x);
        else cin>>x>>y,cout<<query(x,y)<<'\n';
    }
	return 0;
}/*
*/
```
:::
