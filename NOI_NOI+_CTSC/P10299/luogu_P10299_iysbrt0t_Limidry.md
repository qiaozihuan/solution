### 题意

将一个 $2\times n$ 的网格分为尽量多的连通块，使得每个连通块的平均值相等。

### 分析

不难发现小性质：所有数的平均值与各连通块的平均值相等。

将所有数都减去平均之后，问题变为让连通块的和为 0。

考虑 $dp_{i,0/1}$ 表示第 $i$ 列，第 $0/1$ 行所在的连通块和不一定为 $0$ 时的答案。定义 $j$ 为当前所在的行，$sum_{i,0/1}$ 表示第 $0/1$ 行第 $i$ 列时的前缀和。

转移可以分为几类：

1. 将第 $i$ 列两个格子都放入先前的连通块。即 $dp_{i,j}=\max(dp_{i-1,0},dp_{i-1,1})$

2. 另外一行末尾取一列作为连通块使得其和为 $0$。（如下图黄色部分）此时这一行末尾所在连通块的和不一定为 $0$。即 $dp_{i,j}=\max\limits_{l<i,sum_{l,1-j}=sum_{i,1-j}}(dp_{l,j}+1)$![就像这样](https://cdn.luogu.com.cn/upload/image_hosting/xz9610sp.png)

3. 在另外一行末尾取一段和此前的一个不一定合法连通块拼接在一起使得其和为 $0$。由于此前的连通块已经合法，所以此时的转移条件为 $sum_{r,j}+sum_{i,1-j}=0$。即 $dp_{i,j}=\max\limits_{r_i,sum_{r,j}+sum_{i,1-j}=0}(dp_{r,1-j}+1)$。![](https://cdn.luogu.com.cn/upload/image_hosting/a3bhxz6m.png)

4. 若此时两个连通块均合法，则说明原本不确定是 $0$ 的连通块现在是 $0$，即前 $i$ 列全部合法，也就是 $sum_{i,0}+sum_{i,1}=0$。此时需要将 $dp_{i,j}$ 修改为 $\max(dp_{i,0},dp_{i,1}) +1$。

此时的时间复杂度是 $O(n^2)$ 的，使用 `map` 记录 $l$ 和 $r$ 可以优化至 $O(n \log n)$。

### 代码

注释部分是平方做法。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=1e9;
int n,avg=0;
int t[200010][2],sum[200010][2],dp[200010][2];
struct data{int s;inline data(){s=-inf;}};
map<int,data>mp0,mp1,pm0,pm1;
signed main(){
//	freopen("sweet.in","r",stdin);
//	freopen("sweet.out","w",stdout);
	scanf("%lld",&n);
	for(int i=0;i<=1;i++)
		for(int j=1;j<=n;j++){
			scanf("%lld",&t[j][i]);
			avg+=t[j][i];
			t[j][i]*=2*n;
		}
//	avg/=(2*n);
	for(int i=0;i<=1;i++)
		for(int j=1;j<=n;j++){
			t[j][i]-=avg;
			sum[j][i]=sum[j-1][i]+t[j][i];
		}
//	printf("%lld\n",mp0[114]);
	for(int i=1;i<=n;i++){
		mp0[sum[i-1][0]].s=max(dp[i-1][1],mp0[sum[i-1][0]].s);
		mp1[sum[i-1][1]].s=max(dp[i-1][0],mp1[sum[i-1][1]].s);
		
		pm0[sum[i-1][1]].s=max(dp[i-1][0],pm0[sum[i-1][1]].s);
		pm1[sum[i-1][0]].s=max(dp[i-1][1],pm1[sum[i-1][0]].s);
		
		dp[i][0]=dp[i][1]=max(dp[i-1][0],dp[i-1][1]);
//		for(int j=0;j<i;j++)
//			for(int o=0;o<=1;o++)
//				if(sum[j][1-o]==sum[i][1-o])
//					dp[i][o]=max(dp[i][o],dp[j][o]+1);
		dp[i][0]=max(dp[i][0],mp1[sum[i][1]].s+1);
		dp[i][1]=max(dp[i][1],mp0[sum[i][0]].s+1);
//		for(int j=0;j<i;j++)
//			for(int o=0;o<=1;o++)
//				if(sum[i][1-o]+sum[j][o]==0)
//					dp[i][o]=max(dp[i][o],dp[j][1-o]+1);
		dp[i][0]=max(dp[i][0],pm1[-sum[i][1]].s+1);
		dp[i][1]=max(dp[i][1],pm0[-sum[i][0]].s+1);
		if(sum[i][0]+sum[i][1]==0)
			dp[i][0]=dp[i][1]=max(dp[i][0],dp[i][1])+1;
//	printf("%d %d\n",dp[i][0],dp[i][1]);
	}
	printf("%lld",max(dp[n][0],dp[n][1]));
	return 0;
}	
```
