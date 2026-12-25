# 思路

所有传送一定都是垂直链，否则不优。问题转化为对于所有 $j\in[1,k]$ 求出用不超过 $j$ 条点不相交的垂直链进行覆盖产生的最大边权和。设 $f_{u,i}$ 表示子树 $u$ 花了 $i$ 条链产生的最大收益，容易写出 $O(N^2)$ 转移，分数不多。

观察可以发现 $f_u$ 有凸性，边界收益 $\Delta f_i=f_i-f_{i-1}$ 递减，证明放在附录。然后就可以想一下 $w_i=1$ 的部分分。由于 $\Delta f$ 递减，我们给每个 $u$ 开一个大根堆存下来她的 $\Delta f$ 数组。转移的时候启发式合并即可得到当前点的 $\Delta f$ 数组，注意 $\Delta f(1)$ 要加 $1$，就行了。

然后考虑 $w$ 不同怎么办。对于每个儿子，她的第一条路径是特殊的，因为多了一个向父亲连边的选择。所以，设 $h(i)$ 表示选取 $i$ 个孩子，这些孩子的**第一条路径**产生的贡献。那么 $h_u(i)=\max\limits_{|S|=i}(\sum\limits_{v\in S}\Delta f_v(1)+\max\limits_{v\in S}w_{u,v})$。这样，$\Delta h(i)=h(i)-h(i-1)$ 就刻画了新增子树产生的边界收益，把 $\Delta f_v(i),i\neq 1$ 和 $\Delta h(i)$ 扔进大根堆就构成了 $u$ 的差分数组（边界收益数组）。

现在考虑怎么求 $h$。选取的 $S$ 一定大部分是 $\Delta f_v(1)$ 最大的几个 $v$，可能会为了更大的 $\max w$ 而去找一个 $\Delta f_v(1)$ 比较小的 $v$。所以先按 $\Delta f_v(1)$ 降序，然后枚举前缀 $i$，要么选 $[1,i]$ ，要么选 $[1,i-1]$ 拼上后面一个 $\Delta f_v(1)+w_{u,v}$ 最大的 $w$，预处理一个后缀最大值，其他的动态维护即可。

# 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5;
int n,k,fuck,suf[N],h[N];
typedef pair<int,int> pii;
typedef priority_queue<int> pqh;
vector<pii> G[N];
vector<int> g[N];
pii a[N];
pqh dfs(int u,int fa){
	pqh f;f.push(0);
	for(auto[v,w]:G[u])if(v!=fa){
		g[u].push_back(v);
		pqh ff=dfs(v,u);
		a[v]={ff.top(),w};
		ff.pop();
		if(f.size()<ff.size())  swap(f,ff);
		while(!ff.empty())  f.push(ff.top()),ff.pop();
	}
	sort(g[u].begin(),g[u].end(),[](int x,int y){return a[x]>a[y];});
	suf[g[u].size()]=0;
	for(int i=g[u].size()-1;~i;i--)
		suf[i]=max(suf[i+1],a[g[u][i]].first+a[g[u][i]].second);
	for(int sum=0,mx=0,i=0;i<g[u].size();i++){
		int v=g[u][i];
		mx=max(mx,a[v].second);
		h[i+1]=max(sum+suf[i],sum+mx+a[v].first);
		sum+=a[v].first;
	}
	for(int i=0;i<g[u].size();i++)  f.push(max(0ll,h[i+1]-h[i]));
	return f;
}
signed main(){
	n=rd(),k=rd();
	for(int i=1,u,v,w;i<n;i++){
		u=rd(),v=rd(),w=rd();
		G[u].push_back({v,w});
		G[v].push_back({u,w});
		fuck+=w+w;
	}
	pqh res=dfs(1,0);
	for(int i=1;i<=k;i++)  printf("%lld\n",fuck-=res.top()),res.pop();
	return 0;
}
```

# 附录

## 证明

感觉能出一个网络流题，虽然比较典。

模拟费用流。考虑整棵树，子树扔掉多余的点边即可。每个点只能经过一次，所以拆点，搭出来图的骨架：源点向入点、入点向出点、出点向汇点连 $(1,0)$。对于树上一条外向的边 $u\rightarrow v$，将 $u$ 的出点向 $v$ 的入点连 $(1,w)$。那么 $f(i)$ 就是流量为 $i$ 时的最大费用。如果有 $\Delta f(i)<\Delta f(i+1)$，说明 $i-1$ 完全可以利用 $i$ 增广 $i+1$ 的路线来增广 $i$，这样就有 $f'(i)=f(i-1)+\Delta f(i+1)>f(i)$，矛盾。
