看完题发现是凸多边形。

考虑对于每一行拆成一个区间，那么你发现对于两端不能先缩小在扩大。

考虑 $dp_{i,l,r,0\sim 3}$ 表示前 $i$ 行选择了 $l\sim r$ 这一区间。后记状态为左边右边扩大减小两两组合。

这个东西是 $ O(n^5)$，二维前缀和可以做到 $O(n^3)$。

对于转移，考虑在不同状态之间建有向关系即可。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=155;
const int MOD=1e9+7;
int n;
char ch[N][N];
bool g[N][N][N];
int dp[N][N][N][4];
int sum[N][N][N][4];
int query(int i,int k,int l1,int r1,int l2,int r2){
	if(l1>r1||l2>r2)return 0;
	return (sum[i][r1][r2][k]-sum[i][l1-1][r2][k]-sum[i][r1][l2-1][k]+sum[i][l1-1][l2-1][k]+MOD*2)%MOD;
}
void solve(){
	cin>>n;
	for(int i=1;i<=n;i++)
	for(int j=1;j<=n;j++)
	cin>>ch[i][j];
	for(int i=1;i<=n;i++)
	for(int l=1;l<=n;l++)
	for(int r=l;r<=n;r++)
	{
		if(l==r)g[i][l][r]=(ch[i][l]=='G');
		else g[i][l][r]=(ch[i][r]=='G'&&g[i][l][r-1]);
	}
	for(int l=1;l<=n;l++)
	for(int r=1;r<=n;r++)
	dp[1][l][r][0]=g[1][l][r];
	for(int i=1;i<=n;i++){
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				if(!g[i][l][r])continue;
				dp[i][l][r][0]=query(i-1,0,l,r,l,r)+1;
				dp[i][l][r][1]=(query(i-1,0,1,l-1,l,r)+query(i-1,1,1,l,l,r))%MOD;
				dp[i][l][r][2]=(query(i-1,0,l,r,r+1,n)+query(i-1,2,l,r,r,n))%MOD;
				dp[i][l][r][3]=(query(i-1,0,1,l-1,r+1,n)+query(i-1,1,1,l,r+1,n)+query(i-1,2,1,l-1,r,n)+query(i-1,3,1,l,r,n))%MOD;
			}
		}
		for(int k=0;k<=3;k++){
			for(int l=1;l<=n;l++)
			for(int r=1;r<=n;r++)
			sum[i][l][r][k]=(sum[i][l-1][r][k]+sum[i][l][r-1][k]-sum[i][l-1][r-1][k]+dp[i][l][r][k]+MOD)%MOD;
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++)
	for(int l=1;l<=n;l++)
	for(int r=1;r<=n;r++)
	for(int k=0;k<=3;k++)
	ans=(ans+dp[i][l][r][k])%MOD;
	cout<<ans;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	solve();
}
```
