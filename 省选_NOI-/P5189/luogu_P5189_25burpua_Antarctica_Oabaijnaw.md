重做祖玛手搓了一个慢如蜗牛的 $O(n^3k^2V)$ 做法（其中 $n,k$ 同题目定义，$V$ 为颜色种类数），不过跑不满可以艹过去。

一眼区间 dp。定义 $dp_{l,r,j,col}$ 表示消区间 $[l,r]$，最后剩下 $j$ 个颜色为 $col$ 的弹珠，需要加多少弹珠。如果能消完则 $j,col$ 都是 $0$。转移时对于 $[l,r]$ 枚举 $k\in[l,r)$。首先如果 $[l,k]$ 和 $[k+1,r]$ 都能消完则有 $dp_{l,r,0,0}\leftarrow dp_{l,k,0,0}+dp_{k+1,r,0,0}$。然后如果一侧能消完，另一侧不能消完就可以继承其中未消完的一侧，则有 $dp_{l,r,j,col}\leftarrow \min(dp_{l,k,j,col}+dp_{k+1,r,0,0},dp_{l,k,0,0}+dp_{k+1,r,j,col})$。最后如果 $[l,k]$ 和 $[k+1,r]$ 剩下的弹珠同色就可以合并。枚举 $j1,j2$，若 $j1+j2<k$ 则有 $dp_{l,r,j1+j2,col}\leftarrow dp_{l,k,j1,col}+dp_{k+1,r,j2,col}$，否则 $dp_{l,r,0,0}\leftarrow dp_{l,k,j1,col}+dp_{k+1,r,j2,col}$。然后就做完了，答案就是 $dp_{1,n,0,0}$。

注意 $n,V$ 不同！不能把 $V$ 当成 $n$ 不然就喜提 80 pts 了。

难怪能降青，既古老数据又水。

注意 QOJ 上内存只开 32 MB 得用 short 卡空间。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
const short inf=10000;
short n,k,c[105];
short dp[105][105][10][105];
int main(){
	cin>>n>>k;
	for(int l=1;l<=n;l++){
		for(int r=1;r<=n;r++){
			for(int j=0;j<k;j++){
				for(int tp=0;tp<=100;tp++)dp[l][r][j][tp]=inf;
			}
		} 
	}
	for(short i=1;i<=n;i++){
		cin>>c[i];
		dp[i][i][1][c[i]]=0;
		for(short j=2;j<k;j++)dp[i][i][j][c[i]]=j-1;
		dp[i][i][0][0]=k-1;
	}
	for(short len=2;len<=n;len++){
		for(short l=1;l+len-1<=n;l++){
			short r=l+len-1;
			for(short x=l;x<r;x++){
				dp[l][r][0][0]=min(dp[l][r][0][0],(short)(dp[l][x][0][0]+dp[x+1][r][0][0]));
				for(short tp=1;tp<=100;tp++){
					for(short j1=1;j1<k;j1++){
						if(dp[l][x][j1][tp]>=inf)continue;
						dp[l][r][j1][tp]=min(dp[l][r][j1][tp],(short)(dp[l][x][j1][tp]+dp[x+1][r][0][0]));
					}
					for(short j2=1;j2<k;j2++){
						if(dp[x+1][r][j2][tp]>=inf)continue;
						dp[l][r][j2][tp]=min(dp[l][r][j2][tp],(short)(dp[l][x][0][0]+dp[x+1][r][j2][tp]));
					}
					for(short j1=0;j1<k;j1++){
						if(dp[l][x][j1][tp]>=inf)continue;
						for(short j2=0;j2<k;j2++){
							if(dp[x+1][r][j2][tp]>=inf)continue;
							if(j1+j2>=k)dp[l][r][0][0]=min(dp[l][r][0][0],(short)(dp[l][x][j1][tp]+dp[x+1][r][j2][tp]));
							else dp[l][r][j1+j2][tp]=min(dp[l][r][j1+j2][tp],(short)(dp[l][x][j1][tp]+dp[x+1][r][j2][tp])); 
						}
					}
				}
			}
		}
	}
	cout<<dp[1][n][0][0];
}
```
