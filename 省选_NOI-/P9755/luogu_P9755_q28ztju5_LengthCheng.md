# **蒟蒻的第四篇题解**

## [>> P9755 [CSP-S 2023]Plant Trees](https://www.luogu.com.cn/problem/P9755)

### **题目分析**

对于最优性问题，我们通常可以考虑 DP 或者二分，观察题目发现状态过于复杂，而答案在值域上是单调的，所以我们可以考虑二分答案。

不难发现，每当我们二分选定了一个可能的答案（设为 $ limit $），对于每个点，其种树的时间一定会确定一个阈值，在这个点种树的时间不能超过这个阈值，简单来说，就是可以算出在每个点种树的最晚时间。

先考虑如何计算这个阈值，首先，在每个点上树的生长速度都是一个一次函数，则一棵树在一段时间内每天生长的高度是一个等差数列，此时我们可以用等差数列求和公式进行计算（对于一个等差数列 $ a_n $，其每一项之和为 $ \dfrac{(a_1 + a_n) \times n}{2} $），接下来需要分类讨论：

+ 当 $ c \ge 0 $ 时，函数单调不减，则数列单调不减，此时直接利用公式二分计算答案即可。

+ 当 $ c < 0 $ 时，函数单调递减，由于树每天至少长高 $ 1 $ 单位高度，则函数值不能小于 $ 1 $，此时算出函数与直线 $ y = 1 $ 的交点（向下取整），该点之后所有点的函数值均为 $ 1 $，即这一天之后的每一天这棵树都只能长高 $ 1 $ 单位高度，最后讨论一下 $ limit $ 和交点的大小关系用公式计算即可。

在计算过程中，如果有一棵树不能在 $ limit $ 天内长成，则当前答案不合法。 

计算完每个点的阈值后，我们考虑如何选点。不难发现，一个阈值小的点一定要先被选到，所以我们可以贪心的选点，优先选阈值小的点。此时注意到一个性质，一个点能被选到，当且仅当其到 $ 1 $ 号结点的路径上的点都已经被选到了。于是我们按照阈值大小和该选点规则去尝试模拟这个选点的过程，如果在过程中发现一个点被选的时间超出了其阈值，则当前答案不合法。这个选点的过程是 $ \mathcal{O} \left(n\right) $ 的，因为每个点最多被遍历两次。 

这样通过二分得出最后答案的复杂度是 $ \mathcal{O} \left(n \log^{2} K \right) $ 的其中 $ K $ 表示答案的值域大小，$ \log K $ 的上界约为 $ 30 $，可以通过本题（但常数可能会有亿点点大，建议使用较优的输入输出方式）。

### **代码实现**

先建图，并预处理出每个点的 $ father $，然后就可以二分答案计算了。

计算每个点的阈值时注意使用 `__int128`，因为当 $ limit $ 较大时等差数列求和是可能会爆 `long long` 的。

在选点时如果遇到一个已经被选过的点，则这个点一定是合法的，可以直接跳过。因为一个点如果在被遍历到之前就已经被选到了，那说明这个点一定是在前面某个点到根结点的路径上，那么它一定会在一个阈值比它更小的点之前被选到，则如果这个比它阈值小的点是合法的，那么这个点也一定是合法的。

### **code**

```cpp

#include<bits/stdc++.h>
using namespace std;
#define ll __int128
#define int long long
const int N=1e6+10,INF=1e9;
int ver[N*2],nxt[N*2],head[N],idx;
int fa[N];
bool vst[N];
struct Node{
	int a,b,c;
};
Node node[N];
int n;
void add(int x,int y)
{
	ver[++idx]=y;
	nxt[idx]=head[x];
	head[x]=idx;
}
void dfs(int x,int f)
{
	fa[x]=f;
	for(int i=head[x];i;i=nxt[i])
	{
		int y=ver[i];
		if(y==f)
		{
			continue;
		}
		dfs(y,x);
	}
}
ll calc(int id,ll st,ll ed)
{
    return (ed-st+1)*node[id].c*(ed+st)/2+node[id].b*(ed-st+1);
}
pair<int,int> solve(int limit,int i)
{
	if(node[i].c<0)
	{
		int nodal=(1-node[i].b)/node[i].c;
		if(limit-nodal>=node[i].a)
		{
			return {limit-node[i].a+1,i};
		}
		else
		{
			int l=0,r=nodal+1;
			while(r-l>1)
			{
				int mid=(l+r)/2;
				if(calc(i,mid,min(nodal,limit))>=node[i].a-(limit-nodal>0)*(limit-nodal))
				{
					l=mid;
				}
				else
				{
					r=mid;
				}
			}
			return {l,i};
		}
	}
	else
	{
		int l=0,r=limit+1;
		while(r-l>1)
		{
			int mid=(l+r)/2;
			if(calc(i,mid,limit)>=node[i].a)
			{
				l=mid;
			}
			else
			{
				r=mid;
			}
		}
		return {l,i};
	}
}
bool check(int limit)
{
	vector<pair<int,int>> v;
	for(int i=1;i<=n;++i)
	{
		vst[i]=0;
		auto x=solve(limit,i);
		if(!x.first)
		{
			return 0;
		}
		v.push_back(x);
	}
	sort(v.begin(),v.end());
	int tot=0;
	for(auto i:v)
	{
		int x=i.second;
		if(vst[x])
		{
			continue;
		}
		while(!vst[x] && x)
		{
			vst[x]=1;
			x=fa[x];
			tot++;
		}
		if(tot>i.first)
		{
			return 0;
		}
	}
	return 1;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)
	{
		cin>>node[i].a>>node[i].b>>node[i].c;
	}
	for(int i=1;i<n;++i)
	{
		int x,y;
		cin>>x>>y;
		add(x,y);
		add(y,x);
	}
	dfs(1,0);
	int l=n-1,r=INF+1;
	while(r-l>1)
	{
		int mid=(l+r)/2;
		if(check(mid))
		{
			r=mid;
		}
		else
		{
			l=mid;
		}
	}
    cout<<r; 
}

```
