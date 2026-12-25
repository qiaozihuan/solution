## 题目大意

有一颗边带权的树，每条边还可以花费 $c_i$ 的代价将边权提升至 $s_i$。多次询问在一条路径上，如果总共花费不能超过 $e$，最小边权的最大值。

## 题目分析

显然满足可二分性，二分答案，答案的上界是路径上 $s_i$ 的最小值，倍增或是树剖维护都可以。

对于二分的 $mid$，对于 $v_i<mid$ 的值则必须花费其代价升级，总花费就是这些代价的和，离散化 $v_i$ 用主席树即可，复杂度 $O(q\log n\log V)$。

当然，把 $s_i$ 也离散化，在主席树上二分，即可做到 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L(x) xd[x].l
#define R(x) xd[x].r
#define mid (l+r>>1)
#define lc(x) L(x),l,mid
#define rc(x) R(x),mid+1,r
#define OK Ll<=l&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define Pi pair<int,int>
int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N =2e5+5,inf=(1LL<<31)-1;
int root[N],n=read(),m,h[N],to[N<<1],nxt[N<<1],dep[N],v[N<<1],tot,c[N<<1],s[N<<1],cnt,lsh[N],ln,b[N],f[N][18],g[N][18];
void add_(int a,int b,int cs,int d,int e){
    to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,v[cnt]=cs,c[cnt]=d,s[cnt]=e;
}
struct seg{
    int l,r;
    ll s;
}xd[N*40];
int modify(int &x,int X,int l,int r,int p,int k){
    xd[++x]=xd[X],xd[x].s+=k;
    if(l==r)return x;
    int nw=x;
    return (p<=mid?L(nw)=modify(x,lc(X),p,k):R(nw)=modify(x,rc(X),p,k)),nw;
}
inline int query(int x,int y,int z,int l,int r,int Rr,ll lef){
    if(!Rr)return 1;
    if(l==r){
        ll k=xd[x].s+xd[y].s-2LL*xd[z].s;
        if(k<=lef)return l+1;
        return 1;
    }
    if(Rr<=mid)return query(L(x),L(y),lc(z),Rr,lef);
    ll lk=xd[L(x)].s+xd[L(y)].s-2LL*xd[L(z)].s;
    if(lk<=lef)return max(mid+1,query(R(x),R(y),rc(z),Rr,lef-lk));
    return query(L(x),L(y),lc(z),Rr,lef);
}
void dfs(int x,int fa){
    dep[x]=dep[fa]+1;
    rep(i,1,17)f[x][i]=f[f[x][i-1]][i-1],g[x][i]=min(g[x][i-1],g[f[x][i-1]][i-1]);
    e(x)if(y^fa)f[y][0]=x,g[y][0]=s[i],root[y]=modify(tot,root[x],1,ln,v[i],c[i]),dfs(y,x);
}
Pi lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    int del=dep[x]-dep[y],p=0,ans=inf;
    while(del){
        if(del&1)ans=min(ans,g[x][p]),x=f[x][p];
        del>>=1,p++;
    }
    per(i,17,0)if(f[x][i]^f[y][i])ans=min({ans,g[x][i],g[y][i]}),x=f[x][i],y=f[y][i];
    if(x==y)return {x,ans};
    return {f[x][0],min({ans,g[x][0],g[y][0]})};
}
int main(){
    for(int i=1,x,y,v,c,s;i^n;++i)x=read(),y=read(),v=lsh[(i<<1)-1]=read(),c=read(),s=lsh[i<<1]=read(),add_(x,y,v,c,s),add_(y,x,v,c,s);
    sort(lsh+1,lsh+n*2-1);
    rep(i,1,n*2-2)if(lsh[i]^lsh[i+1])b[++ln]=lsh[i];
    rep(i,1,cnt)v[i]=lower_bound(b+1,b+ln+1,v[i])-b,s[i]=lower_bound(b+1,b+ln+1,s[i])-b;
    repn(i)rep(j,0,17)g[i][j]=inf;
    dfs(1,0);
    m=read();
    repm(i){
        int x=read(),y=read(),la,r;
        Pi nw=lca(x,y);
        r=nw.second,la=nw.first;
        ll lim;
        scanf("%lld",&lim);
        pf(b[query(root[x],root[y],root[la],1,ln,r-1,lim)]),putchar('\n');
    }
    return 0;
}
```
