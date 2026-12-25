一道区间 dp。

令 $dp_{i,j}$ 表示给区间 $[i,j]$ 染色的最小步数，所以 $dp_{i,i}$ 显然等于 $1$。那么当 $i<j$ 时：

- 当左端点 $i$ 的颜色和右端点 $j$ 的颜色相同时，也就是 $[i,j]$ 被完全覆盖，那么答案很明显是 $[i,j-1]$ 与 $[i+1,j]$ 中的最小值（有种线段树的感觉），即两段相交部分的最小值（因为不相交的话可能得不出正确答案）。
- 当左端点 $i$ 的颜色和右端点 $j$ 的颜色不同，也就是$[i,j]$ 没有被完全覆盖，那么说明 $[i,j]$ 覆盖了不止一次，那么就枚举 $[i,j]$ 里面的每一个点 $k$，答案就为 $dp_{i,j}$ 与 $dp_{i,k}+dp_{k+1,j}$ 中的最小值。

那么最终答案就为每一个 $[i,i+n-1]$ 的最小值。

可以根据代码理解。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+15,M=1e3+15;

char col[N];
int dp[M][M];

signed main(){
	scanf("%s",col+1);
	int lent=strlen(col+1);
	memset(dp,0x3f,sizeof dp);//记得初始化
	for(int len=1;len<=lent;++len){
		for(int l=1;l+len-1<=lent;++l){
			int r=l+len-1;
			if(len==1){
				dp[l][l]=1;
				continue;
			}
			if(col[l]==col[r]) dp[l][r]=min(dp[l+1][r],dp[l][r-1]);
			for(int k=l;k<=r;++k){
				dp[l][r]=min(dp[l][r],dp[l][k]+dp[k+1][r]);
			}
		}
	}//区间 dp
	int minn=0x3f3f3f;
	for(int i=1;i<=lent;++i){
		minn=min(minn,dp[i][i+lent-1]);
	}
	printf("%lld\n",minn);
	return  0;
}
```
