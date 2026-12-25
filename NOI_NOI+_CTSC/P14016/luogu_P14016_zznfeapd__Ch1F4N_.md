神秘题。

由于 topo 序是从上往下剥的所有我们也从上往下 dp，具体的设计 $dp_{u,i}$ 表示只考虑 $u$ 子树外所有点和 $u$ 自己，$u$ 在 topo 序上位于第 $i$ 个的方案数，从 $u$ 转移到其的儿子 $v$ 时，先把 $u$ 其他儿子塞到 topo 序上点 $u$ 后面，这部分的方案数是一个简单的组合数乘上 $u$ 其他儿子的子树内 topo 序方案乘积，后者容易线性预处理出来。然后考虑将点 $v$ 插到 topo 序上点 $u$ 后面某个位置，这部分的转移用前缀和优化即可做到 $O(n)$，由于每条边处都要做一遍就是 $O(n^2)$，注意最后算答案的时候不要把子树内 topo 序方案漏掉了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int maxn = 5e3+114;
vector<int> E[maxn];
int n;
int sz[maxn];
int dp[maxn];
int C[maxn][maxn];
void dfs(int u){
    sz[u]=0;
    dp[u]=1;
    for(int v:E[u]){
        dfs(v);
        sz[u]+=sz[v];
        dp[u]=dp[u]*dp[v]%mod*C[sz[u]][sz[v]]%mod;
    }
    sz[u]++;
}
int g[maxn];
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
int inv[maxn],fac[maxn];
int ans[maxn];
void DP(int u,vector<int> g,int sum){
    if(sum<u){
        ans[u]=0;
    }else ans[u]=g[u]*dp[u]%mod*C[sum-u+sz[u]-1][sz[u]-1]%mod; 
    int res=1;
    int cnt0=0;
    int chifan=1;
    for(int v:E[u]){
        if(dp[v]==0) cnt0++;
        else res=res*dp[v]%mod;
        chifan=chifan*inv[sz[v]]%mod;
    }
    for(int v:E[u]){
        int Res;
        if(dp[v]==0){
            if(cnt0>1) Res=0;
            else if(cnt0==1) Res=res;
            else assert(0);
        }else{
            if(cnt0>0) Res=0;
            else Res=res*qpow(dp[v],mod-2)%mod;
        }
        int ChiFAN=chifan*fac[sz[v]]%mod;
        ChiFAN=ChiFAN*fac[(sz[u]-1-sz[v])]%mod;
        Res=Res*ChiFAN%mod;
        vector<int> ng=g;
        for(int i=1;i<=sum;i++){
            ng[i]=g[i]*Res%mod*C[sum-i+(sz[u]-1-sz[v])][sz[u]-1-sz[v]]%mod;
        }
        vector<int> sg(n+1);
        for(int i=1;i<=sum+(sz[u]-1-sz[v])+1;i++){
            sg[i]=(sg[i-1]+ng[i-1])%mod;
        }
        DP(v,sg,sum+(sz[u]-1-sz[v])+1);
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=2;i<=n;i++){
        int fa;
        cin>>fa;
        E[fa].push_back(i);
    }
    fac[0]=inv[0]=1;
    for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod,inv[i]=qpow(fac[i],mod-2);
    C[0][0]=1;
    for(int i=1;i<=n;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
    }
    dfs(1);
    vector<int> g(n+1);
    g[1]=1;
    DP(1,g,1);
    for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
    return 0;
}
```
