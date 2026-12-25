一道很水的题。

我们看到所有路径统计贡献不难想到点分治。

考虑现在在分治中心 $c$ 上统计答案。

我们对于点 $i,j$ 满足 $i \to c \to j$ 这一条路径能在 $j$ 处集邮必须满足：
$$len(i,j) \ge t_j \Rightarrow dep_i + dep_j \ge t_j \Rightarrow dep_i \ge t_j - dep_j$$

但是有一种情况是 $j$ 为 $i$ 的祖先，此时 $len(i,j) = dep_i - dep_j$，变成：
$$dep_i - dep_j \ge t_j \Rightarrow dep_i \ge t_j + dep_j$$

然后考虑点 $i$ 的所有的满足条件的点，发现我们对于另外一个子树中的点 $j$，只需要 $i \to j$ 这一条路径上集上邮就可以以点 $j$ 为终点。

由于上面的条件，分别讨论在 $c \to j$ 这一条路径和在 $i \to c$ 这一条路径就可以了。

如果是在 $c \to j$ 这一条路径上，我们记录每一个点 $u$ 到 $c$ 这一条路径上 $(t_j - dep_j)_{\min}$，然后变成二维数点，用排序加双指针做就行。

另一种情况来说，我们对于所有的点 $i$ 使得可以在 $i \to c$ 这一条路径上集邮的点打个标记，具体判断的时候记录路径上 $(t_j + dep_j)_{\min}$，然后再判断与 $dep_i$ 大小。

对于每一个打上标记的点 $i$，我们当然可以以所有 $dep_j \le D - dep_i$ 的点 $j$ 作为终点，这个用树状数组做就行。

然后会做重的原因就是存在点 $j$ 满足 $i \to c,c \to j$ 这两条路径上都可以集邮，在二维数点的过程当中扫到一个点，减去那个点在 $i \to c$ 的贡献就行。

后面的就是朴素的点分治中子树容斥，不过多赘述。

~~我强烈谴责点分治或点分树题目中不放代码的题解。~~

:::success[]
```cpp
#include<bits/stdc++.h>
using namespace std;

// 点分治

struct Fenwick{
	int tree[400005],n;
	void init(int _){ n = _; }
	void add(int x,int y){ for (++x;x <= n;x += x & -x) tree[x] += y; }
	int sum(int x){ int res = 0; for (++x;x;x -= x & -x) res += tree[x]; return res; }
	int qry(int l,int r){ return l > r ? 0 : sum(r) - sum(l - 1); }
} tr,tdep;
int n,D,ans[400005],t[400005];
vector <int> e[400005];
int root,all,msz[400005],sz[400005],top,m;
struct Point{ int dep,dis,u,tag; } stk[400005],tmp[400005];
bool vis[400005],in[400005];

void SIZE(int now,int fa){
	all += sz[now] = 1;
	for (auto v : e[now]) if (!vis[v] &&  v != fa)
		SIZE(v,now), sz[now] += sz[v];
}

void DP(int now,int fa){
	msz[now] = all - sz[now];
	for (auto v : e[now]) if (!vis[v] && v != fa)
		msz[now] = max(msz[now],sz[v]),
		DP(v,now);
	if (msz[now] < msz[root])
		root = now;
}

void add(int now,int fa,int dis,int dep,int mn){
	dis = min(dis,t[now] - dep);
	mn = min(mn,dep + t[now]);
	stk[++top] = {dep,dis,now,dep >= mn};
	for (auto v : e[now]) if (v != fa && !vis[v])
		add(v,now,dis,dep + 1,mn);
}

void calc(int L,int R,int f){
//	cout << "(calc)root = " << root << ": " << L << ' ' << R << '\n';
//	for (int i = L;i <= R;++i) cout << stk[i].dis << ' ' << stk[i].dep << ' ' << stk[i].u << '\n';
	sort(stk + L,stk + R + 1,[](Point x,Point y){ return x.dep < y.dep; });
	m = 0; for (int i = L;i <= R;++i) tmp[++m] = stk[i], tdep.add(stk[i].dep,1); int j = 0;
	sort(tmp + 1,tmp + m + 1,[](Point x,Point y){ return x.dis < y.dis; });
	for (int i = L;i <= R;++i){
		while (j < m && tmp[j + 1].dis <= stk[i].dep) ++j, tr.add(tmp[j].dep,1), tdep.add(tmp[j].dep,-1);
//		cout << i << "(" << stk[i].u << ") -> " << j << ' ' << stk[i].dep << ' ' << tr.qry(0,max(-1,D - stk[i].dep)) << '\n';
		ans[stk[i].u] += f * tr.qry(0,D - stk[i].dep);
		if (stk[i].tag) ans[stk[i].u] += f * tdep.qry(0,D - stk[i].dep);
//		if (stk[i].tag) cout << " extra " << tdep.qry(0,D - stk[i].dep) << '\n';
	}
	for (int i = 1;i <= j;++i)
		tr.add(tmp[i].dep,-1);
	for (int i = j + 1;i <= m;++i)
		tdep.add(tmp[i].dep,-1);
//	for (int i = 1;i <= n;++i) cout << ans[i] << ' '; cout << '\n';
//	cout << '\n';
}

void dfs(int now){
	SIZE(root = now,all = 0);
	DP(now,now); vis[now = root] = 1;
	SIZE(now,all = 0);
//	cout << " f root = " << now << " ----------- \n";
	for (auto v : e[now]) if (!vis[v]){
		int cur = top;
		add(v,now,1000000000,1,t[now]);
		calc(cur + 1,top,-1);
	} stk[++top] = {0,t[now],now,t[now] == 0};
	calc(1,top,1); top = 0;
	for (auto v : e[now]) if (!vis[v])
		dfs(v);
}

signed main(){
	freopen("stamps.in","r",stdin);
	freopen("stamps.out","w",stdout);
	cin >> n >> D; tr.init(n); tdep.init(n);
	for (int i = 1;i <= n;++i)
		cin >> t[i];
	for (int i = 1,u,v;i < n;++i){
		cin >> u >> v;
		e[u].emplace_back(v);
		e[v].emplace_back(u);
	} dfs(1);
	for (int i = 1;i <= n;++i)
		cout << ans[i] << '\n';
	return 0;
} 

/*
8 3
3 1 2 3 0 3 3 1 
1 2
2 3
2 4
3 5
2 6
4 7
6 8

5 3
3 1 2 3 4
1 2
2 3
2 4
4 5
*/
```
:::
