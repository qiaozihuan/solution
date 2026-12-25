第 300 紫。

不难发现对于一个合法区间 $[l,r]$，包含它的任意一个区间都是合法的，所以我们考虑找极小合法区间。

这提示我们固定左端点尺取，所以需要支持的加边删边判断连通性，可以直接 LCT 维护。

然后，对于一个合法区间 $[l,r]$，为了统计不重复，我们只向右扩展，那么对 $i \in [l,r]$，$a_i \gets a_i + n - r + 1$，$a_i$ 为答案数组，对于 $i \in (r,n]$，其加的是一个等差数列，二阶差分一下即可，复杂度 $O(n\log n)$。

```cpp
const ll N=1e6+5,M=1e5+5;
ll n,m,a[N],op,x,y,sum[N],s[N][2],lz[N],fa[N],st[N];pii E[N];
#define ls s[x][0]
#define rs s[x][1]
inline void ps(ll x){sum[x]=sum[ls]^sum[rs]^a[x];}
inline bool nr(ll x){return s[fa[x]][0]==x||s[fa[x]][1]==x;}
inline void rev(ll x){if(x) swap(ls,rs),lz[x]^=1;}
inline void pd(ll x){if(lz[x]) rev(ls),rev(rs),lz[x]=0;}
inline void rtt(ll x)
{
    ll y=fa[x],z=fa[y],k=s[y][1]==x,w=s[x][!k];
    if(nr(y)) s[z][s[z][1]==y]=x;s[y][k]=w,s[x][!k]=y;
    if(w) fa[w]=y;fa[y]=x,fa[x]=z;ps(y),ps(x);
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
signed main(){
    read(n);fo(1,i,n) read(E[i].fi,E[i].se);
    ll r=0;fo(1,l,n)
    {
        if(l!=1) ct(E[l-1].fi,E[l-1].se);ll u,v;while(r<n)
        {
            tie(u,v)=E[r+1];
            if(fr(u)!=fr(v)) lk(u,v),++r;
            else{a[l]+=n-r,a[l+1]-=n-r,a[r+2]--;break;}
        }
    }fo(1,i,n) a[i]+=a[i-1];fo(1,i,n) a[i]+=a[i-1],wr(a[i]),pp;pr;
    return 0;
}
``````
