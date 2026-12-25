最大独立集可以通过取补图转化为最大团。

求一张图的最大团考虑折半搜索。

用 $O(2^{n/2})$ 分别求出前 $25$ 个点和后 $25$ 个点的任意子集是否是团：对于 $S$ 和 $x \in S$，若 $S \setminus \{x\}$ 是团，且 $x$ 与 $S$ 中的其它点均有连边，则 $S$ 也是一个团。实现时不妨取 $x = \operatorname{lowbit}(S)$。

如果枚举前 $25$ 个点中的每个团，可以 $O(2^{n/2})$ 求出它们与后 $25$ 个点中的哪些点相邻。设这个集合为 $R$，如果 $R$ 的子集中有一个团 $T$，那么显然 $S \cup T$ 也是一个团。这是充要的。

考虑求出后 $25$ 个点的任意子集中，最大的团、取到最大值方案数和其中一个方案。设考虑到 $S$ 的子集，$x \in S$，不妨取 $x = \operatorname{lowbit}(S)$。集合 $S \setminus \{x\}$ 的答案（即不包含 $x$ 的团）可以贡献到 $S$。包含 $x$ 的团可以通过集合 $S \setminus \{x\}$ 中的团与 $x$ 拼接而成，具体而言，设 $x$ 的邻域为 $R(x)$，$R(x) \cap (S \setminus \{x\})$ 的子集的答案可以贡献到 $S$。这部分是 $O(2^{n/2})$ 的，拼接前后两部分点的答案与这部分类似，总时间复杂度 $O(2^{n/2})$。

为了实现方便，以下代码将点集大小为 $n$ 的图视为点集大小为 $50$，但多出来的点无法到达自身的图。

以下代码时间、空间上都是最劣解。

```cpp
#include<iostream>

#define popc __builtin_popcount
#define clz __builtin_clz
#define ctz __builtin_ctz

using namespace std;

typedef long long i64;

const int U=(1<<25)-1;

int n,m;
i64 a[50];

static inline int lowbit(int x){return x&(-x);}
static inline int highbit(int x){return 1<<(31-clz(x));}

int f[1<<25];
int g[1<<25];
int h[1<<25];
int pre[1<<25];
int precnt[1<<25];
int nxt[1<<25];

static inline void solve(){
    f[0]=g[0]=true;
    nxt[0]=U;
    precnt[0]=1;
    for(int S=1;S<=U;++S){
        int x=lowbit(S);
        if(f[S^x])
            f[S]=(a[ctz(x)]&S)==S;
        else
            f[S]=false;
        if(g[S^x])
            g[S]=(a[ctz(x)+25]&((i64)S<<25))==((i64)S<<25);
        else
            g[S]=false;
        if(g[S]){
            h[S]=popc(S);
            pre[S]=S;
            precnt[S]=1;
        }else{
            h[S]=h[S^x];
            pre[S]=pre[S^x];
            precnt[S]=precnt[S^x];
            int T=((int)(a[ctz(x)+25]>>25)&S)^x;
            if(!(T&x)){
                if(h[T]+1>h[S]){
                    h[S]=h[T]+1;
                    pre[S]=pre[T]|x;
                    precnt[S]=precnt[T];
                }else if(h[T]+1==h[S])
                    precnt[S]+=precnt[T];
            }
        }
        nxt[S]=nxt[S^x]&(int)(a[ctz(x)]>>25);
    }
    int ans=h[U];
    i64 cnt=precnt[U];
    i64 T=(i64)pre[U]<<25;
    for(int S=1;S<=U;++S)
        if(f[S]){
            int c=h[nxt[S]]+popc(S);
            if(c>ans){
                ans=c;
                cnt=precnt[nxt[S]];
                T=(i64)pre[nxt[S]]<<25|S;
            }else if(c==ans)
                cnt+=precnt[nxt[S]];
        }
    cout<<ans<<' '<<cnt<<endl;
    for(int i=0;i<50;++i)
        if((T>>i)&1)
            cout<<i+1<<' ';
    cout<<endl;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>m;
    for(int i=0;i<n;++i)
        a[i]=1ll<<i;
    for(int i=1;i<=m;++i){
        int u,v;
        cin>>u>>v;
        --u,--v;
        a[u]|=1ll<<v;
        a[v]|=1ll<<u;
    }
    solve();
    for(int i=0;i<n;++i)
        a[i]^=(1ll<<n)-1;
    for(int i=0;i<n;++i)
        a[i]|=1ll<<i;
    solve();
    return 0;
}
```
