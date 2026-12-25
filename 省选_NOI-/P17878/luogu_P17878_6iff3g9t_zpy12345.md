# [中位树 / median](https://www.luogu.com.cn/problem/P17878)

赛后发现自己是啥子/fn

## 思路
考虑二分答案 $mid$，我们需要判断是否存在一种划分连通块的方案，使得权值 $\ge mid$ 的连通块数量严格大于权值 $<mid$ 的连通块数量。

设 $dp_{i,j}$ 表示考虑 $i$ 的子树，要求权值 $\ge mid$ 的连通块数量减去权值 $<mid$ 的连通块数量恰好等于 $j$（**这里的连通块不考虑 $i$ 所在的连通块**），$i$ 所在连通块的权值的最大值。转移参考树上背包，枚举每一条边删还是不删即可，时间复杂度 $O(n^2\log V)$。

实际上我们只需要考虑 $dp_{i,j}$ 中 $j$ 可以取到的最大值和次大值，因为 $i$ 所在连通块对答案的贡献要么是 $1$ 要么是 $-1$，两者的贡献最多差 $2$，如果存在 $p+2\le q$ 的 $dp_{i,p}$ 与 $dp_{i,q}$，即使 $dp_{i,p}$ 再大也不会比 $dp_{i,q}$ 更优。

于是更新状态，设 $f_{i,0/1}$ 为 $i$ 的子树内的连通块个数为奇数/偶数的情况下，权值 $\ge mid$ 的连通块数量减去权值 $<mid$ 的连通块数量的最大值，$g_{i,0/1}$ 表示在满足 $f$ 的条件下 $i$ 所在连通块的最大值。转移枚举每一条边是否断开即可，时间复杂度 $O(n\log V)$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
int t,n;
long long w[N],op,f[N][2],g[N][2];
vector<int> a[N];
void sl(long long &x,long long &y,long long xx,long long yy)
{
	if(x<xx) x=xx,y=yy;
	else if(x==xx) y=max(y,yy);
}
void dfs(int x,int fa)
{	
	f[x][1]=0,g[x][1]=w[x];
	f[x][0]=-1000000000000000000,g[x][0]=-1000000000000000000;
	for(int i=0;i<a[x].size();i++)
		if(a[x][i]!=fa)
		{
			dfs(a[x][i],x);
			long long f1=f[x][1],f0=f[x][0],g1=g[x][1],g0=g[x][0];
			f[x][0]=-1000000000000000000,g[x][0]=-1000000000000000000;
			f[x][1]=-1000000000000000000,g[x][1]=-1000000000000000000;
			sl(f[x][0],g[x][0],f1+f[a[x][i]][1]+(g[a[x][i]][1]>=op?1:-1),g1);
			sl(f[x][0],g[x][0],f0+f[a[x][i]][0]+(g[a[x][i]][0]>=op?1:-1),g0);
			sl(f[x][1],g[x][1],f1+f[a[x][i]][0]+(g[a[x][i]][0]>=op?1:-1),g1);
			sl(f[x][1],g[x][1],f0+f[a[x][i]][1]+(g[a[x][i]][1]>=op?1:-1),g0);
			sl(f[x][0],g[x][0],f1+f[a[x][i]][0],g1+g[a[x][i]][0]);
			sl(f[x][0],g[x][0],f0+f[a[x][i]][1],g0+g[a[x][i]][1]);
			sl(f[x][1],g[x][1],f0+f[a[x][i]][0],g0+g[a[x][i]][0]);
			sl(f[x][1],g[x][1],f1+f[a[x][i]][1],g1+g[a[x][i]][1]);
		}
}
bool check(long long x)
{
	op=x,dfs(1,0);
	return f[1][1]+(g[1][1]>=op?1:-1)>=1;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>t>>t;
	while(t--)
	{
		cin>>n;
		for(int i=1;i<=n;i++) cin>>w[i];
		for(int i=1;i<n;i++)
		{
			int u,v;
			cin>>u>>v;
			a[u].push_back(v),a[v].push_back(u); 
		}
		long long l=-1000000000000000000,r=1000000000000000000,res=-1000000000000000000;
		while(l<=r)
		{
			long long mid=(l+r)>>1;
			if(check(mid)) res=mid,l=mid+1;
			else r=mid-1;
		}
		cout<<res<<"\n";
		for(int i=1;i<=n;i++) a[i].clear();
	}
	return 0;
}

```
