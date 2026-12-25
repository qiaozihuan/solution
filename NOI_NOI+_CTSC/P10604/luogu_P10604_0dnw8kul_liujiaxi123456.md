## 关键词：点分树维护邻域信息
### 思路：
**全局邻域信息**，考虑点分树。

每次建一遍点分树显然不现实，但是发现点分树实际统计的绝大部分信息都和 $i$ （当前查询点）无关，而实际相关的只有 $i$ 的 $\log$ 个祖先。

因此，我们考虑提前把点分树建好，每个点预处理好子树内部的信息，查询时暴力爬 $i$ 的祖先收集信息。

考虑我们在查询时需要什么信息，直接维护答案很难合并，考虑用二分答案转成判定性问题。

此时答案转化小于等于 $mid$ （二分的答案）的路径的数量，因此，我们预处理每一个点 $u$ 所管辖的子树中的每一个点到 $u$ 的距离，每次通过 upper_bound 求出答案。

但是这样会统计重复，原因在于父亲统计了儿子已经统计过的答案，所以在每个点 $u$ 处，还需统计 $u$ 的所有子树到 $fa_u$ 距离。

具体实现看代码吧。
### Code：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn = 1.5e4+5;
int _MemoryPool_[Maxn*40], *_NowPointer_ = _MemoryPool_;

namespace EDGE {
	int sz, head[Maxn];
	struct Edge { int next, to, val; } edge[Maxn*2];
	inline void Add_edge(int u, int v, int w) {
		edge[++sz] = {head[u], v, w};
		head[u] = sz;
	}
} using namespace EDGE;

namespace Josh_zmf {
	
	int N, K, *have1[Maxn], *have2[Maxn], rt, sum, top1[Maxn], top2[Maxn];
	int diss[Maxn], size[Maxn], fa[Maxn]; bool vis[Maxn];
	int dfnnum, dfn[Maxn], nfd[Maxn], st[20][Maxn], logg[Maxn];

	inline void dfs(int u, int faa) {
		nfd[dfn[u] = ++dfnnum] = u, st[0][dfn[u]] = faa;
		for(int i=head[u], v; i; i=edge[i].next) {
			if((v=edge[i].to) == faa)	continue;
			diss[v] = diss[u] + edge[i].val, dfs(v, u);
		}
	}

	inline int get(const int &u, const int &v) { return dfn[u] < dfn[v] ?u :v; };

	inline void Build_LCA() {
		dfs(1, 0);
		for(int i=2; i<=N; i++)	logg[i] = logg[i/2] + 1;
		for(int j=1; j<=logg[N]; j++)
			for(int i=1; i+(1<<j)-1<=N; i++)
				st[j][i] = get(st[j-1][i], st[j-1][i+(1<<(j-1))]);
	}

	inline int LCA(int u, int v) {
		if(u == v)	return u;
		if(dfn[u] > dfn[v])	swap(u, v);
		u = dfn[u]+1, v = dfn[v];
		int k = logg[v-u+1];
		return get(st[k][u], st[k][v-(1<<k)+1]);
	}

	inline int dis(int u, int v) { 
		// printf("dis:: u:%d, v:%d, lca:%d, dis:%d\n", u, v, LCA(u, v), diss[u] + diss[v] - 2*diss[LCA(u, v)]);
		return diss[u] + diss[v] - 2*diss[LCA(u, v)]; 
	}
	
	inline void getrt(int u, int faa) {
		static int maxx[Maxn]; 
		maxx[u] = sum - size[u];
		for(int i=head[u], v; i; i=edge[i].next) {
			if((v=edge[i].to)==faa || vis[v])	continue;
			getrt(v, u);
			maxx[u] = max(maxx[u], size[v]);
		}
		if(!rt || maxx[u] < maxx[rt])	rt = u;
	}
	
	inline int getsz(int u, int faa) {
		size[u] = 1;
		for(int i=head[u], v; i; i=edge[i].next) {
			if((v=edge[i].to)==faa || vis[v])	continue;
			size[u] += getsz(v, u);
		}
		return size[u];
	}

	inline void getdis(int u, int faa, int gfa, int diss) {
		have1[gfa][top1[gfa]++] = diss;
		if(fa[gfa])	have2[gfa][top2[gfa]++] = dis(fa[gfa], u);
		for(int i=head[u], v; i; i=edge[i].next) {
			if((v=edge[i].to)==faa || vis[v])	continue;
			getdis(v, u, gfa, diss + edge[i].val);
		}
	}
	
	inline void Build(int u, int faa) {
		sum = getsz(u, 0), rt = 0, getrt(u, 0), vis[u=rt] = 1;
		size[u] = sum, fa[u] = faa;
		have1[u] = _NowPointer_, _NowPointer_ += size[u];
		have2[u] = _NowPointer_, _NowPointer_ += size[u];
		getdis(u, 0, u, 0);
		sort(have1[u], have1[u]+top1[u]);
		sort(have2[u], have2[u]+top2[u]);
		for(int i=head[u], v; i; i=edge[i].next) {
			if(!vis[v=edge[i].to])	Build(v, u);
		}
	}

	inline bool Query(int u, int mid) {
		int res = upper_bound(have1[u], have1[u]+top1[u], mid) - have1[u]-1, pre, uu = u, tmp;
		for(pre=u, u=fa[u]; u; pre=u, u=fa[u]) {
			tmp = dis(u, uu);
			res += upper_bound(have1[u], have1[u]+top1[u], mid-tmp) - have1[u];
			res -= upper_bound(have2[pre], have2[pre]+top2[pre], mid-tmp) - have2[pre];
		}
		return (res) >= K; // 题中的路径不包含单点
	}

	inline int main() {
		cin>> N>> K; int limit = 0;
		for(int i=1, u, v, w; i<N; i++)	cin>> u>> v>> w, Add_edge(u, v, w), Add_edge(v, u, w), limit += w;
		Build_LCA(), Build(1, 0);
		for(int u=1; u<=N; u++) {
			int l = 0, r = limit, mid, res = -1;
			for(; l<=r; ) {
				mid = (l+r)>>1;
				if(Query(u, mid))	res = mid, r = mid-1;
				else 	l = mid+1;
			}
			cout<< res<< '\n';
		}
		return 0;
	}

}

int main() {
	Josh_zmf::main();
	return 0;
}
```
