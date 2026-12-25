给一个易于理解的办法，**不需要额外的数学知识。**

这个问题看上去很难，但是我们考虑一个简化版：所有 $b$ 相同。

考虑枚举所有点的取值按照大小排序后形成的排列（不妨忽视存在点取值相同的情况，这种情况发生的概率为 $0$），那么所有点取值的大小关系符合这个排列的概率为多少呢？

不难想到就是 $\frac{1}{n!}$，因为我们可以先随出 $n$ 个数再以从小往大的顺序随机填入。

回到原问题，一个想法是先确定所有点的权值构成的排列再划分入若干个值域段中，但是这么做不太好做，因为你没法计算样本空间的大小（也就是所有合法的划分方案数）。

考虑转换回上面的弱化版问题，**我们不妨先对每个点确定其的权值所在的连续段。**

那么不同段之间的限制只有满足或者不满足，同一段之间的限制就是弱化版问题，直接树形背包求 topo 序方案即可做到 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9+7;
const int maxn = 314;
vector<int> lim;
int b[maxn],n;
int fa[maxn];
int root;
int dp[maxn][maxn][maxn];
//dp[u][i][j]
// (lim[i],lim[i+1]) 中，同段有 j 个
int C[maxn][maxn];
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
int inv[maxn];
vector<int> E[maxn];
int sz[maxn];
int g[maxn];
int f[maxn][maxn];
void dfs(int u){
    //比儿子小
    for(int v:E[u]){
        dfs(v);
    }
    for(int i=0;i+1<(int)lim.size();i++){
        if(lim[i+1]>b[u]) continue;
        dp[u][i][1]=(lim[i+1]-lim[i])*qpow(b[u],mod-2)%mod;
        sz[u]=1;
        for(int v:E[u]){
            for(int j=0;j<=n;j++) g[j]=0;
            for(int j=i+1;j+1<(int)lim.size();j++){
                for(int k=1;k<=sz[u];k++){
                    g[k]=(g[k]+dp[u][i][k]*f[v][j])%mod;
                }
            }
            for(int j=1;j<=sz[u];j++){
                for(int k=0;k<=sz[v];k++){
                    g[j+k]=(g[j+k]+dp[u][i][j]*dp[v][i][k]%mod*C[j-1+k][k])%mod;
                }
            }
            sz[u]+=sz[v];
            for(int j=1;j<=sz[u];j++) dp[u][i][j]=g[j],g[j]=0;
        }
    }
    for(int i=0;i+1<(int)lim.size();i++){
        for(int j=1;j<=sz[u];j++){
            f[u][i]=(f[u][i]+dp[u][i][j]*inv[j]%mod)%mod;
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    C[0][0]=1;
    for(int i=1;i<=n;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
    }
    inv[0]=1;
    for(int i=1;i<=n;i++) inv[i]=inv[i-1]*i%mod;
    for(int i=0;i<=n;i++) inv[i]=qpow(inv[i],mod-2);
    for(int i=1;i<=n;i++){
        cin>>b[i]>>fa[i];
        if(fa[i]==0) root=i;
        lim.push_back(b[i]);
        E[fa[i]].push_back(i);
    }
    lim.push_back(0);
    sort(lim.begin(),lim.end());
    lim.erase(unique(lim.begin(),lim.end()),lim.end());
    dfs(root);
    int ans=0;
    for(int i=0;i+1<(int)lim.size();i++) ans=(ans+f[root][i])%mod;
    cout<<ans<<"\n";
    return 0;
}
```
