所有城市走一边，权在边上，所以所有边一定会走一遍，那么问题就变成了加边删边维护最小生成树。

在 [P4172](https://www.luogu.com.cn/problem/P4172) 中，我们将删边变成了加边，然后维护最小生成树，所以 LCT 可以支持加边维护最小生成树，而这题还有删边，所以我们要把删边变成撤销，使用线段树分治。

写一下具体维护方法，为了维护边权，我们对每一条边新建一个点代表边权，所以每一次 ```link``` 和 ```cut``` 都需要两次操作。

每次加边找到其链上的最大边权再判断是否需要删掉即可，复杂度 $O(n\log^2 n)$。

```cpp
const ll N=2e6+5,M=1e5+5;
ll n,m,fa[N],lz[N],s[N][2],st[N],cnt,u,v,w,l,r;tuple<ll,ll,ll,ll> a[N],sum[N];stack<tuple<ll,ll,ll,ll,ll,ll,ll>> sta;i64 ans;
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
    ll y=x,z=0;st[++z]=x;while(nr(y)) st[++z]=y=fa[y];while(z) pd(st[z--]);
    while(nr(x)) y=fa[x],z=fa[y],nr(y)?rtt((s[y][1]==x)^(s[z][1]==y)?x:y):void(),rtt(x);
}
inline void ac(ll x){for(ll y=0;x;x=fa[y=x]) sp(x),rs=y,ps(x);}
inline void mr(ll x){ac(x),sp(x),rev(x);}
inline void sp(ll x,ll y){mr(x),ac(y),sp(y);}
inline ll fr(ll x){ac(x),sp(x);while(ls) x=ls,pd(x);sp(x);return x;}
inline void lk(ll x,ll y){mr(x);if(fr(y)!=x) fa[x]=y;}
inline void ct(ll x,ll y){mr(x);if(fr(y)==x&&fa[y]==x&&!s[y][0]) fa[y]=s[x][1]=0,ps(x);}
inline void link(ll u,ll v,ll w)
{
    a[cnt]={w,++cnt,u,v};
    if(fr(u)!=fr(v)) lk(u,cnt),lk(cnt,v),ans+=w;
    else
    {
        sp(u,v);ll z,pos,x,y;tie(z,pos,x,y)=sum[v];
        if(w<z) ct(x,pos),ct(pos,y),lk(u,cnt),lk(cnt,v),ans+=w-z,sta.push({x,pos,y,u,cnt,v,w-z});
    }
}
vector<tuple<ll,ll,ll>> tree[N<<2];
#define rt tree[root]
inline void upd(ll root,ll l,ll r,ll x,ll y,tuple<ll,ll,ll> k)
{
    if(l>y||r<x||x>y) return;if(x<=l&&y>=r) return rt.pb(k);
    ll mid=l+r>>1;upd(root<<1,l,mid,x,y,k),upd(root<<1|1,mid+1,r,x,y,k);
}
inline void solve(ll root,ll l,ll r)
{
    ll siz=sta.size();for(auto [u,v,w]:rt) link(u,v,w);ll mid=l+r>>1;if(l==r) wr(ans+1),pr;else solve(root<<1,l,mid),solve(root<<1|1,mid+1,r);
    ll x,pos,y,u,cnt,v,dans;while(sta.size()>siz) tie(x,pos,y,u,cnt,v,dans)=sta.top(),sta.pop(),ct(u,cnt),ct(cnt,v),lk(x,pos),lk(pos,y),ans-=dans;
}
signed main(){
    read(n),cnt=n;fo(1,i,n-1) read(u,v,w),link(u,v,w);
    read(m);fo(1,i,m) read(u,v,w,l,r),upd(1,1,32766,l,r,{u,v,w});solve(1,1,32766);
    return 0;
}
``````
