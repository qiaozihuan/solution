纪念一下模拟赛独立想出来的思路（虽然多个 $\log$）。不过赛时因为找环找错了挂飞了 ~~(bushi~~。

---

考虑计算和，最后除 $2^n$。先缩点，最后得到的一定是一棵树。树边的贡献是好计算的，因此主要讲环上的贡献。

对于一种选择，称环上一个点是关键点当且仅当它不经过环上的点能到达的点中有被选择的点。不难发现这个环上需要经过的边数是环长减相邻关键点的最大值。因此考虑对这个最大值进行 dp。先断环为链，枚举最大值 $a$ 和达到最大值的左端点 $l$。设 $dp_i$ 表示从 $l$ 到 $i$ 最大值为 $a$ 且 $i$ 为关键点的方案数，则有
$$
dp_i=w_i\sum_{k=i-a}^{i-1}dp_k
$$
其中 $w_i$ 表示 $i$ 为关键点的方案数。初始 $dp_{l+a}=w_{l+a}$，这一方案的贡献就是 $dp_{l+n}$，$n$ 为环长。

但是还不够。我们发现若一种方案中有 $j$ 个最大值，则会算 $j$ 次。因此再多设一维储存 $j$，则可以得到
$$
dp_{i,j}=w_i(\sum_{k=i-a+1}^{i-1}dp_{k,j}+dp_{i-a,j-1})
$$
初始 $dp_{l+a,1}=w_{l+a}$，对于每个 $j$，这一方案的贡献就是 $\frac{dp_{l+n,j}}{j}$（算 $j$ 次刚好抵消）。

在 $i$ 移动的时候用一个变量维护求和部分可以做到转移 $O(1)$。

至于总的时间复杂度，看似是 $O(n^4)$ 的，实际上因为 $j$ 只需要枚举到 $\frac{n}{a}$，就是 $O(n^3\log n)$ 的。
:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=205,mod=1e9+7;
int qpow(int a,int b){int s=1;for(;b;b>>=1,a=a*a%mod)if(b&1)s=s*a%mod;return s;}
int n,m,dp[N<<1][N],id[N],bln[N],ans,siz[N],psiz[N],inv[N],pw[N];
vector<int>w[N];
vector<pair<int,int>>g[N];
namespace Ring{
    bool v[N];
    int cnt,ID,dep[N],f[N];
    vector<int>g[N];
    void add(int u,int v){g[u].push_back(v),g[v].push_back(u);}
    void dfs(int x,int fa){
        v[x]=1,dep[x]=dep[fa]+1,f[x]=fa;
        for(int y:g[x])
            if(!v[y]) dfs(y,x);
            else if(y!=fa&&dep[y]<dep[x]){
                cnt++,ID=0;
                int k=x;
                while(k!=y) id[k]=++ID,bln[k]=cnt,k=f[k];
                id[k]=++ID,bln[k]=cnt;
            }
    }
    void init(){
        dfs(1,0);
        for(int i=1;i<=n;i++) if(!bln[i]) bln[i]=++cnt,id[i]=1;
        for(int i=1;i<=n;i++) siz[bln[i]]++,psiz[i]=1;
        pw[0]=1;for(int i=1;i<=n;i++)pw[i]=pw[i-1]*2%mod,inv[i]=qpow(i,mod-2);
    }
}
using Ring::init;
using Ring::add;
void solve(vector<int>&w,int n){
    int res=0;
    for(int a=1;a<=n;a++)
        for(int l=1;l<=n;l++){
            dp[l+a][1]=w[l+a];
            for(int j=1;j<=n/a;j++){
                int s=0;
                for(int i=l+a+1;i<=l+n;i++){
                    s=s-dp[i-a][j]+dp[i-1][j];
                    dp[i][j]=(s+dp[i-a][j-1])%mod*w[i]%mod;
                }
            }
            for(int j=1;j<=n/a;j++) res=(res+(n-a)*dp[l+n][j]%mod*inv[j])%mod;
            for(int I=l;I<=l+n;I++)for(int J=1;J<=n/a;J++)dp[I][J]=0;
        }
    ans=(ans+res)%mod;
}
int dfs(int x,int fa,int Fato){
    int Siz=siz[x],Fa=0;
    for(auto i:g[x]){
        int y=i.first,to=i.second;
        if(y==fa){Fa=to;continue ;}
        int ssiz=dfs(y,x,to);
        ans=(ans+(pw[ssiz]-1)*(pw[n-ssiz]-1))%mod;
        Siz+=ssiz;
    }
    vector<int>w(siz[x]*2+1);
    for(int i=1;i<=n;i++){
        if(bln[i]!=x) continue ;
        if(i==Fato) w[id[i]]=w[id[i]+siz[x]]=pw[n-Siz+psiz[i]]-1;
        else w[id[i]]=w[id[i]+siz[x]]=pw[psiz[i]]-1;
    }
    psiz[Fa]+=Siz;
    solve(w,siz[x]);
    return Siz;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int u,v;cin>>u>>v;
        add(u,v);
    } 
    init();
    for(int i=1;i<=n;i++)
        for(int j:Ring::g[i])
            if(bln[i]!=bln[j])
                g[bln[i]].push_back(make_pair(bln[j],j));
    dfs(1,0,0);
    cout<<ans*qpow(pw[n],mod-2)%mod<<'\n';
    return 0;
}/*
*/
```
:::
