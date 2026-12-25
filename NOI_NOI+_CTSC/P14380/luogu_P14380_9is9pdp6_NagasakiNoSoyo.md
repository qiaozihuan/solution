> **_だから どんなに夢が遠くたって_**
>
> 你曾经说过 无论梦想还有多远
> 
> **_あきらめないとキミは言った_**
> 
> 也一定不要就这样放弃
> 
> **_輝く朝日に誓ってる「前へススメ！」_**
> 
> 所以向着灿烂的朝阳宣誓 朝未来前进


定义一个区间 $[l,r]$ 为最小区间，当且仅当 $f(l,r)\neq f(l+1,r)$ 且 $f(l,r)\neq f(l,r-1)$，也就是左右端点都不能被删除。

我们可以只让最小区间贡献进答案，这样解决了 $f(l,r)$ 不同的要求。现在要求所有的最小区间。

考虑寻找最小区间的一个判定方法。设 $a_l$ 为最小的 $r$ 满足 $l\in f(l+1,r)$。$b_r$ 为最大的 $l$ 满足 $r\in f(l,r-1)$。那么 $[l,r]$ 是最小区间当且仅当 $l>b_r$ 且 $r<a_l$。这是一个二维偏序，非常优美。

考虑怎么求出 $a,b$。对于 $a$，从右往左依次对于每个 $l$ 求出 $a_l$ 的值。考察 $l+1$ 这个点在 $l$ 的哪个子树，那么 $a_l$ 的值为这个子树范围的补集中 $>l$ 的点中最小的那个。这可以在 dfn 上开一个单点修区间查 $\min$ 的线段树来简单解决。$b$ 同理。

现在我们要解决这样的问题：给定 $[L,R]$，求有多少对 $[l,r]$ 满足  $l>b_r$ 且 $r<a_l$。可以对 $l$ 从大到小扫描线，这样要做的就是单点修改，区间贡献历史和，查询区间历史和。直接线段树维护即可。

以上所有都可在 $O((n+q)\log n)$ 时间内计算。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
typedef pair<int,int> pii;
#define fi first
#define se second
#define mp make_pair
#define pb push_back
const int N=5e5+10,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,q,ans[N];
vector<int> G[N];
vector<pii> qr[N];
int dfn[N],num,siz[N];
void dfs(int u,int fa){
    dfn[u]=++num;
    siz[u]=1;
    for(int v:G[u]){
        if(v!=fa){
            dfs(v,u);
            siz[u]+=siz[v];
        }
    }
}
struct Seg1{
    int t[N*4],dft;
    void pushup(int p){t[p]=max(t[p*2],t[p*2+1]);}
    void upd(int pos,int v,int p=1,int l=1,int r=n){
        if(l==r){
            t[p]=v;
            return;
        }
        int m=(l+r)>>1;
        if(pos<=m)upd(pos,v,p*2,l,m);
        else upd(pos,v,p*2+1,m+1,r);
        pushup(p);
    }
    int qry(int L,int R,int p=1,int l=1,int r=n){
        if(L>R)return dft;
        if(L<=l&&r<=R)return t[p];
        int m=(l+r)>>1,ans=dft;
        if(L<=m)ans=max(ans,qry(L,R,p*2,l,m));
        if(R>m)ans=max(ans,qry(L,R,p*2+1,m+1,r));
        return ans;
    }
    void clear(int v){
        dft=v;
        for(int i=0;i<N*4;i++)t[i]=v;
    }
}T1;
int a[N],b[N];
void calcab(){
    b[1]=0;
    T1.upd(dfn[1],1);
    for(int i=2;i<=n;i++){
        int son=0;
        for(int v:G[i]){
            if(dfn[v]>dfn[i]&&dfn[v]<=dfn[i-1]&&dfn[i-1]<dfn[v]+siz[v])
                son=v;
        }
        if(son)b[i]=max(T1.qry(1,dfn[son]-1),T1.qry(dfn[son]+siz[son],n));
        else b[i]=T1.qry(dfn[i],dfn[i]+siz[i]-1);
        T1.upd(dfn[i],i);
    }
    T1.clear(-(n+1));
    a[n]=n+1;
    T1.upd(dfn[n],-n);
    for(int i=n-1;i>=1;i--){
        int son=0;
        for(int v:G[i]){
            if(dfn[v]>dfn[i]&&dfn[v]<=dfn[i+1]&&dfn[i+1]<dfn[v]+siz[v])
                son=v;
        }
        if(son)a[i]=max(T1.qry(1,dfn[son]-1),T1.qry(dfn[son]+siz[son],n));
        else a[i]=T1.qry(dfn[i],dfn[i]+siz[i]-1);
        a[i]=-a[i];
        T1.upd(dfn[i],-i);
    }
}
struct Seg2{
    int ts[N],tv[N];
    struct node{
        int s,v;
        int tc;
    }t[N*4];
    void pushup(int p){
        t[p].s=t[p*2].s+t[p*2+1].s;
        t[p].v=t[p*2].v+t[p*2+1].v;
    }
    void pushdown(int p){
        t[p*2].tc+=t[p].tc;
        t[p*2].s+=t[p].tc*t[p*2].v;
        t[p*2+1].tc+=t[p].tc;
        t[p*2+1].s+=t[p].tc*t[p*2+1].v;
        t[p].tc=0;
    }
    void update(int pos,int v,int p=1,int l=1,int r=n){
        // tv[pos]=v;return;
        if(l==r){
            t[p].v=v;
            return;
        }
        int m=(l+r)>>1;
        pushdown(p);
        if(pos<=m)update(pos,v,p*2,l,m);
        else update(pos,v,p*2+1,m+1,r);
        pushup(p);
    }
    void history(int L,int R,int p=1,int l=1,int r=n){
        if(L<=l&&r<=R){
            t[p].s+=t[p].v;
            t[p].tc++;
            return;
        }
        int m=(l+r)>>1;
        pushdown(p);
        if(L<=m)history(L,R,p*2,l,m);
        if(R>m)history(L,R,p*2+1,m+1,r);
        pushup(p);
    }
    int query(int L,int R,int p=1,int l=1,int r=n){
        if(L<=l&&r<=R)return t[p].s;
        int m=(l+r)>>1,ans=0;
        pushdown(p);
        if(L<=m)ans+=query(L,R,p*2,l,m);
        if(R>m)ans+=query(L,R,p*2+1,m+1,r);
        return ans;
    }
}T2;
pii p[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        G[u].pb(v);
        G[v].pb(u);
    }
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        qr[l].pb(mp(r,i));
    }
    dfs(1,0);
    calcab();
    for(int i=1;i<=n;i++)p[i]=pii(b[i],i);
    int pp=1;
    sort(p+1,p+1+n,greater<pii>());
    for(int i=1;i<=n;i++)T2.update(p[i].se,1);
    for(int l=n;l>=1;l--){
        while(pp<=n&&p[pp].fi>=l){
            T2.update(p[pp].se,0);
            pp++;
        }
        T2.history(l,a[l]-1);
        for(pii q:qr[l]){
            ans[q.se]=T2.query(l,q.fi);
        }
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
    return 0;
}
```
