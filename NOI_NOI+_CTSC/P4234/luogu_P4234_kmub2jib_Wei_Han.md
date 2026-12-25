二维信息的最小生成树，考虑对一维扫描线，一维暴力维护。

我们不妨倒着枚举最小的边权，然后只需要让最大的边最小即可，即需要动态维护最小生成树，LCT 即可。

写一下具体维护方法，为了维护边权，我们对每一条边新建一个点代表边权，所以每一次 ```link``` 和 ```cut``` 都需要两次操作。

如果两点已经联通，找到其链上的最大边权再判断是否需要删掉即可，复杂度 $O(n\log n)$。

```cpp
const ll N=1e6+5,M=1e5+5;
ll n,m,u,v,w,cnt,s[N][2],lz[N],fa[N],st[N],ans=inf;vector<pii> E[N];multiset<ll> mst;tuple<ll,ll,ll,ll> sum[N],a[N];
#define ls s[x][0]
#define rs s[x][1]
inline void ps(ll x){sum[x]=max({sum[ls],sum[rs],a[x]});}
inline bool nr(ll x){return s[fa[x]][0]==x||s[fa[x]][1]==x;}
inline void rev(ll x){if(x) swap(ls,rs),lz[x]^=1;}
inline void pd(ll x){if(lz[x]) rev(ls),rev(rs),lz[x]=0;}
inline void rtt(ll x)
{
    ll y=fa[x],z=fa[y],k=s[y][1]==x,w=s[x][!k];
    if(nr(y)) s[z][s[z][1]==y]=x;s[y][k]=w,s[x][!k]=y;
    if(w) fa[w]=y;fa[x]=z,fa[y]=x;ps(y),ps(x);
}
inline void sp(ll x)
{
    ll y=x,z=0;st[++z]=y;while(nr(y)) st[++z]=y=fa[y];while(z) pd(st[z--]);
    while(nr(x)) y=fa[x],z=fa[y],nr(y)?rtt((s[y][1]==x)^(s[z][1]==y)?x:y):void(),rtt(x);
}
inline void ac(ll x){for(ll y=0;x;x=fa[y=x]) sp(x),rs=y,ps(x);}
inline void mr(ll x){ac(x),sp(x),rev(x);}
inline void sp(ll x,ll y){mr(x),ac(y),sp(x);}
inline ll fr(ll x){ac(x),sp(x);while(ls) x=ls,pd(x);sp(x);return x;}
inline void lk(ll x,ll y){mr(x);if(fr(y)!=x) fa[x]=y;}
inline void ct(ll x,ll y){mr(x);if(fr(y)==x&&fa[y]==x&&!s[y][0]) fa[y]=s[x][1]=0,ps(x);}
signed main(){
    read(n,m),cnt=n;fo(1,i,m) read(u,v,w),E[w].pb(mk(u,v));
    Fo(1e4,w,1) for(auto [u,v]:E[w])
    {
        if(u==v) continue;++cnt,a[cnt]={w,cnt,u,v};
        if(fr(u)!=fr(v)) lk(u,cnt),lk(cnt,v),mst.insert(w);
        else
        {
            sp(u,v);ll val,pos,x,y;tie(val,pos,x,y)=sum[u];if(val>w)
            ct(x,pos),ct(pos,y),lk(u,cnt),lk(cnt,v),mst.erase(mst.lbd(val)),mst.insert(w);
        }if(mst.size()==n-1) ckmn(ans,(*--mst.end())-(*mst.begin()));
    }wr(ans),pr;
    return 0;
}
``````
