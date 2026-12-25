显然最后这条链要么一端是 $1$ 要么就是穿过 $1$，不妨先考虑前者。

我们希望把整棵树搞成一条以 $1$ 为根的链，不难发现操作次数的下界是 $n-h$，$h$ 表示树高。因为每一次操作至多只能使得一个点集的深度增加 $1$。

不妨抽出当前以 $1$ 为起点向下的最长的链，这条链的长度就是树高。如果我们可以让一次操作之后这一条链可以比原来长 $1$，树高就一定多了 $1$，之后我们归纳地反复做一样的事情就能控制到下界了。

那么考虑怎么使得这条链比原来更长。不难发现因为此时树还不是一条链，所以这条链上必然存在一个点 $u$ 使得 $u$ 有至少两个儿子，其中有一个儿子 $x$ 是链延伸的方向，剩下若干个儿子都没有贡献，不妨随便从里面取一个叫 $y$。

不难发现我们只需 Cut $x,y$，使得长链的后半部分连接到 $y$ 下面即可使得链长增加 $1$。

于是这样我们就取到了下界，$n-h$ 就是操作需要的最小次数。根据这个取下界的思路向外我们可以实现计数。

下文中直链表示整条链都是直上直下形状的一条链，也即链上深度最小的点是一个链端点的链。

> Lemma 1. 每次操作都必须使得最长直链的长度增加 $1$，否则无法达到下界。  
> Proof. 因为每一次操作至多只能使得一个点集的深度增加 $1$，所以显然。

> Lemma 2. 第一步操作增长了某条最长直链之后，之后每一步操作的本质都一定是在增长这条链。即，这条链的链底深度一定一直在增加。  
> Proof. 考虑如果我们没有这样做，那么事实上这一步操作没有使得最长直链增长（因为第一步操作之后选择的那条最长直链之后总是严格最长的），违背了 Lemma 1。

我们不妨钦定一条最长直链，之后希望每次操作都使得这条最长直链长度增加。不难发现初始所选择的最长链之间是独立的。

> Lemma 3. 如果最开始选择的最长直链不一样，一定可以产生不相同的操作序列。  
> Proof. 从结果上来看，我们最开始选择最长直链等价于选择最终的链底。那么虽然可能前几步操作在增长许多条最长直链，但事实上由于具有目的性地计数，我们仍然可以数到所有的不同的操作序列。

所以我们只需对每条最长直链计数“一直在增长它”的操作序列数量，再求和就是答案。

事实上，操作可以看成是将这条链周围的点“吸收”到链当中来。操作 $x,y$（假设 $f_x=f_y=u$），我们实际上就是把链原来的 $u\to x$ 变成了 $u\to y\to x$，将 $u$ 旁边的一个点吸收进来了。

于是不难发现，这个吸收过程只要求某个链外点的祖先比孙子先吸收进来，所以本质上就是在同时对挂在链上的子树们同时进行拓扑排序。

根据经典结论，一棵树的拓扑序数量等于 $\frac{n!}{\prod sz_i}$，这里所有链外挂子树之间都独立互不影响，最后依次合并反而需要组合数，不妨合起来一起做了。合起来一起做的好处是在本题中上面的阶乘项是确定的，而 $\frac{1}{\prod sz_i}$ 可以合并，垒起来很方便。

现在考虑最终链可以穿过 $1$ 上的情况。不难发现 $1$ 的儿子之间也是独立的，所以我们实际上是把 $1$ 的儿子划分成两个集合 $S$ 和 $\overline{S}$，两边分别造长直链。注意两侧的拓扑序也独立了，可以杂交在一起。

先考虑此时的最小值，显然我们应该把具有最长直链和次长直链的两个儿子分配到两边去，来使得拼接的两部分分别最长。所以答案就是 $n$ 减去经过 $1$ 的最长链长度。

然后考虑计数。不妨钦定 $S$ 当中占据最长直链的那个儿子，于是枚举哪个儿子在 $S$ 当中起到给出最长直链的作用，再在剩下的儿子当中决策次长直链。

于是我们可以得到一个 $\mathcal O(n^2)$ 的算法：枚举最长直链和次长直链，从而我们只需求出所有不在这两条链上的点（当然也不包括 $1$）的 $\prod sz$ 即可。这可以通过补集转化获得：我们求出这两条直链上点的 $w=\prod sz$，然后乘给 $\prod\limits_{i=2}^{n} \frac{1}{sz_i}$ 再求和即可。需要注意的是，根的其他儿子将会有两种去向（加入最长直链，或者次长直链），所以答案在最后还需要乘上一个 $2$ 的次幂（这就是本题出题人和验题人都疏忽了的地方）。

那么 $\mathcal O(n)$ 的算法也就呼之欲出了，我们只需进行前缀和优化，枚举答案中靠左的一条直链，垒后缀最长直链长度和这类直链的 $w$ 之和即可。

注意根只有 $1$ 个儿子时需要特判。

```cpp
//Author: Shunpower / Loventure_G
//Cloud Island & Rain Temperature
//May the force be with you and me.
#include <bits/stdc++.h>
#define ET return 0
#define fi first
#define se second
#define mp make_pair
#define pb emplace_back
#define ll long long
#define ull unsigned long long
#define inf INT_MAX
#define uinf INT_MIN
#define pii pair<int,int>
#define pll pair<ll,ll>
#define fr1(i,a,b) for(int i=a;i<=b;i++)
#define fr2(i,a,b) for(int i=a;i>=b;i--)
#define ld long double
#define il inline
#define all(a) a.begin(),a.end()
//Quickly power: ll d=qpow(b,p>>1,k);
//Segment Tree: Memory Limit Excceed
//Segment Tree: Modify()->Pushdown()
//Mod: +M, %M, define int ll
//Mod: Don't use 998244353 instead of 1e9+7 and so on
//Don't solve a problem for too long time.
using namespace std;
const int N=5e5+10;
namespace Shun{
    int lowbit(int x){
        return x&-x;
    }
    template <typename T>
    inline void read(T &x){
       T s=0,w=1;
       char ch=getchar();
       while(ch<'0'||ch>'9'){
            if(ch=='-'){
                w=-1;
            }
            ch=getchar();
        }
        while(ch>='0'&&ch<='9'){
            s=s*10+ch-'0';
            ch=getchar();
        }
       x=s*w;
    }
    template <typename T>
    inline void write(T x){
        if(x<0){
            putchar('-');
            x=-x;
        }
        if(x>9){
            write(x/10);
        }
        putchar(x%10+'0');
    }
}
using namespace Shun;
const int mod=998244353;
int tc;
int n;
int f[N];
int dep[N];
int lbl[N];
int siz[N];
int maxn;
int fac[N];
int inv[N],ifac[N],pow2[N];
int lkm[N];
vector <int> sons;
int maxdep[N],sumlkm[N];
int sufmdp[N],sufsum[N];
ll qpow(ll b,int p){
    if(!p) return 1;
    ll d=qpow(b,p>>1);
    if(p&1) return d*d%mod*b%mod;
    else return d*d%mod;
}
void init(int n=5e5){
    pow2[0]=1;
    fac[0]=1;
    fr1(i,1,n) pow2[i]=(pow2[i-1]+pow2[i-1])%mod;
    fr1(i,1,n) fac[i]=1ll*fac[i-1]*i%mod;
    ifac[n]=qpow(fac[n],mod-2);
    fr2(i,n-1,0) ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
    fr1(i,1,n) inv[i]=1ll*fac[i-1]*ifac[i]%mod;
}
void solve(){
    cin>>n;
    sons.clear();
    fr1(i,0,n+1){
        maxdep[i]=sufmdp[i]=-2e9;
        sumlkm[i]=sufsum[i]=0;
    }
    maxn=-2e9;
    fr1(i,2,n) cin>>f[i];
    fr1(i,2,n) assert(f[i]<i&&f[i]);
    dep[1]=0;
    fr1(i,2,n) dep[i]=dep[f[i]]+1;
    fr1(i,1,n){
        if(f[i]==1) lbl[i]=i;
        else lbl[i]=lbl[f[i]];
    }
    fr1(i,1,n) siz[i]=1;
    fr2(i,n,1) siz[f[i]]+=siz[i];
    lkm[1]=siz[1];
    fr1(i,2,n) lkm[i]=1ll*lkm[f[i]]*siz[i]%mod;
    fr1(i,2,n){
        if(f[i]==1) sons.pb(i);
    }
    fr1(i,2,n){
        int type=lbl[i];
        if(maxdep[type]==dep[i]) (sumlkm[type]+=lkm[i])%=mod;
        else if(maxdep[type]<dep[i]) maxdep[type]=dep[i],sumlkm[type]=lkm[i];
    }
    fr2(i,(int)sons.size()-1,0){
        if(maxdep[sons[i]]>sufmdp[i+1]) sufmdp[i]=maxdep[sons[i]],sufsum[i]=sumlkm[sons[i]];
        else if(maxdep[sons[i]]==sufmdp[i+1]) sufmdp[i]=sufmdp[i+1],(sufsum[i]=(sumlkm[sons[i]]+sufsum[i+1])%mod);
        else sufmdp[i]=sufmdp[i+1],sufsum[i]=sufsum[i+1];
    }
    fr1(i,0,(int)sons.size()-1){
        // cout<<sons[i]<<' '<<maxdep[sons[i]]<<' '<<sufmdp[i+1]<<endl;
        maxn=max(maxn,maxdep[sons[i]]+sufmdp[i+1]);
    }
    int mul=1;
    fr1(i,1,n) mul=1ll*mul*inv[siz[i]]%mod;
    if(maxn<0){
        // cerr<<"!"<<endl;
        fr1(i,1,n){
            maxn=max(maxn,dep[i]);
        }
        int ans=n-(maxn+1);
        cout<<ans<<' ';
        int res=0;
        fr1(i,1,n){
            if(dep[i]==maxn){
                int cnt=1ll*mul*lkm[i]%mod;
                (res+=cnt)%=mod;
            }
        }
        cout<<1ll*res*fac[ans]%mod<<'\n';
        return;
    }
    int ans=n-(maxn+1);
    cout<<ans<<' ';
    int res=0;
    fr1(i,0,(int)sons.size()-1){
        if(maxdep[sons[i]]+sufmdp[i+1]==maxn){
            (res+=1ll*sufsum[i+1]*sumlkm[sons[i]]%mod*mul%mod*inv[n]%mod)%=mod;
        }
    }
    cout<<1ll*res*fac[ans]%mod*pow2[sons.size()-2]%mod<<'\n';
}
// #define Shun
int main(){
#ifdef Shun
    freopen("hours5-3.in","r",stdin);
    freopen("hours5-3.out","w",stdout);
#endif
    init();
    ios::sync_with_stdio(false);
    cin>>tc;
    while(tc--) solve();
    ET;
}
//ALL FOR Zhang Junhao.
```
