由于图不连通，并且可能有多个出度为 $0$ 或入度为 $0$ 的点，因此先将顶点 $0$ 和所有入度为 $0$ 的点连一条有向边，再将所有出度为 $0$ 的点和顶点 $n+1$ 连一条有向边。这样图就变连通了，也方便我们进行操作。

先用拓扑排序预处理出每对顶点 $(i,j)$ 之间链的数量 $g_{i,j}$ 和每个顶点 $i$ 的拓扑序 $dfn_i$，时间复杂度是 $O(n^2)$ 的。

对于每一组询问，考虑 dp。设 $f_i$ 为从 $0$ 开始，走到第 $i$ 个被删除的点，并且**不经过其他被删除的点**的链数。特别地，我们把顶点 $n+1$ 也算作要被删除的点，最后输出 $f_{k+1}$ 就是答案。

考虑进行容斥，我们有 $f_i=g_{0,i}-\displaystyle\sum_{dfn_j<dfn_i} f_jg_{j,i}$。$g_{0,i}$ 即所有方案，接着需要减去经过被删除的点的链数，根据乘法原理，$0$ 到 $j$ 再到 $i$ 的方案数为 $f_jg_{j,i}$，因此最后要减去 $\displaystyle\sum_{dfn_j<dfn_i} f_jg_{j,i}$，要求 $dfn_j<dfn_i$ 是为了确定一个 dp 顺序。

你可能会问，如果出现 $0$ 到 $k$ 再走到 $j$ 最后到 $i$ 的情况，那么不就多减去了吗？并不会，根据状态的定义，$0$ 到 $k$ 再到 $j$ 这条链不会被算到 $f_j$ 中，因此不会多减。

最终时间复杂度为 $O(n^2+qk^2)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define N 2005
using namespace std;
int n,m,Q,cnt,a[N],g[N][N],dfn[N],in[N],f[N];
vector<int>v[N];
queue<int>q;
bool cmp(int x,int y){return dfn[x]<dfn[y];}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		in[y]++;
	}
	for(int i=0;i<=n+1;i++) g[i][i]=1;
	for(int i=1;i<=n;i++)
	{
		if(!in[i]) in[i]++,v[0].push_back(i);
		if(v[i].size()==0) v[i].push_back(n+1);
	}
	q.push(0);
	while(!q.empty())
	{
		int x=q.front();
		dfn[x]=++cnt;
		q.pop();
		for(int y:v[x])
		{
			for(int i=0;i<=n;i++) g[i][y]=(g[i][y]+g[i][x])%mod;
			in[y]--;
			if(!in[y]) q.push(y);
		}
	}
	cin>>Q;
	while(Q--)
	{
		int L;
		cin>>L;
		for(int i=1;i<=L;i++) cin>>a[i];
		a[L+1]=n+1;
		sort(a+1,a+L+1,cmp);
		for(int i=1;i<=L+1;i++)
		{
			f[i]=g[0][a[i]];
			for(int j=1;j<i;j++) f[i]=(f[i]-f[j]*g[a[j]][a[i]])%mod;
		}
		cout<<(f[L+1]+mod)%mod<<"\n";
	}
	return 0;
}
```
