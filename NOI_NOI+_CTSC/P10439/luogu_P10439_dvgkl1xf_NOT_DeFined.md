神仙题。

涉及到贪心，dp，离线技巧，根号分治。

首先我们对单步移动进行分析：单步移动确定起点后一定走到结束时间最小的好，证明考虑反证，若有更大的，可以走到最小的然后原地不动，这样不会变劣。

然后我们发现单步移动是一个很容易合并的东西，所以我们可以倍增。

常规思路是设 $f_{i,j}$ 表示从 $i$ 点出发走 $2^j$ 步的最小代价，但是发现这样不好合并，因为你无法确定具体的航班。

那我们修改状态为 $f_{i,j}$ 表示从第 $i$ 条**边**的起点出发，跳 $2^j$ 步，并且我们**确定了再跳下一步要走哪条边**时的最小代价，同时设 $nxt_{i,j}$ 表示这条边的编号来辅助合并，这样合并是容易的。

$f_{i,0}$ 的求解就考虑对一个点的所有航班按到达时间排序，然后跑一个双指针状物维护。

处理询问时我们先跳到 $r-1$ 号点，此时 $r-1$ 到 $r$ 的边已经确定，在加上这条边的贡献即可。

此时我们做到了单次询问复杂度 $\operatorname O(m_{l}\log n)$，但是当 $m_l$ 每次都特别大时肯定过不了。

考虑根号分治。

我们按界限 $B$ 处理，小于 $B$ 的我们跑上面的倍增，剩下的我们单独处理。

考虑到当 $m_l>B$ 时这样的 $l$ 不超过 $\frac{n}{B}$ 个。

类似上述倍增的，我们设 $dp_{i,j}$  表示从 $i$ 号点出发，且 $m_i>B$，走到 $j$ 号**边**的最小代价。

这样空间很危险，我们考虑**离线**，把第一维省掉。

转移时我们利用 $nxt_{i,0}$ 和 $f_{i,0}$ 转移，具体的：

$$
dp_{nxt_{j,0}}= \min(dp_j+f_{j,0},dp_{nxt_{j,0}})
$$

其中 $j$ 是枚举的当前边的编号。

统计答案我们从 $r-1$ 找一条边，答案就是这条边的 dp 值加上这条边的代价取最小值。

复杂度单次询问 $\operatorname O(B\log n)$，对整体做一遍 dp 的复杂度是 $\operatorname O(\frac{nM}{B})$。随便代点数，发现 $B$ 取个 100 多比较可过。

Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define P(x, y) make_pair(x, y)
#define PII pair<int,int>
#define c(x) cout << #x << " = " << x << endl;
#define lowbit(x) x &- x
//记得要开long long
//记得算空间,时间
//记得考虑边界情况
//记得换角度考虑
//多测要清空
//记得强制转换类型，比如1ll
//记得算一下大小，long long有可能不够
//左移右移这种东西，一定要注意类型
using namespace std;
const int inf=1e18;
const int N=1e5+10,B=1000;
int T,n,Q;
int m[N];
struct node{
	int a,b,t,id; 
}fl[N];
bool cmp(node a,node b)
{
	return a.b<b.b;
}
vector<node> l[N];
int cnt=0;
int f[N][30],nxt[N][30];
int dp[N],dp1[N];
vector<PII> q[N];
int ans[N*3];
int qry(int id,int x,int y)
{
	int len=y-x-1;
	int res=0;
	for(int j=25;j>=0;j--)
	{
		if((1<<j)<=len)
		{
			res+=f[id][j];
			id=nxt[id][j];
			len-=(1<<j);
		}
	}
	res+=fl[id].t;
	return res;
}
signed main()
{
 	std::ios::sync_with_stdio(false);
 	cin.tie(0);
	cin>>n>>T;
	for(int i=1;i<=n-1;i++)
	{
		cin>>m[i];
		l[i].push_back({0,0,0,0});
		for(int j=1;j<=m[i];j++)
		{
			int a,b;
			cin>>a>>b;
			l[i].push_back({a,b,b-a,0});
		}
		sort(l[i].begin(),l[i].end(),cmp);
		for(int j=1;j<=m[i];j++)
		{
			l[i][j].id=++cnt;
			fl[cnt]=l[i][j];
		}		
	}
	for(int i=1;i<n-1;i++)
	{
		int lst=0;
		for(int j=1;j<=m[i];j++)
		{
			auto to=l[i][j];
			while(lst+1<l[i+1].size()&&l[i+1][lst].a<to.b) lst++;
			if(l[i+1][lst].a>=to.b)
			{
				nxt[to.id][0]=l[i+1][lst].id;
				f[to.id][0]=l[i+1][lst].a-to.a;
			}
			else
			{
				nxt[to.id][0]=l[i+1][1].id;
				f[to.id][0]=l[i+1][1].a+T-to.a;
			}
		}
	}
	for(int j=1;j<=25;j++)
	{
		for(int i=1;i<=cnt;i++)
		{
			nxt[i][j]=nxt[nxt[i][j-1]][j-1];
			f[i][j]=f[i][j-1]+f[nxt[i][j-1]][j-1];
		}
	}
	cin>>Q;
	for(int i=1;i<=Q;i++)
	{
		int x,y;
		cin>>x>>y;
		if((int)l[x].size()<=B)
		{
			ans[i]=inf;
			for(int j=1;j<=m[x];j++)
			{
				ans[i]=min(ans[i],qry(l[x][j].id,x,y));
			}
		}              
		else
		{
			q[x].push_back({y,i});
		}                                                                                                                                                                                                                                                                                                                                                                                                       
	}
	for(int i=1;i<n;i++)
	{
		if((int)l[i].size()<=B) continue;
		for(int j=1;j<=cnt;j++) dp[j]=inf;
		for(int j=1;j<=n;j++) dp1[j]=inf;
		for(auto to:l[i])
			dp[to.id]=0;
		dp1[i]=0;
		for(int j=i;j<n;j++)
		{
			for(int k=1;k<=m[j];k++)
			{
				auto to=l[j][k];
				dp[nxt[to.id][0]]=min(dp[nxt[to.id][0]],dp[to.id]+f[to.id][0]);	
			}	
		}	
		for(int j=2;j<=n;j++)
		{
			for(int k=1;k<=m[j-1];k++)
			{
				dp1[j]=min(dp1[j],dp[l[j-1][k].id]+l[j-1][k].t);
			}
		}
		for(auto to:q[i])
		{
			ans[to.second]=dp1[to.first];
		}
	}
	for(int i=1;i<=Q;i++)
	{
		cout<<ans[i]<<endl;
	}
 	return 0;
}
```
