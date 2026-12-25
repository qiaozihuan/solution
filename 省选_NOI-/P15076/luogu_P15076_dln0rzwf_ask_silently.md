## 思路

可以枚举路径上的每个点作为根求解答案。

设 $dp_u$ 表示以 $u$ 为根的子树内包含 $u$ 的连通块个数，转移显然，维护 $dp$ 的前缀和就能快速求解出路径上除 lca 外的答案。

考虑 lca 的求解。包含其的连通块还可能存在父亲方向的点，因此考虑求解 $g_u$ 表示除去 $u$ 子树（不包含 $u$）后，包含 $u$ 的连通块个数，转移为：$g_u=g_{fa_u} \times \prod_{v \in son_{fa_u} \land v \ne u} (dp_v+1)+1$。逆元求解会被卡，前后缀求积即可。

## AcCode

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define INT_MAX (int)(1e18)

const int N=1e5+10;
const int mod=998244353;

int n,q;

inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return x*f;
}

int idx;
int head[N],nxt[N<<1],ver[N<<1];

void add(int u,int v){
    nxt[++idx]=head[u];
    head[u]=idx;
    ver[idx]=v;
}

int dp[N],dp1[N],dp2[N],bei[17][N],dep[N];

void dfs(int u,int v){
    dp[u]=1,bei[0][u]=v,dep[u]=dep[v]+1;
    for(int i=1;i<17;i++) bei[i][u]=bei[i-1][bei[i-1][u]];
    for(int i=head[u];i;i=nxt[i]){
        int dao=ver[i];
        if(dao==v) continue;
        dfs(dao,u);
        dp[u]=dp[u]*(dp[dao]+1)%mod;
    }
}

int ksm(int x,int y){
    int sum=1;
    while(y){
        if(y&1) sum=sum*x%mod;
        x=x*x%mod,y>>=1;
    }
    return sum;
}

void dfs1(int u,int v){
    dp2[u]=(dp[u]+dp2[v])%mod;
    vector<int> g;
    for(int i=head[u];i;i=nxt[i]) if(ver[i]!=v) g.push_back(ver[i]);
    vector<int> mulp(g.size()+2),muln(g.size()+2);
    mulp[0]=1,muln[g.size()+1]=1;
    for(int i=1;i<=g.size();i++) mulp[i]=mulp[i-1]*(dp[g[i-1]]+1)%mod;
    for(int i=g.size();i>=1;i--) muln[i]=muln[i+1]*(dp[g[i-1]]+1)%mod;
    for(int i=1;i<=g.size();i++)
        dp1[g[i-1]]=(dp1[u]*mulp[i-1]%mod*muln[i+1]+1)%mod;
    for(int i:g) dfs1(i,u);
}

int Lca(int x,int y){
    if(dep[x]>dep[y]) swap(x,y);
    for(int i=16;i>=0;i--)
        if(dep[bei[i][y]]>=dep[x]) y=bei[i][y];
    if(x==y) return x;
    for(int i=16;i>=0;i--)
        if(bei[i][x]!=bei[i][y]) x=bei[i][x],y=bei[i][y];
    return bei[0][x];
}

void init(){
    for(int i=1;i<=n;i++) head[i]=dp[i]=dp1[i]=dp2[i]=dep[i]=0;
    idx=0;
}

void solve(){
    n=read(),q=read();
    for(int i=2;i<=n;i++){
        int x=read();
        add(x,i),add(i,x);
    }
    dfs(1,0);dp1[1]=1;dfs1(1,0);
    while(q--){
        int u=read(),v=read();
        int lca=Lca(u,v);
        int res=dp2[u]+dp2[v]-2*dp2[lca];res%=mod;
        res=(res+dp[lca]*dp1[lca]%mod)%mod+mod;res%=mod;
        cout<<res<<"\n";
    }
    init();
}

signed main(){
    int T=read();
    while(T--) solve();
    return 0;
}
```
