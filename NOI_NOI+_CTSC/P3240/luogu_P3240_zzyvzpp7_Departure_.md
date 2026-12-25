## [[HNOI2015] 实验比较](https://www.luogu.com.cn/problem/P3240)

> 给定 $n$ 个变量和 $\le m$ 个具有传递性的偏序关系（形如 $x_i<y_i$；$x_i=y_i$ 的情况可以将它们视作一个点），求将 $n$ 个变量用 $<$ 或 $=$ 间隔并满足这 $m$ 个关系的排列数。保证所有 $y_i$ 互不相同。
>
> $m\le n\le 100$。

由所有 $y_i$ 互不相同可知，这些偏序关系构成一颗森林的形状。于是问题转化为**类似**求树的 topo 序，考虑建超级根以树形 dp，有一道非常像的题：[[HEOI2013] SAO](https://www.luogu.com.cn/problem/P4099)。复制粘贴一通乱改发现并不能直接那样做，因为有两个不同点。首先，本题中只有 $<$ 没有 $>$，点 $u$ 在其子树内的 topo 序一定是第一个，故我们并不需要记录点 $u$ 的 topo 序。但能直接设 $f(u)$ 为点 $u$ 子树内的方案数吗？尝试后发现并不行，因为**本题中存在 $=$ 的限制**。

$<$ 和 $=$ 的数量是不确定的，我们最好把 $=$ 加进状态里去。可我们转移的重点在于偏序关系啊，记录 $=$ 好像转移并不明显；注意到 $<$ 和 $=$ 是相对的，记录 $<$ 与记录 $=$ 是等价的。于是，我们可以设 $f(u,i)$ 为点 $u$ 子树内答案序列中有 $i-1$ 个 $<$ 把序列分成了 $i$ 部分，其中第 $1$ 部分一定只有 $u$。

考虑转移。对于边 $(u,v)$，$f(u,k)$ 要从 $f(u,i)$ 和 $f(v,j)$ 转移过来，首先，$u$ 的段数一定不会减少，即 $i\le k\le siz_u+siz_v$，而我们要把原来 $u$ 的 $i$ 段放进现在 $u$ 的 $k$ 段中，注意第一段一定是 $u$ 不会变，所以方案数是
$$\binom{k-1}{i-1}$$
接着，我们把 $v$ 的序列放进现在 $u$ 的序列中，首先一定得把刚才 $u$ 没放完的 $k-i$ 个空位补全，然后 $v$ 的序列剩下了 $j-(k-i)$ 个部分，这些部分还得插入到原来 $u$ 的**可以被插入的 $i-1$ 个部分**中，而不能插入到 $v$ 的用来补全的部分中。因此，对于这些剩下的部分，方案数为
$$\binom{i-1}{j-(k-i)}$$
而对于每一个确定的剩下部分的排列方案，用来补全的部分的方案是唯一确定的（要满足在 $v$ 序列中的顺序），所以这部分的贡献为 $1$。于是，我们有最终的转移
$$f(u,k)=f(u,i)\cdot f(v,j)\cdot \binom{k-1}{i-1}\cdot \binom{i-1}{j-(k-i)}$$
最后，有两个要注意的地方。首先，注意判断数据中的偏序关系是否已经不合法，此处我用并查集实现。其次，不要忘记孤立点，这些点是自由的，可以直接算方案数，也可以将其连到超级根并在树形 dp 中一同求出，此处我采用后者的实现。

```cpp
#include<iostream>
#include<algorithm>
#include<cassert>
#include<list>
#include<bitset>
#ifdef ONLINE_JUDGE
#define getchar() (_p==_q&&(_q=(_p=_b)+fread(_b,1,_s,stdin),_p==_q)?-1:*_p++)
#define putchar(x) ((_r-_o<_s)?(*_r++=x):(flush(),_r=_o,*_r++=x))
#endif
#define inline inline __attribute__((__always_inline__))
#define flush() fwrite(_o,_r-_o,1,stdout),fflush(stdout)
using namespace std;const int _s=1<<20;char _b[_s],_o[_s],*_p=_b,*_q=_b,*_r=_o;template<class T>inline bool fr(T&x){x=0;char c=0;bool f=0;do{if((c=getchar())==-1)return 0;if(c=='-')f=1;}while(c<48||c>57);do {x=x*10+c-48;if((c=getchar())==-1)break;}while(c>47&&c<58);if(f)x=-x;return 1;}template<class T>inline void fw(T x){char _d[40],_l=-1;if(x<0)x=-x,putchar('-');do _d[++_l]=x%10+48;while(x/=10);do putchar(_d[_l]);while(~--_l);}

constexpr int maxn=200+5,mod=1e9+7;

int n,m,rt;
bitset<maxn> fa;
int cnt[maxn];

struct _eg{int to,pre;}eg[maxn];int ei=1,eh[maxn];
inline void ea(int u,int v){eg[++ei]={v,eh[u]};eh[u]=ei;}

struct _ln{int u;char c;int v;}ln[maxn];

struct _uni{
    int bel[maxn];int &operator [] (int x){return bel[x];}
    int get(int x){return x==bel[x]?bel[x]:bel[x]=get(bel[x]);}
}uni1,uni2;

int fac[maxn];
inline void calfac(int V){fac[0]=1;for(int i=1;i<=V;i++)fac[i]=1ll*fac[i-1]*i%mod;}

int C[maxn][maxn];
#define C(a,b) C[a][b]
inline void calcom(int V){
    C(0,0)=1;
    for(int i=1;C(i,0)=1,i<=V;i++)
        for(int j=1;j<=i;j++)
            C(i,j)=(C(i-1,j)+C(i-1,j-1))%mod;
}

inline void over(){fw(0),exit((flush(),0));}

int siz[maxn];
int f[maxn][maxn];
#define f(a,b) f[a][b]
void dfs(int u){
    siz[u]=1;
    f(u,1)=1;
    for(int e=eh[u];e;e=eg[e].pre){
        int v=eg[e].to;
        dfs(v);
        static int g[maxn];copy(f[u],f[u]+siz[u]+1,g);fill(f[u],f[u]+siz[u]+1,0);
        for(int i=1;i<=siz[u];i++){
            for(int j=1;j<=siz[v];j++){
                for(int k=i;k<=siz[u]+siz[v];k++){
                    f(u,k)=(f(u,k)+1ll*g[i]*f(v,j)%mod*C(k-1,i-1)%mod*C(i-1,j-(k-i))%mod)%mod;
                }
            }
        }
        siz[u]+=siz[v];
    }
}

signed main(){
    // ios::sync_with_stdio(0),cin.tie(0),cout.tie(0),cerr.tie(0);
    // freopen("2.in","r",stdin);
    // freopen("2.out","w",stdout);
    
    fr(n),fr(m),rt=n+1;
    calcom(rt),calfac(rt);
    for(int i=1;i<=n;i++)uni1[i]=i;
    for(int i=1;i<=n;i++)uni2[i]=i;
    for(int i=1;i<=m;i++){
        auto &[u,c,v]=ln[i];
        fr(u);do{}while(isspace(c=getchar()));fr(v);
        if(c=='=')uni1[uni1.get(u)]=uni1.get(v);
    }
    for(int i=1;i<=m;i++){
        auto [u,c,v]=ln[i];
        if(c=='<'){
            if(uni2.get(u)==uni2.get(v))over();
            uni2[uni2[u]]=uni2[v];
            ea(uni1.get(u),uni1.get(v)),fa[uni1[v]]=1;
        }
    }
    for(int i=1;i<=n;i++){
        cnt[uni1.get(i)]++;
        if(uni1[i]!=i)cnt[i]=-1;
    }
    for(int i=1;i<=n;i++)if(cnt[i]!=-1&&!fa[i])ea(rt,i),fa[i]=rt;
    dfs(rt);
    int ans=0;
    for(int i=1;i<=siz[rt];i++)ans=(ans+f(rt,i))%mod;
    fw(ans);
    exit((flush(),0));
}
```
