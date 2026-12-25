## 前言

拿到了最优解，写篇题解纪念一下。

## 思路

设 $cnt_{u,i}$ 表示 $u$ 子树内深度为 $i$ 的点的个数，$mp_{i,a_u}$ 表示整棵树中深度为 $i$ 且偏好为 $a_u$ 的点的个数。

那么对于每个点 $u$，以 $u$ 作为领导的团队人数应该是 $\sum\limits_{i=dep_u}^{n}\min(cnt_{u,i},mp_{i,a_u})$。这个很好理解，即将每层的颜色为 $a_u$ 的点尽量的换进子树内，而最少的交换次数即为这个团队人数减去原来 $u$ 的子树内偏好为 $a_u$ 的点数 $ton_u$。

$mp_{x,y}$ 很好预处理出，$cnt_{u,i},ton_u$ 都可以通过树上启发式合并求出，问题在于每次遍历这么多的深度时间复杂度会爆炸。

可以发现，若 $u$ 和 $v$ 偏好相同且 $u$ 是 $v$ 的祖先，那么以 $u$ 为领导一定优于以 $v$ 为领导（简单来说就是仅计算最浅的那些点的贡献），而深度也不需要全部枚举，只需要枚举那些存在颜色为 $a_u$ 的那些深度以并且枚举的深度小于等于 $u$ 子树内的最大深度。

而这样做的时间复杂度其实是对的，考虑证明。

对于一种偏好，设这种偏好的个数为 $x$。如果每个点都计算贡献，那么枚举深度的次数是 $x^2$ 的，但是由于我们选的是最浅的那些点，每个点的枚举深度的次数一定小于等于其子树大小，这些点的子树又不交，总枚举次数最多是 $n$ 的。

时间复杂度卡满当且仅当 $x^2=n$，即 $x=\sqrt n$，此时最多有 $\sqrt{n}$ 种偏好，最后的枚举次数就是 $n\sqrt n$。

时间复杂度 $O(n\log n+n\sqrt n)$，跑得飞快。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5+5;
int n,k,a[N],dep[N],son[N],sz[N],dfn[N],idx,pre[N],mx[N];
vector<int> g[N];
vector<pair<int,int>> vec[N];
void dfs1(int u,int fa)
{
	mx[u] = dep[u] = dep[fa]+1,sz[u] = 1,dfn[u] = ++idx,pre[idx] = u;
	vec[a[u]].push_back({dep[u],1});
	for(auto v:g[u])
	{
		if(v==fa) continue;
		dfs1(v,u);
		sz[u]+=sz[v],mx[u] = max(mx[u],mx[v]);
		if(sz[v]>sz[son[u]]) son[u] = v;
	}
}
int cnt[N],ton[N],ans1 = 1,ans2 = 0;//cnt：每个深度的点的个数，ton：子树内每种颜色的个数 
int vis[N];
void dfs2(int u)
{
	if(!son[u])
	{
		++cnt[dep[u]],++ton[a[u]];
		return;
	}
	vis[a[u]]++;
	for(auto v:g[u])
	{
		if(v==son[u]) continue;
		dfs2(v);
		for(int i = dfn[v];i<dfn[v]+sz[v];i++) --cnt[dep[pre[i]]],--ton[a[pre[i]]];
	}
	dfs2(son[u]);
	for(int i = dfn[u];i<dfn[son[u]];i++) ++cnt[dep[pre[i]]],++ton[a[pre[i]]];
	for(int i = dfn[son[u]]+sz[son[u]];i<dfn[u]+sz[u];i++) ++cnt[dep[pre[i]]],++ton[a[pre[i]]];
	vis[a[u]]--;
	if(!vis[a[u]])
	{
		int now1 = 0,now2 = ton[a[u]];
		int p = lower_bound(vec[a[u]].begin(),vec[a[u]].end(),make_pair(dep[u],0))-vec[a[u]].begin();
		while(p<vec[a[u]].size()&&vec[a[u]][p].first<=mx[u])
		{
			int i = vec[a[u]][p].first,c = vec[a[u]][p].second;
			now1+=min(cnt[i],c);
			p++;
		}
		now2 = now1-now2;
		if(now1>ans1) ans1 = now1,ans2 = now2;
		else if(now1==ans1&&now2<ans2) ans2 = now2;
	}
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i = 1;i<=n;i++)
		cin>>a[i],++a[i];
	for(int i = 2,x;i<=n;i++)
		cin>>x,x++,g[x].push_back(i);
	dfs1(1,0);
	for(int i = 1;i<=k;i++)
	{
		sort(vec[i].begin(),vec[i].end());
		vector<pair<int,int>> tmp;
		for(auto _:vec[i])
			if(!tmp.size()||tmp.back().first!=_.first) tmp.push_back(_); 
			else tmp[tmp.size()-1].second++;
		vec[i] = tmp;
	}
	dfs2(1);
	cout<<ans1<<' '<<ans2<<'\n';
	return 0;
}
```
