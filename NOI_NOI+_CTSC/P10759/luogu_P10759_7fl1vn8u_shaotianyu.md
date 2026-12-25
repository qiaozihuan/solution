### 题意

给一棵以 $0$ 为根的树，每个非根节点有权值 $a_i$。

现有钱数 $x$，从 $0$ 节点出发，第一次走到 $i$ 时 $x \leftarrow x+a_i$。可以以任意顺序遍历若干点，在任意时刻停止。走到一个点之前必须先走到他的父亲。期间 $x$ 恒非负，求最后利润最大值。

$n\le 3\times 10^5$。

### 分析

设 $f_u$ 为进入 $u$ 子树时，手上至少要有 $f_u$，才能赚钱。只需要看目前所有的钱数是否不小于 $f_u$，即可判断可不可走进这棵子树。

再维护 $g_u$ 为手里有 $f_u$ 的钱后，暂时只通过这些，赚到的钱。

可知，用 $(f_u,g_u)$ 这对信息，即可表示选择一个含 $u$ 的连通块。当这个连通块被选择，必然还有一些其他子树可以走入，我们设其为 $S_u$。

求这三个东西。

先考虑边界，对于叶子而言：
- 若 $a_u \le 0$，选它肯定不赚钱，$f_u=+\infty,g_u=0,S_u= \varnothing$。
-  若 $a_u > 0$，则 $f_u=0,g_u=a_u,S_u= \varnothing$。

然后考虑从子递归到父。

考虑 $u$ 及其所有儿子 $v \in T_u$。我们先设 $f_u=0,g_u=a_u,S_u=\bigcup_{v\in T_u} (f_v,g_v)$。

若 $a_u > 0$，则不必再做修改。

若 $a_u \le 0$，则考虑走子树，把钱赚回来。依旧遍历 $(f_v,g_v) \in S_u$，每次取 $f_v$ 最小的，然后把进入这棵子树的收益加上，即 $g_u \leftarrow g_u+g_v$，并将 $S_v$ 并进 $S_u$ 中，持续搜索，直至赚钱，也就是 $g_u>0$。

每次，进入子树 $v$ 前需要有 $f_u+g_u \ge f_v$，即现有钱数要不小于子树 $v$ 赚钱的需求，于是每次用 $f_v-g_u$ 更新 $f_u$，取所有 $v$ 该值的最大值。

现 $f,g,S$ 都已求得，设目前钱数为 $x$，维护一个集合 $A$ 表示现在可选的子树。

对于 $(f_u,g_u) \in A$，每次取 $f_u$ 最小的一对，若 $f_u \le x$，则代表可选，更新 $x \leftarrow x+g_u$ 和 $A \leftarrow A \cup S_u \backslash (f_u,g_u)$。若不可选就跳过，$A \leftarrow A \backslash (f_u,g_u)$。最后的 $x$ 就是最大的钱数。注意答案要减去本金。

这样就做完了，$S$ 用优先队列实现，启发式合并，时间复杂度 $O(n \log^2 n)$。

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
#define int long long
#define pii pair<int,int> 
using namespace std;
const int N=3e5+10;

int n,x;
int a[N],f[N],g[N];
priority_queue<pii,vector<pii>,greater<pii>> q[N];
vector <int> G[N]; 

void merge(int i,int j){
	if(q[i].size()>q[j].size()) swap(q[i],q[j]);
	while(!q[i].empty()) q[j].push(q[i].top()),q[i].pop();
}

void dfs(int u){
	if(!G[u].size()){
		if(a[u]>0) f[u]=0,g[u]=a[u];
		else f[u]=2e18,g[u]=0;
		return;
	}
	f[u]=0,g[u]=a[u];
	for(auto v:G[u]){
		dfs(v);	
		q[u].push({f[v],v});
	}
	if(!u) return;
	if(a[u]<=0){
		while(!q[u].empty()){
			pii pr=q[u].top();q[u].pop();
			int v=pr.second;
			f[u]=max(f[u],f[v]-g[u]);
			g[u]+=g[v];merge(v,u);
			if(g[u]>0) break;
		}	
		if(g[u]<=0) f[u]=2e18;
	}
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>x;
	rep(i,1,n){
		int fa;
		cin>>a[i]>>fa;
		G[fa].push_back(i);
	}
	dfs(0);
	int nw=x;
	while(!q[0].empty()){
		int u=q[0].top().second;q[0].pop();
		if(f[u]>nw) break;
		nw+=g[u];
		while(!q[u].empty()) q[0].push(q[u].top()),q[u].pop();
	}
	cout<<nw-x; 
	return 0;
}
```
