如果你想到枚举平民去打架还是种地，那么你就想偏了。

考虑枚举贵族管打架还是种地。

你可能会说：这样时间不是 $\Theta(2^{2^{n-1}})$ 的吗？这样能过吗？

我们发现，每一个平民只会影响他上边的 $n-1$ 个贵族，我们不需要枚举完所有的贵族再计算，每次只用枚举一条国王到平民的路径。这样，时间复杂度是比较优秀的。

然后，怎么计算贡献呢？

考虑背包。

定义 $dp_{i,j}$ 表示 $i$ 的子树内有 $j$ 个平民去打架的最大贡献。

如果 $i$ 是平民，贡献直接算。

如果 $i$ 是贵族，那么有转移：$dp_{i,j}\gets\max\limits_{k=0}^j(dp_{2i,k}+dp_{2i+1,j-k})$。

然后，加一个小优化：我们发现，$i$ 的子树内的平民数不会很多，所以转移的时候可以和 $i$ 子树内的平民数取 min。

吐槽一句：这题的样例是真的【数据删除】，错了一大堆地方还能过……

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,w[1055][15],f[1055][15],dp[1055][1055];
bool l[15];
void dfs(int x,int dep){
	if(dep==n){
		int s0=0,s1=0;
		for(int i=1;i<n;i++){
			if(l[dep-i]==0)s0+=w[x][i];
			else s1+=f[x][i];
		}
		dp[x][1]=s0,dp[x][0]=s1;
		return;
	}
	for(int i=0;i<=min((1<<(n-dep)),m);i++)dp[x][i]=0;
	l[dep]=1;
	dfs(x*2,dep+1);
	dfs(x*2+1,dep+1);
	for(int le=0;le<=min((1<<(n-dep-1)),m);le++)
		for(int ri=0;ri<=min((1<<(n-dep-1)),m);ri++)
			dp[x][le+ri]=max(dp[x][le+ri],dp[x*2][le]+dp[x*2+1][ri]);
	l[dep]=0;
	dfs(x*2,dep+1);
	dfs(x*2+1,dep+1);
	for(int le=0;le<=min((1<<(n-dep-1)),m);le++)
		for(int ri=0;ri<=min((1<<(n-dep-1)),m);ri++)
			dp[x][le+ri]=max(dp[x][le+ri],dp[x*2][le]+dp[x*2+1][ri]);
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=(1<<(n-1));i++)
		for(int j=1;j<n;j++)
			cin>>w[(1<<(n-1))-1+i][j];
	for(int i=1;i<=(1<<(n-1));i++)
		for(int j=1;j<n;j++)
			cin>>f[(1<<(n-1))-1+i][j];
	dfs(1,1);
	int ans=0;
	for(int i=0;i<=m;i++)ans=max(ans,dp[1][i]);
	cout<<ans;
	return 0;
}
```
