## 题意

给定一个 $n$ 个点的平面 DAG，唯一入度为 $0$ 的结点是结点 $1$，唯一出度为 $0$ 的结点是结点 $n$，求最小（可重叠）边链覆盖。

$n\le 5000$。

## 题解

所求为最小（可重叠）边链覆盖等于最小（不可重）（关于边可达性的）偏序集链覆盖等于最长边（关于边可达性的）反链等于 $1-n$ 最大割等于 $1-n$ 对偶图最长路。

综上，只需要求对偶图最长路即可。时间复杂度 $O(n)$。

（$s-t$ 对偶图的求法是，先求出每个点相邻出边围成的面，再将一条边左边的面连向右边的）

## 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,n) for(int i=0,_##i##__end=int(n);i<_##i##__end;++i)
#define rep1(i,n) for(int i=1,_##i##__end=int(n);i<=_##i##__end;++i)
#define pb push_back
using namespace std;
int n;
vector<int> to[5005];
vector<int> l[5005],r[5005];// l,r 表示一条边左右的面
int k,v;
int cnt=1;
vector<int> qwq[50005];
int dp[50005];
int f(int x)
{
	if(dp[x]) return dp[x];
	if(x==1) return 0;
	rep(i,qwq[x].size()) dp[x]=max(dp[x],f(qwq[x][i]));
	return ++dp[x];
}
int top[5005];//拓扑序
int deg[5005];
int q[5005],bg,ed;
int main()
{
	ios_base::sync_with_stdio(false);
	cin>>n;
	rep1(u,n-1)
	{
		cin>>k;
		rep1(_,k)
		{
			cin>>v;
			to[u].pb(v);++deg[v];
			l[u].pb(0);r[u].pb(0);
		}
	}
	bg=ed=0;q[++ed]=1;
	while(bg<ed)
	{
		v=q[++bg];top[v]=bg;
		for(int u:to[v])
		{
			if((--deg[u])==0) q[++ed]=u;
		}
	}
	rep1(i,n-1)
	{
		rep(j,to[i].size()-1)
		{
			l[i][j+1]=++cnt;
			r[i][j]=cnt;
			int x=to[i][j],y=to[i][j+1];
			while(x!=y)
			{
				if(top[x]<top[y])
				{
					r[x][to[x].size()-1]=cnt;
					x=to[x][to[x].size()-1];
				}
				else
				{
					l[y][0]=cnt;
					y=to[y][0];
				}
			}
		}
	}
	++cnt;
	rep1(i,n-1)
	{
		rep(j,l[i].size())
		{
			if(l[i][j]==0) l[i][j]=1;
			if(r[i][j]==0) r[i][j]=cnt;
			qwq[r[i][j]].pb(l[i][j]);
		}
	}
	cout<<f(cnt)<<endl;
	return 0;
}
```
