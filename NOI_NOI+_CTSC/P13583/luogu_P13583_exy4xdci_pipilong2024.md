妙妙题。

~~我是直接搜 2-SAT 搜到这题的，所以秒猜正解快人一步（~~

2-SAT 不好直接求树上连通块，恰好原树是无根树，不妨直接钦定一点为根。

对于点 $i$，不妨设它父亲为 $fa_i$，用 $\lnot$ 表示不取，则可以连下列边。
$$
\lnot fa_i \to \lnot i\\
i \to fa_i\\
$$
原因显然，为了保证连通，当一个点取了后则它父亲必须取，否则就与上面的连通块断掉了，逆反可得它父亲不取则它也不取。

对于两个同色的点 $u,v$，能且仅能取一点，可以连下列边：
$$
u \to \lnot v\\
v \to \lnot u\\
\lnot u \to v\\
\lnot v \to u\\
$$

但这样还会有一个问题，就是这么操作根默认必取，所以我们不妨算两次，分别以同色的两个点为根。

当然直接以重心为根可以可以的，读者可以自行实现。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define time lsdfjld
const int maxn = 4e5 + 10;
int T, n, c[maxn / 2], col[maxn / 4][3], fa[maxn / 2];
bool flag = 0;
int time, dfn[maxn], low[maxn], cnt, sccid[maxn];
stack<int> st;
vector<int> e[maxn / 2], E[maxn];
void tarjan(int u) {
	dfn[u] = low[u] = ++time;
	st.push(u);
	for (auto v : E[u]) {
		if (!dfn[v]) {
			tarjan(v);
			low[u] = min(low[u], low[v]);
		} else if (!sccid[v]) low[u] = min(low[u], dfn[v]);
	}
	if (dfn[u] != low[u]) return;
	++cnt;
	while (!st.empty()) {
		int top = st.top();
		st.pop();
		sccid[top] = cnt;
		if (top == u) break;
	}
}
void init() {
	flag = 0;
	for (int i = 1; i <= n; i++) col[i][0] = 0;
	for (int i = 1; i <= n * 2; i++) e[i].clear();
}
void init_tarjan() {
	cnt = time = 0;
	for (int i = 1; i <= n * 4; i++) E[i].clear(), dfn[i] = low[i] = sccid[i] = 0;
	while (!st.empty()) st.pop();
}
void dfs(int u, int f) {
	fa[u] = f;
	for (auto v : e[u]) {
		if (v == f) continue;
		dfs(v, u);
	}
}
void work(int rt) {
	if (flag) return;
	dfs(rt, 0);
	init_tarjan();
#define get(i,k) (i+k*n*2)//0表示不取，1表示取 
	E[get(rt, 0)].push_back(get(rt, 1));
	for (int i = 1; i <= n * 2; i++) {
		if (i == rt) continue;//这里必须要特判，不然若 i=rt，则 fa[i]=0，get(fa[i],1) 就会跳到 n，边就乱了 
		E[get(fa[i], 0)].push_back(get(i, 0));
		E[get(i, 1)].push_back(get(fa[i], 1));
	}
	for (int i = 1; i <= n; i++) {
		int L = col[i][1], R = col[i][2];
		E[get(L, 1)].push_back(get(R, 0)), E[get(L, 0)].push_back(get(R, 1));
		E[get(R, 1)].push_back(get(L, 0)), E[get(R, 0)].push_back(get(L, 1));
	}
	for (int i = 1; i <= n * 4; i++) if (!dfn[i]) tarjan(i);
	for (int i = 1; i <= n * 2; i++) if (sccid[get(i, 0)] == sccid[get(i, 1)]) return;
	flag = 1;
	for (int i = 1; i <= n * 2; i++) if (sccid[get(i, 0)] > sccid[get(i, 1)]) cout << i << " ";
	cout << "\n";
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while (T--) {
		init();
		cin >> n;
		for (int i = 1; i <= n * 2; i++) cin >> c[i], col[c[i]][++col[c[i]][0]] = i;
		for (int i = 1, u, v; i < n * 2; i++) {
			cin >> u >> v;
			e[u].push_back(v), e[v].push_back(u);
		}
		work(col[1][1]), work(col[1][2]);
		if (!flag) cout << "-1\n";
	}
	return 0;
}
```
