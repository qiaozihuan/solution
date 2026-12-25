模拟赛 T4 弱化版。


#### 思路分析


考虑刻画形态，不难发现是一个点经过往左往右跳 $\le k $ 步到达目标点的样子，但是好像没法直接做。


我们设目标点为 $p$，则左边有一些点直接连到 $p$，右边也是，并且左右两边不交叉，把直连到 $p$ 的点画出来分成若干个区间，则易得区间的点一定不会连边跳出区间，这种形态让我们想到区间 dp。

进一步分析性质，我们发现若两个点 $x<y$，则它们一定不会说 $x$ 到右端点而 $y$ 到左端点，这比较好证，那么中间那些区间就可以枚举分界点转移，这样不难设 $dp_{l,r,k}$ 为区间 $[l,r]$ 到 $l-1/r+1$ 的距离均 $\le k$ 的权值最小和，进一步有 $f_{l,r,k}$ 和 $g_{l,r,k}$ 为只能到左/右端点的答案，转移易，总时间复杂度是 $\mathcal{O}(n^4)$ 的。

注意到平方权值满足区间四边形不等式，故可以做到 $\mathcal{O}(n^3)$。


#### 完整代码

给出 $\mathcal{O}(n^4)$ 的。

```cpp
#include<bits/stdc++.h>
#include <ctime>
using namespace std;
#define int long long
#define ull unsigned long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=130;
const int M=2010; 
const int mod=998244353;
const int inf=1e18;
int c,t,n;
int x[N];
int dp[N][N][N];//两边都能到 
int f[N][N][N];//左边能到
int g[N][N][N];//右边能到 
int ff[N][N][N],gg[N][N][N];
void answer(vector<long long> Ans);
void stations(vector<signed> X){
	n=(int)X.size();
	F(i,1,n) x[i]=X[i-1];
	F(i,1,n) cin>>x[i];
	x[0]=-1000000000;
	x[n+1]=1000000000;
	sort(x+1,x+1+n);
	F(i,1,n) F(j,1,n) F(k,0,n) dp[i][j][k]=f[i][j][k]=g[i][j][k]=gg[i][j][k]=ff[i][j][k]=inf;
	F(i,1,n){
		F(j,0,n) dp[i][i-1][j]=f[i][i-1][j]=g[i][i-1][j]=gg[i][i-1][j]=ff[i][i-1][j]=0;
	}
	F(len,1,n){
		F(i,1,n){
			int j=i+len-1;
			if (j>n) break;
			F(k,1,n){
				g[i][j][k]=min(g[i][j][k],ff[i+1][j][k-1]+(x[j+1]-x[i])*(x[j+1]-x[i]));
				F(p,i,j+1){
					g[i][j][k]=min(g[i][j][k],g[p][j][k]+dp[i+1][p-1][k-1]+(x[j+1]-x[i])*(x[j+1]-x[i]));
				}
				F(p,i,j+1) gg[i][j][k]=min(gg[i][j][k],g[p][j][k]+gg[i][p-1][k-1]);
			} 
			F(k,1,n){
				f[i][j][k]=min(f[i][j][k],gg[i][j-1][k-1]+(x[j]-x[i-1])*(x[j]-x[i-1]));
				F(p,i-1,j){
				f[i][j][k]=min(f[i][j][k],f[i][p][k]+dp[p+1][j-1][k-1]+(x[j]-x[i-1])*(x[j]-x[i-1]));
				}
				F(p,i-1,j) ff[i][j][k]=min(ff[i][j][k],f[i][p][k]+ff[p+1][j][k-1]);
			}
			F(k,1,n){
				F(p,i-1,j){
					dp[i][j][k]=min(dp[i][j][k],ff[i][p][k]+gg[p+1][j][k]);
				}
			}
		}
	}
	vector<int>fans;
	F(k,1,n-1){
		int ans=inf;
		F(p,1,n){
			ans=min(ans,gg[1][p-1][k]+ff[p+1][n][k]);
		}
		fans.pu(ans);
	}
	answer(fans);
}

```
