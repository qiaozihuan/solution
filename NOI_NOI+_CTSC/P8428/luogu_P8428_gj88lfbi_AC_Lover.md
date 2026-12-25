[P8428 [COI 2020] Pastiri](https://www.luogu.com.cn/problem/P8428)

一类非常经典的树上贪心思路。考虑这样一个贪心：每次找到没有被管辖的深度最大的一头羊，然后在其祖先中找到深度最浅的并且能够管辖这头羊的点，在这个点上放置一个牧羊人。我们声称这样是最优的，设这头羊为 $X$，这个祖先是 $P$，那么对于任意一个 $P$ 的子树中一个 $X$ 的兄弟子树中的点 $Q$，即一个与 $X$ 不在同一子树内的 $P$ 子孙 $Q$，$Q$ 能够管辖的点一定被 $P$ 包含，反证法：

![](https://cdn.luogu.com.cn/upload/image_hosting/6namdpwu.png)

不是 $P$ 的点能够管辖的点都被 $P$ 包含，那么 $P$ 自然就是最优的。

因此我们可以得到一个**看似** $O(n^2)$ 的暴力，即将所有羊按照 $dep$ 从深到浅排序处理，如果这个羊已经被管辖就跳过，否则暴力找其最浅的祖先 $P$ 使其能够管辖这头羊，然后再标记 $P$ 能够管辖的所有羊即可，对于判断是否可以管辖，我们可以对每个点求出离它最近的羊的距离 $d_u$，这个可以直接多源bfs求出，然后可以直接判断 $d_P=dep_u-dep_P$。分析一下，由于跳上去之后可以将这一整条链都标记，所以找 $P$ 均摊下来其实是 $O(n)$ 的，而覆盖所有能够管辖的点本质就是一个标记点的 $\mathrm{dfs}$，那均摊也是 $O(n)$ 的。

因此这样时间复杂度就是 $O(k\log k+n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

const int N=500010;
int n,K; 
int h[N],e[N<<1],ne[N<<1],idx;
void add(int u,int v) { e[idx]=v,ne[idx]=h[u],h[u]=idx++; }
int o[N];

int fa[N],dep[N];
void dfs(int u,int fat)
{
	fa[u]=fat, dep[u]=dep[fat]+1;
	for (int i=h[u];i!=-1;i=ne[i]) if (e[i]^fat) dfs(e[i],u);
}
int d[N];
void bfs()
{
	fill(d+1,d+n+1,-1);
	queue<int> q; for (int i=1;i<=K;i++) q.push(o[i]),d[o[i]]=0;
	while (q.size())
	{
		int u=q.front(); q.pop();
		for (int i=h[u];i!=-1;i=ne[i]) 
		{
			int v=e[i];
			if (d[v]==-1) d[v]=d[u]+1,q.push(v);
		}
	}
}
bool vis[N];
void cov(int u,int dis)
{
	vis[u]=true;
	for (int i=h[u];i!=-1;i=ne[i]) 
	{
		int v=e[i];
		if (d[v]==dis-1 && !vis[v]) cov(v,dis-1);
	}
}
vector<int> ans;

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	cin >> n >> K; 
	memset(h,-1,sizeof(h)); 
	for (int i=1;i<n;i++)
	{
		int u,v; cin >> u >> v;
		add(u,v), add(v,u);
	}
	for (int i=1;i<=K;i++) cin >> o[i];
	dfs(1,0); bfs(); sort(o+1,o+K+1,[&](int x,int y){return dep[x]>dep[y];});
	
	for (int i=1;i<=K;i++)
	{
		if (vis[o[i]]) continue;
		int p=o[i]; while (fa[p] && d[fa[p]]==dep[o[i]]-dep[fa[p]]) p=fa[p];
		cov(p,dep[o[i]]-dep[p]); ans.psb(p);
	}
	cout << (int)ans.size() << "\n";
	for (int x : ans) cout << x << " ";
	
	return 0;
}
```
