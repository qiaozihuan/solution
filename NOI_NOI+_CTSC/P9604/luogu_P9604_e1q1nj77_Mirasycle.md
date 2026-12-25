首先肯定是预处理出每一辆车在每个站点的到达时间，直接按照题目里面的描述模拟一遍即可。

把每个车在每个站点的到达时间看成一个状态，注意到备用车第一次被前方慢车拦截后的状态只有 $O(nm)$ 种，可以直接 dp 预处理每种状态的完结时间。

现在问题就来到了我们如何快速找到备用车第一次被拦截所对应的状态。

先去除比备用车快的车，这些车显然是无影响的。然后直接用到达时间的排名来刻画这个过程。注意到由于去掉了快车，所以备用车是最快的，它的时间排名只有可能上升不可能下降。一旦上升就意味着需要遇到阻拦。我们直接对于这个过程进行二分，就可以轻松找到分界点。

二分之后可以 $O(1)$ 进行判定，不需要再二分出排名，因为我们可以预处理出 $rk_{i,j}$ 表达第 $i$ 个站点排名为 $j$ 的信息，由于备用车排名不变，只需要和固定第二维度的 $rk$ 数组比对一下就行了。

时间复杂度 $O(mn\log n+Q\log n)$。


```cpp
//#include "overtaking.h"
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
typedef vector<int> vi;
const int maxn=1e3+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
ll dp[maxn][maxn],t[maxn][maxn],e[maxn][maxn],v0;
ll tim[maxn][maxn],X0;
int s[maxn],v[maxn],p[maxn][maxn],n,m;
bool cmp(int x,int y){ return t[x][0]<t[y][0]; }
bool cmp2(int x,int y){ return (t[X0][x]<t[X0][y])||(t[X0][x]==t[X0][y]&&v[x]<v[y]); }
pair<int,int> find(int x,int y,ll Y){
	int l=x,r=m;
	while(l<r){
		int mid=(l+r+1)>>1;
		if(tim[mid][y]<Y+1ll*(s[mid]-s[x])*v0) l=mid;
		else r=mid-1;
	}
	if(l==m) return mp(-1,-1);
	return mp(l+1,y);
}
void solve(int x){
	for(int i=1;i<=n;i++) p[x][i]=i;
	X0=x; sort(p[x]+1,p[x]+1+n,cmp2);
	for(int i=1;i<=n;i++) tim[x][i]=t[x][p[x][i]];
}
void init(int L,int N,vector<ll> T,vi W,int X,int M,vi S){
	v0=X; n=N; m=M-1; int tot=0;
	for(int i=1;i<=n;i++)
		if(W[i-1]>v0) t[0][++tot]=T[i-1],v[tot]=W[i-1];
	n=tot; solve(0);
	for(int i=0;i<=m;i++) s[i]=S[i];
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++)
			e[i][j]=t[i-1][j]+1ll*(s[i]-s[i-1])*v[j];
		ll mx=0;
		for(int j=1;j<=n;j++) t[i][p[i-1][j]]=max(mx,e[i][p[i-1][j]]),mx=max(mx,t[i][p[i-1][j]]);
		solve(i);
	}
	for(int i=1;i<=n;i++) dp[m][i]=tim[m][i];
	for(int i=m-1;i>=1;i--){
		for(int j=1;j<=n;j++){
			int k=lower_bound(tim[i]+1,tim[i]+1+n,tim[i][j])-tim[i]-1;
			if(!k){ dp[i][j]=tim[i][j]+1ll*(s[m]-s[i])*v0; continue; }
			pair<int,int> z=find(i,k,tim[i][j]);
			if(z.fi<0) dp[i][j]=tim[i][j]+1ll*(s[m]-s[i])*v0;
			else dp[i][j]=dp[z.fi][z.se];
		}
	}
	return ;
}
ll arrival_time(ll Y){
	int k=lower_bound(tim[0]+1,tim[0]+1+n,Y)-tim[0]-1;
	if(!k) return Y+1ll*s[m]*v0;
	pair<int,int> z=find(0,k,Y);
	if(z.fi<0) return Y+1ll*s[m]*v0;
	else return dp[z.fi][z.se];
}
```
