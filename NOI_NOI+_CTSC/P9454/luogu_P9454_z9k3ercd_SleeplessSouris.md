比较锻炼基本功的好题（？）

首先分析一下图的性质，因为任意两点之间至多一条路径经过 $1$，所以把 $1$ 和所有点的连边删除之后，会形成一个森林。那么在这张图上 dfs 的过程就很清晰了：每次进入一个子树，走完这个子树之后再进别的子树。

算 dfs 序的期望实际上就是算期望几个数在自己前面，因此可以把贡献拆开。我们分成同一子树和不同子树两个部分计算。

对于同一子树的部分，是经典的，考虑 $rt\to x$ 的链 $p_1=rt,p_2,p_3,\dots p_k=x$，每次从 $p_i$ 走向 $p_{i+1}$ 的时候，其他儿子分别都有 $\frac{1}{2}$ 的概率先进入，所以每个子树贡献 $\frac{sz}{2}$。也就是所有 $x$ 子树外，不在 $x$ 到根路径上的点系数为 $\frac{1}{2}$，$x$ 到根路径上的点系数为 $1$，子树内的点系数为 $0$。

我们相当于限制了一部分点可以作为根，对每个点求所有根的答案之和。这可以用换根 dp 轻松解决。具体来说，把上面的贡献表示成 $\frac{S-sz_x+dep_x}{2}$ 的形式，就很容易处理了。

对于不同子树的部分，我们就是要考虑其他子树有多少排在要求的子树之前。对于两棵分别有 $s,t$ 个起点（与 $1$ 相连的点）的子树，含有 $s$ 个的排在含有 $t$ 个的之前的概率为 $\frac{s}{s+t}$，贡献为 $\frac{s\cdot sz}{s+t}$。

这个分式不好拆开算贡献，大概率只能硬算。仔细一想确实能算，因为不同的 $s$ 只有 $\mathcal O(\sqrt n)$ 个，所以把 $s$ 相同的放一起贡献就行了，最后再扣掉自己到自己的贡献。时间复杂度 $\mathcal O(n)$。

我偷懒了写了 $\mathcal O(n\log n)$，细节有点多，样例比较弱，不是很舒适。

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
const ll N=1e6+9,Mod=998244353,inv2=(Mod+1)>>1;
ll n,m,U[N],V[N],rt[N],tot,ans[N],bel,vis[N],s[N];
ll coef[N],coef2[N],tmp[N],tc;
ll dep[N],sz[N],szt[N],sqz[N],cnt,sumd,sumz;
ll fac[N],ifac[N],inv[N];
ll qr[N],bsz[N],ssz[N],ft[N];
vector<ll>to[N],pt;
ll pw(ll x,ll p){
    ll res=1;
    while(p){
        if(p&1)res=res*x%Mod;
        x=x*x%Mod,p>>=1;
    }
    return res;
}
void dfs1(ll x,ll fa){
    dep[x]=dep[fa]+1,sz[x]=1,szt[x]=rt[x];
    if(rt[x])sumd+=dep[x];
    pt.push_back(x);
    for(ll y:to[x]){
        if(y==fa)continue;
        dfs1(y,x);
        sz[x]+=sz[y],szt[x]+=szt[y],sqz[x]+=sqz[y];
    }
    if(rt[x])sqz[x]=sz[x],sumz+=sz[x];
}
void dfs2(ll x,ll fa,ll bel){
    vis[x]=bel,bsz[bel]++;
    for(ll y:to[x]){
        if(y==fa)continue;
        ft[y]=x;
        ans[y]=ans[x];
        ans[y]=(ans[y]-szt[y]*2+cnt)%Mod;
        dfs2(y,x,bel);
    }
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read(),m=read();
    rep(i,1,m)U[i]=read(),V[i]=read();
    rep(i,1,m){
        if(U[i]>V[i])swap(U[i],V[i]);
        if(U[i]==1)rt[V[i]]=1,tot++;
        else to[U[i]].push_back(V[i]),to[V[i]].push_back(U[i]);
    }
    rep(i,2,n){
        if(vis[i])continue;
        pt.clear(),sumd=0,sumz=0;
        dfs1(i,0),cnt=szt[i];
        ans[i]=(sz[i]*cnt+sumd+Mod)%Mod;
        dfs2(i,0,++bel);
        for(ll y:pt){
            for(ll z:to[y]){
                if(ft[z]==y){
                    ll c=szt[z];
                    ans[y]=(ans[y]-c*(sz[i]-sz[z])%Mod+Mod)%Mod;
                }
                else {
                    ll c=szt[i]-szt[y];
                    ans[y]=(ans[y]-c*sz[y]%Mod+Mod)%Mod;
                }
            }
            if(rt[y])ans[y]=(ans[y]-sz[i]+Mod)%Mod;
            ans[y]=(ans[y]+cnt)*inv2%Mod;
        }
    }
    rep(i,2,n){
        if(rt[i])s[vis[i]]++;
    }
    rep(i,1,bel)tmp[++tc]=s[i];
    sort(tmp+1,tmp+tc+1);
    tc=unique(tmp+1,tmp+tc+1)-tmp-1;
    fac[0]=1;
    rep(i,1,n)fac[i]=fac[i-1]*i%Mod;
    ifac[n]=pw(fac[n],Mod-2);
    per(i,n-1,0)ifac[i]=ifac[i+1]*(i+1)%Mod;
    rep(i,1,n)inv[i]=ifac[i]*fac[i-1]%Mod;
    rep(i,1,bel)qr[i]=lower_bound(tmp+1,tmp+tc+1,s[i])-tmp;
    rep(i,1,bel)ssz[qr[i]]+=bsz[i];
    rep(i,1,tc){
        rep(j,1,tc)coef[i]=(coef[i]+tmp[j]*inv[tmp[i]+tmp[j]]%Mod*ssz[j])%Mod;
    }
    rep(i,1,bel)coef2[i]=(coef[qr[i]]-s[i]*inv[s[i]+s[i]]%Mod*bsz[i]%Mod+Mod)%Mod;
    write(1),putchar(' ');
    rep(i,2,n)write((1+coef2[vis[i]]+ans[i]*inv[s[vis[i]]])%Mod),putchar(' ');
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
