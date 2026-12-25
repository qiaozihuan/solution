设 $dp_{i,j}$ 表示设了 $j$ 个集会点，考虑到第 $i$ 个位置的最小总移动。

设 $pre_i$ 表示前 $i$ 个格子居民移动距离前缀和。

设 $cnt_i$ 表示前 $i$ 个格子居民数量的前缀和。

有转移方程：

$dp_{i,j}=\min_{x\lt i}dp_{x,k-1}+pre_i-pre_x-cnt_x\times (d_i-d_x)$。

斜率优化即可。

code：


```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define maxn 1000005
using namespace std;
int n,L,d[maxn],t[maxn],pre[maxn],cnt[maxn];
int head,tail,q[maxn],dp[maxn][5];
inline double Y(int i,int k){return dp[i][k]-pre[i]+d[i]*cnt[i];}
inline double X(int i){return cnt[i];}
inline double K(int i,int j,int k){return (Y(i,k)-Y(j,k))/(X(i)-X(j)==0?1e-9:X(i)-X(j));}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>L;
    for(int i=1;i<=n;++i)
        cin>>d[i]>>t[i];
    d[++n]=L;t[n]=0;
    cnt[0]=t[0];pre[0]=0;
    for(int i=1;i<=n;++i){
        cnt[i]=cnt[i-1]+t[i];
        pre[i]=pre[i-1]+cnt[i-1]*(d[i]-d[i-1]);
    }
    for(int i=1;i<=n;++i)
        dp[i][1]=dp[i-1][1]+cnt[i-1]*(d[i]-d[i-1]);
    for(int k=2;k<=4;++k){
        head=1;tail=0;
        for(int i=0;i<=n;++i)q[i]=0;
        for(int i=0;i<=n;++i)dp[i][k]=1e18;
        for(int i=1;i<=n;++i){
            while(head<tail&&K(q[tail-1],q[tail],k-1)>=K(q[tail],i-1,k-1))tail--;
            q[++tail]=i-1;
            while(head<tail&&K(q[head],q[head+1],k-1)<=d[i])head++;
            int j=q[head];dp[i][k]=dp[j][k-1]+pre[i]-pre[j]-cnt[j]*(d[i]-d[j]);
        }
    }
    cout<<dp[n][4];
    return 0;
}
```
