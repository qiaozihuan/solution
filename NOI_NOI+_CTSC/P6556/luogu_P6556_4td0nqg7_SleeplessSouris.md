看到这个题回想起四年前我还是个小朋友的时候在 luogu 举办的 SHjOI，当时对于那些大神永远都只能是仰望。如今 UM，lgd，glx 等等各位前辈也都结束了自己的最后一场 NOI。Past Glory 很快也就荣光不再了，可是即将正为正式选手的自己看起来完全没有准备好成为 Present Glory 啊...

首先考虑 70 分的链怎么做：对右端点进行扫描线，用一棵线段树维护每个左端点对应的「点数 - 边数」，那么每次就是进行若干个区间加，查询最小值个数。时间复杂度 $\mathcal O(n\log n)$。

把这个做法推广到树上。考虑 dfs 一个端点，维护另一个端点对应的「点数 - 边数」，每次一条红边带来的贡献是一个子树 $-1$（注意可能是在不同根意义下的）。那么我们在将根从 $u$ 换到 $v$ 的时候，枚举 $u$ 往 $v$ 子树方向的红边和 $v$ 往 $v$ 子树外方向的红边并进行更新。直接枚举复杂度容易退化成 $\mathcal O(\sum deg_i^2)$，但是由于均摊次数是 $\mathcal O(n)$ 的，所以可以先把所有的红边按照 dfs 序排序，用个指针扫过去就行了。时间复杂度 $\mathcal O(n\log n)$。

给 z 宝讲做法的时候他听完 dfs 一个端点之后就把做法报完了，并表示后面那个复杂度退化的避免是显然的。可能这就是 CNOI 的 Future Glory 吧。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=1e5+9,INF=1e9;
ll T,n,U[N],V[N],ans,dfn[N],tim,sz[N];
ll mn[N<<2],cnt[N<<2],tag[N<<2];
vector<ll>to[N],es[N],vson[N];
void Build(ll x,ll l,ll r){
    mn[x]=INF,cnt[x]=r-l+1,tag[x]=0;
    if(l==r)return ;
    ll mid=(l+r)>>1;
    Build(x<<1,l,mid),Build(x<<1|1,mid+1,r);
}
void Pushup(ll x){
    mn[x]=min(mn[x<<1],mn[x<<1|1]);
    cnt[x]=cnt[x<<1]*(mn[x<<1]==mn[x])+cnt[x<<1|1]*(mn[x<<1|1]==mn[x]);
}
void Pushtag(ll x,ll k){
    mn[x]+=k,tag[x]+=k;
}
void Pushdown(ll x){
    if(!tag[x])return ;
    Pushtag(x<<1,tag[x]);
    Pushtag(x<<1|1,tag[x]);
    tag[x]=0;
}
void Upd(ll x,ll l,ll r,ll ql,ll qr,ll k){
    if(l>qr||r<ql||ql>qr)return ;
    if(ql<=l&&r<=qr){
        Pushtag(x,k);
        return ;
    }
    Pushdown(x);
    ll mid=(l+r)>>1;
    Upd(x<<1,l,mid,ql,qr,k);
    Upd(x<<1|1,mid+1,r,ql,qr,k);
    Pushup(x);
}
void dfs1(ll x,ll f){
    dfn[x]=++tim,sz[x]=1;
    for(ll y:to[x]){
        if(y==f)continue;
        dfs1(y,x);
        vson[x].push_back(y);
        sz[x]+=sz[y];
    }
}
bool In(ll x,ll y){
    return dfn[x]<=dfn[y]&&dfn[y]<=dfn[x]+sz[x]-1;
}
void dfs2(ll x){
    for(ll y:vson[x])dfs2(y);
    Upd(1,1,n,dfn[x],dfn[x]+sz[x]-1,1);
    for(ll y:es[x]){
        if(In(x,y))Upd(1,1,n,dfn[y],dfn[y]+sz[y]-1,-1);
    }
}
void dfs3(ll x){
    ans+=cnt[1];
    ll p=0;
    while(p<(ll)es[x].size()&&!In(x,es[x][p]))p++;
    for(ll y:vson[x]){
        vector<pair<pii,ll> >v;
        while(p<(ll)es[x].size()&&In(y,es[x][p])){
            Upd(1,1,n,dfn[es[x][p]],dfn[es[x][p]]+sz[es[x][p]]-1,1);
            v.push_back({{dfn[es[x][p]],dfn[es[x][p]]+sz[es[x][p]]-1},-1});
            p++;
        }
        Upd(1,1,n,dfn[y],dfn[y]+sz[y]-1,-1);
        v.push_back({{dfn[y],dfn[y]+sz[y]-1},1});
        Upd(1,1,n,1,dfn[y]-1,1);
        Upd(1,1,n,dfn[y]+sz[y],n,1);
        v.push_back({{1,dfn[y]-1},-1});
        v.push_back({{dfn[y]+sz[y],n},-1});
        for(ll z:es[y]){
            if(!In(y,z)){
                if(In(z,x)&&z!=x){
                    ll l=0,r=vson[z].size()-1,q=-1;
                    while(l<=r){
                        ll mid=(l+r)>>1;
                        if(dfn[vson[z][mid]]<=dfn[x])q=vson[z][mid],l=mid+1;
                        else r=mid-1;
                    }
                    Upd(1,1,n,1,dfn[q]-1,-1);
                    Upd(1,1,n,dfn[q]+sz[q],n,-1);
                    v.push_back({{1,dfn[q]-1},1});
                    v.push_back({{dfn[q]+sz[q],n},1});
                }
                else if(z==x){
                    Upd(1,1,n,1,dfn[y]-1,-1);
                    Upd(1,1,n,dfn[y]+sz[y],n,-1);
                    v.push_back({{1,dfn[y]-1},1});
                    v.push_back({{dfn[y]+sz[y],n},1});
                }
                else {
                    Upd(1,1,n,dfn[z],dfn[z]+sz[z]-1,-1);
                    v.push_back({{dfn[z],dfn[z]+sz[z]-1},1});
                }
            }
        }
        dfs3(y);
        for(pair<pii,ll> p:v)Upd(1,1,n,p.first.first,p.first.second,p.second);
    }
}
void solve(){
    n=read();
    rep(i,0,n+1)to[i].clear(),es[i].clear(),vson[i].clear();
    rep(i,2,n)U[i]=read(),V[i]=read();
    tim=0,ans=0;
    rep(i,2,n){
        es[U[i]].push_back(V[i]);
        es[V[i]].push_back(U[i]);
    }
    rep(i,2,n){
        ll x=read(),y=read();
        to[x].push_back(y);
        to[y].push_back(x);
    }
    Build(1,1,n);
    dfs1(1,0);
    rep(i,1,n){
        sort(es[i].begin(),es[i].end(),[&](ll x,ll y){
            return dfn[x]<dfn[y];
        });
    }
    dfs2(1);
    dfs3(1);
    write((ans+n)/2),putchar('\n');
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    T=read();
    while(T--)solve();
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
