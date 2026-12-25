首先考虑每个位异或起来为 $1$ 的数量。设这个位置上为 $1$ 的数的个数为 $x$，则这一位为一当且仅当选了奇数个 $1$，即 $\sum_{i=1}^x[i\equiv1\pmod2]C_x^i$。

那么上式在 $x=0$ 时为 $0$，其他时候都是总方案数的 $\frac{1}{2}$。因此，只要第 $i$ 位不是全部为 $0$，那么就会产生 $2^{L-1}$ 的贡献，其中 $L$ 为路径长度。更进一步，答案应当就是区间或乘上 $2^{L-1}$。

于是考虑树剖，改成区间问题。

那么考虑在异或上另一个数时怎么维护区间或。先看每一位。若异或上的数这一位为 $0$，则不用管。若为 $1$，则需要知道区间里的数有没有这一位为 $0$ 的。因此，我们再维护一个区间与。那么与和或的更新都是，若另一个数这一位为 $1$，那么这一位为 $0$，否则为 $1$。然后用位运算加速每一位的更新即可。

时间复杂度 $O(m\log^2n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,mod=1e9+7;
int n,m,w[N],pw[N];
int siz[N],son[N],fa[N],dep[N],top[N],dfn[N],id[N],tot;
vector<int>g[N];
struct Node{
    int And,Or;
    void maketag(int x){
        int tAnd=And,tOr=Or;
        Or=(tOr|x)&~(tAnd&x),And=(tAnd|x)&~(tOr&x);
    }
    friend Node operator+(const Node a,const Node b){return Node{a.And&b.And,a.Or|b.Or};}
}tr[N<<2],I=Node{(1ll<<31)-1,0};
int tag[N<<2];
void maketag(int k,int x){tag[k]^=x,tr[k].maketag(x);}
void pushdown(int k,int ls,int rs){maketag(ls,tag[k]),maketag(rs,tag[k]),tag[k]=0;}
void pushup(int k,int ls,int rs){tr[k]=tr[ls]+tr[rs];}
void update(int k,int L,int R,int l,int r,int x){
    if(L>r||R<l) return ;
    if(l<=L&&R<=r) return maketag(k,x);
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    pushdown(k,ls,rs);
    update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
    pushup(k,ls,rs);
}
Node query(int k,int L,int R,int l,int r){
    if(L>r||R<l) return I;
    if(l<=L&&R<=r) return tr[k];
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    pushdown(k,ls,rs);
    return query(ls,L,mid,l,r)+query(rs,mid+1,R,l,r);
}
void build(int k,int L,int R){
    if(L==R) return void(tr[k]=Node{w[id[L]],w[id[L]]});
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    build(ls,L,mid),build(rs,mid+1,R);
    pushup(k,ls,rs);
}
void update(int x,int y,int d){
    while(top[x]!=top[y])
        if(dep[top[x]]>dep[top[y]]) update(1,1,n,dfn[top[x]],dfn[x],d),x=fa[top[x]];
        else update(1,1,n,dfn[top[y]],dfn[y],d),y=fa[top[y]];
    if(dfn[x]>dfn[y]) swap(x,y);
    update(1,1,n,dfn[x],dfn[y],d);
}
int query(int x,int y){
    int cnt=0;
    Node s=I;
    while(top[x]!=top[y])
        if(dep[top[x]]>dep[top[y]]) s=s+query(1,1,n,dfn[top[x]],dfn[x]),cnt+=dep[x]-dep[top[x]]+1,x=fa[top[x]];
        else s=s+query(1,1,n,dfn[top[y]],dfn[y]),cnt+=dep[y]-dep[top[y]]+1,y=fa[top[y]];
    if(dfn[x]>dfn[y]) swap(x,y);
    s=s+query(1,1,n,dfn[x],dfn[y]),cnt+=dep[y]-dep[x]+1;
    return 1ll*s.Or*pw[cnt-1]%mod;
}
void dfs1(int x,int f){
    fa[x]=f,dep[x]=dep[f]+1,siz[x]=1;
    for(int y:g[x]){
        if(y==f) continue ;
        dfs1(y,x),siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}
void dfs2(int x,int ftop){
    top[x]=ftop;
    tot++,dfn[x]=tot,id[tot]=x;
    if(son[x]) dfs2(son[x],ftop);
    for(int y:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y,y);
}
void init(){
    dfs1(1,0),dfs2(1,1);
    pw[0]=1;for(int i=1;i<=n;i++)pw[i]=pw[i-1]*2%mod;
    build(1,1,n);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<n;i++){
        int u,v;cin>>u>>v;
        g[u].push_back(v),g[v].push_back(u);
    }
    for(int i=1;i<=n;i++) cin>>w[i];
    init();
    while(m--){
        int op,x,y,d;
        cin>>op>>x>>y;
        if(op==1) cout<<query(x,y)<<'\n';
        else cin>>d,update(x,y,d);
    }
    return 0;
}/*
*/
```
:::
