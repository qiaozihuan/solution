一个集合中两两异或最小值在排序后相邻的元素间取到。

因为需要相同才可以减少异或值，而越高位相同值就越小，因此值在排序后会相邻。

然后考虑排序后变成提取出一个子序列的问题，考虑刻画这个子序列，不难发现转移时只需要知道两个序列最后一个元素即可。

首先前一个元素一定是某一个序列的最后一个元素，记录下属于哪一个序列并记录下另一个子序列的最后一个元素，形式化的说就是设计状态 $dp_{i,u,0/1}$ 表示考虑到第 $i$ 位，第 $i$ 位的元素是哪个子序列的结尾，另一个子序列的结尾为 $u$ 的方案数。

转移有 $4$ 种，这里讨论两种，其余类似。

1. 第 $i-1$ 位属于第一个序列，第 $i$ 位属于第二个，那么 $dp_{i,a_{i-1},1} = \sum_{u \oplus a_i \geq k_1} dp_{i-1,u,0}$。

2. 第 $i-1$ 位属于第一个序列，第 $i$ 位属于第一个，那么假若 $a_{i-1} \oplus a_{i} \geq k_1$ 则可以全部继承过来，否则贡献为 $0$。

第二种是好维护的，第一种考虑将所有状态以 $u$ 为下标丢到字典树上转移即可。

时间复杂度 $O(n \log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9+7;
//dp[u][k][0] -> dp[u][k][0]*(a[i]^a[i-1]>=k1)
//dp[u][k][0] -> dp[u][a[i-1]][1]*(k^a[i]>=k2) 所有 dp[u][k][0] 之和
//dp[u][k][1] -> dp[u][k][1]*(a[i]^a[i-1]>=k2)
//dp[u][k][1] -> dp[u][a[i-1]][0]*(k^a[i]>=k1) 所以 dp[u][k][1] 之和
const int maxn = 2e5+114;
int tr[maxn*130],ls[maxn*130],rs[maxn*130],tot;
void ins(int x,int v,int rt){
  int u=rt;
  for(int i=60;i>=0;i--){
    tr[u]+=v;
    tr[u]%=mod;
    if((1ll<<i)&x){
      if(rs[u]==0) rs[u]=++tot;
      u=rs[u];
    }else{
      if(ls[u]==0) ls[u]=++tot;
      u=ls[u];
    }
  }
  tr[u]+=v;
  tr[u]%=mod;
}
int ask(int k,int x,int rt){//异或上 x 不小于 k 的权值之和
  int u=rt,res=0;
  for(int i=60;i>=0;i--){
    if((1ll<<i)&k){
      if((1ll<<i)&x) u=ls[u];
      else u=rs[u];
    }else{
      if((1ll<<i)&x) res+=tr[ls[u]],res%=mod,u=rs[u];
      else res+=tr[rs[u]],res%=mod,u=ls[u];
    }
  }
  res+=tr[u];
  res%=mod;
  return res;
}
int a[maxn],n,k1,k2;
signed main(){
  cin>>n>>k1>>k2;
  for(int i=1;i<=n;i++) cin>>a[i];
  sort(a+1,a+n+1);
  int rt1=++tot,rt2=++tot;
  ins(a[1],1,rt1);
  ins(a[1],1,rt2);
  int sum=a[1]^a[2];
  for(int i=3;i<=n;i++){
    int add1=ask(k2,a[i],rt1);
    int add2=ask(k1,a[i],rt2);
    if((a[i]^a[i-1])<k1) rt1=++tot;
    if((a[i]^a[i-1])<k2) rt2=++tot;
    ins(a[i-1],add1,rt2);
    ins(a[i-1],add2,rt1);
    if(sum>=k2) ins(a[i-1],1,rt1);
    if(sum>=k1) ins(a[i-1],1,rt2);
    sum=min(sum,(a[i]^a[i-1]));
  }
  int ans=(tr[rt1]+tr[rt2])%mod;
  cout<<ans<<'\n';
  return 0;
}
```
