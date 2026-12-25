好题。

## 题目分析

不妨把整个过程看成一条折线。

那么一个点计入答案有四种情况：

+ 往上。

+ 往下。

+ 往下转往上。

+ 往上转往下。

需要注意的是，后面两种可能会取到多次。

然后对于这种折线最优化/计数，就可以愉快地扫描线然后连续段或者线头你想咋叫都行 dp 了。

具体地，记 $dp_{i,j}$ 表示用了 $i \sim n+1$ 的点，目前共有 $j$ 个连续段。记 $a_i$，$b_i$，$c_i$，$d_i$ 分别表示四种情况的代价，转移为：

$$
dp_{i,j} \gets dp_{i+1,j} + (2j+1)*T + a_i
$$

$$
dp_{i,j} \gets dp_{i+1,j} + (2j+1)*T + b_i (j \neq 0)
$$

$$
dp_{i,j+k} \gets dp_{i+1,j} + (2j+1)*T + k c_i (k>0,j+k \le n)
$$

$$
dp_{i,j-k} \gets dp_{i+1,j} + (2j+1)*T + k d_i (k>0,j-k \ge 0)
$$

这样是 $O(n^3)$ 的。

注意到下面两个式子可以用类似完全背包的方法优化，瞎搞一下就好了。$O(n^2)$。

## Code

```cpp
#include<bits/stdc++.h>
bool Mst;
using namespace std;
using ll=long long;
using ld=long double;
#define int ll
using pii=pair<int,int>;
inline void chkmin(int &x,int y)
{
	x=min(x,y);
}
const int N=3e3+5,inf=1e18;
int dp[N][N][2],uu[N],ud[N],v[N],w[N]; // continue(up) continue(down) close open
bool Med;
signed main()
{
//	cerr<<"Memory Size: "<<abs((&Med)-(&Mst))/1024.0/1024<<" MB\n";
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
	int n,t;
	cin>>n>>t;
	for(int i=1,a,b,c,d;i<=n;i++) cin>>a>>b>>c>>d,uu[i]=a+b,ud[i]=c+d,v[i]=c+b,w[i]=a+d;
	for(int i=1;i<=n+1;i++) for(int j=0;j<=n;j++) dp[i][j][1]=dp[i][j][0]=inf;
	dp[n+1][0][1]=0;
	for(int i=n;i>=1;i--)
	{
		for(int j=0;j<=n;j++)
		{
			int val=min(dp[i+1][j][1],dp[i+1][j][0])+(2*j+1)*t;
			chkmin(dp[i][j][1],val+uu[i]);
			if(j) chkmin(dp[i][j][1],val+ud[i]);
			chkmin(dp[i][j+1][0],val+w[i]);
			if(j) chkmin(dp[i][j-1][0],val+v[i]);
		}
		for(int j=n;j>=1;j--) chkmin(dp[i][j-1][0],dp[i][j][0]+v[i]);
		for(int j=0;j<=n;j++) chkmin(dp[i][j+1][0],dp[i][j][0]+w[i]);
	}
	cout<<min(dp[1][0][0],dp[1][0][1])+t<<"\n";
	return 0;
}
```
