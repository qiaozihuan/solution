不知道什么重心性质，赛时自制做法。

树剖维护每个点的权值 $a_i$。设 $s_u$ 为 $u$ 子树内 $a_i$ 之和，拍到 dfs 序上单 $\log$ 可求，我们要找到那个最深的的点 $u$ 满足 $s_u\ge \lceil\frac{s_1}2\rceil$。

假如我们知道有一个点是重心的子孙，那么我们可以倍增找到那个重心。

那这个点可能会是什么呢？

- 旧的重心，这个显然，如果其子树外加东西，会导致新重心上移，如果在其子树内另论。
- 链加时，两个端点 $u,v$，如果旧的重心不在 $u,v$ 子树内的话新重心肯定会向 $u,v$ 的祖先跑。
- 子树加时，子树 $u$ 的不带权重心。这个有点意思，因为如果旧重心不在 $u$ 子树内的话，$s_1$ 加上了 $w\times siz_u$，新重心 $s$ 增值肯定要 $\ge \lceil\frac{w\times siz_u}2\rceil$。

新的重心一定是上述某些点的祖先，将总计 $O(1)$ 个可能的点都跑一边，找那个最深的点就是重心，复杂度 $O(n\log^2_2n)$。

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define int long long
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
using namespace std;
const int N=1e5+5;
int T,n,q,a[N],f[N][17],rt;
int fa[N],sz[N],dp[N],sn[N],tp[N];
int dfn[N],nfd[N],to[N],srt[N],cnt;
vector<int> e[N],us,ans;
struct SEG{
    int h[N<<2],s[N<<2],t[N<<2];
    void mt(int p,int v){s[p]+=v*h[p],t[p]+=v;}
    void pd(int p){mt(ls,t[p]),mt(rs,t[p]),t[p]=0;}
    void bd(int p,int l,int r){
        h[p]=r-l+1,s[p]=t[p]=0;if(l==r)return;
        bd(ls,l,mid),bd(rs,mid+1,r);
    }void upd(int p,int l,int r,int L,int R,int v){
        if(L<=l&&r<=R)return mt(p,v);pd(p);
        if(L<=mid)upd(ls,l,mid,L,R,v);
        if(mid<R)upd(rs,mid+1,r,L,R,v);
        s[p]=s[ls]+s[rs];
    }int ask(int p,int l,int r,int L,int R){
        if(L<=l&&r<=R)return s[p];pd(p);int k=0;
        if(L<=mid)k+=ask(ls,l,mid,L,R);
        if(mid<R)k+=ask(rs,mid+1,r,L,R);
        return k;
    }
}gty;
int ask(int u){return gty.ask(1,1,n,dfn[u],nfd[u]);}
struct GES{
    int s[N<<2];
    void bd(int p,int l,int r){
        s[p]=0;if(l==r)return;
        bd(ls,l,mid),bd(rs,mid+1,r);
    }void upd(int p,int l,int r,int x,int y){
        if(l==r){s[p]=y;return;}
        if(x<=mid)upd(ls,l,mid,x,y);
        else upd(rs,mid+1,r,x,y);
        s[p]=max(s[ls],s[rs]);
    }int ask(int p,int l,int r,int L,int R,int v){
        if(s[p]<v)return -1;if(l==r)return l;
        if(R<=mid)return ask(ls,l,mid,L,R,v);
        if(mid<L)return ask(rs,mid+1,r,L,R,v);
        int k=ask(rs,mid+1,r,L,R,v);
        return k!=-1?k:ask(ls,l,mid,L,R,v);
    }
}zyq;
void dfs(int u){
    f[u][0]=fa[u],sz[u]=1;
    for(int i=1;i<17;++i)
        f[u][i]=f[f[u][i-1]][i-1];
    for(int v:e[u])if(v!=fa[u]){
        dp[v]=dp[fa[v]=u]+1;
        dfs(v),sz[u]+=sz[v];
        if(sz[v]>sz[sn[u]])sn[u]=v;
    }
}void dfs(int u,int t){
    tp[u]=t,to[dfn[u]=++cnt]=u;
    zyq.upd(1,1,n,dfn[u],sz[u]);
    if(sn[u])dfs(sn[u],t);
    for(int v:e[u])if(v!=fa[u]&&v!=sn[u])
        dfs(v,v);
    nfd[u]=cnt;
    srt[u]=to[zyq.ask(1,1,n,dfn[u],nfd[u],(sz[u]+1)/2)];
}int sol(int u){
    int w=(gty.s[1]+1)/2;
    if(ask(u)>=w)return u;
    for(int i=16;i>=0;--i)
        if(f[u][i]&&ask(f[u][i])<w)
            u=f[u][i];
    return fa[u];
}void solve(){
    cin>>n>>q,gty.bd(1,1,n),zyq.bd(1,1,n);
    for(int i=1;i<=n;++i)cin>>a[i];
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,e[u].pb(v),e[v].pb(u);
    dp[1]=1,dfs(1),dfs(1,1),rt=1;
    for(int i=1;i<=n;++i)
        gty.upd(1,1,n,dfn[i],dfn[i],a[i]);
    for(int i=1,w=(gty.s[1]+1)/2;i<=n;++i)
        if(ask(i)>=w&&dfn[i]>dfn[rt])rt=i;
    for(int o,u,v,w;q;--q){
        cin>>o>>u>>v,us.pb(rt);
        if(o==1){
            cin>>w,us.pb(u),us.pb(v);
            for(;tp[u]!=tp[v];){
                if(dp[tp[u]]<dp[tp[v]])swap(u,v);
                gty.upd(1,1,n,dfn[tp[u]],dfn[u],w);
                u=fa[tp[u]];
            }if(dp[u]>dp[v])swap(u,v);
            gty.upd(1,1,n,dfn[u],dfn[v],w);
        }else{
            us.pb(srt[u]);
            gty.upd(1,1,n,dfn[u],nfd[u],v);
        }rt=1;
        for(int x:us){
            int t=sol(x);
            if(dfn[t]>dfn[rt])rt=t;
        }ans.pb(rt);
        if(ask(rt)*2==gty.s[1])
            ans.pb(fa[rt]);
        sort(ans.begin(),ans.end());
        for(int v:ans)cout<<v<<' ';cout<<endl;
        us.clear(),ans.clear();
    }for(int i=1;i<=n;++i){
        fa[i]=sz[i]=dp[i]=sn[i]=tp[i]=0;
        a[i]=dfn[i]=nfd[i]=to[i]=srt[i]=0;
        for(int j=0;j<17;++j)f[i][j]=0;
        e[i].clear();
    }rt=cnt=0;
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
