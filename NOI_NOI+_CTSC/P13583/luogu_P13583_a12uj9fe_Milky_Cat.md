可爱题。妙妙题。

考虑相同颜色的约束即为，假设 $u$ 和 $v$ 同色，那么 $u$ 选了 $v$ 一定不选，反之 $v$ 一定选，这部分是好做的。

然后考虑连通块的问题，如果有个根会很好做，假设 $u$ 是 $v$ 的父亲，如果 $v$ 选了 $u$ 一定选，如果 $u$ 不选 $v$ 一定不选。

考虑根需要怎么样答案才能对，显然根要在选出的连通块内，然后因为每种颜色只有两个点，任取一种颜色，枚举两个点为根的情况跑就可以了。

放函数里枚举应该优雅一些。

```cpp
#include<bits/stdc++.h>
using namespace std;
int T, n, a[200005];
vector<int> tr[200005], G[400005];
int dfn[400005], low[400005], col[400005];
vector<int> qwq[200005];
int cnt, ccnt;
bool vis[400005];
stack<int> s;
void tarjan(int u){
	dfn[u] = low[u] = ++cnt;
	s.push(u);
	vis[u] = 1;
	for (auto &v : G[u]){
		if (!dfn[v]){
			tarjan(v);
			low[u] = min(low[u], low[v]);
		}else if (vis[v])
			low[u] = min(low[u], dfn[v]);
	}
	if (dfn[u] == low[u]){
		ccnt++;
		while (!s.empty()){
			int v = s.top();
			s.pop();
			vis[v] = 0;
			col[v] = ccnt;
			if (u == v)
				break;
		}
	}
}
void clr(){
	cnt = ccnt = 0;
	for (int i = 1; i <= 4 * n; i++){
		vis[i] = dfn[i] = low[i] = col[i] = 0;
		G[i].clear();
	}
}
void tclr(){
	for (int i = 1; i <= 2 * n; i++)
		tr[i].clear();
}
void dfs(int u, int fa){
	for (auto v : tr[u]){
		if (v == fa)
			continue;
		G[u + 2 * n].emplace_back(v + 2 * n);
		G[v].emplace_back(u);
		dfs(v, u);
	}
}
void work(){
	for (auto r : qwq[1]){
		clr();
		dfs(r, 0);
		for (int i = 1; i <= n; i++){
			int u = qwq[i][0], v = qwq[i][1];
			G[u + 2 * n].emplace_back(v);
			G[v + 2 * n].emplace_back(u);
			G[u].emplace_back(v + 2 * n);
			G[v].emplace_back(u + 2 * n);
		}
		for (int i = 1; i <= 2 * n; i++){
			if (!dfn[i])
				tarjan(i);
		}
		bool flg = 0;
		for (int i = 1; i <= 2 * n; i++){
			if (col[i] == col[i + 2 * n]){
				flg = 1;
				break;
			}
		}
		if (flg)
			continue;
		for (int i = 1; i <= 2 * n; i++)
			if (col[i] < col[i + 2 * n]){
				cout << i << " ";
			}
		cout << "\n";
		return;
	}
	cout << "-1\n";
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> T;
	while (T--){
		cin >> n;
		for (int i = 1; i <= n; i++)
			qwq[i].clear();
		for (int i = 1; i <= 2 * n; i++){
			cin >> a[i];
			qwq[a[i]].emplace_back(i);
		}
		tclr();
		for (int i = 1; i < 2 * n; i++){
			int u, v;
			cin >> u >> v;
			tr[u].emplace_back(v);
			tr[v].emplace_back(u);
		}
		work();
	}
	return 0;
}
```
