发现只有单点修改和同颜色链查询，不妨对每一个颜色考虑，同一颜色内图没有环，说明是 DAG，每个点度数只有 $2$，说明图是一条链。

然后我们将修改操作拆成断边和连边，只需要支持删边连边单点修改权值查询链 $\max$，而且 $C \le 10$，直接开 $C$ 个 LCT 就好了。

对于条件 $1$，单独记一下每个颜色的度数即可。

对于条件 $2$，直接在同一颜色内判断两点 ```findroot``` 是否相同即可。

复杂度大常数 $O(n\log n)$。

```cpp
const ll N=1e4+5,M=1e5+5;
ll n,m,op,x,y,a[N],c,k;map<pii,ll> cl;
struct LCT
{
    ll sum[N],lz[N],fa[N],s[N][2],st[N],a[N],deg[N];
    #define ls s[x][0]
    #define rs s[x][1]
    inline void ps(ll x){sum[x]=max({sum[ls],sum[rs],a[x]});}
    inline void rev(ll x){if(x) swap(ls,rs),lz[x]^=1;}
    inline void pd(ll x){if(lz[x]) rev(ls),rev(rs),lz[x]=0;}
    inline bool nr(ll x){return s[fa[x]][0]==x||s[fa[x]][1]==x;}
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
}t[10];
signed main(){
    read(n,m,c,k);fo(1,i,n){read(a[i]);fo(0,j,c-1) t[j].a[i]=a[i];}
    ll u,v,w;fo(1,i,m) read(u,v,w),t[w].lk(u,v),cl[mk(u,v)]=cl[mk(v,u)]=w,t[w].deg[u]++,t[w].deg[v]++;
    fo(1,i,k)
    {
        ll op,x,y,z;read(op);
        if(op==0){read(x,y);fo(0,i,c-1) t[i].sp(x),t[i].a[x]=y,t[i].ps(x);}
        if(op==1)
        {
            read(x,y,z);if(!cl.count(mk(x,y))){printf("No such edge.\n");continue;}
            ll col=cl[mk(x,y)];if(col==z){printf("Success.\n");continue;}  
            if(t[z].deg[x]>=2||t[z].deg[y]>=2){printf("Error 1.\n");continue;}
            if(t[z].fr(y)==t[z].fr(x)){printf("Error 2.\n");continue;}
            printf("Success.\n");cl[mk(x,y)]=cl[mk(y,x)]=z;
            t[col].deg[x]--,t[col].deg[y]--;t[col].ct(x,y);
            t[z].deg[x]++,t[z].deg[y]++,t[z].lk(x,y);
        }
        if(op==2) read(z,x,y),t[z].fr(x)!=t[z].fr(y)?wr(-1),pr:(t[z].sp(x,y),wr(t[z].sum[x]),pr);
    }
    return 0;
}
``````
