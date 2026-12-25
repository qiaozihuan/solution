> 给定 $n$ 个节点的带权树，
>
> 希望从 $1$ 出发途径所有节点再回到 $1$，
>
> 但是可以选择使用 $k$ 次操作，每次操作可以从当前节点 $a$ 传送回曾经途径的节点 $b$，$a$ 到 $b$ 的路径不能经过不可用节点，然后操作后 $a$ 到 $b$ 的路径上所有节点变为不可用。
>
> $\forall k\in [1,K]$，求出需要走过的距离的最小值。
>
> $2\le K\le n\le 5\times 10^5$。

考虑完全不使用传送的时候，按照 dfs 序遍历节点可以做到每条边恰好经过两次，也就是 $2\sum_e w_e$。

考虑一次从 $a$ 到 $b$ 的传送，设 $c=\mathrm{lca}(a,b)$，路径 $a\to b$ 可以拆成 $a\to c\to b$。

发现只有 $a\to c$ 可以真正减少走过的距离，对于 $c\to b$ 上的边，因为 $b$ 曾经途径，所以曾到过 $b$ 子树，而我们又重新跳到 $b$ 子树内，因为 $c\to b$ 上的节点不再可用，所以不能再传送出 $b$ 子树，只能走回根，此时这条边仍旧需要经过至少 $2$ 次。

所以我们选择传送的 $a,b$ 一定是从后代 $a$ 传送到祖先 $b$，是一条竖直链，且节省的距离恰好为 $\mathrm{dis}(a,b)$。

> 考虑从 $b$ 开始往下走，沿途遍历链上挂出去的所有子树，最终到达 $a$ 然后传送回 $b$，此时链上的边只走一次，其余边仍走两次。

于是问题等价于 $\forall k$，求至多选择 $k$ 条点不相交的竖直链时，链上边权总和的最大值。

令 $f_{u,i}$ 表示在 $u$ 子树中选择至多 $i$ 条点不相交的竖直链，最大的边权和。

初始未进行转移有 $f_{u,0}=f_{u,1}=0$（可以认为单点也是链）。

然后我们可以选择一个 $v$ 将它的一条链延伸到 $u$，贡献 $w_{u,v}$（因为 $w_{u,v}\ge 1$，显然选择一个 $v$ 延伸到 $u$ 肯定是不劣的，所以可以认为 $f_{v,j}(j\ge 1)$ 一定有一条链延伸到 $v$）。

考虑转移，设 $g/g'$ 为没选/选了链延伸到 $u$ 的最大边权和：

- 不选边 $(u,v)$，有 $g_{i+j}\leftarrow \max(g_{i+j},g_{i}+f_{v,j}),g'_{i+j}\leftarrow \max(g'_{i+j},g'_{i}+f_{v,j})$。
- 选边 $(u,v)$，有 $g'_{i+j}\leftarrow \max(g'_{i+j},g_{i}+f_{v,j}+w_{u,v})(j\ge 1)$。

时间复杂度 $\mathcal{O}(nK^2)$。

发现 $f_{u,i}$ 关于 $i$ 的斜率 $\Delta_i=f_{u,i}-f_{u,i-1}$递减，也就是凸函数，看这个转移形式，考虑维护斜率从大到小的堆。

设儿子 $v$ 的斜率为 $x_{v,1}\sim x_{v,r}$，那么有 $f_{v,i}=\sum_{j=1}^i x_{v,j}$，对于边权 $w_{u,v}$，能否取到只取决于 $j$ 是否 $\ge1$，于是把 $x_{v,2}\sim x_{v,r}$ 直接扔进 $f_u$ 的堆里，然后取出 $(x_{v,1},w_{u,v})$。

设 $u$ 有 $t$ 个儿子，有 $val_{v}=x_{v,1},c_v=w_{u,v}$。

假设选择集合 $S$ 中的儿子进行贡献，那么总边权和为 $\sum_{v\in S}val_v+\max_{v\in S}c_v$。

按 $val$ 从大到小排序 $x_1\ge x_2\ge \cdots\ge x_t$，相应的边权为 $c_1\sim c_t$。

考虑恰好使用 $i$ 个 $v$（未使用的 $v$ 对应的 $j=0$）：

- 如果直接选择前 $i$ 大的 $x$，贡献 $\sum_{j=1}^i x_j+\max_{j=1}^{i}c_j$。

- 否则尝试选择最大的 $c_p$，若 $p\ge i$，贡献 $\sum_{j=1}^{i-1}x_j+\max_{j=i}^{t}(x_j+c_j)$。

预处理后缀 $\max$，对两种情况的贡献取 $\max$ 得到恰好在 $i$ 个 $v$ 中选择至少一条链以及其中一条延伸到 $u$ 获得的最大边权和 $mx_i$ 即可。

最后把 $\Delta_i=mx_{i}-mx_{i-1}$ 插入 $f_u$ 维护的堆。

显然如果儿子 $v$ 在 $f_{u,i}$ 被选了，那么一定先选其对应的 $mx$，再选 $x_{v,2}\sim x_{v,r}$，因为 $mx$ 严格优于它们。

真实的 $f_{u,i}$ 就是堆中前 $i$ 大的斜率的和。

因为堆使用启发式合并，所以每个点提供的链，只会被移动 $\mathcal{O}(\log n)$ 次，时间复杂度 $\mathcal{O}(n\log^2 n+K\log n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
#define PLL pair<ll,ll>
using namespace std;
const int MAXN = 5e5 + 10;

int n,K;
ll Sum=0;
ll ans[MAXN],suf[MAXN];
vector<PII>G[MAXN];
vector<PLL>E[MAXN];
priority_queue<ll>q[MAXN];

void dfs(int u,int fth){
	q[u].push(0);
	for(auto i:G[u]){
		int v=i.first,w=i.second;
		if(v==fth) continue;
		dfs(v,u);
		E[u].push_back({q[v].top(),w});
		q[v].pop();
		if((int)q[u].size()<(int)q[v].size()) swap(q[u],q[v]);
		while(!q[v].empty()) q[u].push(q[v].top()),q[v].pop();
	}
	sort(E[u].begin(),E[u].end(),greater<PLL>());
	suf[(int)E[u].size()]=0;
	for(int i=(int)E[u].size()-1;i>=0;i--)
		suf[i]=max(suf[i+1],E[u][i].first+E[u][i].second);
	ll mx=0,sum=0;
	ans[0]=0;
	for(int i=0;i<(int)E[u].size();i++){
		mx=max(mx,E[u][i].second),sum+=E[u][i].first;
		ans[i+1]=max(sum+mx,(sum-E[u][i].first)+suf[i]);
	}
	for(int i=0;i<(int)E[u].size();i++) q[u].push(ans[i+1]-ans[i]);
}

int main(){
	freopen("explore.in","r",stdin);
	freopen("explore.out","w",stdout);
	scanf("%d%d",&n,&K);
	FL(i,1,n-1){
		int u,v,w;
		scanf("%d%d%d",&u,&v,&w);
		G[u].push_back({v,w});
		G[v].push_back({u,w});
		Sum+=w;
	}
	Sum<<=1;
	dfs(1,0);
	FL(i,1,K)
		Sum-=q[1].top(),q[1].pop(),printf("%lld\n",Sum);
}
```
