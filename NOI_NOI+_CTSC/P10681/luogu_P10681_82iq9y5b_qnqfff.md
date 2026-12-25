模拟赛考了，写了一整场，寄了，赛后半小时过，泵。

### 思路

考虑处理最后一行，发现填的位置对答案没有影响，考虑填一个填两个分开考虑。

1.填一个：

钦定填左下角，那么先不考虑填的那一列，就变成了一个 $(n-1)\cdot(m-1)$ 的子问题，递归处理，对于填的那一列，最多再填一个，发现任就是一个子问题，也可以递归。

2.填两个：

钦定填左下角的两个，不考虑那两列是一个 $(n-1)\cdot(m-2)$ 的子问题，对于那两列继续分讨。

2.1两列只填一个：

发现是情况1，递归处理。

2.2两列填两个：

如果重叠直接就是一整块子问题，直接递归，否则是情况2。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=1e9+7;
using namespace std;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9') p=p*10+c-'0',c=getchar();return p*flg;}
int n,m,dp[3010][3010],f[3010][3010],g[3010][3010];
int dfs(int n,int m);  
int go(int n,int m){
    if(n<=0||m<=0) return 0;if(~f[n][m]) return f[n][m];if(m==1) return f[n][m]=(n<=2?1:0);
    return f[n][m]=(dfs(n-1,m-1)+go(m,n-1))*m%mod;
}
int _go(int n,int m){
    if(n<=0||m<=0) return 0;if(~g[n][m]) return g[n][m];if(m==1) return g[n][m]=(n==2?3:(n==3?2:0));if(m==2) return g[n][m]=((dfs(n-2,m-1)+go(m,n-2))*2%mod*m%mod+dfs(n-2,m-1)*m%mod+(n<=4?(n==2?1:(n==3?3:2)):0)*2%mod)%mod;
    return g[n][m]=((dfs(n-2,m-1)+go(m,n-2))*2%mod*m%mod+dfs(n-2,m-1)*m%mod+(_go(m,n-2)+dfs(n-2,m-2))*m%mod*(m-1)%mod)%mod;
}
int dfs(int n,int m){
	if(n<=0||m<=0) return 0;if(~dp[n][m]) return dp[n][m];if(2*n<m||2*m<n) return dp[n][m]=0;if(n==1||m==1) return dp[n][m]=1;
    return dp[n][m]=((dfs(n-1,m-1)+go(m,n-1))*m%mod+(dfs(n-1,m-2)+_go(m,n-1))*(m*(m-1)/2)%mod)%mod;
}
void solve(){memset(dp,-1,sizeof(dp));memset(f,-1,sizeof(f));memset(g,-1,sizeof(g));cout<<dfs(n,m);}
signed main(){
    n=read();m=read();if(2*n<m){cout<<0;return 0;}if(n==1){cout<<1;return 0;}solve();
    return 0;
}
```
