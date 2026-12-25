定义 $f_i$ 为 $i$ 号点最远到达的点，$dis_i$ 为到达 $i$ 号点的最少步数。

考虑如果要计算 $p_i$ 为到这个位置花费最少代价的方案数，那么 $p_i\leftarrow p_j$，满足 $f_j+1=f_i,a_i-a_j<m+1$。

因为题目只要求找 $p_i=2$ 的情况，而如果满足转移过来的点满足 $p_j>0$，所以对于 $i$，最多从 $dis_j+1=dis_i$ 的末尾三个位置转移过来就能判断该点是否合法，发现这种状态数是极少的，最多如下只有 $6$ 种。
```
1
2
1 1
_ 1
_ 2
_ 1 1
```
记 $dp_{i,j}$ 为第 $i$ 种状态，考虑了后 $n-j+1$ 个位置，直接 $6$ 倍常数dp即可。

已过民间数据。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+5;long long _,t,n,m,a[N],dp[7][N],f[N],ans=0;
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>_>>t;while(t--){
		cin>>n>>m,ans=0;for(int i=1;i<=n;i++) cin>>a[i];
        f[0]=0;for(int i=1;i<=n;i++){
            f[i]=f[i-1];while(f[i]<n&&a[f[i]+1]-a[i]<=m) f[i]++;
        }
        for(int i=n;i>=1;i--){
            dp[1][i]=dp[2][i]=dp[3][i]=dp[4][i]=dp[5][i]=dp[6][i]=0;if(f[i]==i) continue;
            if(i+1==f[i]) dp[1][i]=dp[1][f[i]],dp[2][i]=dp[2][f[i]]+f[i]-i;
            else if(i+2==f[i]) dp[1][i]=dp[3][f[i]],dp[2][i]=dp[5][f[i]]+f[i]-i;
            else dp[1][i]=dp[6][f[i]],dp[2][i]=dp[5][f[i]]+f[i]-i;
            ans+=dp[1][i];if(i==1) break;
            dp[3][i]+=max(0ll,f[i-1]-i);if(i+1==f[i]) dp[3][i]+=dp[f[i]==f[i-1]?2:1][f[i]];
            else if(f[i]==f[i-1]) dp[3][i]+=dp[5][f[i]];
            else if(f[i-1]+1==f[i]) dp[3][i]+=dp[4][f[i]];
            else dp[3][i]+=dp[i+2==f[i]?3:6][f[i]];
            if(f[i]==f[i-1]) dp[4][i]=0;
            else if(i+1==f[i]) dp[4][i]=dp[1][f[i]];
            else if(f[i-1]+1==f[i]) dp[4][i]=dp[4][f[i]];
            else dp[4][i]=dp[i+2==f[i]?3:6][f[i]];
            dp[5][i]=f[i]-max(f[i-1],1ll*i);
            if(f[i-1]==f[i]) dp[5][i]=0;
            else if(i+1==f[i]) dp[5][i]+=dp[2][f[i]];
            else dp[5][i]+=dp[5][f[i]];
            dp[6][i]=max(0ll,f[i-1]-max(1ll*i,f[i-2]));
            if(f[i-2]==f[i]) dp[6][i]=0;
            else if(i+1==f[i]) dp[6][i]+=dp[f[i-1]==f[i]?2:1][f[i]];
            else if(f[i-1]==f[i]) dp[6][i]+=dp[5][f[i]];
            else if(f[i-1]+1==f[i]) dp[6][i]+=dp[4][f[i]];
            else if(i+2==f[i]) dp[6][i]+=dp[3][f[i]];
            else dp[6][i]+=dp[6][f[i]];
        }
        cout<<ans<<"\n";
	}
	return 0;
}
```
