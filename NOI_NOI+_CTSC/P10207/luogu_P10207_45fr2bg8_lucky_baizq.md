**I.[P10207 [JOI 2024 Final] 马拉松比赛 2 / Marathon Race 2 - 洛谷](https://www.luogu.com.cn/problem/P10207)**

题意：给定 $n$ 个球，位置为 $pos_1∼pos_n$，$q$ 次询问 $x,y,t$，要求从 $x$ 走到 $y$，要走到每个球的位置上并拿起所有球，拿 $k$ 个球时速度为 $\frac{1}{k+1}$，求是否能在 $t$ 时间内到达。

数据范围：$n,q,pos_i,x,y,t≤5×10^5$。

题解：考虑怎么移动最优，发现一定是我在最后一次经过它时拿取最优，那么考虑方案就很特殊了，没有拿的一定是中间的一段，且你在左端点/右端点。

设计 DP，设 $dp_{l,r,0/1,0/1}$ 表示你没拿到的球实在 $[l,r]$ 区间内，起点在最左边/最右边，当前在 $l$ 或 $r$ 的最小花费。

时间复杂度 $O(n^2)$。

但是但是但是，$t\leq 5\times10^5$ 这里有细节，发现当你的 $n>10^3$ 时，你的最小花费就已经超过 $5\times10^5$ 了，所以 DP 复杂度 $O(t)$。

对于答案查询，根据移动最优的结论，我们最后一个拿取的一定是在 $y$ 左右两侧距离 $y$ 最近的那两个位置,直接取个最小值即可，时间复杂度 $O(q\log n)$。

Code：yyyx_ 神了，膜拜！

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=500010;
int n,m,q,s,g,t,ans,pr[N],x[N],dp[1010][1010][2][2];
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>x[i];
		pr[x[i]]++;
	}
	for(int i=1;i<=m;i++)pr[i]+=pr[i-1];
	sort(x+1,x+n+1);
	n=unique(x+1,x+n+1)-x-1;
	cin>>q;
	if(n>=1000){
		while(q--){
			cout<<"No\n"; 
		}
		return 0;
	}
	memset(dp,0x3f,sizeof(dp));
	dp[1][n][0][0]=dp[1][n][1][1]=0;
	for(int len=n-1;len;len--){
		for(int l=1;l<=n-len+1;l++){
			int r=l+len-1;
			int s=pr[x[l]-1]+pr[m]-pr[x[r]]+1;
			for(int o:{0,1})
			dp[l][r][o][0]=min(dp[l-1][r][o][0]+s*(x[l]-x[l-1]),dp[l][r+1][o][1]+s*(x[r+1]-x[l])),
			dp[l][r][o][1]=min(dp[l][r+1][o][1]+s*(x[r+1]-x[r]),dp[l-1][r][o][0]+s*(x[r]-x[l-1]));
		}
	}
	while(q--){
		cin>>s>>g>>t;
		int l=upper_bound(x+1,x+n+1,g)-x-1;
		int ans=min(dp[l][l][0][0]+(g-x[l])*(pr[m]+1)+(abs(s-x[1])),dp[l][l][1][0]+(g-x[l])*(pr[m]+1)+(abs(x[pr[m]]-s)));
		++l;int Ans=min(dp[l][l][0][0]+(x[l]-g)*(pr[m]+1)+(abs(s-x[1])),dp[l][l][1][0]+(x[l]-g)*(pr[m]+1)+(abs(x[pr[m]]-s)));
//		cout<<l<<" "<<min(ans,Ans)<<endl;
		if(t>=pr[m]+min(ans,Ans))cout<<"Yes\n";
		else cout<<"No\n";
	}
	return 0; 
}
```
