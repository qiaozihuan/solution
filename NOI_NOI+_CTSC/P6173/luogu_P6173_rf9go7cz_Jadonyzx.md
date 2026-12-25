典中典模型，考虑**破环成链**。

经过神秘转换，考虑让奶牛们从谷仓**~往返自然~出来**然后就是[P8632 [蓝桥杯 2015 国 B] 居民集会](https://www.luogu.com.cn/problem/P8632)了。

设 $dp_{i,j}$ 表示设了 $j$ 个出口，考虑到第 $i$ 个位置的最小总移动。

设 $pre_i$ 表示前 $i$ 个格子奶牛移动距离前缀和。

设 $cnt_i$ 表示前 $i$ 个格子奶牛数量的前缀和。

有转移方程：

$dp_{i,j}=\min_{x\lt i}dp_{x,k-1}+pre_i-pre_x-cnt_x\times (i-x)$。

斜率优化即可。

最外层循环枚举初始开口。

code：


```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define maxn 1005
using namespace std;
int L,d[maxn],t[maxn],pre[maxn],cnt[maxn];
int head,tail,q[maxn],dp[maxn][10],ans=1e18;
inline double Y(int i,int k){return dp[i][k]-pre[i]+d[i]*cnt[i];}
inline double X(int i){return cnt[i];}
inline double K(int i,int j,int k){return (Y(i,k)-Y(j,k))/(X(i)-X(j)==0?1e-9:X(i)-X(j));}
int n,Kop,r[maxn];
inline void CZS_AK_NOI2085(){
    int noi2085=r[1];
    for(int i=1;i<n;++i)r[i]=r[i+1];r[n]=noi2085;
    return;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>Kop;for(int i=1;i<=n;++i)cin>>r[i];
    for(int i=1;i<=n;++i)d[i]=i-1;reverse(r+1,r+1+n);
    for(int CZS_AK_IOI2085=1;CZS_AK_IOI2085<=n;++CZS_AK_IOI2085){
        cnt[0]=pre[0]=dp[0][1]=0;
        for(int i=1;i<=n;++i){
            cnt[i]=cnt[i-1]+r[i];
            pre[i]=pre[i-1]+cnt[i-1];
            dp[i][1]=dp[i-1][1]+cnt[i-1];
        }
        for(int k=2;k<=Kop;++k){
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
        ans=min(ans,dp[n][Kop]);
        CZS_AK_NOI2085();
    }
    cout<<ans;
    return 0;
}
```
