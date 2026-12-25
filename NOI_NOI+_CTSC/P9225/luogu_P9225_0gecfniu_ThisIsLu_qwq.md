斜优还是太吃操作了，来点无脑做法。

首先可以发现一个机器不可能开超过 $2\sqrt{V}$ 次，否则的话不如直接开一次 $n$。

于是，一个机器至多影响它之后的 $12$ 个位，于是就可以有 $dp_{i,j}$ 表示考虑了前 $i$ 个机器，$i+1\sim i+12$ 的状态为 $j$。

转移就是

$$dp_{i,j}=\min_{0\le k\le 2j} dp_{i-1,k}+a_i(2j-k)+b_i\binom{2j-k}{2}$$

如果令 $g_{i,j}=dp_{i,2j}$，那么就是

$$g_{i,j}=\min_{0\le k\le j}dp_{i-1,k}+a_i(j-k)+b_i\binom{j-k}{2}$$

显然 $a_i(j-k)+b_i\binom{j-k}{2}$ 是下凸的，于是 $dp_{i,j}$ 就应该是下凸的。

于是直接求闵可夫斯基和即可。

code:

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
int n, m;
const int N = 2e3,V=1e7,INF = 1e9;
int a[N + 5],b[N+5];
int dp[4096];
vector<int> vec;
void solve(int idT)
{
    cin>>n;
    for(int i=1;i<=n;++i) cin>>a[i];
    for(int i=1;i<=n;++i) cin>>b[i];
    dp[0]=0;
    for(int i=1;i<4096;++i) dp[i]=INF;
    for(int i=1;i<n;++i){
        vec.clear();
        vec.emplace_back(0);
        for(int i=1;i<4096;++i){
            if(dp[i]<INF){
                vec.emplace_back(dp[i]-dp[i-1]);
            }
        }
        for(int j=1;j<5000;++j){
            if(a[i]+b[i]*(j-1ll)<=V){
                vec.emplace_back(a[i]+b[i]*(j-1ll));
            }
            else break;
        }
        sort(vec.begin(),vec.end());
        for(int j=1;j<4096;++j){
            dp[j]=INF;
        }
        for(int j=1;j<vec.size();++j){
            vec[j]+=vec[j-1];
            if(vec[j]>=INF) break;
            dp[j>>1]=min(dp[j>>1],vec[j]);
        }
    }
    int ans=a[n];
    for(int i=1;i<4096;++i) ans=min(ans,dp[i]);
    cout<<ans;
}
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0);
    int Tcases = 1;
    //cin >> Tcases;
    for(int i=1;i<=Tcases;i++) solve(i);
    return 0;
}
```
