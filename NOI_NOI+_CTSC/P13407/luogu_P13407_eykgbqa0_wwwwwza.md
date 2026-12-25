如果栈顶的字母等于现在要印的字母，对于这个栈不做处理，这是显然的，所以栈内不存在形如 `AA` 的字母段。

如果现在要印的字母为 `A`，栈顶为 `B`，次栈顶为 `A`，发现将 `A` 压入栈是不优的，用归纳法可以证明。所以栈内不存在形如 `ABA` 的字母段。

综上栈只能是形如 `ABCABCABCA...` 的字母段，长度也不大于 $n$，直接 DP 即可，时间复杂度 $O(Tn^2)$。

需要稍微优化一下常数才能过。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=7e3+5,inf=0x3f3f3f3f;
int t,a[N],dp[2][N][6],s[6][3]={{0,1,2},{0,2,1},{1,0,2},{1,2,0},{2,0,1},{2,1,0}};
char ch[N];
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >>t;
	for(int i=1;i<=t;i++){
		cin >>ch+1;
		int n=strlen(ch+1),ans=inf;
		for(int i=1;i<=n;i++)a[i]=ch[i]-'A';
		for(int j=0;j<=n;j++)for(int k=0;k<6;k++)dp[0][j][k]=dp[1][j][k]=inf;
		for(int k=0;k<6;k++)dp[0][0][k]=0;
		for(int i=1;i<=n;i++){
			for(int j=0;j<=i;j++)for(int k=0;k<6;k++)dp[i&1][j][k]=inf;
			for(int j=1;j<=i;j++)for(int k=0;k<6;k++){
				if(s[k][(j-1)%3]!=a[i])continue;
				dp[i&1][j][k]=min(dp[i&1][j][k],dp[(i&1)^1][j][k]);
				if(j-2>=0)dp[i&1][j][k]=min(dp[i&1][j][k],dp[(i&1)^1][j-2][k]+2);
				if(j-1>=0)dp[i&1][j][k]=min(dp[i&1][j][k],dp[(i&1)^1][j-1][k]+1);
				if(j+1<=i)dp[i&1][j][k]=min(dp[i&1][j][k],dp[(i&1)^1][j+1][k]+1);
				if(j+2<=i)dp[i&1][j][k]=min(dp[i&1][j][k],dp[(i&1)^1][j+2][k]+2);
			}
			dp[i&1][1][0]=dp[i&1][1][1]=min(dp[i&1][1][0],dp[i&1][1][1]);
			dp[i&1][1][2]=dp[i&1][1][3]=min(dp[i&1][1][2],dp[i&1][1][3]);
			dp[i&1][1][4]=dp[i&1][1][5]=min(dp[i&1][1][4],dp[i&1][1][5]);
		}
		for(int j=0;j<=n;j++)for(int k=0;k<6;k++)ans=min(ans,dp[n&1][j][k]+j);
		cout <<"Case #"<<i<<": "<<ans+n<<"\n";
	}
	return 0;
}

```
