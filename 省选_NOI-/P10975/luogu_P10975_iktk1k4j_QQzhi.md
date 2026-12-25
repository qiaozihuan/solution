### 详尽分析
状压动规，不熟悉则可先做下板子[P2704 [NOI2001] 炮兵阵地](https://www.luogu.com.cn/problem/P2704)，关于本类题目可自行搜索了解插头动规。

我们用 $dp_{i,j}$ 表示第 $i$ 排状态为 $j$ 时的方案数，其中 $j$ 每一位记录每列下方边框是否完整，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/zid3uwc8.png)

可知上下`0 1`即构成竖砖，排除竖砖后横排`1 1`即构成横砖。

转移时，要排除以下状态：

1. （跨行嵌合）上下均为`0 0`，即非法放置的竖上半砖。
2. （行内嵌合）排除竖的上下半砖后，连续的横半砖的数量为奇数，即非法放置的横上半砖。

![](https://cdn.luogu.com.cn/upload/image_hosting/u1gha1oa.png)

动规部分判断状态合法后，统计转移即可。
### 代码
优化：`ans` 记忆结果以支持多次查询，翻转地面使 $n\ge m$ 以合并镜像情况。
```cpp
#include <cstdio>
#include <cstring>
#define w (1<<m)
int n,m;
long long dp[11][1<<11],ans[12][12];
bool chk(int a,int b){
	if ((~a)&(~b)&(w-1))return 0;//判断非法竖半砖
	bool cnt=0;
	for (int i=0;i<m;i++){
		if ((~b)&1||(~a)&1){//竖半砖处对横半砖连续段进行结算
			if (cnt)
				return 0;//判断非法横半砖
			else
				cnt=0;
		}else{
			cnt=!cnt;//奇偶反转
		}
		a>>=1,b>>=1;
	}
	return !cnt;
}
void solve(){
	memset(dp,0,sizeof(dp));
	for (int i=0;i<w;i++)
		dp[0][i]=chk(w-1,i);//第一排上方视为完整的边界
	for (int i=1;i<n;i++)
		for (int j=0;j<w;j++)
			for (int k=0;k<w;k++)
					dp[i][k]+=chk(j,k)*dp[i-1][j];
	printf("%lld\n",ans[n][m]=dp[n-1][w-1]);//最后一排下方应为完整的边界
}
int main(){
	memset(ans,-1,sizeof(ans));
	while(scanf("%d%d",&n,&m),n){
		if (n<m)
			n^=m,m^=n,n^=m;
		if (ans[n][m]==-1)
			solve();
		else
			printf("%lld\n",ans[n][m]);
	}
}
```
