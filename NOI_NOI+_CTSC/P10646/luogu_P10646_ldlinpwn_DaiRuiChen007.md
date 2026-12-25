[Problem Link](https://www.luogu.com.cn/problem/P10646)

**题目大意**

> 给定字符串序列 $S_1\sim S_n$，对于一个字符串序列 $T_1\sim T_m$，其权值定义为其所有长度为 $k+1$ 的子区间 $T_i\sim T_{i+k}$ 在 $S$ 中出现次数的最小值。
>
> $q$ 次询问给定 $m,T_1\sim T_k$，构造 $T_{m+1}\sim T_{m+k}$ 最大化 $T$ 的权值。
>
> 数据范围：$n,\sum m\le 5\times 10^5,q\le 10^5,|S_i|,|T_i|,k\le 10$。

**思路分析**

显然可以把 $S_1\sim S_n$ 映射成 $[1,n]$ 的整数，我们可以把 $S_1\sim S_n$ 的每个长度为 $k$ 的子区间离散化成节点，每个长度为 $k+1$ 的子区间对应的就是一条边。

那么我们设每条边的边权就是这个子区间的出现次数，询问等价于求从某个点出发走 $m$ 步后路径最小值最大是多少。

注意到边权总和为 $\mathcal O(n)$ 级别，因此对于每个 $x$，权值 $\ge x$ 的边总数是均摊 $\mathcal O(n)$ 的，只考虑这些边的端点，点数也是均摊 $\mathcal O(n)$ 的。

快速回答询问只需要在反图上拓扑排序，求出每个点的最长路，仅考虑权值 $\ge x$ 的边构成的图时，若最长路 $<m$ 时则该询问的答案就是 $x-1$。

对每个起点上的询问按 $m$ 排序，每次确定答案的都是一段后缀，用栈维护。

拓扑排序时记录最优转移即可构造方案。

注意我们需要在考虑权值 $\ge x$ 的图时弹出一些询问，这些询问要用到权值 $\ge x-1$ 上的最长路构造，滚动数组一下即可。

时间复杂度 $\mathcal O(n+m)$，忽略离散化过程中用 `map` 维护的开销。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e5+5,inf=1e9;
struct Edge { int u,v,c; };
struct Graph {
	int deg[MAXN],f[MAXN],nxt[MAXN],col[MAXN];
	vector <Edge> G[MAXN];
	void build(const vector<int>&V,const vector<Edge>&E) {
		if(V.empty()||E.empty()) return ;
		for(int i:V) deg[i]=f[i]=nxt[i]=col[i]=0,G[i].clear();
		for(auto e:E) ++deg[e.u],G[e.v].push_back({e.v,e.u,e.c});
		queue <int> q;
		for(int i:V) if(!deg[i]) q.push(i);
		while(q.size()) {
			int u=q.front(); q.pop();
			for(auto e:G[u]) {
				if(f[u]+1>f[e.v]) f[e.v]=f[u]+1,col[e.v]=e.c,nxt[e.v]=u;
				if(!--deg[e.v]) q.push(e.v);
			}
		}
		for(auto e:E) if(deg[e.u]&&deg[e.v]) nxt[e.u]=e.v,col[e.u]=e.c;
	}
	int qry(int x) { return deg[x]?inf:f[x]; }
	void dfs(int u,int k,vector<int>&x) {
		while(k--) x.push_back(col[u]),u=nxt[u];
	}
}	G[2];
int a[MAXN],b[MAXN],c[MAXN];
map <string,int> sid;
string wrd[MAXN],str;
map <vector<int>,int> qid;
map <array<int,2>,array<int,2>> edg;
vector <Edge> E[MAXN];
vector <int> V[MAXN];
vector <array<int,2>> Q[MAXN];
vector <int> ans[MAXN];
signed main() {
	ios::sync_with_stdio(false);
	int n,k,q,m=0;
	cin>>n>>k;
	for(int i=1,tot=0;i<=n;++i) {
		cin>>str;
		if(!sid.count(str)) sid[str]=++tot,wrd[tot]=str;
		a[i]=sid[str];
	}
	for(int i=1;i+k-1<=n;++i) {
		vector <int> t(a+i,a+i+k);
		if(!qid.count(t)) qid[t]=++m;
		b[i]=qid[t];
	}
	for(int i=1;i+k<=n;++i) {
		int u=b[i],v=b[i+1];
		if(!edg.count({u,v})) edg[{u,v}]={1,a[i+k]};
		else ++edg[{u,v}][0];
	}
	for(auto e:edg) {
		int u=e.first[0],v=e.first[1],w=e.second[0],h=e.second[1];
		c[u]=max(c[u],w),c[v]=max(c[v],w);
		for(int i=1;i<=w;++i) E[i].push_back({u,v,h});
	}
	for(int i=1;i<=m;++i) for(int j=1;j<=c[i];++j) V[j].push_back(i);
	cin>>q;
	for(int o=1,e;o<=q;++o) {
		cin>>e;
		vector <int> p;
		bool flg=1;
		for(int i=0;i<k;++i) {
			cin>>str;
			if(!sid.count(str)) p.push_back(-1),flg=0;
			else p.push_back(sid[str]);
		}
		if(!flg||!qid.count(p)) ans[o].resize(e,1);
		else Q[qid[p]].push_back({e,o});
	}
	for(int i=1;i<=m;++i) sort(Q[i].begin(),Q[i].end());
	for(int o=1;o<=n-k;++o) {
		G[o&1].build(V[o],E[o]);
		for(int i:V[o]) {
			while(Q[i].size()&&Q[i].back()[0]>G[o&1].qry(i)) {
				auto z=Q[i].back();
				if(o==1) ans[z[1]].resize(z[0],1);
				else G[(o&1)^1].dfs(i,z[0],ans[z[1]]);
				Q[i].pop_back();
			}
			if(c[i]==o) {
				while(Q[i].size()) {
					auto z=Q[i].back();
					G[o&1].dfs(i,z[0],ans[z[1]]);
					Q[i].pop_back();
				}
			}
		}
	}
	for(int i=1;i<=q;++i) {
		for(int x:ans[i]) cout<<wrd[x]<<" ";
		cout<<"\n";
	}
	return 0;
}
```
