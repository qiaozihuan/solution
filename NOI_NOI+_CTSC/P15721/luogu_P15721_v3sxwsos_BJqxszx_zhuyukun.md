这个 $\lvert A-B\rvert=1$ 看上去很非平凡，对其进行观察，发现等价于将一个连通块的颜色按照 $1\rightarrow 2\rightarrow 3\rightarrow \dots\rightarrow k$ 的顺序合并，另一个按照 $n\rightarrow n-1\rightarrow n-2\rightarrow \dots \rightarrow k+1$ 的顺序合并，最后再将这两个连通块合并。

发现对于一个方案，可能存在多个 $k$，我们不妨钦定对于一个方案，只有它最大的 $k$ 才是满足条件的 $k$。那么我们枚举每条**有向边** $(u,v)$，钦定颜色 $1$ 在 $u$ 这侧。那么容易知道 $k=siz_u$。

接下来我们考虑如何求 $u$ 联通块的染色方案使得可以将它的颜色全部变到相同。根据我们第一步的观察，应该从小到大进行合并。考虑 DP，枚举根节点，钦定这个根节点是全连通块初始颜色的最小值，设 $dp_u$ 表示将 $u$ 子树的颜色全部变成相同（也就是子树大小）的方案数。仔细考虑这个东西，发现它等价于一棵树的拓扑序数量。首先 $u$ 必须是第一个点，$dp_u=1$。接着我们合并儿子 $v$。设合并前 $u$ 连通块大小是 $siz_u$，儿子 $v$ 子树大小 $siz_v$，那么除了钦定的点 $u$，剩下共 $siz_u+siz_v-1$ 个点。我们考虑其中 $siz_v$ 个点的拓扑序如何并到整个拓扑序里。显然，只要在 $v$ 子树内满足拓扑序，那么可以任意插入到 $siz_u-1$ 个点的拓扑序中间，也就是：

$$
dp_u\gets dp_udp_v\binom{siz_u+siz_v-1}{siz_v}
$$

然后考虑 $v$ 侧，如果 $v$ 的度数是 $1$，也就是叶子，此时 $k=n-1$，则 $v$ 点应该是颜色 $n$。这种情况我们会在之后的“不断边”情况中处理，所以舍去。

如果 $v$ 的度数是 $2$，如果 $v$ 的颜色是 $k+1$，那么我们把断边移动到 $v$ 的另一侧 $(v,w)$ 可以让 $k$ 更大而答案不变，所以我们利用简单容斥，减去 $color_v=k+1$ 的情况。

其他情况我们可以发现是不用处理的。

然后我们考虑不断边的情况。直接在原树上跑一个 DP 就行了。

此时你发现你已经做到了 $O(n^3)$。

这个雷霆组合数钦定我们必须按照类似于树上背包的东西合并，无疑是不利于加速的，考虑展开成阶乘形式：

$$
dp_udp_v\binom{siz_u+siz_v-1}{siz_v}\\
=dp_udp_v\frac{(siz_u+siz_v-1)!}{(siz_u-1)!siz_v!}
$$

设 $p$ 表示 $siz_v$ 前缀和，全部并起来得到：

$$
dp_u=\prod_v dp_v \times \prod_i\frac{(p_{i+1}-1)!}{(p_i-1)!siz_v!}\\
=(siz_u-1)!\prod_v\frac{dp_v}{siz_v!} \\
=\prod_v\frac{(siz_u-1)!dp_v}{siz_v!}
$$

然后我们发现我们的计算过程中有枚举根节点这一项，所以我们考虑换根 DP。设 $f_u$ 表示 $u$ 为根节点的时候的答案。有换根 DP：

$$
f_v=f_u\cdot\frac{siz_v}{n-siz_v}
$$

注意，这里的 $n$ 是连通块大小，而不是输入的 $n$。

然后思考怎么得到答案。先不考虑容斥的时候，显然有答案累加 $(\sum_{i\in G(u)} f_i)(\sum_{i\in G(v)} f_i)$。假设我们容斥减去的点是 $w$，答案减去 $(\sum_{i\in G(u)} f_i)(\sum_{i\in \{x\mid x\in G(v),x\neq v\})} f_i)$。

这样就做完了！时间复杂度 $O(n^2)$。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll MAXN=2e3+23,MOD=998244353;
struct graph{
    ll nxt,from,to;
    graph(const ll &A=0,const ll &B=0,const ll &C=0):nxt(A),from(B),to(C){}
};
ll n,m,u,v,w,tot,sum,sum2,ans;
ll hd[MAXN],deg[MAXN],dp[MAXN],siz[MAXN],f[MAXN],fact[MAXN],invfac[MAXN],inv[MAXN];
graph edge[MAXN<<1];
void add(const ll &u,const ll &v){
    edge[++tot]=graph(hd[u],u,v);
    hd[u]=tot;
    deg[u]++;
    edge[++tot]=graph(hd[v],v,u);
    hd[v]=tot;
    deg[v]++;
    return;
}
ll qpow(ll a,ll b){
    ll res=1;
    while(b){
        if(b&1) res=res*a%MOD;
        a=a*a%MOD;
        b>>=1;
    }
    return res;
}
void init(){
    fact[0]=1;
    for(ll i=1;i<=n;i++) fact[i]=fact[i-1]*i%MOD;
    invfac[n]=qpow(fact[n],MOD-2);
    for(ll i=n;i;i--) invfac[i-1]=invfac[i]*i%MOD;
    for(ll i=1;i<=n;i++) inv[i]=fact[i-1]*invfac[i]%MOD;
    return;
}
void dfs1(const ll &u,const ll &fath){
    ll v;
    dp[u]=siz[u]=1;
    for(ll i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        if(v!=fath){
            dfs1(v,u);
            siz[u]+=siz[v];
            dp[u]=dp[u]*dp[v]%MOD*invfac[siz[v]]%MOD;
        }
    }
    dp[u]=dp[u]*fact[siz[u]-1]%MOD;
    return;
}
void dfs2(const ll &u,const ll &fath){
    ll v;
    sum=(sum+f[u])%MOD;
    for(ll i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        if(v!=fath){
            f[v]=f[u]*siz[v]%MOD*inv[m-siz[v]]%MOD;
            dfs2(v,u);
        }
    }
    return;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(ll i=1;i<n;i++){
        cin>>u>>v;
        add(u,v);
    }
    init();
    for(ll i=1;i<=tot;i++){
        u=edge[i].from,v=edge[i].to;
        if(deg[v]==1) continue;
        sum=0;
        dfs1(u,v);
        m=siz[u];
        f[u]=dp[u];
        dfs2(u,v);
        sum2=sum;
        sum=0;
        dfs1(v,u);
        m=siz[v];
        f[v]=dp[v];
        dfs2(v,u);
        ans=(ans+sum*sum2)%MOD;
        if(deg[v]==2){
            w=edge[hd[v]].to;
            if(w==u) w=edge[edge[hd[v]].nxt].to;
            sum=0;
            dfs1(w,v);
            m=siz[w];
            f[w]=dp[w];
            dfs2(w,v);
            ans=(ans-sum*sum2%MOD+MOD)%MOD;
        }
    }
    sum=0;
    m=n;
    dfs1(1,0);
    f[1]=dp[1];
    dfs2(1,0);
    for(ll i=1;i<=n;i++) ans=(ans+f[i])%MOD;
    cout<<ans;
    return 0;
}
```
