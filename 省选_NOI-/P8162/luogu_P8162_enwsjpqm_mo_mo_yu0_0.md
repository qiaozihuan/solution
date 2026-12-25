本做法思维难度偏低，比较无脑的 dp 做法。

先注意到 $n\le 500$，往 $O(N^3)$ 的做法上思考。为了方便，把 $-1$ 转化为 $+\infty$。

考虑我们已经选好了两个交集为空的子集 $S,T$，$S$ 作为协作者，$T$ 作为仅获得选票。那么我们肯定先 $S$ 再 $T$ 是最优的。同时，$S$ 内部我们把 $B$ 从小到大排序。

注意到 $T$ 子集的贡献与选择顺序无关，只和 $\sum a$ 以及 $k$ 有关。其中 $k$ 是协作者的个数。我们不妨枚举 $k$，按照 $b$ 来排序。直接设 $dp_{i,j,p}$ 表示前 $i$ 个人内选择 $j$ 个人（包括两个子集），$p$ 个协作者的方案。那么 $S$ 的贡献可以用 $p$ 算出来，$T$ 的贡献可以用 $k$ 算出来。时间复杂度 $\mathcal O(N^4)$。

题解区大部分做法是通过转化优化掉一个 $N$。这里比较无脑的是直接用算法来优化。

首先，注意到 $S,T$ 两个子集根据 $k$ 的大小单增或者单减。稍微推一下式子注意到这个是单峰的。于是我们直接三分。时间复杂度 $\mathcal O(N^3\log N)$。

接着看向数据范围，我们发现有一个 $K=N$ 的 subtask，此时我们不需要记录 $j$ 了。我们想想怎么把这个优化掉。我们优化的是选择个数，显然是可以 wqs 二分解决掉的。这个是板子。

综上，时间复杂度 $\mathcal O(N^2\log^2 N)$。可以通过本题。

::::success[code]

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace SvWf{
	
	const int N=510;
	int n,k;
	struct node{
		double a,b;
	}e[N];
	
	bool cmpa(node x,node y){
		return x.a<y.a;
	}
	bool cmpb(node x,node y){
		return x.b<y.b;
	}
	
	double f[110][110][110];
	double g[N][N];
	pair<double,int>dp[N][N];
	
	double solve3(int cnt){
		double L=-1000,R=0;
		auto check=[&](double x)->pair<double,int>{
			for(int i=0;i<N;i++)
			for(int j=0;j<N;j++)
			dp[i][j]={1000000000000000.0,0x3f3f3f3f3f3f3f3f};
			dp[0][0]={0,0};
			for(int i=1;i<=n;i++)
			for(int p=0;p<=k;p++){
				dp[i][p]=min(dp[i-1][p],dp[i][p]);
				dp[i][p]=min(dp[i][p],{dp[i-1][p].first+x+e[i].a/(cnt+1),dp[i-1][p].second+1});
				if(p)dp[i][p]=min(dp[i][p],{dp[i-1][p-1].first+x+e[i].b/p,dp[i-1][p-1].second+1});
			}
			return dp[n][cnt];
		};
		int test=35;
		while(test--){
			double addt=(L+R)/2;
			if(check(addt).second<k)R=addt;
			else L=addt;
		}
		return check(L).first-k*L;
	} 

	void main(){
		cin>>n>>k;
		for(int i=1;i<=n;i++)cin>>e[i].a>>e[i].b; 
		for(int i=1;i<=n;i++)if(e[i].b==-1)e[i].b=1000000000000;
		sort(e+1,e+n+1,cmpb); 
		int L=0,R=k;
		double ans=1000000000000.0;
		while(R-L>4){
			int mid1=(R-L)/3+L;
			int mid2=R-(R-L)/3;
			double x1=solve3(mid1);
			double x2=solve3(mid2);
			if(x1<x2)R=mid2;
			else L=mid1;
		}
		for(int i=L;i<=R;i++)ans=min(ans,solve3(i));
		cout<<fixed<<setprecision(3)<<ans<<'\n';
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	SvWf::main();
	return 0;
}
```

::::
