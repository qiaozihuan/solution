感觉一上来就想着建 Kruskal 重构树，再上线段树不是什么很自然的想法。讲一下我是怎么从零开始想到整道题的做法的。

首先发现最终得到的子图为一棵树，且一定是最小生成树，否则可以替换一条边，找到一个环，环上最大边加入时一定有一条边更小，矛盾。

正着做是不好做的，感觉无论如何都得对每个点维护现在的状态，怎么也是平方的。我们不妨试着反过来考虑：比如先考虑最终状态前的最后一条边，一定是最小生成树上最大的那条边。设两端为 $(x,y)$，那么 $x$ 那一侧的点一定是在 $x$ 内部全部走完了，经过 $(x,y)$ 这条边，再从 $y$ 开始遍历整个 $y$ 一侧。

观察到这个过程中走到 $y$ 之后的顺序就和起点无关了，因为都是从 $y$ 开始的。这时候我们需要维护的信息量就可以压缩了：我们合并 $x,y$ 实际上就是在 $x$ 所在连通块所有点的序列末尾加入 $(x,y)$ 这条边，再加入 $y$ 开始遍历 $y$ 所在连通块的序列。这就不需要维护整个序列了，维护哈希即可。这个操作可以表示为 $x\to x\times 10^a+b$ 的形式。

因此我们对每个连通块都维护这个 $(a,b)$ 的懒标记，从小到大加入所有边。每次合并的时候，考虑启发式合并，重构较小的连通块。由于模数为质数，因此标记可逆，我们可以把较小连通块的哈希值统一成较大连通块的标记值。因此复杂度为启发式合并的 $\mathcal O(n\log n)$，可以通过。

可以看到我们的思路虽然是倒过来的，但是最后做法还是正着做的。感觉比凭空冒出来一个 Kruskal 重构树靠谱一点，供大家参考。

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
const ll N=1e6+9,Mod=1e9+7;
ll n,m,U[N],V[N];
ll fa[N],sz[N],f[N],tag1[N],tag2[N];
ll pw10[N],ipw10[N];
vector<ll>vec[N];
ll pw(ll x,ll p){
    ll res=1;
    while(p){
        if(p&1)res=res*x%Mod;
        x=x*x%Mod,p>>=1;
    }
    return res;
}
ll find(ll x){
    return fa[x]==x?x:fa[x]=find(fa[x]);
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read(),m=read();
    rep(i,1,m)U[i]=read(),V[i]=read();
    iota(fa+1,fa+n+1,1ll),fill(sz+1,sz+n+1,1ll);
    rep(i,1,n)vec[i].push_back(i);
    pw10[0]=1;
    rep(i,1,n)pw10[i]=pw10[i-1]*10%Mod;
    ipw10[0]=1,ipw10[1]=pw(10,Mod-2);
    rep(i,2,n)ipw10[i]=ipw10[i-1]*ipw10[1]%Mod;
    rep(i,1,m){
        ll u=U[i],v=V[i],fu=find(U[i]),fv=find(V[i]);
        if(fu==fv)continue;
        if(sz[fu]>sz[fv])swap(fu,fv),swap(u,v);
        ll u1=tag1[fu]+sz[fv];
        ll u2=(tag2[fu]*pw10[sz[fv]]+i*pw10[sz[fv]-1]+(f[v]*pw10[tag1[fv]]+tag2[fv]))%Mod;
        ll v1=sz[fu]+tag1[fv];
        ll v2=(tag2[fv]*pw10[sz[fu]]+i*pw10[sz[fu]-1]+(f[u]*pw10[tag1[fu]]+tag2[fu]))%Mod;
        tag1[fu]=u1,tag2[fu]=u2,tag1[fv]=v1,tag2[fv]=v2;
        for(ll x:vec[fu]){
            ll rf=(f[x]*pw10[tag1[fu]]+tag2[fu])%Mod;
            rf=(rf-tag2[fv]+Mod)*ipw10[tag1[fv]]%Mod;
            f[x]=rf,vec[fv].push_back(x);
        }
        sz[fv]+=sz[fu],fa[fu]=fv;
    }
    rep(i,1,n)write((f[i]*pw10[tag1[find(i)]]+tag2[find(i)])%Mod),putchar('\n');
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
