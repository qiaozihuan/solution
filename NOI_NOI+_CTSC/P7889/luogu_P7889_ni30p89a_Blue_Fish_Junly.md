考虑除去所有操作静态地处理多个询问，你会想到用动态规划来做。具体来说我们设 $f_{i,j}$ 表示在以 $i$ 为根的子树中假设所有点值加 $j$，所能获取的最大含根连通块点权和，也就是每个询问要问的东西。

有一个很轻松的转移，就是：

$$
f_{i,j}=a_i+j+\sum_{k \in \textrm{son}(i) ~ \land ~ f_{k,j}>0} f_{k,j}
$$

直接设出数组会爆炸，我们需要思考这个 dp 的性质。

观察这个转移式，不难发现一个关键的性质：当参数 $j$ 逐渐增大的时候，每个节点的 dp 值 $f(i,j)$ 都是单调不降的。

我们知道对于一个节点有一个临界值 $t_k$，当 $j$ 小于 $t_k$ 时 $f(k,j)$ 一直小于等于零，在转移中对父亲没有贡献；一旦 $j$ 大于等于 $t_k$，$f(k,j)$ 就会变成正数，父亲就会加上这个子树带来的收益。

而且由于单调性，当 $j$ 继续增大时，$f(k,j)$ 不会再变回负数，这个儿子就永远“激活”了。

这个性质让我们可以把 $j$ 从小到大的过程看作一个逐步加边的过程。

随着 $j$ 增加，某些子树开始变得有利可图，它们会“接入”到父亲的连通块里。我们如果把原树中尚未激活的边看作断开，激活的边看作连接，那么整个树就变成了一片森林；节点 $i$ 所在的连通块，就是当前 $j$ 下它所能纳入的所有已激活子树构成的整体。

在这样的森林里面，原先带条件的复杂转移一下子变得非常简单。

对于森林中一棵树的根 $u$，它的 dp 值其实就是这个连通块内所有点的 $a$ 值之和，再加上 $j$ 乘上块的大小。记这个块的大小为 $\textrm{sz}$，内部点权和为 $\textrm{sum}$，那么 $f(u,j)$ 就是 $\textrm{sum} + j \cdot \textrm{sz}$。

因此，原来那个需要每个儿子分别判断的 dp，本质上就是随着 $j$ 增加，不断把一些满足条件的子树合并到父亲上，同时维护每个连通块的 $\textrm{sum}$ 和 $\textrm{sz}$。而合并的时机，也就是 $t_k$，可以通过解方程得到：当我们知道儿子 $k$ 当前所在连通块的 $\textrm{sum}$ 和 $\textrm{sz}$ 后，令 $\textrm{sum} + t_k \cdot \textrm{sz} = 0$，就能算出临界值 $t_k = \lceil -\textrm{sum} / \textrm{sz} \rceil$。一旦 $j$ 达到这个值，这个连通块就会与父亲所在的连通块合并，两个块的 $\textrm{sum}$ 和 $\textrm{sz}$ 相加，形成更大的块。

这样一来，我们就把所有的询问离线，按 $j$ 从小到大排序。

一开始每个点都是独立的连通块，$\textrm{sz}$ 等于 $1$，$\textrm{sum}$ 等于自己的 $a_i$。我们预先算好每个连通块与父亲连通的阈值，放进一个能快速取出最小值的结构里。然后依次处理每个询问的 $j$，在过程中把所有阈值不超过当前 $j$ 的边合并掉，更新相应连通块的 $\textrm{sum}$ 和 $\textrm{sz}$，并重新计算合并后新连通块的阈值。查询某个节点 $u$ 时，只需要找到 $u$ 所在连通块的 $\textrm{sum}$ 和 $\textrm{sz}$，答案就是 $\textrm{sum} + j \cdot \textrm{sz}$。

考虑用堆维护加边过程，用并查集和树状数组维护加边结果（连通块以及增加的树边），时间复杂度的保证在于每条边只会合并一次。

此题可解。

```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define N 1000002
using namespace std;
struct queries {
	int u,id;
	ll x;
	inline bool operator < (const queries &p) const {
		return x<p.x;
	}
} qu[N];
struct nodes { // 存储每一个作为根的节点与其向父亲连边的临界值
	int pos;
	ll lim;
	inline bool operator < (const nodes &p) const {
		return lim>p.lim;
	}
};
vector<int> vec[N];
int n,m,f[N],L[N],R[N],cur;
ll ans[N],sum[N];
bool vis[N];
priority_queue<nodes> pq;
inline void dfs(int x) {
	L[x]=++cur;
	for(int i=0; i<vec[x].size(); i++) dfs(vec[x][i]);
	R[x]=cur;
}
int dsu[N];
inline int find_dsu(int x) {
	if(x==dsu[x]) return x;
	return dsu[x]=find_dsu(dsu[x]);
}
struct BIT {
	ll T[N];
	inline ll ask(int x) {
		if(x==0) return 0;
		ll res=0;
		while(x) {
			res+=T[x];
			x-=(-x&x);
		}
		return res;
	}
	inline void add(int x,ll del) {
		if(x==0) return;
		while(x<N) {
			T[x]+=del;
			x+=(-x&x);
		}
	}
	inline ll asktree(int x) {
		return ask(R[x])-ask(L[x]-1);
	}
	inline void addchain(int fr,int to,ll del) {
		add(fr,del);
		if(to!=1) add(L[f[to]],-del);
	}
} bitsz,bitsum;
inline void link(int u,ll x) {
	for(int v; u!=1; u=v) {
		vis[u]=1;
		v=find_dsu(f[u]);
		dsu[find_dsu(u)]=v;
		bitsz.addchain(L[f[u]],v,bitsz.asktree(u));
		bitsum.addchain(L[f[u]],v,bitsum.asktree(u));
		ll newSz=bitsz.asktree(v);
		ll newVal=bitsum.asktree(v);
		if(newSz*x+newVal<0) {
			if(v==1) break;
			pq.push({v,ceil(-1.0*newVal/newSz)});
			break;
		}
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=2; i<=n; i++) {
		cin>>f[i];
		vec[f[i]].push_back(i);
	}
	dfs(1); // 求出每一个点的子树范围
	for(int i=1; i<=n; i++) {
		cin>>sum[i], dsu[i]=i;
		pq.push({i,-sum[i]});
		bitsz.addchain(L[i],i,1);
		bitsum.addchain(L[i],i,sum[i]);
	}
	for(int i=1; i<=m; i++) cin>>qu[i].u>>qu[i].x, qu[i].id=i;
	sort(qu+1,qu+m+1);
	for(int i=1; i<=m; i++) {
		ll U=qu[i].u, V=qu[i].x;
		while(!pq.empty() and pq.top().lim<=V){
			int x=pq.top().pos; pq.pop();
			if(!vis[x]) link(x,V);
		}
		ans[qu[i].id]=(bitsz.asktree(U))*V+bitsum.asktree(U);
	}
	for(int i=1; i<=m; i++) cout<<ans[i]<<"\n";
	return 0;
}
```
