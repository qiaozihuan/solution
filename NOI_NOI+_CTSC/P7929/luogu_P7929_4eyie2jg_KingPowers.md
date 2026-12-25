一眼肯定是要跑基环树 dp 的，所以先考虑如果是树怎么做。

不难想到设 $f_{u,0/1/2/3}$ 表示 $u$ 子树内：

- $0$ 表示 $u$ 不是关键点且 $u$ 的儿子里没有关键点。

- $1$ 表示 $u$ 不是关键点但 $u$ 的儿子里有关键点。

- $2$ 表示 $u$ 是关键点但 $u$ 的儿子里没有关键点。

- $3$ 表示 $u$ 是关键点且 $u$ 的儿子里有关键点。

这些情况下的最小关键点个数。

转移比较基础，不写了。

对于基环树的情况，我们考虑任意取出一条环上的边 $(u,v)$，断掉这条边之后就会变成一棵树，这样我们就只需要在树的基础上考虑 $u,v$ 两个点之间的限制即可，不妨再继续分讨：

- 如果最后 $u,v$ 都不是关键点，以 $u$ 为根 dp，并钦定 $v$ 不能是关键点即可，统计 $f_{u,1}$ 为答案。

- 如果最后 $u$ 是关键点且 $v$ 不是关键点，以 $u$ 为根 dp，并钦定 $v$ 及其邻居不能是关键点即可，统计 $f_{u,3}$ 为答案。

- 如果最后 $v$ 是关键点且 $u$ 不是关键点，以 $u$ 为根 dp，并钦定 $v$ 是关键点即可，统计 $f_{u,0}$ 为答案。

- 如果最后 $u,v$ 都是关键点，以 $u$ 为根 dp，并钦定 $v$ 是关键点且 $v$ 的邻居不能是关键点即可，统计 $f_{u,2}$ 为答案。

钦定 $v$ 的邻居不能为关键点不需要特判，dfs 到 $v$ 时直接令 $f_{v,1/3}$ 的 dp 值改为 $f_{v,0/2}$ 即可，并令其它状态的值为 $\infty$。

我的代码写得非常长，但是实际一大半的内容都是复制粘贴的，四个 dfs 只有开始和结束的钦定部分不一样，并不算难写。

时间复杂度显然的 $O(n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define deb(x) cerr << #x"=" << x << '\n';
using namespace std;
const int N = 5e5 + 5, INF = 1e18;
int n, a[N], deg[N];
int du, dv, f[N][4], tmp[4];  //没选没儿子选 没选有儿子选 选了没儿子选 选了有儿子选
bool g[N][4], inc[N];
vector<int> e[N];
void cmin(int &x, int y){x = min(x, y);}
void dfs1(int now, int fa){
	if(now == dv){  //钦定另一端必须不选
		g[now][0] = 1;
		f[now][0] = 0;
	}
	else{
		g[now][0] = g[now][2] = 1;
		f[now][0] = 0; f[now][2] = 1;
	}
	for(int to : e[now]){
		if(to == fa) continue;
		dfs1(to, now);
		For(i, 0, 3) tmp[i] = INF;
		if(g[now][0] && g[to][1]) cmin(tmp[0], f[now][0] + f[to][1]);
		if(g[now][0] && g[to][3]) cmin(tmp[1], f[now][0] + f[to][3]);
		if(g[now][1] && g[to][1]) cmin(tmp[1], f[now][1] + f[to][1]);
		if(g[now][2] && g[to][0]) cmin(tmp[2], f[now][2] + f[to][0]);
		if(g[now][2] && g[to][2]) cmin(tmp[3], f[now][2] + f[to][2]);
		if(g[now][3] && g[to][0]) cmin(tmp[3], f[now][3] + f[to][0]);
		For(i, 0, 3) f[now][i] = tmp[i], g[now][i] = tmp[i] != INF;
	}
}
void dfs2(int now, int fa){
	if(now == dv){  //钦定另一端必须选
		g[now][2] = 1;
		f[now][2] = 1;
	}
	else{
		g[now][0] = g[now][2] = 1;
		f[now][0] = 0; f[now][2] = 1;		
	}
	for(int to : e[now]){
		if(to == fa) continue;
		dfs2(to, now);
		For(i, 0, 3) tmp[i] = INF;
		if(g[now][0] && g[to][1]) cmin(tmp[0], f[now][0] + f[to][1]);
		if(g[now][0] && g[to][3]) cmin(tmp[1], f[now][0] + f[to][3]);
		if(g[now][1] && g[to][1]) cmin(tmp[1], f[now][1] + f[to][1]);
		if(g[now][2] && g[to][0]) cmin(tmp[2], f[now][2] + f[to][0]);
		if(g[now][2] && g[to][2]) cmin(tmp[3], f[now][2] + f[to][2]);
		if(g[now][3] && g[to][0]) cmin(tmp[3], f[now][3] + f[to][0]);
		For(i, 0, 3) f[now][i] = tmp[i], g[now][i] = tmp[i] != INF;
	}
}
void dfs3(int now, int fa){
	if(now == dv){  //钦定另一端必须不选
		g[now][0] = 1;
		f[now][0] = 0;
	}
	else{
		g[now][0] = g[now][2] = 1;
		f[now][0] = 0; f[now][2] = 1;
	}
	for(int to : e[now]){
		if(to == fa) continue;
		dfs3(to, now);
		For(i, 0, 3) tmp[i] = INF;
		if(g[now][0] && g[to][1]) cmin(tmp[0], f[now][0] + f[to][1]);
		if(g[now][0] && g[to][3]) cmin(tmp[1], f[now][0] + f[to][3]);
		if(g[now][1] && g[to][1]) cmin(tmp[1], f[now][1] + f[to][1]);
		if(g[now][2] && g[to][0]) cmin(tmp[2], f[now][2] + f[to][0]);
		if(g[now][2] && g[to][2]) cmin(tmp[3], f[now][2] + f[to][2]);
		if(g[now][3] && g[to][0]) cmin(tmp[3], f[now][3] + f[to][0]);
		For(i, 0, 3) f[now][i] = tmp[i], g[now][i] = tmp[i] != INF;
	}
	if(now == dv){  //这里要求周围没有选的
		f[now][1] = f[now][0]; g[now][1] = g[now][0];
		For(i, 0, 3) if(i != 1) f[now][i] = INF, g[now][i] = 0;
	}
}
void dfs4(int now, int fa){
	if(now == dv){  //钦定另一端必须选
		g[now][2] = 1;
		f[now][2] = 1;
	}
	else{
		g[now][0] = g[now][2] = 1;
		f[now][0] = 0; f[now][2] = 1;		
	}
	for(int to : e[now]){
		if(to == fa) continue;
		dfs4(to, now);
		For(i, 0, 3) tmp[i] = INF;
		if(g[now][0] && g[to][1]) cmin(tmp[0], f[now][0] + f[to][1]);
		if(g[now][0] && g[to][3]) cmin(tmp[1], f[now][0] + f[to][3]);
		if(g[now][1] && g[to][1]) cmin(tmp[1], f[now][1] + f[to][1]);
		if(g[now][2] && g[to][0]) cmin(tmp[2], f[now][2] + f[to][0]);
		if(g[now][2] && g[to][2]) cmin(tmp[3], f[now][2] + f[to][2]);
		if(g[now][3] && g[to][0]) cmin(tmp[3], f[now][3] + f[to][0]);
		For(i, 0, 3) f[now][i] = tmp[i], g[now][i] = tmp[i] != INF;
	}
	if(now == dv){  //这里要求周围没有选的
		f[now][3] = f[now][2]; g[now][3] = g[now][2];
		For(i, 0, 2) f[now][i] = INF, g[now][i] = 0;
	}
}
void Solve(){
	cin >> n;
	For(i, 1, n){
		int u, v; cin >> u >> v;
		e[u].emplace_back(v);
		e[v].emplace_back(u);
		deg[u]++; deg[v]++;
	}
	queue<int> q;
	fill(inc + 1, inc + n + 1, 1);
	For(i, 1, n) if(deg[i] == 1) q.push(i);
	while(!q.empty()){
		int now = q.front(); q.pop();
		inc[now] = 0;
		for(int to : e[now]){
			deg[to]--;
			if(deg[to] == 1) q.push(to);
		}
	}
	For(i, 1, n) if(inc[i])
		for(int j : e[i]) if(inc[j]) du = i, dv = j;
	e[du].erase(find(e[du].begin(), e[du].end(), dv));
	e[dv].erase(find(e[dv].begin(), e[dv].end(), du));

	int ans = INF;
	For(i, 1, n){
		f[i][0] = f[i][1] = f[i][2] = f[i][3] = INF;
		g[i][0] = g[i][1] = g[i][2] = g[i][3] = 0;
	}
	dfs1(du, 0);
	if(g[du][1]) ans = min(ans, f[du][1]);

	For(i, 1, n){
		f[i][0] = f[i][1] = f[i][2] = f[i][3] = INF;
		g[i][0] = g[i][1] = g[i][2] = g[i][3] = 0;
	}
	dfs2(du, 0);
	if(g[du][0]) ans = min(ans, f[du][0]);

	For(i, 1, n){
		f[i][0] = f[i][1] = f[i][2] = f[i][3] = INF;
		g[i][0] = g[i][1] = g[i][2] = g[i][3] = 0;
	}
	dfs3(du, 0);	
	if(g[du][3]) ans = min(ans, f[du][3]);

	For(i, 1, n){
		f[i][0] = f[i][1] = f[i][2] = f[i][3] = INF;
		g[i][0] = g[i][1] = g[i][2] = g[i][3] = 0;
	}
	dfs4(du, 0);
	if(g[du][2]) ans = min(ans, f[du][2]);

	if(ans == INF) cout << -1 << '\n';
	else cout << ans << '\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
