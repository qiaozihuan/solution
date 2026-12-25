[双倍经验（单向）](https://www.luogu.com.cn/problem/CF273D)。

条件 3,4 是可以转化的，子集左右两边必须是凸的，即左端点的纵坐标单调不升后单调不降，右端点相反。

我们就可以 dp 了，记 $f_{i,j,k,l,m}$ 为第 $i$ 行，上一行为区间 $[j,k]$，左区间单调不升还是不降，右端点单调不降还是单调不升。

我们就可以直接枚举这一行的区间并计算贡献，可以写 $O(N^5)$ 的一个做法。但在你有一定把握这个状态是正确的时，不建议写 $O(N^5)$ 做法的，因为它和正解细节比较多。

考虑使用前缀和优化，因为每次加和都是对 $j,k$ 一个固定范围，在考虑范围时一定要记住区间和上一个一定要相交。

还有就是每行都能当作 $dp$ 开头，每行也都能当作结尾，写的时候注意一下。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int n;
char a[155][155];
int dp[155][155][155][2][2];
int he[155][155][155][2][2];
const int mod=1e9+7;
void lu(int &m){
	m%=mod;
	if(m<0)m+=mod;
}
void ycl(int i){
	for(int j=0;j<=1;j++){
		for(int k=0;k<=1;k++){
			for(int l=1;l<=n;l++){
				for(int m=1;m<=n;m++){
					he[i][l][m][j][k]=he[i][l-1][m][j][k]+he[i][l][m-1][j][k]-he[i][l-1][m-1][j][k]+dp[i][l][m][j][k];
					lu(he[i][l][m][j][k]);
				} 
			}
		}
	}
}
int query(int i,int j,int k,int x1,int x2,int y1,int y2){
	int l=he[i][x2][y2][j][k]-he[i][x1-1][y2][j][k]-he[i][x2][y1-1][j][k]+he[i][x1-1][y1-1][j][k];
	lu(l);
	return l; 
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
//	freopen("balanced.in","r",stdin);
//	freopen("balanced.out","w",stdout);
	cin>>n;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)cin>>a[i][j];
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
			if(a[1][j]=='.')break;
			dp[1][i][j][0][0]=1;
		}
	}
	ycl(1);
	for(int i=2;i<=n;i++){
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				if(a[i][r]=='.')break;//合法区间
				dp[i][l][r][0][0]=query(i-1,0,0,l,n,1,r)+1;/*每行都能当作开头*/lu(dp[i][l][r][0][0]); 
				dp[i][l][r][0][1]=query(i-1,0,0,l,r,r+1,n)+query(i-1,0,1,l,r,r,n);lu(dp[i][l][r][0][1]);
				dp[i][l][r][1][0]=query(i-1,0,0,1,l-1,l,r)+query(i-1,1,0,1,l,l,r);lu(dp[i][l][r][1][0]);
				dp[i][l][r][1][1]=query(i-1,0,0,1,l-1,r+1,n)+query(i-1,1,0,1,l,r+1,n)+query(i-1,0,1,1,l-1,r,n)+query(i-1,1,1,1,l,r,n);lu(dp[i][l][r][1][1]);
			}
		}
		ycl(i);
	}
	int ans=0;
	for(int ll=1;ll<=n;ll++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				for(int k=0;k<=1;k++){
					for(int l=0;l<=1;l++){
						ans+=dp[ll][i][j][k][l];
						lu(ans);
					}
				}
			}
		}
	}
	
	cout<<ans;
	return 0;
}
```
总复杂度 $O(N^3)$。
